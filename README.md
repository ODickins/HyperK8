<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/brand/hyperk8-logo-dark.svg">
    <img alt="HyperK8" src="docs/brand/hyperk8-logo.svg" width="420">
  </picture>
</p>

<p align="center">Kubernetes on Hyper-V, end to end. A Windows service creates highly available Kubernetes clusters as Hyper-V VMs from signed node images. It gives you node pools, autoscaling, rolling upgrades and auto-repair, with persistent storage from <a href="https://github.com/ODickins/HyperVolume">HyperVolume</a>.</p>

> [!WARNING]
> This is a placeholder repository at this time.

## Why HyperK8

HyperK8 grew out of [HyperVolume](https://github.com/ODickins/HyperVolume). HyperVolume was built to make running Kubernetes on Hyper-V a bit more seamless, because storage always felt like the disjointed part. Partway through, the obvious question came up: if storage can be made this easy, why can't running Kubernetes end to end be just as easy? One command, `hyperk8 cluster create <name>`, and you have a cluster. While it's at it, it could provision the cluster's HyperVolume pool too, handing the cluster a pre-provisioned key to authenticate with, so the pool and the cluster always stay aligned, whatever the cluster is called.

The idea is something like k3s, but built specifically for Hyper-V and run the way GKE runs clusters. Node pools would scale by adding and removing VMs as load changes. Nodes would come from signed VHDX images, built and tested in GitHub Actions before they're published. Upgrades would be done by the background service: drain a node, replace it with one on the new image, and work through the cluster slowly. Because the images are ours, they can be locked down from the start, with security built in rather than something you have to bolt onto a general-purpose Ubuntu install.

The physical cluster and its fault tolerance are already there: Hyper-V failover clustering provides them, and HyperK8 builds on top. And the name? HyperK8, said "Hyper-Kate". It just sounds alright.

## Documentation

- [Design](docs/design.md)

## Contributing

Contributions are very welcome, whether that's code, testing on different Hyper-V and Kubernetes setups, documentation, or ideas. Open an issue to discuss a change, or send a pull request. The [design doc](docs/design.md) explains how the pieces are meant to fit together.

If you run Kubernetes on Hyper-V and have opinions about how it should work, they're very welcome.

## Licence

HyperK8 is licensed under the [Apache License 2.0](LICENSE).

The software is provided **"as is", without warranty of any kind**. The authors and contributors accept no liability for data loss or any other damages arising from its use. Keep backups.
