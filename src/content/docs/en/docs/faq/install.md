---
title: Installation FAQ
description: Common questions about installing ZIGNOS, covering the Live ISO GUI/TUI installer, stage3, Secure Boot, WiFi and the root password.
---

## Is there a ZIGNOS installer ISO?

Yes. The **Live 2026.12.06 (Alpha)** ISO is available from the
[download page](/en/download/#live). It includes the KDE Plasma 6 desktop and a
**GUI installer (Qt6/QML)**, and boots from USB on both BIOS and UEFI. The GUI
offers:

- **Offline** — copy Testing + KDE Plasma 6. 15–30 minutes
- **Online** — download a stable stage3 and build the selected software.
  30–60 minutes minimal, 8–15 hours with Plasma

The Live application menu also keeps the previous TUI installer
(`zignos-installer`) as a fallback.

## What does online installation include?

It uses the stable stage3 and its bundled stable recipes. The Linux kernel,
GRUB and doas are always installed, then you can select:

- KDE Plasma 6 (`plasma-meta`)
- KDE applications (`kde-applications`, requires Plasma)
- Tessa
- Flatpak (requires Plasma or Tessa)
- Japanese input (fcitx5 + Mozc / Plasma)
- OpenSSH
- NetworkManager + WiFi firmware

Selecting a desktop also sets the GPU (`VIDEO_CARDS`). `zpkg sync` is not run
during the install; only the stage3's recipes are used. Switch to testing /
unstable after install with `zpkg sync` → `zpkg channel` → `zpkg upgrade`.

## Does online installation need a network?

Yes. Connect wired or WiFi in the Live NetworkManager. The GUI's
"WiFi / network" dialog accepts an SSID and password. Next stays disabled
until the connectivity check succeeds. The target disk is not touched until
the stage3 download and SHA-256 verification pass.

## Where do I get the stage3 tarball?

It is available from [Download](/en/download/) (GitHub Releases). The current
stage3 is **r23 / 70 packages / about 1092 MiB**. Developers can also generate
it with `zignos-build/make-stage3.sh`. The file name, size and SHA-256 are
recorded in [Current release](/en/releases/current/) and `/releases.json`.

## Should I use the Live ISO or stage3?

- **Live ISO (offline)** — you want the shortest path to a KDE Plasma desktop
  and an installation without a network
- **Live ISO (online)** — you want a stable stage3 and to select only the
  software you need. Slower, but works for a minimal system when online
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

Use the **Install ZIGNOS** desktop icon, or run `doas zignos-installer-gui`
from a terminal. If the GUI cannot be used, choose **Install ZIGNOS (TUI)** from
the application menu, or run `doas zignos-installer` in a terminal.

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
`nmcli` or `nmtui`. An offline-installed system includes NetworkManager;
an online install includes it only when "NetworkManager + WiFi" is selected.
