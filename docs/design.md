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

**Supported platform:** Windows Server 2025 or later on every Hyper-V host (Failover Clustering, affinity rules, current Hyper-V features; one code path to test). Node VMs are Gen2.

## Architecture

One HyperK8 Controller, running as a failover-cluster role, orchestrates; a host agent on every Hyper-V host does the local VM and disk work. Kubernetes runs only inside the VMs: the controller manages VMs, never Kubernetes itself. There is no management cluster.

```mermaid
flowchart LR
    CLI["hyperk8 CLI / REST API"] --> CTL["HyperK8 Controller<br/>failover-cluster role (one active)"]
    GHCR["GHCR<br/>signed node VHDX (OCI)"] -- pulls by digest --> CTL
    CTL -- state, inbox, lease --> CSV[("Cluster Shared Volume<br/>state, golden images, node disks, HyperVolume PVCs")]
    CTL -- add role, affinity rules --> WSFC["Failover Clustering<br/>placement, anti-affinity"]
    AGENT["Host agent, every host<br/>local WMI: VMs, disks, vsock"] -- reads its requests --> CSV
    AGENT <-- vsock --> VMS["Cluster VMs<br/>control plane + pools"]
    VMS -- autoscaler, via vsock --> AGENT
```

- **Host agent** (an ordinary Windows service on every node, installed by the MSI): local WMI work on its own host (creating and deleting VMs, copying node disks), and the vsock endpoint for its VMs (node bootstrap, the HyperVolume CSI driver, the autoscaler). It is the HyperVolume Agent, or the same service grown.
- **HyperK8 Controller** (the MSI installs it on every node; it is registered once as a Generic Service clustered role, so WSFC runs exactly one active copy and moves it if its host fails): the REST API and `hyperk8` CLI, the image cache, IP pools, HyperVolume pool and key creation, and every reconcile loop (cluster create and delete, pool scaling, rolling upgrades, auto-repair).
- **Cluster VMs:** Talos (or a locked-down Ubuntu) with kube-vip, Cilium and the HyperVolume CSI driver preinstalled.

### Creating VMs on other hosts

No remote WMI or WinRM between hosts: they bring credentials and Kerberos problems the design avoids. **The controller asks the target host's agent** to create the VM there, through the shared inbox on the CSV (a request file and a result file, like HyperVolume's leases and `_hosts` status files). The agent copies the node disk, creates the VM locally and reports back; the controller then adds the clustered role and affinity rules. No live migration per VM.

The controller picks the target host before asking: free memory and CSV space, **keeping the failover cluster's N+1 reserve** (the capacity to restart every VM if the largest host fails), so a full host fails the check early instead of the create failing late.

Rejected: creating every VM on the controller's own host and live-migrating it (`Move-ClusterVirtualMachineRole`): a migration per VM, and failures surface late on full hosts.

### One controller, safely

- WSFC quorum ensures one owner. A **fencing lease** on the CSV adds a second guard: an epoch the controller holds and renews. **What it guards:** the epoch is checked before each operation starts and written into every request the controller issues; host agents refuse requests carrying an older epoch than the lease's. A Hyper-V job already in flight can't be fenced, so every operation is idempotent: a second controller finishing or repeating it reaches the same state.
- **State lives on the CSV** (`hyperk8\clusters\<name>\cluster.json`: desired state and progress), never only in memory. A failed-over controller resumes where the last one stopped.
- **Every step is idempotent and resumable.** A failover halfway through an upgrade simply continues, as HyperVolume already handles live migration mid-operation.

### Why not Cluster API and a management cluster

| Need | With a management cluster | With the WSFC controller |
| --- | --- | --- |
| Single orchestrator | CAPI leader election | WSFC role + CSV lease |
| Pools and replacement | MachineDeployments | the controller's own loop |
| Autoscaling | Cluster Autoscaler CAPI provider | Cluster Autoscaler in each cluster, `externalgrpc` provider through a vsock sidecar to its host agent |
| Upgrades and repair | CAPI rollouts, MachineHealthCheck | the controller's drain-and-replace loop |
| Extra VMs | 1–3 | none |

The cost is writing and maintaining the reconcile logic instead of reusing Cluster API. In return there is no bootstrap cluster, everything is Windows-native for Hyper-V admins, and the install is one MSI.

## Control plane

The control plane runs in Linux VMs, never as a clustered Windows service: kube-apiserver, the controller manager and the scheduler are supported only on Linux, etcd only experimentally on Windows, and a Generic Service role is active/passive while etcd's availability comes from a 3- or 5-member quorum. etcd is also very sensitive to fsync latency, which a CSV in redirected I/O or mid-failover makes worst.

