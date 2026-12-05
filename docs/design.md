# HyperK8 design: Kubernetes on Hyper-V, end to end

Background design notes. Status: proposal, 2026-12-05.

## Summary

HyperK8 (pronounced "hyper-kate") is a Windows service on a Hyper-V failover cluster that creates and runs whole Kubernetes clusters as VMs, as close to GKE as on-premises Hyper-V allows. Clusters are built from signed, pre-built node images (VHDX). Node pools scale and repair themselves, and [HyperVolume](https://github.com/ODickins/HyperVolume) provides persistent storage. It is feasible: the MVP is a few months for one engineer, and full GKE-like behaviour is more than a year. Most of that time goes on networking and safe upgrades, not on creating VMs.

**Goals**

- One command or API call creates a highly available cluster and returns a kubeconfig.
- Node pools with fixed size or autoscaling, a machine size per pool, auto-repair and rolling upgrades.
- Immutable, signed node images, built and published by GitHub Actions.
- Two modes: bring-your-own cluster (HyperVolume CSI only) or HyperK8, a full end-to-end managed cluster.
- The same trust model as HyperVolume: no WinRM, no credentials in guests, one pool per cluster.

**Non-goals (v1)**

- Windows worker nodes, GPU passthrough, multi-site clusters.
- A hosted control plane in v1 (control-plane nodes are VMs the user can see); a later phase may add one (see Control plane).
- Replacing SCVMM or Azure Local / AKS hybrid features beyond Kubernetes.

## Architecture

One HyperK8 Controller, running as a failover-cluster role, orchestrates; a host agent on every Hyper-V host does the local VM and disk work. Kubernetes runs only inside the VMs: the controller manages VMs, never Kubernetes itself. There is no management cluster.

```mermaid
flowchart LR
    CLI["hyperk8 CLI / REST API"] --> CTL["HyperK8 Controller<br/>failover-cluster role (one active)"]
    GHCR["GHCR<br/>signed node VHDX (OCI)"] -- pulls by digest --> CTL
    CTL -- state, requests, lease --> CSV[("Cluster Shared Volume<br/>state, golden images, node disks, HyperVolume PVCs")]
    CTL -- create VM, add role, live-migrate --> WSFC["Failover Clustering<br/>placement, anti-affinity"]
    AGENT["Host agent, every host<br/>local WMI: VMs, disks, ISO, KVP, vsock"] -- reads requests --> CSV
    AGENT <-- vsock --> VMS["Cluster VMs<br/>control plane + pools"]
    VMS -- autoscaler, via vsock --> AGENT
```

- **Host agent** (an ordinary Windows service on every node, installed by the MSI): local WMI work on its own host (VMs, differencing disks, config ISOs, KVP), and the vsock endpoint for its VMs (node bootstrap, the HyperVolume CSI driver, the autoscaler). It is the HyperVolume Agent, or the same service grown.
- **HyperK8 Controller** (the MSI installs it on every node; it is registered once as a Generic Service clustered role, so WSFC runs exactly one active copy and moves it if its host fails): the REST API and `hyperk8` CLI, the image cache, IP pools, HyperVolume pool and key creation, and every reconcile loop (cluster create and delete, pool scaling, rolling upgrades, auto-repair).
- **Cluster VMs:** Talos (or a locked-down Ubuntu) with kube-vip, Cilium and the HyperVolume CSI driver preinstalled.

### Creating VMs on other hosts

No remote WMI or WinRM between hosts: they bring credentials and Kerberos problems the design avoids. Two ways, simplest first:

1. **Create locally, let WSFC place it:** the controller creates the VM on its own host through local WMI, adds it as a clustered VM role and live-migrates it to the target host (`Move-ClusterVirtualMachineRole`). Only cluster operations, no remote calls.
2. **Ask the target's host agent** through files on the CSV (a request file and a result file, like HyperVolume's leases and `_hosts` status files), when the disk or ISO must be prepared on that host.

### One controller, safely

