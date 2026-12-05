---
title: History
description: From a package manager for Linux From Scratch inspired by KISS Linux to an independent ZIGNOS distribution.
---

ZIGNOS did not start as a distribution. It began as a small package manager for
building Linux From Scratch.

## A package manager for LFS

Building a system by following Linux From Scratch means repeating the same
builds by hand. The first goal was to let a package manager handle that work.
KISS Linux's `kiss` was the reference.

- Recipes are directories and shell scripts
- No special DSL
- No unnecessary abstraction
- A single binary

That minimal KISS-style design became the prototype of **zpkg**. The first
`zpkg v0` was exactly a tool for handling LFS builds.

## From zpkg v0 to the base system

Around 2026-11-15, `zpkg v0` was working and was integrated into a cross
bootstrap following the LFS 13.1-systemd procedure.

- A stage0/1 cross toolchain
- Building the final system with zpkg after chroot
- Turning the entire base system into recipes
- A boot image with kernel + initramfs + rootfs
- Introducing OpenRC

This settled the system on OpenRC instead of systemd, and ZIGNOS moved from
"a tool for LFS" to "its own distribution". The installer for self-install,
dhcpcd and SSH, doas, and the seed workflow all arrived around this time.

## Becoming a distribution

In the next stage, zpkg stopped being just a build tool.

- DB schema 2, world, `zpkg upgrade`
- USE flags, `package.use`, IUSE
- Recipe hooks and transactions
- Slots, binpkgs, `zpkg sync`
- A base definition through `base.list`
- Full zpkg ownership of `/usr`

initramfs, UEFI, GRUB and stage3 were completed in the same flow, and the first
alpha, **2026.11.17-alpha**, was published on 2026-11-17.

## The package manager evolves

Once distribution started, zpkg needed more.

- Dependency resolution (version constraints, provides, conflicts, USE constraints)
- Ed25519 signing and verification
- Build isolation with bubblewrap
- Reproducible builds, provenance and SPDX SBOM
- Three channels: stable / testing / unstable
- Release information consolidated in `release.json`
- SAT-based dependency resolution (zpkg 0.4.0)
- The ZIGNOS MENU overlay (0.5.0)
- Upstream version tracking with `zpkg bump` (0.6.x)

The small package manager that started from KISS grew its own dependency
resolver, signing, reproducibility and release channels.

## Desktop and distribution

From 2026-11-20 onward, the focus shifted from "a system that boots" to "a
desktop you can use".

- KDE Plasma 6 / Wayland
- Qt 6, KF6 and KWin
- PipeWire / WirePlumber, UDisks2 and NetworkManager
- SDDM and Plasma Login Manager
- Spectacle, kio-extras and KDE applications
- Tessa (Zig/wlroots), Flatpak and Japanese input
- Live ISO, the TUI installer and the Qt6/QML GUI installer
- Offline copy and online installation
- BIOS / UEFI and eMMC / NVMe

The official **2026.11.24** release followed on 2026-11-24, and the GUI-installer
Live **2026.11.29** with stage3 r22 was published on 2026-11-29.

## Where we are now

ZIGNOS today:

- zpkg **0.6.7**
- Three channels: stable / testing / unstable
- Distributed as both stage3 and a Live ISO
- A Plasma 6 desktop and a GUI installer
- More than 1,300 recipes
- A website, forum and Discord

On 2026-12-05, we placed **"Excessive simplicity backfires"** at the top of the
ZIGNOS principles.

We started from KISS minimalism. But removing choices and hiding the internals
for the sake of simplicity leaves you unable to repair the system when it
breaks. What ZIGNOS aims for is not "having nothing", but **understanding
complexity and being able to manage it yourself**.

That is how a tool for making LFS builds easier came this far.
