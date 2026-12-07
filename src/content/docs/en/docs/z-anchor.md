---
title: Project Z-Anchor — functional architecture (concept)
description: "Project Z-Anchor — a concept for turning ZIGNOS into a distribution whose whole system can be rebuilt from its inputs: immutable store, explicit dependencies, hash-managed outputs and generations."
---

:::caution[Under consideration]
This page describes a **concept as of 2026-12-07**. Nothing is implemented yet, and
the main choices — including the configuration language — are still open. The
current ZIGNOS (2026.12.06) keeps managing packages with zpkg as before.
:::

A concept for moving ZIGNOS from "a distribution that writes packages into
`/usr`" to **a distribution whose whole system can be rebuilt from its inputs**.
We call this concept **Project Z-Anchor**.

- The same inputs (sources, dependencies, build script, environment) give the
  same result
- Results are identified by hash and stored in an immutable store
- The system switches as a whole generation and can return to earlier ones
- Dependencies are declared as explicit inputs, not as an implicit `/usr`

## Five properties

| Property | Meaning |
|---|---|
| Built from source, always | Artifacts can always be regenerated from recipes. A binary cache is only a substitute for the same hash |
| Fully isolated builds | The sandbox sees only declared inputs. Network is allowed only for fixed-output downloads |
| Dependencies as explicit inputs | Dependencies, tools, environment variables and the script itself are recorded in the derivation |
| Hash-managed results | The input hash becomes the store path. Same content, same path |
| Immutable store and generations | Never rewrite `/usr`. Switch generations and roll back at any time |

The second and third properties reinforce each other: **the sandbox is the
detector for undeclared dependencies**. Reading a library that was not declared
makes the build fail, so explicit dependencies are enforced mechanically rather
than by discipline.

## Layers

```
ZIGNOS SYSTEM CONFIGURATION   declaration (language is under consideration)
        │ evaluation
        ▼
ZPKG FUNCTIONAL ENGINE        dependency resolution → derivation graph → store paths
        │
        ▼
ZIGNOS BUILD                  isolated, reproducible builds with bubblewrap
        │
        ▼
IMMUTABLE PACKAGE STORE       /z/store/<hash>-<name>-<version> (read-only)
        │
        ▼
ATOMIC SYSTEM GENERATION      generation N → /run/current-system → /etc, services, GRUB
```

## Store and generations

```
/z/store/<hash>-hello-2.12/          # package (read-only)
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
| M1 | Proof of concept for store + derivation hashing + sandbox; build twice and prove identical hashes |
| M2 | Bootstrap glibc / gcc / binutils into the store |
| M3 | A minimal bootable system (kernel + OpenRC + eudev) with generation switch and rollback |
| M4 | Declarative services and generated `/etc` |
| M5 | Qt / KF6 / Plasma in the store, and a Live ISO built from a generation |
| M6 | Declare inputs for every existing recipe |
| M7 | Binary cache, GC, signing, content-addressed derivations |

M3 is where a "working purely functional ZIGNOS" becomes visible. The whole
effort is on the order of one to two years for one person working part-time.

## Open questions

- **Configuration language**: TOML + modules, Scheme, or a Nix-compatible DSL
- How far to separate cross-compilation inputs (`nativeBuildInputs`)
- When to move to content-addressed derivations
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