- WSFC quorum ensures one owner. A **fencing lease** on the CSV adds a second guard: an epoch the controller holds, renews and checks before every action, so a controller paused through a partition can't act after a new one has taken over.
- **State lives on the CSV** (`_hyperk8\clusters\<name>.json`: desired state and progress), never only in memory. A failed-over controller resumes where the last one stopped.
- **Every step is idempotent and resumable.** A failover halfway through an upgrade simply continues, as HyperVolume already handles live migration mid-operation.

### Why not Cluster API and a management cluster

| Need | With a management cluster | With the WSFC controller |
| --- | --- | --- |
| Single orchestrator | CAPI leader election | WSFC role + CSV lease |
| Pools and replacement | MachineDeployments | the controller's own loop |
| Autoscaling | Cluster Autoscaler CAPI provider | Cluster Autoscaler in each cluster, `externalgrpc` provider, calling the controller over vsock through its host agent |
| Upgrades and repair | CAPI rollouts, MachineHealthCheck | the controller's drain-and-replace loop |
| Extra VMs | 1–3 | none |

The cost is writing and maintaining the reconcile logic instead of reusing Cluster API. In return there is no bootstrap cluster, everything is Windows-native for Hyper-V admins, and the install is one MSI.

## Control plane

The control plane runs in Linux VMs, never as a clustered Windows service: kube-apiserver, the controller manager and the scheduler are supported only on Linux, etcd only experimentally on Windows, and a Generic Service role is active/passive while etcd's availability comes from a 3- or 5-member quorum. etcd is also very sensitive to fsync latency, which a CSV in redirected I/O or mid-failover makes worst.

| Mode | Shape | For |
| --- | --- | --- |
| `--control-plane=compact` | One control-plane VM as a clustered role; WSFC restarts it on another host within a minute or two after a host failure, live migration covers maintenance. k3s-style datastore (SQLite or embedded etcd) on its VHDX. | Dev and small clusters |
| `--control-plane=ha` | Three control-plane VMs with real etcd quorum, kept on different hosts (see Placement). | Production |
| Hosted (later phase) | Each cluster's control plane as pods in a shared HA cluster (Kamaji or k0smotron); workload clusters are worker VMs only. Closest to how GKE works; that shared cluster becomes critical infrastructure. | Many clusters |

