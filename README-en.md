# BaculaNT Installer

[Português](README.md) · [English](README-en.md) · [Español](README-es.md)

Official BaculaNT installer. Deploy plain Bacula Community or BaculaNT.

> **Under development.** The first version (v3.0) has not been released yet.
> Meanwhile, the previous installer is still available at
> [bacula_molinux_install](https://github.com/molinux/bacula_molinux_install).

## What it is

BaculaNT Installer is a single program that sets up a backup server with
[Bacula Community](https://www.bacula.org): it configures the official Bacula
repository and installs the catalog (PostgreSQL, recommended, or MySQL), the
Director, the Storage and the Client, and can install the Bacularis web
interface.

It offers two editions:

| Edition | What it installs | Status |
| --- | --- | --- |
| Bacula Community | Plain Bacula Community, from the official Bacula packages | Under development |
| BaculaNT | Bacula Community with Nomaland plugins and improvements | Coming soon |

## Supported distributions in v3.0

| Distribution | Versions |
| --- | --- |
| Debian | 12, 13 |
| Ubuntu | 22.04 LTS, 24.04 LTS |
| AlmaLinux, Rocky Linux, Oracle Linux, RHEL | 9, 10 |

amd64 (x86_64) only. Older releases are planned for v3.1.

## Installation

`.deb`, `.rpm` and `.tar.gz` packages will be published on the
[Releases](https://github.com/molinux/baculant-installer/releases) page starting
with v3.0.

## Support

Open an [issue](https://github.com/molinux/baculant-installer/issues) or write
to marcusmolinero@nomaland.com.br.

## Partners

Developed and maintained by [Nomaland Tecnologia](https://www.nomaland.com.br),
the official and exclusive Bacula Systems representative in Brazil and
Venezuela, serving all of Latin America.

Bacula® is a registered trademark of Kern Sibbald.
