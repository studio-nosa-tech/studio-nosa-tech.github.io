---
title: Project Z-Anchor — functional architecture (concept)
description: "Project Z-Anchor — turning ZIGNOS into a Functional Source-Based Linux: declarative recipes, bootstrap chain, immutable store, explicit dependencies, hash-managed outputs and generations."
---

:::caution[Under consideration]
This page describes a **plan as of 2026-12-07**. Nothing is implemented yet. Finit is
the chosen init and the recipe language is a Nix-inspired DSL; the configuration
language is still open. The current ZIGNOS (2026.12.06) keeps managing packages with
zpkg as before.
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

**ZIGNOS SOLVER becomes independent of ZPKG.** The solver only decides "what to
build, in which order, with which inputs"; ZPKG handles fetching, installation and
queries.

## Packages as functions

```nix
package {
  name = "zlib";
  version = "1.3.2";

  source = {
    url = "https://example.org/zlib-1.3.2.tar.gz";
    hash = "sha256:SOURCE_HASH";
  };

  build = {
    system = "cmake";
    purity = "strict";       # strict (Level 1/2) / relaxed (Level 3)
    compiler = "gcc";
    flags = [
      "-DCMAKE_BUILD_TYPE=Release"
      "-DBUILD_SHARED_LIBS=ON"
    ];
  };

  platforms = {
    build = "x86_64-linux";
    host = "x86_64-linux";
    target = "x86_64-linux"; # toolchains only
  };

  dependencies = {
    nativeBuildInputs = [ "cmake" "ninja" ];
    buildInputs = [ "glibc" ];
    runtime = [ "glibc" ];
  };

  outputs = {
    runtime = { paths = [ "lib/libz.so*" ]; };
    development = {
      paths = [ "include/**" "lib/pkgconfig/**" "lib/cmake/**" ];
    };
    static = { paths = [ "lib/libz.a" ]; };
    documentation = { paths = [ "share/doc/**" ]; };
  };

  environment = {
    network = false;
    writablePaths = [ "build" ];
  };
}
```

`outputs` splits bin / lib / dev / doc so development and documentation files do
not enter a system generation. Packages needing special handling use
`build.system = "custom"` with an isolated script.

### Purity levels for builds

Allowing custom builds does not mean allowing arbitrary scripts. Non-deterministic
operations such as `date`, `uname`, `env` or `curl` would break the declarative
model, and disabling the network alone is not enough.

| Level | Name | Content |
|---|---|---|
| Level 1 | Declarative | Use standard backends such as CMake, Meson or Autotools (standard) |
| Level 2 | Restricted Custom | Arbitrary scripts allowed, but inputs, outputs, environment and network are strictly restricted (permitted) |
| Level 3 | Impure | Non-deterministic operations allowed (discouraged); artifacts cannot enter the normal pure build cache |

Level 2 restricts inputs, outputs, environment and network, and hides the host's
`/usr`, `/etc`, `/proc` and `/sys`. Builds that depend on host kernel information
belong to Level 3, and their artifacts stay local. Recipes carry a
`purity: strict` / `purity: relaxed` distinction. **Never treat an impure build as
a pure one.**

### Output definitions

A name-only `outputs` list does not say which files belong to which output. For
zlib there are `libz.so` / `libz.so.1` (shared), `libz.a` (static), headers,
pkg-config and CMake files, and documentation. Outputs are therefore **independent
artifacts defined by paths**.

```yaml
outputs:
  runtime:
    paths:
      - lib/libz.so*
  development:
    paths:
      - include/**
      - lib/pkgconfig/**
      - lib/cmake/**
  static:
    paths:
      - lib/libz.a
  documentation:
    paths:
      - share/doc/**
```

Each output carries its **own dependency relations**: the runtime output pulls
only runtime dependencies, while the development output pulls development ones.
Dependencies at the output level, not just the package level, are required.

A source build produces every output, while caching, GC and installation operate
per output. `outputsToInstall` defines the default outputs when only a package
name is given. Executables go into the first output (`bin`) by the
**binaries-first** convention; a build input prefers the `development` output; and
`symlinkJoin` combines several outputs into one path.

The YAML-like fragments below illustrate structure; actual recipes are written in
the Nix-inspired DSL.

### Package variants

Expressing USE-flag functionality as combinations of package names makes recipes
complicated. Configurations that change the same package, such as Mesa's Vulkan /
OpenGL / LLVM / GPU drivers, become **package variants**, a first-class concept.

```yaml
options:
  vulkan:
    default: true
  llvm:
    default: true
  gallium:
    default: true
```

Option values are **included in the Derivation ID**; the same Mesa with different
options is a different derivation. Whether the existing CDCL SAT can be reused
must be verified: solving the SAT and representing all dependency information
needed for a source build are different problems.

### Recipe compatibility

Today's zpkg keeps build scripts in Shell, while Z-Anchor's declarative recipes
put the responsibility elsewhere.

```
Recipe (legacy):   build (Shell) → Configure / Compile / Install
Recipe (Z-Anchor): Declarative Definition → Derivation → Build Plan → Executor
```

Existing recipes are not abolished at once; three kinds are supported in parallel.

| Recipe type | Purpose |
|---|---|
| Legacy Recipe | Current Shell recipe |
| Declarative Recipe | Z-Anchor standard (Nix-inspired DSL) |
| Restricted Custom Recipe | Special build processing |

Legacy Recipes are **outside the pure-build guarantee**, and packages migrate to
declarative recipes over a transition period. Never treat an existing Shell recipe
as if the new purity guarantees applied to it.

### Recipe language: a Nix-inspired DSL

The recipe language is a **Nix-inspired DSL of our own** (decided 2026-12-07).
It is neither Nix itself nor YAML/TOML. The configuration language is still open.

It borrows Nix's attribute sets, functions, `let`, conditionals, interpolation,
lists and merging, but stays a small language dedicated to recipes.

