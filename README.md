<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/readme/banner-dark.svg">
  <img src="docs/assets/readme/banner-light.svg" alt="OPNsense Encrypted Git Backup by VH &amp; Co">
</picture>

[![Latest release](https://img.shields.io/github/v/release/vhco-pro/opnsense-encrypted-git-backup?style=flat-square&label=release)](https://github.com/vhco-pro/opnsense-encrypted-git-backup/releases/latest)
[![PHP checks](https://github.com/vhco-pro/opnsense-encrypted-git-backup/actions/workflows/php.yml/badge.svg?branch=main)](https://github.com/vhco-pro/opnsense-encrypted-git-backup/actions/workflows/php.yml)
[![BSD 2-Clause license](https://img.shields.io/badge/license-BSD--2--Clause-blue?style=flat-square)](LICENSE)

[Install](docs/installation.md) · [Compatibility](docs/compatibility.md) · [Restore](docs/recovery.md) · [Migrate](docs/legacy-migration.md)

</div>

OPNsense Encrypted Git Backup is an independent plugin from VH & Co.
It saves password-encrypted firewall configuration snapshots to a Git repository over SSH.

Set it up under **System → Configuration → Backups** and use OPNsense's **Remote backup** job to schedule it.
The status page shows the last verified backup and its remote commit, so you can find the exact snapshot in Git.

## Get started

Install from the [signed VHCO package repository](https://pkg.vhco.pro/).
The [installation guide](docs/installation.md) walks you through checking compatibility and the signing key, setting up a private Git repository and verifying your first backup.
Use a test appliance first. The documented test appliance ran **OPNsense Community Edition 26.7.9_1 on amd64** with package ABI `FreeBSD:15:amd64`. See the [compatibility notes](docs/compatibility.md) for the tested runtime.

[![The Encrypted Git form in OPNsense with an example SSH repository, branch and credential references](docs/images/backup-provider.png)](docs/images/backup-provider.png)

The Encrypted Git provider with example settings on a test appliance.

## Restore or migrate

Each backup commit contains an encrypted OPNsense export and snapshot metadata. Pick a verified commit to [restore an encrypted backup](docs/recovery.md) on an isolated appliance. Keep the password for each snapshot separately from the repository. To compare configurations, decrypt the relevant exports first.

If you already use the plaintext Git provider, follow the [migration guide](docs/legacy-migration.md) before switching. Earlier plaintext commits remain readable in Git after migration.

## Project and license

The code is licensed under [BSD-2-Clause](LICENSE). The VH & Co logo is covered by its [separate notice](web/packages/public/_site/VHCO-LOGO-NOTICE.txt). Any submission to OPNsense would require a separate maintainer decision and upstream review.
