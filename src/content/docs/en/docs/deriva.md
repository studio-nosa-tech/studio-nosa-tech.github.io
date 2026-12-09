---
title: DERIVA — Derivation-based Functional System
description: "DERIVA (Derivation-based Functional System): rebuilding ZIGNOS from its inputs with an immutable store, SAT resolution, sandboxed builds, generation boot, persistent root and a self-hosted toolchain."
---

:::caution[Separated from ZIGNOS (2026-12-10)]
This project has become a separate product from ZIGNOS. This page will no longer be updated.
:::

**DERIVA** (Derivation-based Functional System) moved ZIGNOS from
"a distribution that writes packages into `/usr`" to
**a distribution whose entire system can be rebuilt from its inputs**.
The former name was Project Z-Anchor.

The content below is a record as of the separation (2026-12-09).

:::note[Status at separation (2026-12-09)]
This was no longer only a design. Builds, boot, generation switching and GC ran at that time.
Full clean-store reproducibility (`--repeat 2`) and the desktop remained unfinished.
:::

## Principles

| Principle | Implementation |
|---|---|
| Build | Build from source by default |
| Purity | Depend only on declared inputs |
| Reproducibility | Same inputs should yield the same Output Hash |
| Packages | Immutable, hash-addressed |
| Dependencies | Explicitly resolved by SAT |
| System management | Declarative `operating-system` |
| Updates | Atomic per generation |
| Rollback | Previous generations retained |
| Build environment | bubblewrap + dedicated build users |

```
Recipe → Derivation → Build Plan → Build Root → Store → Generation → Boot
```

## Components

| Component | Repository | Role |
|---|---|---|
| SYSTEM | `ZIGNOS-SYSTEM` | evaluate `operating-system`, generate `/etc`, users, services, activation |
| ZPKG | `zpkg-ANCHOR` | CLI, build submission, system operations |
| MENU | `ZIGNOS-MENU-ANCHOR` | Nix-inspired DSL, recipe evaluation, canonical JSON |
| BUILD | `ZIGNOS-BUILD-ANCHOR` | sandbox, build daemon, ELF fixup, sources |
| SOLVER | `ZIGNOS-SOLVER` | CDCL SAT, multiple versions, unsat core |
| STORE | `ZIGNOS-STORE` | immutable store, TreeHash, references, GC |
| GENERATIONS | `ZIGNOS-GENERATIONS` | generation records, switch / rollback |
| LINUX SYSTEM | `ZIGNOS-LINUX-SYSTEM` | kernel, Finit, GRUB, QEMU, root images |

SOLVER is independent of ZPKG.

## Current state

### Implemented

- **M0–M2**: DSL, store, sandbox, SAT solver
- **M4a/M4b**: m4 / bison / flex / bc / binutils, glibc, GCC stage1/2, native GCC, final toolchain
- **M5**: Finit + eudev boot, Linux 6.18.66, GRUB BIOS/UEFI, generation boot, persistent rw root, virtio/NVMe/AHCI
- **M6 (partial)**: service diff, `initctl` planning/apply, `switch`/`test` integration, live initctl QEMU test
- **M8 (partial)**: mark-and-sweep GC, `gc-roots`, source keep, `--repeat` infrastructure

### Verified

- A 19-node clean-store build (m4 → bison/flex → binutils → GCC stage1 → glibc pass1 → GCC stage2 → glibc pass2 → native GCC → final toolchain)
- `gcc-final` has zero `/toolchain` references and runs a hosted hello
- glibc 2.44 yields identical Output Hashes for pass1/pass2/glibc3
- QEMU BIOS/UEFI: GRUB → kernel → initramfs → `switch_root` → Finit → services → poweroff
- `/var` boot counter persists across reboots (1 → 2)
- Live Finit accepts `initctl restart` (`ZANCHOR-INITCTL: ok`)

### Not finished

- GCC stage2 `--repeat 2` is blocked by `g++-mapper-server` `.strtab` nondeterminism
- Full final-toolchain reproducibility
- Kernel modules / depmod / firmware
- Qt / KF6 / Plasma desktop and Live ISO generation from generations
- Automatic rollback after a failed boot

## Recipe DSL

The Nix-inspired DSL is strict, pure and supports functions, `let`, `import`,
interpolation and attribute sets. Evaluation performs no IO; sources are declared.
The configuration language reuses the recipe DSL core.

```nix
package {
  name = "zlib";
  version = "1.3.2";
  source = { url = "..."; hash = "sha256:..."; };
  build = { system = "cmake"; purity = "strict"; };
  dependencies = { buildInputs = [ "glibc" ]; };
  outputs = { out = { paths = [ "**" ]; }; };
}
```

## Store and generations

- Input-addressed store; `.zignos-meta` records Derivation ID, Output Hash and references
- Re-registering an existing path compares Output Hashes and rejects mismatch
- Generations are retained as `system-N`; GRUB entries carry kernel/initrd and `ZANCHOR-BOOT-GENERATION`
- GC marks generations, `gc-roots`
 and explicit keeps, then sweeps

## Boot and operation

```text
GRUB → bzImage → initramfs → switch_root → Finit
     → udev/coldplug → services → poweroff/login
```

The persistent root is ext4 rw. `/boot/zignos/generation-N` holds per-generation
kernels/initrds; `/zignos/store` and `/zignos/profiles` are preserved.

## Next milestones

1. Fix GCC mapper determinism and complete `--repeat 2`
2. Modules / depmod / firmware and real storage
3. Finish M6 service diff, users and `/etc/static`
4. Migrate representative recipes to the declarative DSL
5. Qt / KF6 / Plasma and a Live ISO generated from generations
6. GC, signing, binary cache and system tests

See the [design document](https://github.com/studio-nosa-tech/zignos/blob/main/docs/design-functional.md)
for details.