- Values: `null`, `bool`, `int`, `string`, `path`, `list`, `attrset`, `function`
- Expressions: attribute sets, lists, `let ... in`, `if ... then ... else`,
  function application, `inherit`, `//` (shallow merge), `++` (list concat), `import`
- Builtins: pure functions such as `map`, `filter`, `concatMap`, `length`, `toString`
- No IO during evaluation: no network, process execution, environment or clock.
  Sources are declared with `source`
- No global fixpoint; attribute references are checked as an acyclic graph
- Dependencies are package names and constraints as strings; SOLVER resolves them,
  rather than evaluating a whole package set as Nix does

```
package {
  name = "zlib";
  version = "1.3.2";

  source = {
    url = "https://example.org/zlib-1.3.2.tar.gz";
    hash = "sha256:...";
  };

  build = {
    system = "cmake";
    flags = [ "-DBUILD_SHARED_LIBS=ON" ];
  };

  dependencies = {
    nativeBuildInputs = [ "cmake" "ninja" ];
    buildInputs = [ "glibc" ];
    runtime = [ "glibc" ];
  };

  options = { shared = true; };
  purity = "strict";
}
```

`package { ... }` is validated against a schema, with source-located errors for
missing fields. Overrides are explicit through `//` and functions; there is no
implicit module-fixpoint merge.

| Item | Nix Language | ZIGNOS DSL |
|---|---|---|
| Package set | Evaluate all of Nixpkgs | Recipe tree + SOLVER |
| Modules | Fixpoint | Not used |
| IO | `fetchTarball` etc. | No IO during evaluation |
| Types | Dynamic | Recipe schema validation |
| Errors | Traces | Source locations |

The parser and evaluator are planned in Go. `zpkg eval`, `zpkg fmt` and `zpkg lint`
are provided, and existing Shell recipes remain supported as Legacy. The exact
grammar is settled in M0.

## Platforms and dependencies

**Platform roles** and **dependency kinds** are kept separate. The earlier text
mixed the Build / Host / Runtime dependency categories with the Build / Host /
Target platform distinction; that conflation is what the design review flagged.

### Platform roles

| Term | Meaning |
|---|---|
| Build | Machine that runs the build |
| Host | Machine the generated program runs on |
| Target | What the generated program generates code for (compilers) |

Building an **ARM64 cross compiler** on AMD64 Linux:

- Build: x86_64-linux
- Host: x86_64-linux
- Target: aarch64-linux

Cross-compiling an **application** for ARM64 on AMD64 Linux:

- Build: x86_64-linux
- Host: aarch64-linux
- Target: usually irrelevant

### Nine dependency kinds

A dependency `d` is classified along two axes: the platform where `d` executes and
the platform for which `d` emits code. `*` means the dependency does not emit code
(a library or tool).

| Kind | d's host | d's target | Example |
|---|---|---|---|
| `build→*` | build | none | Native build tool (cmake) |
| `build→build` | build | build | Early compiler used to build |
| `build→host` | build | host | Cross compiler |
| `build→target` | build | target | Tool producing the target runtime |
| `host→*` | host | none | Host library (glibc, zlib) |
| `host→host` | host | host | Compiler metaprogramming library |
| `host→target` | host | target | Assembler |
| `target→*` | target | none | Target runtime library |
| `target→target` | target | target | Target JIT |

Ordinary recipes use these shorthand fields:

| Field | Kind | Meaning |
|---|---|---|
| `nativeBuildInputs` | `build→host` | Tools executed during the build |
| `buildInputs` | `host→*` | Libraries linked into the artifact |
| `depsBuildBuild` / `depsBuildTarget` | `build→build` / `build→target` | Toolchain only |
| `depsHostHost` / `depsTargetTarget` | `host→host` / `target→target` | Special toolchains |
| `runtime` | `host→*` / `target→*` | Run-time dependencies |

Target-related kinds are used only by packages that have a Target, such as
compilers and toolchains. New recipes default to `strictDeps`, which makes an
undeclared dependency a build error; Legacy recipes relax it during migration.

### Dependency classification and cycles

Cycles are common in source-based distributions. If A needs B to build and B needs A
to build, a pure topological sort does not exist. Dependencies are classified as:

- normal dependency
- bootstrap dependency (resolved by a temporary bootstrap output)
- cyclic dependency
- optional dependency (enabled by an option)
- runtime-only dependency

When a cycle occurs, define which package is resolved by a temporary bootstrap
output. Bootstrap outputs are kept distinct from normal store artifacts and are
not registered in the pure cache.

## ABI profile

ABI management matters in a source-based distribution. glibc vs musl, GCC vs
Clang, the C++ ABI, CPU architecture, instruction sets, 32/64-bit, shared/static,
LTO, PIE and hardening settings all change package compatibility. Since ZIGNOS may
aim for a choice of libc, ABI is a required concept.

```yaml
abi:
  architecture: x86_64
  libc: glibc
  libc_version: "2.x"
  compiler_abi: gcc
  cxx_abi: libstdc++
  endianness: little
```

Version strings alone are insufficient; **ABI identifiers** that capture actual ABI
compatibility and build configuration are included in the Derivation ID.

## Store and hashes

```
/zignos/
├── store/<hash>-zlib-1.x/
├── profiles/{system,user,generations}/
├── sources/
├── build/
└── gc-roots/
```

The hash is split into four:

| ID | Target |
|---|---|
| Source Hash | Source archives and patches (fixed output) |
| Recipe Hash | Recipe and evaluation result |
| Derivation ID | Identification of all build inputs |
| Output Hash | Content of the actual artifact (verification and attestations) |

`Derivation ID` takes the source, recipe, dependencies, toolchain (**store paths**
of compiler, linker and libc, not version strings), build flags, platforms,
environment and evaluator version. The same GCC 15 built differently produces
different output, so the toolchain's store path is included.

**Everything that can affect the output is an input; everything that must not is
fixed.** Parallelism, wall-clock time, hostname, locale, TZ, umask and filesystem
behaviour are fixed. `-march=native` is forbidden; if CPU features matter, they
become an explicit input.