| Mode | Shape | For |
| --- | --- | --- |
| `--control-plane=compact` | One control-plane VM running single-member etcd, as a clustered role; WSFC restarts it on another host within a minute or two after a host failure (a crash restart of etcd, safe because etcd fsyncs), live migration covers maintenance. **No control-plane HA:** the API is down while the VM restarts. | Dev and small clusters |
| `--control-plane=ha` | Three control-plane VMs with real etcd quorum, kept on different hosts (see Placement). | Production |
| Hosted (later phase) | Each cluster's control plane as pods in a shared HA cluster (Kamaji or k0smotron); workload clusters are worker VMs only. Closest to how GKE works; that shared cluster becomes critical infrastructure. | Many clusters |

`--control-plane=ha` on a 2-node failover cluster is refused (three separate hosts aren't possible), offering `compact` instead.

## Placement and anti-affinity

Control-plane VMs are kept on different hosts by Failover Clustering itself, which respects the rules during placement, failover, node drain and load balancing, so live migration doesn't undo them.

- **Affinity rules** (available on every supported Windows Server version): one rule per cluster.
  ```powershell
  New-ClusterAffinityRule -Name "hk8-prod-cp" -RuleType DifferentNode
  Add-ClusterGroupToAffinityRule -Name "hk8-prod-cp" -Groups "hk8-prod-cp-1","hk8-prod-cp-2","hk8-prod-cp-3"
  ```
  Also `SameNode`, `DifferentFaultDomain` (racks or chassis, with `Set-ClusterFaultDomain`) and `SameFaultDomain`.
- **Always soft, plus checking** (decision): the rule is soft on every cluster size, so behaviour is the same everywhere and a control-plane VM is never left offline for want of a free host (with exactly three hosts, a hard rule would do that during patching). The controller checks placement every cycle, and logs and alerts when two control-plane VMs share a host. A hard rule on clusters of four or more hosts was considered and not taken.
- **Workers** get a soft rule per pool: spread out, allowed to double up.
- **Host patching:** `Suspend-ClusterNode -Drain` and Cluster-Aware Updating live-migrate VMs off one host at a time within the rules, so etcd keeps quorum.
- **Optional:** possible-owner lists keep control planes off chosen hosts.

**Verify on a real host:** the affinity-rule cmdlet names and behaviour on the target Windows Server version.

## Node bootstrap

A new VM learns its cluster, role, network settings and credentials with no network, over **one channel: vsock**.

- **A Talos system extension** in the image (built by HyperK8, part of the signed image) connects at boot to CID 2 on a HyperK8 port. The host agent takes the caller's VM ID from the socket, exactly as HyperVolume does, and returns only that VM's Talos machine config: role, static IP, gateway, DNS, join token, certificates, the etcd encryption key. Talos then applies it.
- **The machine config is the secret** (it holds CA keys, the join token and the etcd key). Delivered over vsock it is never written to an ISO or to the CSV in a form a VM could read; it can be fetched again at upgrade or rejoin.
- **Open risk:** the extension must run before Talos looks for its config. Until that is proven on the pinned Talos version, the fallback is a per-VM config ISO, detached and deleted after first boot, with a short-lived join token; while the fallback is in use the "no secrets at rest" guarantee does not hold, and the doc and release notes say so.

**Rejected**

| Option | Why not |
| --- | --- |
| KVP (Data Exchange integration service) for static settings | Stock Talos has no KVP daemon; vsock already carries everything, so one channel and nothing extra in the image |
| Config ISO as the main channel | Leaves the machine config on the CSV until deleted |
| Writing config into the new disk before first boot | Windows can't write ext4; mounting VHDXs on the host is fiddly and racy |
| Ubuntu with a systemd boot agent | Works natively, but brings back the CIS hardening Talos avoids |

**Verify on a real host:** that a Talos system extension can fetch and apply the machine config over vsock early enough on the pinned version.

## Cluster ↔ controller channel

Pods inside a cluster (the Cluster Autoscaler first) reach the controller through their own host's agent over vsock; the agent relays changes to the controller through the CSV. Any node can talk, wherever the controller runs.

```mermaid
flowchart LR
    POD["Cluster Autoscaler<br/>(elected copy, any node)"] -- externalgrpc, localhost --> SIDE["vsock sidecar"]
    SIDE -- vsock, long-lived --> AGENT["Local host agent"]
    AGENT -- reads: cached state --> STATE[("CSV: published cluster state")]
    AGENT -- changes: request file --> REQ[("CSV: shared inbox")]
    CTL["Controller<br/>(any host)"] -- polls 1 s --> REQ
    CTL -- publishes --> STATE
```

**Why a relay.** A VM's vsock connection (CID 2) only reaches the host it runs on. Anti-affinity spreads control-plane VMs across hosts, and the controller role can be on any host, often one with no control-plane VM, so "talk only when the controller is on my host" leaves long periods where nobody can talk.

**How it works**

- **One talker:** the Cluster Autoscaler runs as a Deployment with its own Kubernetes leader election. No special DaemonSet.
- **A vsock sidecar** in the autoscaler pod: the `externalgrpc` provider dials TCP (with mTLS), not AF_VSOCK, so the sidecar serves the provider's gRPC API on localhost (mTLS between the two containers, certificates from the cluster's bootstrap) and forwards each call over vsock to the host agent. It reads the cluster's key from a mounted Secret, as the CSI driver does.
- **Provider IDs:** each node's kubelet runs with `--provider-id=hyperk8://<VM ID>` (set in its machine config), so `NodeGroupForNode` maps a node to its VM and pool. `TemplateNodeInfo` comes from the pool's machine size, so pools can scale from zero.
- **Long-lived connection,** as the HyperVolume CSI driver does it: one connection, an authorised request at least every ~20 s, reconnect with back-off. A live migration drops it; it reconnects to the new host's agent within seconds.
- **Reads** (pools, sizes, node lists) are answered by the host agent from the cluster state the controller publishes to the CSV. No relay.
- **Changes** go into **one shared inbox** on the CSV (not a folder per cluster: polling one folder per cluster every second would grow CSV metadata traffic with the number of clusters, a cost HyperVolume already found significant). The controller polls it every second (no `FileSystemWatcher`: HyperVolume found it unreliable for changes made from another CSV node). A round trip is about 1–3 s; a scale-up takes minutes (create, boot, join, Ready), so the relay is noise. Answered requests are removed by the controller after their result has been read or after a timeout.
- **Scale-up is desired state:** "pool `workers` target = 5", never "add 2"; repeated, delayed, or sent by two leaders during a hand-over, it ends in the same result.
- **Scale-down names nodes:** the autoscaler's `DeleteNodes` picks specific nodes. Each is a request "remove VM X from pool `workers`", idempotent by VM ID (a VM already gone is success), and the controller lowers the pool's target by the nodes actually removed. Gaps during maintenance or controller failover just delay the next reconcile; a failed-over controller picks up pending requests.

