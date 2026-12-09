---
title: OpenRC → Finit migration plan
description: A proposed plan to move ZIGNOS from OpenRC to Finit for PID 1 and service management. Current dependencies, service mapping, compatibility commands, phases and acceptance criteria.
---

:::caution[Under consideration (2026-12-10)]
The current **stable / testing releases use OpenRC**. This is a proposal for
**validation in the unstable channel**; it may change. There is no plan to
swap the init system in stable mid-release.
:::

## Goal

We are considering replacing PID 1 and service management from OpenRC to
**Finit**:

- declarative service definitions (`finit.conf` / `finit.d/*.conf`)
- fewer shell init scripts and runlevel symlinks
- a small, fast supervisor with restarts built in
- the same mechanism on minimal images and the desktop

This matches ZIGNOS's principles ("keep only what you need", "be able to
explain what is inside"), but the init system is the foundation of the
system, so validation and migration procedures come first.

## Current OpenRC footprint

- `/sbin/init` → `/usr/sbin/openrc-init`
- Base services (`initscripts/init.d/`, 14):
  chronyd, console, console-vga, crond, dbus, dhcpcd, elogind, mdev,
  nftables, polkit, root-rw, sshd, udev, wpa_supplicant
- Package-specific (4): sddm, plasmalogin, upower, networkmanager
- OpenRC itself, `rc-update` / `rc-service` / `rc-status`, `openrc-shutdown`
  (used by `zignos-power`)

18 services in total. The migration is concentrated in this set.

## Finit design

### Placement and enabling

- Packages ship `/etc/finit.d/available/<service>.conf` (disabled)
- `rc-update add` equivalent creates `/etc/finit.d/<service>.conf` and runs
  `initctl reload`
- Services enabled by default (udev / console / root-rw) are linked by
  `initscripts`
- Runlevels use the stanza's `[S]` / `[2]`: `S` is sysinit, `2` is normal boot.
  Login services (sddm / plasmalogin) run late in `2`

### Service mapping (proposal)

| OpenRC | Finit | runlevel | Notes |
|---|---|---|---|
| udev | `service` | S | `udevd --resolve-names=never`; coldplug is a `task` |
| root-rw | `task` | S | remount the initramfs ro root read-write |
| console / console-vga | getty | S/2 | ttyS0 / tty1 |
| dbus | `service` | 2 | `dbus-daemon --system --nofork` |
| elogind | `service` | 2 | after dbus |
| polkit | `service` | 2 | after dbus |
| NetworkManager | `service` | 2 | after dbus / polkit |
| wpa_supplicant | `service` | 2 | opt-in |
| dhcpcd | `service` | 2 | opt-in |
| sshd | `service` | 2 | opt-in |
| chronyd | `service` | 2 | opt-in |
| crond | `service` | 2 | opt-in |
| nftables | `task` | 2 | apply rules once |
| upower | `service` | 2 | after dbus |
| sddm | `service` | 2 | after dbus / elogind / polkit |
| plasmalogin | `service` | 2 | same |
| mdev | `service` | S | fallback, disabled by default |

Ordering is expressed with runlevels and conditions; wait tasks are used only
where necessary.

### Compatibility commands

`initscripts` provides thin wrappers:

- `rc-service <svc> start|stop|restart|status` → `initctl`
- `rc-update add|del <svc> <runlevel>` → symlink between
  `finit.d/available` and `finit.d`, then `initctl reload`
- `rc-status` → formatted `initctl status`
- `zignos-power` → `initctl poweroff` / `initctl reboot`
- `openrc-shutdown` is no longer used

Scripts with `#!/sbin/openrc-run` keep only their pre-start work in a small
wrapper; the daemon itself is started directly by Finit.

## Phases

### Phase 0: minimal boot (unstable)
- `finit` recipe and `finit-services` (udev / root-rw / console)
- compatibility wrappers (`rc-service` / `rc-update` / `rc-status`)
- QEMU: GRUB → kernel → initramfs → switch_root → finit → udev → root rw → console
- compare boot time and logs with OpenRC

### Phase 1: base services
- start/stop/restart/status for dhcpcd / sshd / chronyd / crond / nftables
- enable/disable persistence across reboots
- `zignos-power` poweroff / reboot
- supervision on abnormal exit

### Phase 2: desktop
- dbus / elogind / polkit / NetworkManager / upower
- SDDM / plasmalogin / Plasma login
- Japanese input, audio (PipeWire stays on XDG autostart)
- lock screen, power menu, reboot / shutdown

### Phase 3: distribution
- stage3 / Live ISO / installers (TUI / GUI)
- documentation (enabling services, emergency recovery)
- release notes and known limitations

### Phase 4: existing installations
- if adopted, in a **future major release**; reinstalling is recommended
- an optional migration tool for volunteers
- document backups and how to return to OpenRC

## Acceptance criteria

- boots on BIOS / UEFI, stage3 / Live / installed systems
- the 18 services start/stop/restart/status and enable/disable as with OpenRC
- enabled state persists across reboots
- Plasma login, networking, SSH and power operations work
- boot time and memory do not regress
- a failed migration can return to OpenRC (image or procedure)

## Risks and mitigations

| Risk | Mitigation |
|---|---|
| Finit reload / restart behaviour | keep service definitions stable; treat changes as explicit restarts |
| insufficient ordering primitives | runlevels, conditions and limited wait tasks; verify with boot logs |
| `rc-*` compatibility gaps | wrapper tests and a migration table |
| desktop regressions | validate Phase 2 in unstable first; keep stable on OpenRC if large |
| failed migration of existing systems | recommend reinstall; optional tool with backups |
| Finit maturity | long validation on QEMU and real hardware; decide after Phase 2 |

## Current status

- The distributed ZIGNOS still uses **OpenRC**; this plan is not applied yet
- Progress and decisions will be announced in the [roadmap](/en/docs/roadmap/) and news
- Current service procedures are in [Services (OpenRC)](/en/docs/system/services/)
