# Saige Accounting — Official Update Site

This repository is the **official update distribution site** for
[Saige Accounting](https://saigeaccounting.com).

Saige applications check the **Releases** of this repository for new
versions, download the vendor-signed update package, verify its Ed25519
signature, back up the whole installation, and then apply the update.

## Current version

**1.0.14** — see [Releases](https://github.com/mulkproject/saigeaccounting-updater/releases)

## Security

Every update package is signed with the vendor Ed25519 key. The app
refuses to install anything unsigned or tampered with, regardless of
where it was downloaded from. Version and database-schema gates apply
on top of that.

## Update channels

| Edition | Package | Install path |
|---|---|---|
| Standalone (server + app on one PC) | `saige-update-<version>.zip` | Saige app → Server page → Install Update |
| Client (office terminals) | `saige-client-<version>.zip` | Automatic prompt after login, or sidebar → Install Update (super admin) |