**Security** (the same rules as HyperVolume): the host agent takes the caller's VM ID from the socket, maps it to its HyperK8 cluster, and requires that cluster's key. A VM can only change its own cluster's pools, within the admin's min and max. Any pod can reach vsock, so the key and the limits are what matter.

**Alternatives considered**

| Option | Verdict |
| --- | --- |
| Talk only from a control-plane VM on the controller's host (lease + "is the controller here?" ping) | Rejected: with anti-affinity, often no control-plane VM shares the controller's host |
| Controller keeps a control-plane VM on its host (moves itself with `Move-ClusterGroup`, lighter than live-migrating a VM) | Only if HyperK8 is limited to one cluster per failover cluster: the controller serves every cluster and can't sit beside a control-plane VM of each |
| CSV for discovery only (`hyperk8\controller\controller.json`: host, endpoint, epoch), then a direct forward over the cluster network, request files as fallback | Later optimisation if the relay proves too slow; needs host-to-host authentication (mTLS or computer accounts), which the design otherwise avoids |

## Feature mapping to GKE

Most of GKE's core features have a Hyper-V equivalent; networking is the hardest.

| GKE feature | HyperK8 equivalent | Difficulty |
| --- | --- | --- |
| Node images | Signed, pre-built VHDX (Talos preferred), pulled from GHCR by digest | Medium |
| Provisioning | A full copy of the golden image per node + `New-VM` over WMI on the target host; first-boot config over vsock | Easy–medium |
| HA / placement | VMs registered as failover-cluster roles; affinity rules keep control-plane VMs on different hosts | Easy |
| Bootstrap | Talos machine config, delivered over vsock by a HyperK8 Talos extension | Medium |
| Load balancers | kube-vip for the API VIP; MetalLB or Cilium LB-IPAM for `LoadBalancer` Services from a per-cluster IP pool | Hard |
| CNI | Cilium | Medium |
| Persistent disks | HyperVolume (exists) | Done |
| Node pools, autoscaling | The controller's pool loop + the stock Cluster Autoscaler (`externalgrpc` through a vsock sidecar) | Medium–hard |
| Upgrades | Rolling immutable replacement: new VM on the new image, cordon and drain, delete the old VM | Medium |
| Auto-repair | The controller replaces VMs whose node stays unhealthy | Medium |
| `gcloud container` CLI | `hyperk8` CLI + REST API on the controller | Medium |

