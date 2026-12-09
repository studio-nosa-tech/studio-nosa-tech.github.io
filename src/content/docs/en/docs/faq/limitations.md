---
title: Limitations
description: Known limitations of ZIGNOS as of 2026.12.06, covering distribution, Secure Boot, encryption, real GPUs, signing and the Live installer.
---

ZIGNOS published **stage3 r23** on 2026.12.06.
The following are the known limitations as of 2026-12-06.

## Distribution

- stage3 is available from [Download](/en/download/) (GitHub Releases)
- The **Live ISO** is available from [Download](/en/download/#live). It includes
  KDE Plasma 6 and a GUI installer (Qt6/QML), and boots from USB on BIOS and
  UEFI
- Live installation supports **offline** (a copy of Testing + KDE Plasma 6) and
  **online** (stable stage3 + source builds of the selected packages)
- Online is stable only. Switch to testing / unstable after install with
  `zpkg sync` → `zpkg channel` → `zpkg upgrade`
- No public binpkg repository is operated. Online Plasma and other packages
  are source builds and take time

## Security

- **No Secure Boot support**. GRUB and the kernel are unsigned
- The official signing key is not in use yet, and releases are unsigned
- **No LUKS / TPM support**. The official installation procedure uses no
  encryption

## Hardware

- The supported architecture is **x86_64 only**
- Live and installed Plasma have been verified in QEMU with virtio-gpu / qxl.
  Visual verification of Plasma / SDDM / PLM on real GPUs is ongoing
- AMD and NVIDIA GPUs have not been verified on real hardware. NVIDIA support
  is nouveau only; the proprietary driver is not in the official repository
- eMMC / NVMe installation is supported, but full installation under KVM / on
  real hardware remains to be verified
- WiFi requires `linux-firmware` and `wpa_supplicant`. Real-hardware
  verification remains for chips other than a few verified ones
- Xwayland GLX is enabled, but verification on real GPUs remains

## Software

- stage3 is CLI only and does not include an editor / SSH / DHCP / WiFi / man
- The Live ISO includes KDE Plasma 6, KDE applications, NetworkManager,
  PipeWire, fcitx5 + Mozc, Flatpak and GPU drivers
- Japanese UI translation for the desktop is not available (display with
  Noto CJK / IPAex fonts is supported)
- systemd is not used. Software that depends on systemd may not work as is
- PipeWire's Bluetooth / RTKit integration is not installed
- Live logs in with SDDM; offline-installed systems use Plasma Login Manager,
  and online stable uses SDDM. SDDM and PLM cannot be enabled at the same time
- Online is a source build: Plasma can take 8–15 hours and 20–30 GB. A minimal
  build takes 30–60 minutes
- Online WiFi uses the WiFi firmware in the Live image. Real-hardware chip
  verification is ongoing
- Online software selection is KDE Plasma / KDE apps / Tessa / Flatpak /
  Japanese input / SSH / NetworkManager + WiFi

## Operations

- There is no way to roll back the whole set in one transaction. Installation
  failures are reverted per package
- `zpkg sync` replaces the whole tree by default; `--channel <name>` updates a
  single channel from a tarball or directory source
- `zpkg orphans` computes the runtime closure from world for every installed
  slot. It matches dependency atoms by name, slot and provides name and assumes
  version constraints are already satisfied
- stage3 r23 bundles zpkg 0.6.7. The current recipe tree has zpkg 0.6.7;
  update it with `zpkg sync` and `zpkg upgrade`

See the [roadmap](/en/docs/roadmap/) and [news](/en/news/) for the latest
status.