### Addressing modes

Store paths are determined in one of three ways.

| Mode | Store path | Use |
|---|---|---|
| Fixed-output | Source Hash (canonical archive) | Source fetching |
| Input-addressed (default) | `Hash(Derivation ID, output name)` | Normal builds |
| Content-addressed (optional) | Output Hash | Deduplication and early cutoff |

**The default is input-addressing.** The store path is known before the build, so
an artifact can embed its own path without a cycle and no placeholder rewriting is
needed. Cache lookup uses the Derivation ID; the Output Hash verifies the content.

Content-addressing derives the store path from the Output Hash. Identical content
gets the same path, enabling deduplication and early cutoff, but self-references
must be rewritten. Only textual self-references are handled; packages with
non-textual self-references (JARs, zip files, binary blobs) fall back to
input-addressing. It is enabled only when a recipe says `addressing: content`.

**The Output Hash is always recorded.** Even with input-addressing it is used in
metadata, build attestations, cache verification and `zpkg verify`. The Output Hash
is not known before the build; never confuse it with the Derivation ID.

### Recording references

After a build the artifact is scanned for embedded store paths and the result is
recorded as the **Reference Set**. The runtime closure is computed from the output
and its Reference Set. The scan covers not only ELF `DT_NEEDED` but also scripts,
configuration files and strings in binaries. References are used for GC
reachability and for consistency checks when importing from a cache.

### Dynamic linking and store paths

An executable references the **absolute store paths** of the libraries it needs.
If an application references `/zignos/store/abc123-openssl/lib/libssl.so`,
updating OpenSSL only adds a new store path; the old one remains. Within ABI
compatibility, applications do not have to be rebuilt for every library update.

ELF dependencies are designed from the start.

- The build **fails** unless every `DT_NEEDED` entry resolves inside the Build Root
- RPATH/RUNPATH points at the store `lib` of each dependency
- PT_INTERP and shebangs are rewritten to store interpreters
- The runtime dependency closure is computed from ELF references and recorded in the generation

Things loaded with `dlopen()` — Qt plugins, GStreamer plugins, KDE KService/KCM,
GIO modules, NSS, PAM — do not appear in `DT_NEEDED`. Recipes declare the
relationship between the package that provides a plugin and the package that
loads it, and wrappers pin `QT_PLUGIN_PATH` and friends to store paths. In KDE
Plasma a missing plugin dependency often shows up as a feature that silently does
not work (screen casting, Japanese input) even though the build succeeded.

During the fixup phase the build verifies that every `DT_NEEDED` entry resolves
from RUNPATH and that the file exists. Foreign binaries are patched automatically,
shebangs are rewritten to store interpreters, debug information is split into a
separate output, and the artifact is scanned for disallowed store references.

### Safety of garbage collection

Which store paths `zpkg gc` may delete is decided **only by reachability from GC
roots**. Reference counting becomes inconsistent after a crash and cannot collect
cycles.

| GC root | Content |
|---|---|
| Current system generation | The active generation manifest |
| Previous generations | Retained generations (the last N by default) |
| User profiles | References held per user |
| Builds and installs in progress | In-flight plans and transactions |
| Manual keep | Store paths explicitly retained |
| Remote builder references | Artifacts being distributed or about to be |
| Running processes | Store paths referenced by running binaries |

The default is dry-run; deletion requires `zpkg gc --delete`. GC excludes builds
and updates with a lock, and if the lock cannot be taken it aborts GC rather than
delaying the update. The root set is snapshotted at mark time so roots added
during GC are not missed.

`--free-space` (collect until the requested space is free), `--delete-generations`,
`--list-busy` (references from running processes), `--verify=contents,repair`,
`zpkg store optimise` (hardlink identical files) and `zpkg store diff-closures`
(generation-to-generation diff) are also provided.

## Never modify existing packages

Updating Mesa does not replace the existing Mesa. Instead:

1. Build the new Mesa
2. Place it in the new store
3. Build the new system generation
4. Switch the system profile

The old Mesa stays as long as an old generation references it, making recovery
easy and allowing several versions to coexist.

## Dependency graph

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
only the GTK version reuses GLib, libdrm and the rest, saving a large amount of
build time.

## Cache strategy

Being source-based is not the same as building from source every time.

```
ZPKG → ZIGNOS SOLVER → Derivation ID
                              │
                              ▼
                        Local Cache
                     ├── Found   → Verify → Use
                     └── Missing → Remote Cache
                                   ├── Found   → Verify → Use
                                   └── Missing → Source Build
                                                 → Output Hash → Store
```

Policy:

- Source builds are the basis
- A trusted cache may be used
- The cache can be disabled for a fully source-built system
- Cache artifacts are always verified
- **The default is no cache, as today**
- Artifacts built by third parties require a signature and a build attestation

## Signatures and build attestations

A signature protects "what", "who" and "from what" separately. Trying to prove
everything with one signature produces an information model that cannot be
verified.

| Target | What is verified | What it proves |
|---|---|---|
| Recipe | Repository signature | The recipe has not been tampered with |
| Source | Source hash | The source is the declared one |
| Build plan | Derivation ID | Which inputs, dependencies and toolchain are used |
| Artifact | Output Hash | The content matches the record |
| Build attestation | Builder signature | Who built it, in which environment |
| Cache | Distributor signature | The distributed artifact is unmodified |

**A signature does not mean the build is safe or correct.** It proves who made it
and that it was not tampered with, not that the artifact was produced from the
declared inputs. The latter needs an independent build or a verifiable attestation.
Key expiry, revocation, rotation and recovery after compromise are part of the
operational design.

Cache transfer uses `zignos-archive`, which stores file kinds, contents and
symlinks in a deterministic order. Owner and permissions are separated into
metadata, and the content hash is kept distinct from the tree hash. Metadata
includes the store path, Derivation ID, Output Hash, Reference Set, size and
signature. Signatures are Ed25519 over
`1;<store-path>;<output-hash>;<size>;<references>`. `require-sigs = true` is the
default and only trusted keys are accepted. Fixed-output sources can be verified
by content hash and do not need a signature. `zpkg key`, `zpkg archive`,
`zpkg copy` and `zpkg publish` provide the operations.

