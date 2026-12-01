---
title: Installation FAQ
description: Common questions about installing ZIGNOS, covering the Live ISO GUI/TUI installer, stage3, Secure Boot, WiFi and the root password.
---

## Is there a ZIGNOS installer ISO?

Yes. The **Live 2026.11.29 (Alpha)** ISO is available from the
[download page](/en/download/#live). It includes the KDE Plasma 6 desktop and a
**GUI installer (Qt6/QML)**, and boots from USB on both BIOS and UEFI. The
offline installer copies Testing + KDE Plasma 6 to the target disk. Online
installation is in preparation.

The Live application menu also keeps the previous TUI installer
(`zignos-installer`) as a fallback.

## Where do I get the stage3 tarball?

It is available from [Download](/en/download/) (GitHub Releases). The current
stage3 is **r22 / 64 packages / about 1066 MiB**. Developers can also generate
it with `zignos-build/make-stage3.sh`. The file name, size and SHA-256 are
recorded in [Current release](/en/releases/current/) and `/releases.json`.

## Should I use the Live ISO or stage3?

- **Live ISO** — you want the shortest path to a KDE Plasma desktop, an
  installation without a network, and a GUI for disk, user and locale setup
- **stage3** — you want to build up from a minimal CLI, choose the channel,
  disk layout and packages freely, or use it for a server or learning

See the comparison at the top of [Installation](/en/docs/install/).

## Can I install with Secure Boot enabled?

No. GRUB and the kernel are unsigned, so disable Secure Boot in the firmware
settings. This applies to both the Live ISO and stage3.

## Can I install on either BIOS or UEFI?

Yes. The Live ISO supports USB boot on both BIOS and UEFI. For manual stage3
installation, UEFI uses GPT + ESP (FAT32) and BIOS uses MBR. See the tables in
the [installation guide](/en/docs/install/) for the disk layout.

## The GUI installer does not start

Use the **Install ZIGNOS** desktop icon, or run `sudo zignos-installer-gui`
from a terminal. If the GUI cannot be used, choose **Install ZIGNOS (TUI)** from
the application menu, or run `sudo zignos-installer` in a terminal.

## I do not know the root password

The Live `live` user can log in with `live` / `live`. The stage3 root is locked;
enter the chroot and set a password with `passwd`. If you cannot log in after
installation, mount the root partition from the Live ISO or SystemRescue,
`chroot` into it and run `passwd`.

## WiFi does not work

WiFi requires firmware and `wpa_supplicant`. With NetworkManager,
`zpkg install networkmanager-wifi` installs them together. For wired only,
`zpkg install networkmanager` alone is fine. See the WiFi section of the
[installation guide](/en/docs/install/) for details.

## The GRUB menu does not appear at boot

On UEFI, GRUB must be at `/EFI/ZIGNOS/grubx64.efi` on the ESP; on BIOS, in the
disk's MBR. Check the `grub-install` target and `/boot/vmlinuz-...` in
`grub.cfg`. If a UEFI NVRAM entry is needed, use `efibootmgr`.

## No network connection after installation

Check the NIC with `ip addr`, and if using DHCP, enable `dhcpcd`. With
NetworkManager, run `rc-update add networkmanager default` and connect with
`nmcli` or `nmtui`. A system installed from the Live ISO includes
NetworkManager.
