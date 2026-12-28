# Zero1Local-ix2

<!-- GIGABYTE GROVE REPOSITORY BADGES START -->
<p align="center">
  <a href="https://github.com/gigabytegrove/zero1local-ix2"><img alt="GitHub repository" src="https://img.shields.io/badge/GitHub-Repository-181717?logo=github&logoColor=white"></a>
  <a href="https://github.com/gigabytegrove/zero1local-ix2/stargazers"><img alt="GitHub stars" src="https://img.shields.io/github/stars/gigabytegrove/zero1local-ix2?style=flat&label=Stars&logo=github"></a>
  <a href="https://github.com/gigabytegrove/zero1local-ix2/issues"><img alt="Issues" src="https://img.shields.io/badge/Issues-View-555555?logo=github"></a>
  <a href="https://github.com/gigabytegrove/zero1local-ix2/releases"><img alt="Releases" src="https://img.shields.io/badge/Releases-View-555555?logo=github"></a>
  <a href="https://paypal.me/gigabytegrove"><img alt="Donate via PayPal" src="https://img.shields.io/badge/Donate-PayPal-0070BA?logo=paypal&logoColor=white"></a>
</p>
<p align="center">
  <a href="https://github.com/gigabytegrove/zero1local-ix2">Repository</a> · <a href="https://github.com/gigabytegrove/zero1local-ix2/stargazers">Stars</a> · <a href="https://github.com/gigabytegrove/zero1local-ix2/issues">Issues</a> · <a href="https://github.com/gigabytegrove/zero1local-ix2/releases">Releases</a> · <a href="https://paypal.me/gigabytegrove">Donate via PayPal</a>
</p>
<!-- GIGABYTE GROVE REPOSITORY BADGES END -->

[![Join the Gigabyte Grove Discord](https://img.shields.io/badge/Discord-Join%20Our%20Community-5865F2?style=for-the-badge&logo=discord&logoColor=white)](https://discord.gg/6Nvbc5cjtj)

**Join the Gigabyte Grove community.** Join our [official Discord community](https://discord.gg/6Nvbc5cjtj) to get faster help, connect with other users and developers, suggest features, test upcoming releases, and contribute to the development and continued support of this project.

**Zero1Local-ix2** is a local-first replacement management environment for the Lenovo/Iomega ix2 NAS.

The project ports the established Zero1Local management UI and appliance model to the older Marvell Kirkwood / ARMv5 ix2 hardware while removing features that do not fit the platform, such as Docker and heavyweight container applications.

## Current development status

Current qualification release: **v0.8.5**

The project is still under active qualification. Current work focuses on replacing the stock Lenovo LifeLine management environment with Zero1Local while preserving a safe recovery path.

### Current management layout

During the current qualification phase:

- Zero1Local is intended to become the primary LAN UI on **HTTP port 80**.
- HTTPS is optional and is **not required** for LAN-only operation.
- Lenovo LifeLine is retained only as a recovery environment on port **8088**.
- No U-Boot, partition table, RAID membership, LVM, filesystem, or data-pool changes are performed by the v0.8.x UI qualification releases.

## Target hardware

Primary target:

- Lenovo/Iomega ix2
- Marvell Kirkwood
- ARMv5 / armel
- hardware profile: `lenovo-iomega-ix2-ng-armel`

The ix2 fork is intentionally separate from the main IronCow Zero1Local product.

## Update repository

Official update source:

`https://github.com/gigabytegrove/zero1local-ix2`

Zero1Local-ix2 checks GitHub Releases for hardware-gated update packages named:

`Zero1Local-ix2-<version>-update.zip`

Update packages must identify:

- product: `Zero1Local-ix2`
- hardware: `lenovo-iomega-ix2-ng-armel`

The updater verifies the release asset SHA-256 digest before staging an installation.

## Release channels

- **Stable** — production releases only
- **Beta** — beta, RC, and GitHub prerelease builds
- **Alpha** — all channels

Qualification builds such as v0.8.5 should be treated as Beta/prerelease builds.

## Update workflow

For normal releases:

1. Create the release tag.
2. Publish `Zero1Local-ix2-<version>-update.zip` as a GitHub Release asset.
3. Publish the SHA-256 checksum.
4. A Zero1Local-ix2 appliance on an eligible channel checks the GitHub Releases feed.
5. The appliance verifies product, hardware profile, version, release policy, and asset digest.
6. The update may then be installed from the Zero1Local Updates interface or automatically when automatic installation is enabled.

## Safety model

The current qualification branch intentionally blocks destructive storage and bootloader operations.

The v0.8.x releases do **not**:

- repartition disks
- format filesystems
- change RAID membership
- modify LVM
- overwrite the data pool
- modify U-Boot

The existing LifeLine environment is being pushed into a recovery-only role until the native Zero1Local kernel/rootfs path is fully validated.

## Project direction

The final product goal is for Zero1Local-ix2 to own the appliance experience:

- management UI
- authentication
- users/groups
- shares and ACLs
- SMB/NFS/SFTP/FTP where supported
- storage and health management
- networking
- firewall
- updates
- notifications
- backup/replication
- reboot/shutdown
- recovery and appliance lifecycle

Lenovo LifeLine is transitional and is not intended to remain part of normal day-to-day administration.

## Google Drive and Syncria product direction

Zero1Local-ix2 will **not** embed a native Google Drive OAuth or synchronization engine. The planned [Syncria](https://github.com/gigabytegrove/syncria) companion (**Coming soon**) may operate on a separate Linux/Windows or Docker-capable host and access explicitly authorized ix2 SMB/NFS shares. The ix2 appliance does **not** need Docker or a built-in Syncria runtime, and this roadmap does not assert a working connector exists yet.

## License

License information will be published with the public project.

## Support Gigabyte Grove

If this project is useful to you, you can support ongoing Gigabyte Grove development with an optional [PayPal donation](https://paypal.me/gigabytegrove). Donations are appreciated but never required to use this repository.
