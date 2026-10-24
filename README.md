# Oct4pus OS

A Linux distribution with its own desktop shell, built from scratch: a custom bar, panels, lock screen, settings app, widgets and a small companion called Otto. It is based on Arch Linux packages and installs from a single ISO, offline, with a graphical installer.

> **Status: early release.** It has been tested on a ThinkPad X220 only. Expect rough edges, and please do not use it on a machine with data you cannot lose without a backup.

## Download

- **ISO (2.5 GB):** [oct4pus-os-2026.10.24-x86_64.iso on SourceForge](https://sourceforge.net/projects/oct4pusos/files/oct4pus-os-2026.10.24-x86_64.iso/download)
- **SHA-256:** `1a9116631820a67187361db3921bd5ad3646a297fc6a2ec4d48f811fbd09c77b`

Check the download before using it:

```sh
sha256sum oct4pus-os-2026.10.24-x86_64.iso
```

The result must match the SHA-256 above.

## Install

1. Write the ISO to a USB stick (8 GB or more) with [balenaEtcher](https://etcher.balena.io/) or `dd`. This erases the stick.
2. Boot the computer from the USB stick (usually F12, F2, Esc or Del at power-on opens the boot menu; on UEFI machines pick the entry for the USB stick).
3. Start the installer from the live desktop and follow the steps. If you install next to another system, choose your partitions carefully.
4. Restart, remove the stick, and log in.

Requirements: a 64-bit PC, UEFI recommended, 4 GB of RAM or more, 20 GB of free disk space.

## Updates

After installing, open **Settings > About** and press **Check now**. If a newer version exists, press **Update**: it is downloaded, its signature is verified, and it is installed. An internet connection is needed. The ISO published here may be older than the latest update, so do this first.

Updates are published at [aftertimeOfficial/oct4pus-releases](https://github.com/aftertimeOfficial/oct4pus-releases).

## Known issues

- Tested on one laptop so far: the live USB may need a different USB port on some machines.
- The weather widget may not show data on a fresh install.

## License

Oct4pus OS is released under the GNU General Public License v3.0. See the [LICENSE](LICENSE) file.

## Third-party software

Oct4pus OS is built on top of Arch Linux packages and other free and open-source software, each under its own license (for example the Linux kernel, Quickshell, Calamares and the Mango window manager). Their licenses and sources remain those of their authors. Oct4pus OS is provided as is, without any warranty.