## Security updates

**Grafts** are adopted in a limited way to deliver security fixes quickly. A graft
replaces the store path a pre-built artifact references with a fixed version,
without rebuilding its dependents.

- A recipe declares `replacement`; `zpkg upgrade --security` selects the grafted version
- Existing store paths are not modified; a new grafted artifact is created
- Shared libraries must keep the same SONAME and be ABI-compatible
- Applied grafts are recorded in the generation and shown by `zpkg system describe`
- `--no-grafts` disables them so a pure rebuild can be verified
- They are limited to security updates, not routine version bumps

Because grafts weaken purity, reproducibility verification treats the
non-grafted build as the reference.

## Build system design

Builds must not be able to reach the host OS freely.

| Item | Policy |
|---|---|
| Network | Disabled in principle |
| Host `/usr` | No access |
| Host `/etc` | No access |
| Sources | Read-only |
| Build area | Writable |
| Output area | Dedicated |
| Environment variables | Explicitly defined |
| Time | Fixed via a dedicated mechanism |
| Parallel builds | Managed from dependencies |

Implemented with namespaces, mount namespaces, seccomp and cgroups. Namespaces
alone are not a complete security boundary, so untrusted recipes need additional
isolation and privilege separation.

```
zignos-build/
├── engine/{scheduler,sandbox,executor,reproducibility}/
├── backends/{meson,cmake,autotools,cargo,custom}/
├── toolchains/
└── tests/
```

ZIGNOS BUILD does not reimplement CMake or Meson; it **controls** them. What
matters is managing the execution environment and inputs on the ZIGNOS side,
not trusting the internals of each build system.

### Build Root