`--control-plane=ha` on a 2-node failover cluster is refused (three separate hosts aren't possible), offering `compact` instead.

## Placement and anti-affinity

Control-plane VMs are kept on different hosts by Failover Clustering itself, which respects the rules during placement, failover, node drain and load balancing, so live migration doesn't undo them.

- **Affinity rules** (Windows Server 2022 and later, Azure Local): one rule per cluster.
  ```powershell
  New-ClusterAffinityRule -Name "hk8-prod-cp" -RuleType DifferentNode
  Add-ClusterGroupToAffinityRule -Name "hk8-prod-cp" -Groups "hk8-prod-cp-1","hk8-prod-cp-2","hk8-prod-cp-3"
  ```
  Also `SameNode`, `DifferentFaultDomain` (racks or chassis, with `Set-ClusterFaultDomain`) and `SameFaultDomain`.
- **`AntiAffinityClassNames`** on older versions: `(Get-ClusterGroup "hk8-prod-cp-1").AntiAffinityClassNames = "hk8-prod-cp"`. Soft by default; `(Get-Cluster).ClusterEnforcedAntiAffinity = 1` makes it hard.
- **Soft rules plus checking.** A hard rule with three control-plane VMs on three hosts leaves one VM offline while a host is patched (a 3-member etcd survives on 2, but nothing gains). The controller keeps the rule soft, checks placement every cycle, and logs and alerts when two control-plane VMs share a host.
- **Workers** get a soft rule per pool: spread out, allowed to double up.
- **Host patching:** `Suspend-ClusterNode -Drain` and Cluster-Aware Updating live-migrate VMs off one host at a time within the rules, so etcd keeps quorum.
- **Optional:** possible-owner lists keep control planes off chosen hosts.

**Verify on a real host:** the affinity-rule cmdlet names and behaviour on the target Windows Server version.

## Node bootstrap

A new VM learns its cluster, role, IP and credentials with no network, in two stages:

1. **Static, non-secret bootstrap through KVP** (the Hyper-V Data Exchange integration service; the host writes with `Msvm_VirtualSystemManagementService.AddKvpItems`, the guest's `hv_kvp_daemon` reads `/var/lib/hyperv/.kvp_pool_0`): IP, gateway, DNS, cluster ID, role. A tiny config ISO is the fallback.
2. **Everything sensitive over vsock:** a boot agent in the image (a systemd unit before kubelet) connects to CID 2 on a HyperK8 port. The host agent takes the caller's VM ID from the socket, exactly as HyperVolume does, and returns only that VM's config: join token, certificates, full node config. Nothing secret is written to disk or an ISO, and it can be fetched again at upgrade or rejoin.

| | Config ISO | KVP | vsock |
| --- | --- | --- | --- |
| Works with no network | yes | yes | yes |
| Secrets stored at rest | yes, until deleted | small, in VM config | no |
| Size | any | 512 B keys, 2 KB values | any |
| Change after boot | re-attach | yes | yes |
| Image support | universal (cloud-init `cidata`, Talos config volume) | needs the KVP daemon | needs a boot agent |

Writing config into the new disk before first boot is rejected: Windows can't write ext4, and mounting VHDXs on the host is fiddly and racy. Talos has no native vsock config source: it needs an extension, or the ISO for its initial bootstrap.

**Verify on a real host:** KVP size limits, and the Talos config volume mechanism for the pinned version.

## Feature mapping to GKE

Every GKE feature has a Hyper-V equivalent; networking is the only hard one.

| GKE feature | HyperK8 equivalent | Difficulty |
| --- | --- | --- |
| Node images | Signed, pre-built VHDX (Talos preferred), pulled from GHCR by digest | Medium |
| Provisioning | Differencing disk from the golden image + `New-VM` over WMI; first-boot config by a NoCloud/Talos config ISO | Easy–medium |
| HA / placement | VMs registered as failover-cluster roles; affinity rules keep control-plane VMs on different hosts | Easy |
| Bootstrap | Talos machine config (or kubeadm join tokens over cloud-init) | Medium |
| Load balancers | kube-vip for the API VIP; MetalLB or Cilium LB-IPAM for `LoadBalancer` Services from a per-cluster IP pool | Hard |
| CNI | Cilium | Medium |
| Persistent disks | HyperVolume (exists) | Done |
| Node pools, autoscaling | The controller's pool loop + the stock Cluster Autoscaler (`externalgrpc`, over vsock) | Medium–hard |
| Upgrades | Rolling immutable replacement: new VM on the new image, cordon and drain, delete the old VM | Medium |
| Auto-repair | The controller replaces VMs whose node stays unhealthy | Medium |
| `gcloud container` CLI | `hyperk8` CLI + REST API on the controller | Medium |

## Node pools, autoscaling and vertical scaling

Horizontal autoscaling is the primary mechanism; a vertical change is a rolling node replacement, as in GKE.

- **Pools** are records in the cluster's state on the CSV, each with a machine size (vCPU, memory, disk) and a count or an autoscale range.
- **Horizontal autoscaling:** the stock Cluster Autoscaler runs in each cluster with the `externalgrpc` provider and asks the controller, over vsock through its host agent, to add or remove VMs.
- **Vertical scaling (changing a pool's machine size):** a new pool template, rolled out node by node (drain, new VM at the new size, delete the old VM).
- **Why not live resize:** Hyper-V cannot hot-add vCPUs (a restart is needed). Memory can be hot-added on Gen2 VMs, but shrinking is unreliable and the kubelet reports node capacity only at startup, so the scheduler would not see it.
- **Dynamic Memory** is allowed only as a cushion for spikes, never as the scaling mechanism.
- **Capacity check:** before a scale-up the controller checks free host memory and CSV space across the failover cluster, and refuses with a clear reason rather than overcommitting.

## Machine image pipeline (GitHub Actions)

Node images are built on hosted Linux runners with KVM and converted to VHDX at the end; hosted Windows runners can't run Hyper-V (no nested virtualisation).

1. **Build a raw image** on `ubuntu-24.04`: the Talos `imager` container (`metal`, amd64), or Packer's QEMU builder / `mkosi` for Ubuntu or Flatcar.
2. **Convert:** `qemu-img convert -f raw -O vhdx -o subformat=dynamic,block_size=1M image.raw node.vhdx` (1 MiB blocks, as Hyper-V and HyperVolume use).
3. **Boot test** in QEMU/KVM with OVMF (UEFI): wait for the Talos API or kubelet marker on the serial console.
4. **Compress and sign:** zstd, `SHA256SUMS`, cosign keyless.
5. **Publish** as an OCI artifact to GHCR with `oras push` (release assets are capped at 2 GiB); the controller pulls by digest and verifies the signature.
6. **Real Hyper-V test** on a self-hosted Windows runner in the lab: create a Gen2 VM, boot, join a test cluster, delete.

**Image requirements:** GPT + EFI partition (Gen2); Secure Boot via the Microsoft UEFI CA template and a shim-signed loader, or off; `hv_vmbus`, `hv_storvsc`, `hv_netvsc`, `hv_utils` in the initramfs; no secrets baked in; every input pinned by digest; a small disk (~8 GB) that the controller grows with `Resize-VHD` and first boot expands.

## Networking, security and upgrades

**Networking.** Each cluster gets a VM switch/VLAN and an IP pool (static ranges or DHCP reservations) declared in the controller's config. kube-vip holds the API server VIP; Cilium is the CNI and provides LoadBalancer IPs from the pool (MetalLB as the alternative). No cloud load balancer exists, so the IP pool is a required input.

**Security.**

- The controller talks to hosts the HyperVolume way: a local agent per host, no WinRM, no credentials in guests.
- One HyperK8 cluster = one HyperVolume pool = one key; the controller creates the pool, the key and the `hypervolume-auth` Secret, so the key never passes through a person.
- Node images are verified by cosign signature and digest before any VM is created.
- Talos: no SSH, API-only, mTLS; kubeconfigs issued with short-lived admin credentials.
- The controller API (REST + CLI) is admin-only: Windows authentication, Hyper-V Administrators.

**Upgrades.** Kubernetes and OS upgrades are image upgrades: control plane first (one node at a time, etcd health checked between), then each pool rolled with surge 1 and PodDisruptionBudgets respected. Version skew follows upstream policy (control plane at most one minor ahead). The controller upgrades itself through its MSI, independently of clusters.

## Phasing

1. **MVP (a few months):** create and delete a cluster (`compact` control plane), fixed-size pools, KVP + vsock bootstrap, Talos images from CI, kube-vip, Cilium, HyperVolume preinstalled, kubeconfig out.
2. **Managed pools:** the controller as a failover-cluster role with its CSV lease, autoscaling through `externalgrpc` over vsock, auto-repair, machine-size changes by rolling replacement, `ha` control planes with affinity rules.
3. **Lifecycle:** rolling Kubernetes/OS upgrades, etcd backups to the CSV, a web UI.

## Risks

| Risk | Mitigation |
| --- | --- |
| Networking varies per site (VLANs, DHCP, IP ownership) | Make the IP pool and switch explicit inputs; validate before create |
| Two controllers act at once (partition) | WSFC quorum + the CSV fencing lease checked before every action |
| Upgrade bugs break clusters | Immutable nodes, surge 1, etcd snapshots before each control-plane step |
| Host capacity overcommitted by autoscaling | Capacity check on memory and CSV space before every scale-up |
| Scope creep toward a full cloud | Hold to the non-goals; keep the controller's reconcile loops small; lean on Talos and stock Kubernetes components |
| Overlap with Microsoft AKS hybrid | Position as open-source and standalone: no Azure Arc or licence |

## Open questions

- Talos only, or Ubuntu + kubeadm as a second image?
- Request files on the CSV, or create-locally-and-migrate, as the default way to place VMs?
- One controller per failover cluster, or one per site managing several clusters?
