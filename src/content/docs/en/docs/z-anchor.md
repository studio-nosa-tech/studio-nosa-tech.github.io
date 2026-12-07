---
title: Project Z-Anchor — functional architecture (concept)
description: "Project Z-Anchor — a concept for turning ZIGNOS into a distribution whose whole system can be rebuilt from its inputs: declarative recipes, immutable store, explicit dependencies, hash-managed outputs and generations."
---

:::caution[Under consideration]
This page describes a **plan as of 2026-12-07**. Nothing is implemented yet, and the
recipe and configuration languages are still open. The current ZIGNOS (2026.12.06)
keeps managing packages with zpkg as before.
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

A build is a function.

```
Build(Source, Dependencies, Compiler, Flags) → Output
```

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

In particular, **ZIGNOS SOLVER becomes independent of ZPKG**. The solver only
decides "what to build, in which order, with which inputs"; ZPKG handles
fetching, installation and queries.

## Packages as functions

Packages are defined by **declarative recipes**, not imperative shell scripts.
The zlib example:

```yaml
name: zlib
version: "1.3.2"

source:
  url: "https://example.org/zlib-1.3.2.tar.gz"
  hash: "sha256:SOURCE_HASH"

build:
  system: cmake
  compiler: gcc
  configure:
    - "-DCMAKE_BUILD_TYPE=Release"
    - "-DBUILD_SHARED_LIBS=ON"

dependencies:
  build: []
  host: []
  runtime: []

outputs:
  - bin
  - lib
  - dev
  - doc

environment:
  network: false
  writable_paths:
    - build
```

`outputs` splits bin / lib / dev / doc so development and documentation files do
not enter a system generation. Packages that need special handling use
`build.system: custom` with an isolated script.

### Recipe language candidates

| Language | Strength | Weakness |
|---|---|---|
| Guile Scheme | Lisp, macros, functional design | Learning cost |
| Nix Language | Proven in Nix | Design similarity to Nix |
| Dhall | Typed, configuration-oriented, safe | Poor for complex processing |
| Own DSL | Can be optimal for ZIGNOS | High development cost |

## Three kinds of dependencies

| Kind | Purpose | Example |
|---|---|---|
| Build | Needed only at build time | CMake, Ninja |
| Host | Tools that run in the build target environment | Code generators |
| Runtime | Needed at run time | zlib, OpenSSL |

For cross-compilation, **Build / Host / Target platforms** are distinguished as well.

## Store and hashes

```
/
├── boot/zignos/
├── zignos/
│   ├── store/<hash>-zlib-1.x/
│   ├── profiles/{system,user,generations}/
│   ├── sources/
│   ├── build/
│   └── gc-roots/
├── etc/zignos/system.scm
└── var/{log,lib}/
```

The hash covers sources, recipe, dependencies, toolchain, build flags and
platform.

```
H = Hash(Source, Recipe, Dependencies, Toolchain, BuildFlags, Platform)
```

Strictly, **Derivation ID** (what is used to build) and **Output Hash** (the
artifact actually produced) are managed separately, and the store path comes
from the Output Hash. This lets you verify that different environments produced
the same artifact from the same inputs.

## Never modify existing packages

Updating Mesa does not replace the existing Mesa. Instead:

1. Build the new Mesa
2. Place it in the new store
3. Build the new system generation
4. Switch the system profile

The old Mesa stays as long as an old generation references it. Recovery from a
failed update is easy, and multiple versions can coexist.

## Dependency graph

Every package is represented as a dependency graph, and build order is decided
automatically.

```
ZIGNOS Desktop
├── GTK
│   └── GLib
├── Wayland
│   └── libdrm
│       └── libpciaccess
└── Mesa
    ├── libdrm
    └── LLVM
```

If dependencies have not changed, existing build results are reused. Changing
only the GTK version reuses GLib, libdrm and the rest, which saves a large
amount of build time.

## Roadmap

| Stage | Content |
|---|---|
| M0 | Settle the component split and the recipe format |
| M1 | Proof of concept for store + hashing + sandbox; identical Output Hash across rebuilds |
| M2 | Extract the solver from the existing SAT and emit reuse information |
| M3 | Migrate representative recipes (20) to declarative YAML |
| M4 | Bootstrap glibc / gcc / binutils into the store |
| M5 | A minimal bootable system with generation switch and rollback |
| M6 | Declarative services and generated `/etc` |
| M7 | Qt / KF6 / Plasma in the store, and a Live ISO built from a generation |
| M8 | Migrate all recipes, binary cache, GC and signing |

M5 is where a "working purely functional ZIGNOS" becomes visible. The whole
effort is on the order of one to two years for one person working part-time.

## Open questions

- **Recipe language** (Guile Scheme / Nix Language / Dhall / own DSL) and the
  **configuration language**
- How Derivation ID and Output Hash coexist (graph construction and early cutoff)
- The API boundary between the solver and ZPKG
- How much custom builds must cover packages that standard build systems cannot express
- How to resolve collisions between generated `/etc` and files shipped by packages
- User profiles, remote builders and the cache trust model

## Relation to the current system

The migration is not a single switch-over. The current zpkg, recipes, sandbox
and SAT resolver are reused as foundations, and the new mechanism is developed
in parallel under separate commands and trees. The 2026.12.06 release remains
usable until the migration completes.

Related: [Build sandbox](/en/docs/build-sandbox/) ·
[Reproducible builds](/en/docs/reproducibility/) ·
[zpkg design](/en/docs/design-pkg/) ·
[Roadmap](/en/docs/roadmap/)
