---
title: Project Z-Anchor — functional architecture (concept)
description: "Project Z-Anchor — a concept for turning ZIGNOS into a distribution whose whole system can be rebuilt from its inputs: immutable store, explicit dependencies, hash-managed outputs and generations."
---

:::caution[Under consideration]
This page describes a **plan as of 2026-12-07**. Nothing is implemented yet, and the
main choices — including the configuration language — are still open. The current
ZIGNOS (2026.12.06) keeps managing packages with zpkg as before.
:::

A concept for moving ZIGNOS from "a distribution that writes packages into
`/usr`" to **a distribution whose whole system can be rebuilt from its inputs**.
We call this concept **Project Z-Anchor**.

## Design principles

| Principle | Design |
|---|---|
| Build | Build from source in principle |
| Purity | Builds depend only on declared inputs |
| Reproducibility | Aim for identical artifacts from identical inputs |
| Packages | Immutable and hash-based |
| Dependencies | Fully explicit |
| System management | Declarative |
| Updates | Atomic switching per generation |
| Rollback | Keep previous generations |
| Build environment | Isolated in a sandbox |

The key idea is to treat a build as a function.

```
Build(Source, Dependencies, Compiler, Flags) → Output
```

Returning the same output for the same inputs is "purity"; identifying outputs by
hash is the "immutable store"; switching a set of outputs as generations is the
"atomic update".

## Architecture

```
ZIGNOS SYSTEM           Declarative Operating System Configuration
        │
        ├── ZPKG          Functional Package Manager
        ├── ZIGNOS MENU   Package Definitions & Repository
        ├── ZIGNOS BUILD  Build Execution Engine
        └── ZIGNOS SOLVER Dependency & Build Graph
        │
        ▼
ZIGNOS STORE            Content-addressed Immutable Package Store
        │
        ▼
ZIGNOS GENERATIONS      System Profiles / Atomic Switching / Rollback
        │
        ▼
ZIGNOS LINUX SYSTEM     Kernel / Init / Services / Applications
```

| Component | Role |
|---|---|
| ZIGNOS SYSTEM | Declarative configuration for the whole OS |
| ZPKG | Package management frontend |
| ZIGNOS MENU | Package definitions and recipe management |
| ZIGNOS BUILD | Sandboxed builds |
| ZIGNOS SOLVER | Dependency resolution and build graph generation |
| ZIGNOS STORE | Immutable package storage (content-addressed) |
| ZIGNOS GENERATIONS | System generation management |
| ZIGNOS LINUX SYSTEM | Kernel, init, services and applications |

### Why ZIGNOS SOLVER is separate

Today's zpkg centres on fetching and installing packages. Project Z-Anchor
extracts **dependency resolution and build graph generation into an independent
component**.

- The solver only decides "what to build, in which order, with which inputs"
- ZPKG consumes that result and handles fetching, installation and queries
- This keeps ZPKG itself comparatively small

The existing SAT resolver (`internal/sat`) is reused as the foundation of the
solver.

## Store and generations

```
/z/store/<hash>-hello-2.12/          # package (read-only, content-addressed)
/z/store/<hash>-hello-2.12.drv.json  # complete record of its inputs
/z/var/generations/7 -> /z/store/<hash>-system
/z/var/current -> generations/7
/run/current-system -> /z/var/current
/etc -> /run/current-system/etc      # generated; never edited by hand
```

`zignos switch` builds a new generation and switches to it, rolling back to the
previous one if anything fails. GRUB lists one entry per generation, so you can
pick an older system at boot.

## Roadmap

| Stage | Content |
|---|---|
| M0 | Settle the component split (ZPKG / MENU / BUILD / SOLVER / STORE / GENERATIONS) |
| M1 | Proof of concept for store + derivation hashing + sandbox; build twice and prove identical hashes |
| M2 | Extract the solver: turn the existing SAT into ZIGNOS SOLVER and emit build graphs |
| M3 | Bootstrap glibc / gcc / binutils into the store |
| M4 | A minimal bootable system (kernel + OpenRC + eudev) with generation switch and rollback |
| M5 | Declarative services and generated `/etc` |
| M6 | Qt / KF6 / Plasma in the store, and a Live ISO built from a generation |
| M7 | Declare inputs for every recipe, binary cache, GC and signing |

M4 is where a "working purely functional ZIGNOS" becomes visible. The whole
effort is on the order of one to two years for one person working part-time.

## Open questions

- **Configuration language**: TOML + modules, Scheme, or a Nix-compatible DSL
- How content addressing and input addressing coexist (graph construction and early cutoff)
- The API boundary between the solver and ZPKG
- How far to separate cross-compilation inputs (`nativeBuildInputs`)
- How to resolve collisions between generated `/etc` and files shipped by packages
- Whether to provide user profiles (like `nix-env`)
- Remote builders and the cache trust model

## Relation to the current system

The migration is not a single switch-over. The current zpkg, recipes, sandbox
and SAT resolver are reused as foundations, and the new mechanism is developed
in parallel under separate commands and trees. The 2026.12.06 release remains
usable until the migration completes.

Related: [Build sandbox](/en/docs/build-sandbox/) ·
[Reproducible builds](/en/docs/reproducibility/) ·
[zpkg design](/en/docs/design-pkg/) ·
[Roadmap](/en/docs/roadmap/)