## Node pools, autoscaling and vertical scaling

Horizontal autoscaling is the primary mechanism; a vertical change is a rolling node replacement, as in GKE.

- **Pools** are records in the cluster's state on the CSV, each with a machine size (vCPU, memory, disk) and a count or an autoscale range.
- **Horizontal autoscaling:** the stock Cluster Autoscaler runs in each cluster with the `externalgrpc` provider and asks the controller, through its vsock sidecar and host agent, to add or remove VMs (see Cluster ↔ controller channel).
- **Vertical scaling (changing a pool's machine size):** a new pool template, rolled out node by node (drain, new VM at the new size, delete the old VM).
- **Why not live resize:** Hyper-V cannot hot-add vCPUs (a restart is needed). Memory can be hot-added on Gen2 VMs, but shrinking is unreliable and the kubelet reports node capacity only at startup, so the scheduler would not see it.
- **Dynamic Memory** is allowed only as a cushion for spikes, never as the scaling mechanism.
- **Capacity check:** before a scale-up the controller checks free host memory and CSV space across the failover cluster, keeping the N+1 failover reserve, and refuses with a clear reason rather than overcommitting.
- **Node disks are full copies** of the golden image (~8 GB), not differencing disks: no shared parent read by hundreds of nodes, nodes independent of each other, an old image prunable as soon as no new node needs it, and a disk resized with a plain `Resize-VHD`. The cost is CSV space and a copy at create (seconds on a CSV with ODX or block cloning, longer without; measure in the lab).

### Control-plane sizing

Control-plane CPU and memory grow with the cluster (nodes, pods, objects such as Secrets, ConfigMaps and CRDs, watch traffic, API request rate), so an idle VM in CI gives only the floor.

1. **Measured in the lab under load:** clusterloader2 or kube-burner against real HyperK8 clusters at several sizes, recording API server latency, etcd fsync and commit latency, and memory.
2. **Published as tiers.** Starting points, to be replaced with measured values (rough figures from upstream guidance; Talos and kubeadm list 2 vCPU and 2–4 GB as the minimum):

   | Tier | Worker nodes | Control-plane VM (each) |
   | --- | --- | --- |
   | Small | up to ~10 | 2 vCPU, 4 GB |
   | Medium | up to ~50 | 4 vCPU, 8 GB |
   | Large | up to ~250 | 8 vCPU, 16–32 GB |

3. **The controller follows the cluster:** it picks a tier at `cluster create`; when the node count passes a tier it warns, or moves the control plane up a tier by rolling replacement (one control-plane VM at a time, etcd quorum kept).
4. **Disk matters more than CPU for etcd:** a fixed-size or low-latency disk, and fsync latency on the CSV watched; it is the number most likely to cause trouble.

## Machine image pipeline (GitHub Actions)

**One image, two roles.** The control plane and workers run almost the same software (kernel, containerd, kubelet, CNI); what differs is configuration. One image is built, and the node bootstrap gives each VM its role: Talos's machine config says `controlplane` or `worker`; on an Ubuntu or Flatcar image the boot agent enables the control-plane static pods (etcd, API server, controller manager, scheduler) or only the kubelet. That halves the pipeline (one build, boot test, signature and set of security fixes per release), keeps control plane and workers on the same tested build (an upgrade is one digest for the whole cluster), and gives up almost nothing: control-plane-only software is a few container images, tens of MB. A specialised worker variant (GPU drivers, say) would later be an extension of the same image, not a separate line.

Node images are built on hosted Linux runners with KVM and converted to VHDX at the end; hosted Windows runners can't run Hyper-V (no nested virtualisation).

1. **Build a raw image** on `ubuntu-24.04`: the Talos `imager` container (`metal`, amd64), or Packer's QEMU builder / `mkosi` for Ubuntu or Flatcar.
2. **Convert:** `qemu-img convert -f raw -O vhdx -o subformat=dynamic,block_size=1M image.raw node.vhdx` (1 MiB blocks, as Hyper-V and HyperVolume use).
3. **Boot test** in QEMU/KVM with OVMF (UEFI), twice: once as control plane, once as worker; wait for the API server or kubelet marker on the serial console.
4. **Compress and sign:** zstd, `SHA256SUMS`, cosign keyless.
5. **Publish** as an OCI artifact to GHCR with `oras push` (release assets are capped at 2 GiB); the controller pulls by digest and verifies the signature.
6. **Real Hyper-V test** on a self-hosted Windows runner in the lab: create a Gen2 VM, boot, join a test cluster, delete. Each release also runs a short load test at the Small tier and fails if API server latency or etcd fsync time regress against the last release.

**Image requirements:** GPT + EFI partition (Gen2); Secure Boot via the Microsoft UEFI CA template and a shim-signed loader, or off; `hv_vmbus`, `hv_storvsc`, `hv_netvsc`, `hv_utils` in the initramfs; no secrets baked in; every input pinned by digest; a small disk (~8 GB) that the controller grows with `Resize-VHD` and first boot expands.

## Networking

No cloud network exists, so every network input is explicit, owned by the controller, and checked before anything is created.

- **Switch and VLAN:** each cluster names a Hyper-V virtual switch and a VLAN ID. The switch must exist with the **same name on every host** (a live-migration and failover prerequisite); the controller checks every node before create and refuses with the hosts that differ. VLANs are set on each VM's network adapter (`Set-VMNetworkAdapterVlan`), never by changing host switches.
- **IPAM:** each cluster declares an IP pool (a static range, split into node addresses, the API VIP and LoadBalancer addresses). The controller owns allocation, recorded in the cluster's state on the CSV, so no two nodes or clusters get the same address. Before assigning, it checks the address doesn't answer (ARP/ping from the host where possible) and refuses on a conflict. DHCP reservations are a later option.
- **API endpoint and DNS:** kube-vip holds the API VIP. Each cluster gets a DNS name for its API (`<cluster>.<zone>`); v1 prints the record for the admin to create (or writes it to a Windows DNS server if configured, later). Node DNS servers and search domains come from the cluster's network settings.
- **MTU:** Cilium's VXLAN/Geneve overlay adds ~50 bytes. The controller sets Cilium's MTU from the network's MTU (default 1500 → pods 1450), or uses native routing where the network allows; jumbo frames are supported when the switch, adapters and VLAN all carry them.
- **MAC spoofing and L2 announcements:** kube-vip's ARP mode and Cilium's L2 announcements move addresses between nodes. The controller enables MAC address spoofing on the network adapters of VMs that may hold a VIP (`Set-VMNetworkAdapter -MacAddressSpoofing On`), and leaves it off elsewhere.
- **LoadBalancer Services:** Cilium LB-IPAM from the cluster's pool (MetalLB as the alternative).
- **Egress:** optional HTTP(S) proxy and no-proxy lists per cluster, passed into Talos and containerd, for sites where nodes reach registries through a proxy.
- **Reaching the API:** the controller never needs network access to a cluster's API: it acts on VMs, and talks to nodes over vsock. Admins reach the API through the VIP.

## Security and identity

- The controller talks to hosts the HyperVolume way: a local agent per host, no WinRM, no credentials in guests.
- One HyperK8 cluster = one HyperVolume pool = one key; the controller creates the pool, the key and the `hypervolume-auth` Secret, so the key never passes through a person.
- Node images are verified by cosign signature and digest before any VM is created.
- Talos: no SSH, API-only, mTLS.
- **Controller API (v1):** admin-only (Windows authentication, Hyper-V Administrators), with an **audit log** of every API call (who, what, which cluster, result), written like HyperVolume's audit log. The REST API is versioned from the start (`/v1/`).
- **Kubeconfigs (v1):** short-lived admin credentials issued by the controller, with a renewal command (`hyperk8 get-credentials` again). Kubernetes and Talos certificates are rotated by Talos; the cluster CAs' lifetimes and a CA rotation procedure are documented.
- **Later phase:** OIDC / Active Directory sign-in for kubeconfigs, and per-team, per-cluster roles on the controller API.

## Upgrades of clusters

Kubernetes and OS upgrades are image upgrades by drain and replace: control plane first (one node at a time, etcd health checked between), then each pool. Version skew follows upstream policy (control plane at most one minor ahead).

- **Capacity first:** before starting, the controller checks there is capacity for surge 1 (one extra node at the pool's size, plus the N+1 failover reserve); if not, the rollout doesn't start and says why.
- **Blocked drains:** PodDisruptionBudgets are always respected. A drain still blocked after a timeout (default 30 minutes, per cluster) **pauses** the rollout and alerts; it never forces evictions. An admin fixes the workload or resumes.
- **Control-plane rollback:** an etcd snapshot is taken before each control-plane step; if a step fails its health checks, the rollout stops, and rollback is a restore from that snapshot onto the previous image.
- **etcd membership:** replacing a control-plane VM adds the new member, waits until it is healthy and caught up, then removes the old member, so quorum never drops below the original count.
- The controller upgrades itself through its MSI, independently of clusters (see Upgrades of HyperK8 itself).

## Cluster deletion and garbage collection

- **`cluster delete`** removes, in order: the clustered VM roles and affinity rules, the VMs, their node disks, the IP allocations and DNS records it created, the cluster's state folder and its requests. The **HyperVolume pool is kept** while it holds volumes (HyperVolume's `pool remove` refuses then anyway); `--delete-volumes` deletes the PVC volumes first, after a confirmation that names how many. Then the pool and its key.
- **Resumable:** deletion is recorded in the cluster's state; a failover mid-delete continues.
- **Orphan detection:** each cycle the controller lists VMs, roles, disks and IP allocations tagged as HyperK8's (VM Notes `hyperk8:cluster=<name>`) that no cluster's state accounts for, and reports them (never deletes them automatically).
- **Image retention:** a golden image is pruned once no cluster's current or rollback release refers to it (node disks are full copies, so no node depends on it), keeping the last two releases.
- **Inbox clean-up:** answered requests are removed after their result is read, and stale ones after a timeout.

## Testing

- **Unit and scenario tests** against fakes, as HyperVolume does: a fake Hyper-V host, a fake WSFC (roles, owners, affinity rules, failover), a fake CSV (files, sharing violations, latency) and a fake vsock. Scenarios cover failover mid-create, mid-upgrade and mid-delete, two controllers with a stale epoch, blocked drains, and capacity refusals.
- **Real-host checklist** per release on the lab failover cluster: create, scale, upgrade, delete; controller failover; host drain; live migration with vsock reconnects; the items marked "verify on a real host" in this doc.
- **Image tests** as in the image pipeline (QEMU boot per role, lab Hyper-V boot, Small-tier load test).

## Encryption at rest

Data at rest is covered at the host layer by BitLocker on the CSV; disk encryption inside the guest is an opt-in per cluster, off by default.

**Default (`none`)**

1. **CSV BitLocker** encrypts every VHDX on the physical disks; encrypted backup targets are a documented requirement (copies outside the CSV are the main gap).
2. **Secure Boot on** (Gen2, no vTPM needed; Microsoft UEFI CA template or a Talos signing key): only the signed Talos boot chain runs.
3. **Secrets encrypted in etcd** with a key in the Talos machine config, delivered over vsock at boot (Node bootstrap), never baked into an image or left on an ISO.
4. **Node disks are disposable;** persistent data lives in HyperVolume VHDXs on the encrypted CSV.

**Opt-in TPM encryption**

```yaml
cluster: prod
security:
  diskEncryption: none     # none (default) | tpm  (kms later)
```

- **`tpm`:** the controller gives each VM a vTPM, and the bootstrap tells Talos to encrypt its system and data partitions with a TPM-sealed key. Same image, different machine config.
- **Key protector:** without a Host Guardian Service, `Set-VMKeyProtector -NewLocalKeyProtector` then `Enable-VMTPM` (a local "untrusted guardian"). A VM with a vTPM starts only on a host holding that guardian's certificate, so every failover-cluster node needs the same guardian, or failover and live migration fail.
- **Pre-flight:** before creating a `tpm` cluster the controller checks every host has the guardian and refuses with a clear message otherwise; a command (`hyperk8 security init-guardian`, say) creates it and spreads it across the nodes.
- **Secure Boot required** with `tpm` (Talos seals the key to the boot measurements).
- **Fixed at cluster creation;** changing it is a planned "re-key" rollout replacing every node.
- **`kms` (later):** keys from a key service, possibly the controller. Talos expects its KMS over the network, not vsock: needs checking, or a small proxy.

**Consequences**

- Guardian certificates become critical: losing them loses every disk in `tpm` clusters. Back them up like BitLocker recovery keys.
- Worker keys lost = a rebuild; control-plane disks hold etcd, so etcd snapshots to the CSV are mandatory for `tpm` clusters.
- Protects VHDX copies outside the CSV (backups, replicas). Not Hyper-V admins on a local guardian: that needs a Host Guardian Service and shielded VMs, out of scope.

**Verify on a real host:** vTPM with a local key protector across live migration and failover, and the cmdlets on the target Windows Server version.

## Storage layout

HyperK8 and HyperVolume are sibling roots. HyperVolume is not moved inside HyperK8's folder: it stands alone (the bring-your-own-cluster mode), every immediate subfolder of its root is a pool or a reserved `_` folder, and relocating a live root would move its storage-ID marker, leases and every VHDX path that VMs and PVs point at. Because `VhdRoot` is configurable, a new install nests both under one parent without changing HyperVolume:

```
C:\ClusterStorage\Volume1\HyperK8\
├── volumes\                  HyperVolume's VhdRoot (its own rules: pools, _keys, _config, ...)
│   ├── .hypervolume
│   ├── _default\
│   └── prod\                 pool for cluster "prod"
└── hyperk8\                  HyperK8's root: own marker and ACL
    ├── .hyperk8
    ├── controller\           fencing lease, controller.json (where it runs)
    ├── images\               verified golden VHDX by digest (copied per node)
    ├── inbox\                shared request / response files from host agents
    └── clusters\
        └── prod\
            ├── cluster.json  desired state + progress
            ├── state.json    published state (host agents' cached reads)
            └── nodes\        each VM's disk (a full copy of the golden image), fallback ISO if used
```

- **One cluster = one HyperVolume pool of the same name;** the controller creates both and the pool's key. Cluster names follow HyperVolume's pool-name rules (`PoolNames.Normalise`), so they can never drift apart.
- **HyperVolume's safety rules apply:** its own marker, nothing created while the marker is missing (an offline CSV can resolve to the system drive), SYSTEM + Administrators only, names validated, never sanitised.
- **Existing HyperVolume installs** keep their root; HyperK8 reads `Agent:VhdRoot` from `agent.json` and uses it wherever it is. The nesting is a default for new installs, not a requirement.
- **Later:** node disks behind a configured path per pool (`clusters\<name>\nodes\` by default), so they can move to other CSVs, each with its own marker.

## Installation

HyperVolume's MSI stays exactly as it is; HyperK8 ships a WiX bundle (Burn) that chains it:

```
HyperK8-Setup.exe (bundle)
├── HyperVolume.Agent-<v>.msi   VHDROOT="[HK8ROOT]\volumes"
└── HyperK8-<v>.msi             HK8ROOT="C:\ClusterStorage\Volume1\HyperK8"
```

- One location (`HK8ROOT`) is asked for; `[HK8ROOT]\volumes` is passed to HyperVolume's MSI, whose own `configure --vhd-root … --create-vhd-root` action does the rest. Silent: `HyperK8-Setup.exe /quiet HK8ROOT="C:\ClusterStorage\Volume1\HyperK8"`. Run on every Hyper-V node with the same `HK8ROOT`.
- **HyperVolume already installed:** `VHDROOT` is left out (its MSI writes nothing on an upgrade without it); HyperK8 uses the existing root.
- **Versions:** the bundle carries a known-good HyperVolume and upgrades an older one, never downgrades. The controller checks the agent version from its handshake and refuses to create clusters against one that is too old.
- **Uninstall:** HyperVolume is a shared package (Burn reference counting); removing HyperK8 never removes it, since PVs depend on it. Nothing under the CSV roots is ever deleted.
- **Controller role:** the HyperK8 MSI registers the Generic Service clustered role idempotently (the first node creates it, later ones see it exists), and checks the Failover Clustering feature first.
- **Later:** if the host agents merge, the bundle simply ships a newer HyperVolume MSI.

## Upgrades of HyperK8 itself (later phase)

A signed release manifest decides what has to move; hosts upgrade only when the release needs newer agents, and everything else is a rolling replacement inside the clusters.

### Release manifest

Each release publishes one small signed file beside its images (the CSI driver is a container image run by a DaemonSet, not part of the node VHDX, so the manifest, not the image, says what changed):

```json
{
  "release": "0.4.0",
  "nodeImage":  "ghcr.io/odickins/hyperk8-node@sha256:…",
  "csiDriver":  "ghcr.io/odickins/hypervolume-csi@sha256:…",
  "agent":      { "version": "0.4.0", "minVersion": "0.3.0" },
  "controller": { "minVersion": "0.4.0" },
  "kubernetes": "1.37.2"
}
```

| What changed | Path |
| --- | --- |
| `agent.minVersion` above what hosts run (new JSON models or protocol), or `controller.minVersion` above the running controller | Hosts → CSI drivers → nodes |
| CSI driver changed, current agents still in its supported range | CSI drivers → nodes; hosts stay put |
| Only the node image or Kubernetes version | Nodes only |

- `minVersion` is set at release time by whoever makes a breaking change; CI tests the driver against the oldest agent the manifest claims to support.
- A new driver never lands on hosts that can't serve it.
- Each cluster can stay on its node image after the hosts move, as long as its driver stays in the agents' range; admins choose when each cluster rolls (like GKE maintenance windows).

### Rolling host upgrade

One host at a time, coordinated through the CSV (the Cluster-Aware Updating pattern applied to HyperK8):

1. **Take the upgrade lease** (`hyperk8\upgrade\lease.json`, an exclusive handle as HyperVolume's locks), so only one host upgrades at a time.
2. **Move the controller off this host** if it runs here (`Move-ClusterGroup`, to an upgraded host where possible); its CSV state lets it carry on.
3. **VMs normally stay:** an agent restart doesn't disturb running VMs, and leases outlive it (HyperVolume's TTL is 120 s by default). Drain (`Suspend-ClusterNode -Drain`) only when the host must reboot.
4. **Install** the new MSIs, downloaded and cosign-verified against the release identity, silently.
5. **Verify:** services running, the agent's handshake reports the new version, root monitor healthy, `cluster.json` applied.
6. **Record** "host X done at version Y" in the progress file, release the lease; the next host takes it.
7. **On failure:** stop, mark the lease failed, alert. Never continue after a failed verification; a human retries or rolls back.

Optionally driven by Cluster-Aware Updating's pre- and post-update scripts, so HyperK8 rides the window admins already use for Windows patches. Order after the hosts: the controller (already new once its role lands on an upgraded host), then each cluster's CSI driver DaemonSet once every host reports the new version, then node images by drain-and-replace.

### Compatibility window (N / N−1)

During a rollout versions are mixed: old and new agents across hosts, old drivers talking to new agents.

- An agent accepts requests from the current and previous driver version; hosts on N and N−1 agree on `cluster.json` (`schemaVersion`), lease and status file formats.
- New fields are optional; no removals or renames within the window. A breaking change takes two releases: add first, remove later.
- The controller refuses a rollout that skips a version (N−2 → N).
- Applies only once versioning starts at HyperVolume v0.1.0 final; until then its protocol changes freely and agent and driver are installed together. The N/N−1 rule then becomes part of HyperVolume's protocol policy too.

**Still to decide:** automatic node rolls on a schedule (maintenance windows) or only on request; how long an old release stays supported before the controller insists on moving on.

## Phasing

1. **MVP (a few months):** create and delete a cluster (`compact` control plane, no control-plane HA), fixed-size pools, vsock bootstrap through the Talos extension (ISO fallback until proven), Talos images from CI, networking inputs and checks, kube-vip, Cilium, HyperVolume preinstalled, kubeconfig out, controller audit log.
2. **Managed pools:** the controller as a failover-cluster role with its CSV lease and shared inbox, autoscaling through `externalgrpc` and the vsock sidecar, auto-repair, machine-size changes by rolling replacement, `ha` control planes with affinity rules, garbage collection.
3. **Lifecycle:** rolling Kubernetes/OS upgrades with surge checks and pause-on-blocked-drain, etcd backup and disaster recovery, a web UI.
4. **Later:** observability, air-gapped installs, OIDC / AD sign-in and per-team access, hosted control planes, upgrades of HyperK8 itself.

### Deferred, by decision

- **etcd operations and disaster recovery (phase 3):** snapshot schedule and retention, restore, recovery from quorum loss (two of three control-plane VMs lost), defrag and quota alarms, backups of the controller's state and the HyperVolume keys, and what to do if the CSV or the whole failover cluster is lost. Until then, MVP and phase 2 clusters have no designed recovery from etcd loss: a known risk, stated in the release notes.
- **Observability (later):** metrics, alerts, events and log collection for the controller, host agents and clusters.
- **Air-gapped installs (later):** an offline bundle (images, release manifest, signatures with a bundled trust root, verified offline) and a local registry mirror. Until then, hosts need internet access to GHCR and Sigstore.

## Risks

| Risk | Mitigation |
| --- | --- |
| Networking varies per site (VLANs, DHCP, IP ownership) | Explicit inputs, controller-owned IPAM, preflight checks on every host (see Networking) |
| Two controllers act at once (partition) | WSFC quorum + the fencing epoch checked before each operation and carried in every request; idempotent operations |
| Talos extension can't fetch config early enough | ISO fallback with a short-lived join token, stated honestly; prove it on the pinned Talos version first |
| etcd lost before backup and DR exist (until phase 3) | `ha` control planes for anything important; stated as a known risk |
| CSV metadata load from polling | One shared inbox, polled once a second; measured in the lab |
| Upgrade bugs break clusters | Immutable nodes, surge 1, etcd snapshots before each control-plane step |
| Host capacity overcommitted by autoscaling | Capacity check on memory and CSV space before every scale-up |
| Scope creep toward a full cloud | Hold to the non-goals; keep the controller's reconcile loops small; lean on Talos and stock Kubernetes components |
| Overlap with Microsoft AKS hybrid | Position as open-source and standalone: no Azure Arc or licence |

## Open questions

- One controller per failover cluster, or one per site managing several clusters?
- Automatic node rolls on a schedule (maintenance windows), or only on request?
- How long an old release stays supported before the controller insists on moving on?
