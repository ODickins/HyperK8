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
- A hosted control plane (control-plane nodes are VMs the user can see).
- Replacing SCVMM or Azure Local / AKS hybrid features beyond Kubernetes.

## Architecture

A Windows controller service is the cloud API; Cluster API does the orchestration; a host agent on every Hyper-V host does the VM and disk work.

```mermaid
flowchart LR
    CLI["hyperk8 CLI / REST API"] --> CTL["HyperK8 Controller<br/>Windows service (HA role)"]
    CTL -- creates CRs --> MGMT["Management cluster<br/>CAPI + Hyper-V provider"]
    GHCR["GHCR<br/>signed node VHDX (OCI)"] -- pulls by digest --> CTL
    MGMT -- VM create / delete --> AGENT["Host agent, per host<br/>WMI: VMs, disks, VHDX"]
    AGENT <-- VMs + vsock --> VMS["Workload cluster VMs<br/>3 control plane + pools"]
    AGENT --> CSV[("Cluster Shared Volume<br/>golden images, node disks, HyperVolume PVCs")]
```

- **HyperK8 Controller** (Windows service, a failover-cluster role for HA): REST API and `hyperk8` CLI, image cache, IP pools, HyperVolume pool and key creation.
- **Management cluster:** a small 1–3 VM cluster the controller creates first. It runs the Cluster API controllers and `cluster-api-provider-hyperv`, which calls the host agents to create, start and delete VMs.
- **Host agent:** extends the HyperVolume Agent model (local WMI, no WinRM). It creates VMs from differencing disks off the golden image, attaches config ISOs and registers VMs as cluster roles.
- **Workload clusters:** Talos VMs with kube-vip, Cilium and the HyperVolume CSI driver preinstalled.

## Feature mapping to GKE

Every GKE feature has a Hyper-V equivalent; networking is the only hard one.

| GKE feature | HyperK8 equivalent | Difficulty |
| --- | --- | --- |
| Node images | Signed, pre-built VHDX (Talos preferred), pulled from GHCR by digest | Medium |
| Provisioning | Differencing disk from the golden image + `New-VM` over WMI; first-boot config by a NoCloud/Talos config ISO | Easy–medium |
| HA / placement | VMs registered as failover-cluster roles; `AntiAffinityClassNames` spreads control-plane nodes across hosts | Easy |
| Bootstrap | Talos machine config (or kubeadm join tokens over cloud-init) | Medium |
| Load balancers | kube-vip for the API VIP; MetalLB or Cilium LB-IPAM for `LoadBalancer` Services from a per-cluster IP pool | Hard |
| CNI | Cilium | Medium |
| Persistent disks | HyperVolume (exists) | Done |
| Node pools, autoscaling | Cluster API MachineDeployments + the stock Cluster Autoscaler | Medium–hard |
| Upgrades | Rolling immutable replacement: new VM on the new image, cordon and drain, delete the old VM | Medium |
| Auto-repair | Cluster API MachineHealthCheck replaces unhealthy VMs | Medium |
| `gcloud container` CLI | `hyperk8` CLI + REST API on the controller | Medium |

## Node pools, autoscaling and vertical scaling

Horizontal autoscaling is the primary mechanism; a vertical change is a rolling node replacement, as in GKE.

- **Pools** are Cluster API MachineDeployments, each with a machine size (vCPU, memory, disk) and a count or an autoscale range.
- **Horizontal autoscaling:** the stock Cluster Autoscaler with the Cluster API provider adds and removes VMs.
- **Vertical scaling (changing a pool's machine size):** a new MachineTemplate, rolled out node by node (drain, new VM at the new size, delete the old VM).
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

1. **MVP (a few months):** create and delete a cluster, fixed-size pools, Talos images from CI, kube-vip, Cilium, HyperVolume preinstalled, kubeconfig out.
2. **Managed pools:** Cluster API provider (`cluster-api-provider-hyperv`), autoscaling, MachineHealthCheck, machine-size changes by rolling replacement.
3. **Lifecycle:** rolling Kubernetes/OS upgrades, etcd backups to the CSV, a web UI.

## Risks

| Risk | Mitigation |
| --- | --- |
| Networking varies per site (VLANs, DHCP, IP ownership) | Make the IP pool and switch explicit inputs; validate before create |
| Upgrade bugs break clusters | Immutable nodes, surge 1, etcd snapshots before each control-plane step |
| Host capacity overcommitted by autoscaling | Capacity check on memory and CSV space before every scale-up |
| Scope creep toward a full cloud | Hold to the non-goals; lean on Cluster API and Talos rather than custom code |
| Overlap with Microsoft AKS hybrid | Position as open-source and standalone: no Azure Arc or licence |

## Open questions

- Talos only, or Ubuntu + kubeadm as a second image?
- Is the Cluster API management cluster a VM set the controller creates, or does the controller embed the CAPI controllers?
- One controller per failover cluster, or one per site managing several clusters?