The current sandbox exposes the installed system read-only, so an undeclared
dependency (the host's OpenSSL, for example) can be reached by accident. Z-Anchor
builds get a **dedicated Build Root** containing only what SOLVER decided.

```
Build Root
├── bin/      sh, gcc, make, cmake
├── lib/      declared dependencies
├── include/  declared headers
├── source/   read-only
├── build/    writable
└── output/   dedicated output
```

### Daemon and build users

Store writes and builds are centralised in a **privileged daemon**, and builds run
as dedicated **build users**. A build cannot modify the store directly or
interfere with another build.

- The store is owned by root; build users cannot write to it
- Concurrent builds run under separate UIDs
- Builds see only the Build Root, not the host `/usr` or `/etc`
- Network is denied by default; only fixed-output (source fetch) builds may use it
- The daemon verifies outputs before registering them in the store
- `max-jobs`, `cores`, `max-silent-time` and `timeout` are configurable
- Store paths in use by a build are protected as temporary GC roots
- A rootless mode (unprivileged daemon + user namespaces) is also provided

### Differences from the current sandbox

| Current behaviour | Required for Z-Anchor |
|---|---|
| The whole installed system is visible | Only declared dependencies are visible |
| Network allowed by default | Network denied by default |
| Runs directly when bwrap is unavailable | Strict mode always fails |
| No resource limits | CPU, memory and disk limits |
| Some hooks run outside isolation | Hooks split into managed build/install phases |

### Three levels of reproducibility verification

`--repro-check` builds twice on the same machine and compares manifests. Separating
manifest equality from archive byte equality is a sound design decision, but it is
a different stage from "build in multiple independent environments and verify
identical artifacts".

Two builds on one machine share the same compiler bugs, host kernel, CPU, build
tools and system libraries. Manifest comparison alone may not verify every
attribute: owner, permissions, xattr, ACL, hardlinks or file capabilities.

| Level | Content |
|---|---|
| Level 1 Local Rebuild | Build twice in the same environment and diff (basic) |
| Level 2 Independent Rebuild | Run the same Derivation on another machine/environment (important) |
| Level 3 Bootstrap Verification | Independently verify the toolchain's self-build (long-term) |

The comparison targets are: the normalized file-tree hash, file contents,
permissions, owner/group, symlinks, hardlinks, xattr/capabilities, and the artifact
hash including the archive format. If we call it "reproducible", we must state what
has to match.

## Declarative system management

The whole OS is defined by a configuration file (pseudo-code).

```scheme
(operating-system
  (host-name "zignos-machine")
  (state-version "2026.12")

  (kernel
    (package linux)
    (arguments '("quiet" "zignos.lang=en")))

  (bootloader
    (type 'grub)
    (targets '("/boot"))
    (configuration-limit 20))

  (init (type 'finit))

  (users
    (user
      (name "suiren")
      (groups '("wheel" "video" "audio"))))

  (packages
    (cons* zsh git vim mesa firefox
           %base-packages))

  (services
    (cons* (service openssh-service-type
                    (openssh-configuration
                      (port-number 22)))
           %base-services)))
```

ZIGNOS SYSTEM resolves the required packages and services and generates the
whole system from this file. Configuration is built from records plus service
extensions: a service type can contribute configuration to another service type.
`%base-services` and `%base-packages` provide the defaults, and users write only
the differences.

`state-version` is the version of persistent data, not of packages. Services use
it to decide whether a data migration is needed. Rolling back a generation does
not roll back `/var`, so data compatibility after migration is not guaranteed.

### Managing /etc

`/etc` is neither "all in the store" nor "all edited by the user". It is split
into three kinds so that declarative management and hands-on editing do not
silently collide.

| Kind | Examples | Management |
|---|---|---|
| Declarative Configuration | hostname, fstab, locale.conf, sshd_config | Generated from the system definition |
| Mutable Configuration | machine-id, SSH host keys, NetworkManager connections | Kept in `/etc`, changed by the user |
| Runtime State | PIDs, sockets, locks, temporary files | Kept in `/run` or `/var` |

Packages ship defaults inside the store; the files actually used in `/etc` are
generated from them.

```
/zignos/store/<hash>-openssh/
└── etc/ssh/sshd_config.default     # package default

/etc/ssh/sshd_config                # configuration actually used
```

Identical content is merged; on difference the declaration wins and the package
default is kept as `.default`. A conflict that cannot be decided is an error at
system evaluation time, not something resolved silently. When a user edits a
declaratively managed file, the difference is recorded as a **Local Override**;
`zpkg system rebuild` does not overwrite it but lists it as a conflict. The
resolution is explicit: fold the change into the system definition, reset to the
declaration with `--overwrite`, or merge in three ways.

Switching uses an indirection through `/etc/static`. `/etc/static` is atomically
replaced with the new generation's `etc` tree, and declarative files are symlinks
from `/etc/<path>` to `/etc/static/<path>`. Files that need a specific mode or
owner are copied and tracked in `/etc/.clean`. Special files such as `/bin/sh`
and `/usr/bin/env` are created by a `special-files` service.

User and group accounts are declared, while passwords remain mutable. With
`mutable-users = true`, declared accounts are merged into the existing
`/etc/passwd` and `/etc/group`, and existing passwords are not changed. UIDs and
GIDs are recorded in `/var/lib/zignos/uid-map` and `gid-map` so that deleted and
recreated accounts keep stable IDs. Switching all of `/etc` through an overlayfs
is available as an advanced option.

### /var and persistent data

With an immutable store, every writable state leaves the store. `/var` is where
it lives.

```
/
├── zignos/{store,profiles,sources}/
├── etc/                  # generated + mutable configuration
├── var/{log,lib,cache,spool}/
├── home/
└── run/
```

Logs, databases, caches, service state, container data, package-manager metadata
and user data live in `/var` and `/home` and stay writable.

**Rolling back a generation and rolling back application data are separate
problems.** A generation switch changes only OS artifacts; `/var` and `/home` are
retained. If a new generation migrated a database schema, the old generation's
service may not be able to read the data, so data compatibility across rollback
is not guaranteed. Packages that need migration provide backups and a recovery
procedure for the previous generation.

## Generations

```
Generation 1: Kernel 6.x / Mesa 24.x / Firefox 140
Generation 2: Kernel 6.x / Mesa 25.x / Firefox 140
Generation 3: Kernel 6.x / Mesa 25.x / Firefox 145
```

```sh
sudo zpkg system rollback     # return to the previous generation
sudo zpkg system switch 2     # switch to a specific generation
```

The kernel, initramfs and bootloader configuration are tied to generations too.
Generation numbers increase monotonically and are never reused. The bootloader
lists the current and previous generations; entries beyond `configuration-limit`
(20 by default) are removed.

### Switch modes

| Mode | Bootloader | Running system | Use |
|---|---|---|---|
| `system build` | unchanged | unchanged | Build artifacts only |
| `system boot` | set for next boot | unchanged | Reboot to switch |
| `system switch` | set for next boot | activation + service diff | Switch now |
| `system test` | unchanged | activation + service diff | Try it |
| `system dry-activate` | unchanged | show the diff | Preview |
| `system rollback` | previous generation default | live switch if needed | Go back |

`switch` updates the bootloader first, syncs the store, then switches the running
system. `boot` leaves the running system untouched, which is safer for kernel
updates.

### Service diffing

`switch` and `test` compare the current service state with the new generation and
perform only the necessary actions. Service definitions carry
`reload-if-changed`, `restart-if-changed`, `stop-if-changed`, `reload-triggers`
and `restart-triggers`.

- Added services are started; removed services are stopped
- Services with unchanged definitions are left alone
- When a dependency restarts, dependents restart if needed
- Early-boot services are restarted before normal services
- Failed services are listed but do not fail the whole switch

The order is stop/remove → activation → reload → restart → start.
`dry-activate` computes the same diff without executing it. With Finit, the JSON
from `initctl status` is the current state, and `initctl start` / `stop` /
`restart` / `reload` are issued. `/var` is outside the generation switch, so after
a data migration the previous generation's service may not be able to read it.

### Atomic switching

Updating the `/zignos/profiles/system` symlink is easy for user space, but with a
new kernel, initramfs and bootloader configuration, a power loss mid-update can
leave a new kernel with an old system. The minimum sequence is:

1. Finish the generation manifest first (all artifacts and hashes)
2. Verify every artifact (Output Hash)
3. Confirm the system is bootable (kernel, initramfs, modules, firmware)
4. Generate the bootloader configuration into a temporary file
5. Switch the active generation last
6. Keep the previous generation on failure
7. Provide a recovery path if the next boot fails (previous entry, ESP backup, Live recovery)

The **EFI System Partition cannot be treated like the normal Linux store.** ESP
updates must not assume filesystem atomicity; design backups and recoverable
procedures.

## ZIGNOS MENU

ZIGNOS-RECIPES grows into a package definition repository that manages every
definition needed to build the OS, not just a package list.

```
zignos-menu/
├── core/{system,kernel,toolchain}/
├── libraries/{glibc,zlib,openssl,llvm}/
├── development/{gcc,cmake,meson}/
├── graphics/{mesa,vulkan-loader}/
├── desktop/{kde,gnome,xfce}/
├── applications/
├── services/
├── toolchains/
└── manifests/{minimal,desktop,development}.scm
```

## Channels

stable / testing / unstable are kept, but each becomes an **immutable snapshot
of a specific recipe set** rather than a version category.

| Channel | Purpose |
|---|---|
| stable | Verified recipes |
| testing | Candidates for the next stable |
| unstable | Recipes in development |

When a channel is updated, the Git commit or manifest hash is recorded, so past
environments can be rebuilt from the same recipe set.

### Channel lock and provenance

The channels in use are pinned in `channels.lock`.

```json
{
  "schema": "zignos.channels/1",
  "channels": [
    {
      "name": "stable",
      "url": "https://github.com/studio-nosa-tech/zignos-recipes",
      "commit": "<40-hex>",
      "tree_hash": "<sha256>",
      "introduction": {
        "commit": "<first signed commit>",
        "key": "<Ed25519 public key>"
      }
    }
  ]
}
```

- `zpkg sync --lock` fetches only the pinned commits
- `zpkg system rebuild --from-lock` recreates the same recipe set
- `zpkg describe` shows the current channels, commits and tree hashes
- `zpkg time-machine --lock` runs a command with a past lock
- The recipe tree is signed per commit and verified against the `introduction` key
- `configuration.scm` and `channels.lock` are included in the system artifact

Unsigned channels are allowed only for development, never for a system. Key
rotation uses a transition commit signed by the old key.

## Commands

| Command | Function |
|---|---|
| `zpkg build` | Build a package |
| `zpkg install` | Add a package to the system |
| `zpkg remove` | Remove a package from the system |
| `zpkg sync` | Fetch MENU definitions (`--lock` to pin) |
| `zpkg pull` | Update recipes and zpkg itself |
| `zpkg upgrade` | Update the whole system |
| `zpkg search` | Search packages |
| `zpkg info` | Package information |
| `zpkg dependencies` | Show dependencies |
| `zpkg graph` | Show the build graph |
| `zpkg explain` | Explain why a dependency was selected |
| `zpkg verify` | Verify artifacts |
| `zpkg describe` | Show channels and commits |
| `zpkg shell` | Ephemeral development environment |
| `zpkg profile` | Manage user profiles |
| `zpkg system build` | Build the system artifact |
| `zpkg system boot` | Set for next boot |
| `zpkg system switch` | Switch the running system |
| `zpkg system test` | Try without changing the bootloader |
| `zpkg system dry-activate` | Show the activation diff |
| `zpkg system rollback` | Return to the previous generation |
| `zpkg system generations` | List generations |
| `zpkg system describe` | Provenance of the current generation |
| `zpkg system diff-generations` | Diff two generations |
| `zpkg system vm` / `container` | Test VM or container |
| `zpkg store` | Store management (`verify` / `repair` / `optimise` / `size`) |
| `zpkg gc` | Delete unused artifacts (`--free-space` etc.) |
| `zpkg challenge` | Compare caches and local builds |
| `zpkg test` | System tests in QEMU or containers |
| `zpkg pack` / `copy` / `archive` / `publish` | Distribution and transfer |
| `zpkg key` | Generate and authorize signing keys |

`sudo zpkg install firefox` performs internally:

1. Fetch the recipe from MENU
2. Verify sources and hashes
3. Resolve dependencies recursively
4. Generate the build graph
5. Check the existing store and cache
6. Build the missing packages
7. Generate a new system generation
8. Verify, then switch the generation

Developer commands:

```sh
zpkg build firefox --from-source
zpkg build firefox --no-cache --rounds 2
zpkg build firefox --check
zpkg graph firefox
zpkg explain firefox
zpkg verify firefox
zpkg challenge firefox
zpkg system vm --config ./system.scm
```

### Profiles and development environments

Per-user profiles have generations and `zpkg profile rollback` returns to a
previous one. `manifest.scm` declares a package set, with `channels.lock` providing
the pinning. `zpkg profile export-manifest` generates a manifest from the current
profile.

`zpkg shell` creates an ephemeral environment without changing a profile. `--pure`
clears the environment; `--container` isolates it from the host. `ZIGNOS_ENVIRONMENT`
points at the environment, and the profile's `etc/profile.d` sets `PATH` and other
search paths. `zpkg pack` produces a relocatable bundle including dependencies.

## Init / kernel / bootloader and generations

Updating the kernel is not just about the kernel itself. These are managed as
**one system generation**:

- Linux kernel
- Kernel modules
- Initramfs
- Firmware
- Bootloader configuration
- Root filesystem configuration

**Finit is the chosen init** (decided 2026-12-07); OpenRC is not adopted. Finit is
a small MIT-licensed PID 1 with service supervision, runlevels, condition-based
ordering, cgroup v2 and readiness notification, and it has seen desktop use.

ZIGNOS generates `/etc/finit.conf` and `/etc/finit.d/*.conf` blocks from the
system definition. `service` is for daemons, `task` / `run` for activation and
one-shot work, and `tty` for getty. Start order is declared with `conditions`
(`pid/...`, `net/...`, `service/<name>/ready`). Runlevels are S (bootstrap),
2 (multi-user) and 5 (graphical).

Service diffs are applied through `initctl` status / start / stop / restart /
reload; `initctl` returns JSON status, which is used to compute the diff between
generations. elogind, D-Bus, polkit, NetworkManager and SDDM remain ordinary
packages. eudev is kept because Mesa and libinput use libudev.

The current 2026.12.06 release stays on OpenRC; the new Z-Anchor system is built
with Finit. Migration converts OpenRC service scripts into Finit blocks and
verifies boot on a serial console and QEMU. Unconvertible services can call the
old script from a `run` block temporarily, but this is not a permanent
compatibility layer.

Service definitions remain **capability-based**. A service declares the
capabilities it needs — supervision, readiness, cgroup, restart, ordering — and
the Finit backend implements them with native features. A capability the backend
cannot provide is an **error at system evaluation time**, not a silent loss of
function. The abstraction remains as a boundary for adding another init later.

## Bootstrap

Building GCC from source needs a C compiler, a C++ compiler, Binutils, GMP, MPFR,
MPC, libc and Linux kernel headers. So what builds the first libc, the first
Binutils and the first C compiler? Simply listing Stage 1–3 does not resolve the
circular dependency. An explicit **bootstrap DAG** is required.

```
Trusted Bootstrap Environment
        ├── Bootstrap Binutils
        ├── Bootstrap Headers
        └── Bootstrap Compiler
                │
   Bootstrap Binutils + Bootstrap Headers
                │
                ▼
        Bootstrap libc
                │
                ▼
        Native GCC
                │
                ▼
        Native Binutils
                │
                ▼
        Rebuilt libc
                │
                ▼
        Final Toolchain
                │
                ▼
        Full ZIGNOS Build
```

This is a concept diagram for Track A (a practical bootstrap from trusted seeds);
in practice GCC's staged builds and the temporary libc and header order need
further decomposition. The first toolchain is **limited to one** (GCC), with
LLVM/Clang added later as a separate path.

The bootstrap environment is not trusted indefinitely: origin records, hash and
signature verification, attestation records and independent-build verification
apply as before.

### Two tracks

- **Track A (short term)**: fetch a trusted bootstrap seed as fixed output, then
  build Binutils / Headers / Compiler / libc / GCC in stages. Verify that the final
  toolchain does not reference the seed. The seed is recorded with its hash and
  origin in `bootstrap.lock` and is not trusted forever
- **Track B (long term)**: a full-source bootstrap from a much smaller seed through
  Mes and Gash. Establish it on x86_64 first, then ARM64

Until Track B is complete, Track A is used, and its artifacts record that they are
seed-derived in the attestation. The chain from seed to toolchain is traceable
through build attestations and verified by independent rebuilds.

## Scope of purity

A "purely functional Linux" does not make the whole OS side-effect free. File
writes, networking, hardware access, user input, service start-up and time
lookups are all necessary. ZIGNOS defines purity as follows.

| Layer | Property | Meaning |
|---|---|---|
| Package Evaluation | Pure | Recipe evaluation is declarative and pure |
| Build Execution | Isolated | Only declared inputs; external side effects restricted |
| Package Store | Immutable | Artifacts are never modified once created |
| System Configuration | Declarative | System state is generated from the declaration |
| Runtime | Imperative | Side effects are allowed inside a clear boundary |

The design brings the build and package-management layers close to purely
functional, rather than pretending the runtime is pure.

## Focus for differentiation

Listing features alone does not create unique value. ZIGNOS focuses on five
points:

1. **Source-first Architecture** — build from source as a first-class feature, not dependent on binary distribution
2. **Independent Build Engine** — develop our own build engine
3. **Reproducible Build Verification** — build in multiple independent environments and verify identical artifacts
4. **Flexible System Profiles** — generate and switch different system compositions easily
5. **Modular Architecture** — Finit as init, with libc and compiler choices folded into the system design

The third is the technical signature we want to stand on.

## Additional design items

| Item | Why it is added |
|---|---|
| Build Plan Format | Fix the API between SOLVER and BUILD |
| Store Garbage Collection | Safe removal of unused packages |
| /etc Management | Define how configuration files are generated and conflicting ones resolved |
| /var and persistent data | Define the writable area outside the immutable store |
| Build Attestation | Evidence of the build environment and artifacts |
| Cross Compilation | Support other architectures such as ARM64 |

### Build Plan Format

The information SOLVER hands to BUILD is standardised in JSON or CBOR (JSON is
the first candidate; CBOR is an option when size or speed matters). The plan
carries a schema name and version, `zignos.buildplan/1`, and uses a canonical
serialization so the plan itself can be hashed. BUILD consumes only the plan and
its inputs; it does not resolve dependencies or fetch sources.

```json
{
  "schema": "zignos.buildplan/1",
  "platforms": {
    "build": "x86_64-linux",
    "host": "x86_64-linux",
    "target": "x86_64-linux"
  },
  "build_root": "/zignos/build/<derivation-id>",
  "nodes": [
    {
      "id": "<derivation-id>",
      "name": "zlib",
      "version": "1.3.2",
      "inputs": {
        "src": {"url": "https://example.org/zlib-1.3.2.tar.gz", "sha256": "..."}
      },
      "dependencies": {
        "depsBuildBuild": [],
        "nativeBuildInputs": [],
        "depsBuildTarget": [],
        "depsHostHost": [],
        "buildInputs": [],
        "depsTargetTarget": [],
        "runtime": []
      },
      "addressing": "input",
      "outputs": ["out", "dev"],
      "env": {"SOURCE_DATE_EPOCH": "1700000000"}
    }
  ],
  "edges": [["<id>", "<id>"]],
  "order": ["<id>"],
  "reuse": ["/zignos/store/<hash>-glibc-2.x"],
  "register": "metadata"
}
```

`addressing` is `fixed`, `input` or `content`; the default is `input`.
`register: metadata` means that the Output Hash, Reference Set, Derivation ID and
attestation are recorded in metadata when the artifact is registered.

### Cross Compilation

Carry Build / Host / Target in the plan and select with
`zpkg build --target aarch64-linux`, using QEMU user-mode / binfmt or native
builders as appropriate. Dependencies use the nine kinds from the dependency
section; `depsBuildTarget` is reserved for toolchains.

GC, `/etc`, `/var` and build attestations are covered in their own sections above.

## P0 design issues (design review)

Before feasibility, the consistency of the features when connected must be settled.

| # | Issue | Status |
|---|---|---|
| P0-1 | Derivation ID vs store path cycle and dependency model | Resolved (four hashes and three addressing modes; input is the default) |
| P0-2 | Underspecified Build / Host / Target | Resolved (nine kinds; cross design adopted) |
| P0-3 | Purity of builds vs custom scripts | Resolved (three levels) |
| P0-4 | Concrete bootstrap dependencies | Resolved (bootstrap DAG and two tracks) |
| P0-5 | Atomic system generation switching | Resolved (switching sequence) |

### P1 design issues

| # | Issue | Status |
|---|---|---|
| P1-1 | Output splitting alone does not complete the package layout | Resolved (output definitions) |
| P1-2 | No handling of ABI and build options | Resolved (ABI profile) |
| P1-3 | Compatibility with USE flags undefined | Resolved (package variants) |
| P1-4 | No handling of cyclic dependencies | Resolved (classification and bootstrap outputs) |
| P1-5 | Current Shell recipe contract conflicts with the new recipe format | Resolved (three recipe types in parallel) |
| P1-6 | The current sandbox cannot be inherited as-is | Resolved (Build Root and differences) |
| P1-7 | Do not overestimate the current reproducibility check | Resolved (three levels and comparison targets) |
| P1-8 | Handling of /etc is insufficient | Resolved (three kinds, /etc/static, mutable users) |
| P1-9 | No handling of /var and persistent data | Resolved (layout and rollback policy) |
| P1-10 | Relationship between dynamic linking and store paths is unclear | Resolved (ELF/RUNPATH validation and dlopen handling) |
| P1-11 | Store garbage collection is not safe enough | Resolved (GC roots and mark-and-sweep) |
| P1-12 | Information model for package signatures and build attestations is insufficient | Resolved (per-target model and signature format) |
| P1-13 | OpenRC and Finit cannot necessarily share one abstraction | Resolved (Finit adopted, OpenRC not adopted) |

### Issues added by the prior-art study

| # | Issue | Status |
|---|---|---|
| P1-14 | Store addressing and self-references | Resolved (fixed / input / content) |
| P1-15 | Dependency model insufficient for cross-compilation | Resolved (nine kinds) |
| P1-16 | No daemon or build users to protect the store | Resolved (daemon + build users) |
| P1-17 | No specification for live switching and service diffs | Resolved (switch / boot / test / dry-activate) |
| P1-18 | No channel pinning or provenance | Resolved (channels.lock and introduction) |
| P1-19 | No handling of security updates (grafts) | Resolved (limited adoption) |
| P1-20 | Bootstrap trust model has only one path | Resolved (two tracks) |
| P1-21 | Mutability of users/groups and stable IDs | Resolved (mutable users and ID maps) |
| P1-22 | Cache archive format and signature details | Resolved (zignos-archive and Ed25519) |

## What we learned from prior art

Z-Anchor studies prior functional package-management implementations and selects
proven parts rather than copying them. Without naming the implementations, the
lessons are:

- **Store addressing**: input-addressing is the default for normal builds, with
  the Output Hash recorded for verification. Content-addressing is optional
  because of self-reference restrictions
- **Nine dependency kinds**: classify dependencies by where they execute and what
  they emit, so cross-compilation and toolchains are handled correctly
- **Recipe language is a Nix-inspired DSL**: borrow attribute sets, functions and
  `let`, but exclude fixpoints and evaluation-time IO
- **Daemon and build users**: separate store ownership from builds so a build
  cannot damage the store
- **`/etc/static` and mutable users**: symlink declarative files, merge user
  accounts with existing ones, and keep UIDs/GIDs stable
- **Activation and service diffs**: provide switch / boot / test / dry-activate and
  reload or restart only changed services
- **Service extensions**: a service type contributes configuration to another
  service type; no global fixpoint merge
- **Finit as init**: a small PID 1 + supervisor, condition-based ordering,
  cgroup v2 and `initctl` JSON status
- **Channel lock and provenance**: pin recipe-set commits and hashes, and keep them
  with the system
- **Signed archives**: deterministic archives and Ed25519 signatures for caches
- **Limited grafts**: only for security updates; replace references without
  rebuilding dependents, with `--no-grafts` for pure verification
- **Two-track bootstrap**: start from trusted seeds and aim for a full-source
  bootstrap
- **Independent build verification**: a `challenge` command comparing multiple
  environments and caches

The following are deliberately not adopted:

- Global fixpoint module merging (infinite recursion, evaluation cost, complex
  error messages)
- Content-addressing as the default (weak with non-textual self-references)
- Grafts as a routine mechanism (they weaken purity and reproducibility)
- `/etc` overlay as the default (heavy kernel and user-management requirements)
- Implicit sandbox fallback (fail when isolation is unavailable)

## Roadmap

| Stage | Content |
|---|---|
| M0 | Settle the component split, recipe format, CLI, addressing and nine dependency kinds |
| M1 | Proof of concept for store + hashing + sandbox; daemon + build users; identical Output Hash across rebuilds |
| M2 | Extract the solver from the existing SAT |
| M3 | Migrate representative recipes (20) to declarative YAML |
| M4 | Bootstrap glibc / gcc / binutils into the store; verify no seed references |
| M5 | A minimal bootable system with kernel + Finit + eudev, generation switch and rollback |
| M6 | Declarative system and generated `/etc`; `/etc/static` and mutable users |
| M7 | Qt / KF6 / Plasma in the store, and a Live ISO built from a generation |
| M8 | Migrate all recipes, cache, GC, signing, attestations, grafts, `challenge`, profiles and system tests |

M5 is where a "working purely functional ZIGNOS" becomes visible. The whole
effort is on the order of one to two years for one person working part-time.

## Open questions

- The **configuration language** (including whether to reuse the recipe DSL syntax)
- The exact recipe DSL grammar (semicolons, list separators, `rec` / `with`)
- The API boundary between the solver and ZPKG
- How much custom builds must cover packages that standard build systems cannot express
- The format and verification of third-party build attestations
- Remote builders and details of the cache trust model
- The operational policy for which packages may use grafts

## Positioning

```
ZIGNOS
Functional Source-Based Linux
Engineered for Performance. Designed for Independence.

Core Technologies
- ZPKG          — Functional Package Manager
- ZIGNOS MENU   — Declarative Package Repository
- ZIGNOS BUILD  — Isolated Build Engine
- ZIGNOS SOLVER — Dependency Resolution Engine
- ZIGNOS STORE  — Immutable Package Storage
- ZIGNOS SYSTEM — Declarative System Configuration

Core Principles
- Pure Functional Package Evaluation
- Source-First Package Building
- Reproducible Builds
- Immutable Package Storage
- Declarative System Management
- Atomic System Generations
```

## Relation to the current system

The migration is not a single switch-over. The current zpkg, recipes, sandbox
and SAT resolver are reused as foundations, and the new mechanism is developed
in parallel under separate commands and trees. The 2026.12.06 release remains
usable until the migration completes.

Related: [Build sandbox](/en/docs/build-sandbox/) ·
[Reproducible builds](/en/docs/reproducibility/) ·
[zpkg design](/en/docs/design-pkg/) ·
[Roadmap](/en/docs/roadmap/)
