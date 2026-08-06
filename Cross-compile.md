# Cross Compilation Phase 1 Design

## Summary

LLAR should support cross-building C-family libraries for a small built-in
target set by composing three independent inputs:

- an already prepared LLVM Toolchain for the build host;
- target information derived from the selected matrix;
- an ordinary formula whose output is a target sysroot.

Phase 1 does not download or manage compiler tools. It resolves the target
sysroot as a normal formula dependency, prepares target-specific CMake,
Autotools, compiler, linker, and pkg-config settings, and applies those
settings through the existing command broker. Formula configuration always
takes precedence over LLAR defaults.

This proposal replaces the earlier managed-toolchain experiment. Tool
dependency management is a separate Phase 2 proposal.

## Motivation

The design is grounded in three workflows:

1. Build Linux arm64 libraries on Linux amd64 using Clang and a glibc sysroot
   selected for Linux arm64.
2. Build macOS arm64 libraries on Linux arm64 using Clang, `ld64.lld`, and a
   macOS SDK sysroot, then run the relocated artifacts on macOS arm64.
3. Build libraries for ESP32 and ESP32-C3 without requiring ESP-IDF by using
   the Espressif-capable LLVM targets and a newlib sysroot.

The Linux and macOS workflows have been validated with real dynamic-library
builds. The resulting ELF and Mach-O files did not retain build-workspace or
sysroot paths, and the target loaders resolved their runtime libraries after
the artifacts were moved.

The common need is: given a target OS and architecture, LLAR must select the
target development environment and project it into each supported build
system without treating the sysroot and compiler distribution as one package.

## Definitions

**Build platform** is the OS and architecture on which LLAR and build tools
run.

**Target platform** is the selected `os` and `arch` in `formula.Matrix`.
An empty `os` denotes a bare-metal target.

**Cross build** means the target platform does not equal the build platform.
Phase 1 performs no automatic cross configuration when they are equal.

**Sysroot formula** is an ordinary formula whose output contains the target
headers, link-time libraries, startup objects when applicable, and other
target development files. It is not a special formula class.

**Build inputs** are module versions that affect an artifact. They include
ordinary target dependencies and the active sysroot formula. Phase 2 can add
tool dependencies to the same set.

## Goals

- Support the six built-in target combinations defined by this proposal.
- Keep sysroot selection independent from compiler distribution management.
- Reuse ordinary formula loading, MVS, build results, and artifact handling.
- Inject complete cross information for CMake, Autotools, direct compiler
  commands, link commands issued through compiler drivers, and pkg-config.
- Prevent target builds from finding host headers and libraries accidentally.
- Let formulas override every LLAR-provided default.
- Preserve multiple artifact variants built from different build inputs
  without adding sysroot-specific fields to the logical cache key.

## Out of Scope

- Downloading, installing, updating, or selecting versions of LLVM tools.
- Modeling build tools as host dependencies. This belongs to Phase 2.
- Automating how prebuilt sysroot archives are produced or uploaded.
- Packaging a target libc for deployment with ordinary library artifacts.
- ESP-IDF integration, board support packages, bootloaders, flash layouts,
  board linker scripts, and final firmware images.
- Emulation or automatic execution of target binaries during `onTest`.
- Automatic sysroot or target injection for unsupported target combinations.
- Detecting that a formula ignored an unsupported matrix. A future matrix
  tracker may turn an unhandled target into an error.
- Bare-metal `amd64` and `arm64` policies.
- Choosing among multiple libc implementations through a matrix dimension.

## Target Selection

### Structured Matrix Input

Target selection uses the existing structured matrix. LLAR must read `os` and
`arch` from `Matrix.Require`; it must not recover them by splitting
`Matrix.Combinations()[0]`.

The selected matrix is already injected into each formula before `filter` and
`onRequire`. Formulas continue to read it through:

```go
target.require["os"]
target.require["arch"]
```

The encoded matrix string remains useful for display and logical artifact
lookup, but it is not a source of target semantics.

### Built-In Target Set

Phase 1 recognizes exactly these target combinations:

| Matrix | Target family | Default sysroot formula | Compiler target |
|---|---|---|---|
| `amd64-linux` | Linux | fixed glibc formula version | `x86_64-linux-gnu` |
| `arm64-linux` | Linux | fixed glibc formula version | `aarch64-linux-gnu` |
| `amd64-darwin` | macOS | fixed macOS SDK formula version | policy-defined Apple x86_64 target |
| `arm64-darwin` | macOS | fixed macOS SDK formula version | policy-defined Apple arm64 target |
| `esp32` | bare metal | fixed `goplus/newlib` version | `xtensa-esp-elf`, `-mcpu=esp32` |
| `esp32c3` | bare metal | fixed embedded libc formula version, to be selected | `riscv32-esp-unknown-elf` plus ESP32-C3 ISA and ABI flags |

The table is a list, not a Cartesian product. For example, `esp32-linux` and
`esp32-darwin` are not built-in targets.

Default formula versions are fixed policy values. LLAR must never resolve a
default sysroot by requesting `latest`.

### Native Builds

If build OS/arch equals target OS/arch, LLAR performs no automatic action:

- no hidden default sysroot dependency;
- no compiler or linker rewrite;
- no CMake or Autotools cross settings;
- no pkg-config sysroot isolation.

This is deliberate. Phase 1 does not use an older glibc or SDK to change the
compatibility baseline of a native build.

### Unsupported Targets

For every other `os`/`arch` combination, LLAR passes the selected matrix to the
formula and does nothing else. It does not reject the matrix merely because it
has no built-in policy.

For example, an empty OS with `arch=amd64` is visible to the formula but does
not receive a bare-metal amd64 target triple or default libc.

If the formula defines `filter`, its existing filter behavior remains in
effect. If it does not handle the matrix, Phase 1 does not attempt to infer
that omission. Matrix-use tracking and the future unhandled-target error are
separate work.

## Default Sysroot Formulas

### Ordinary Formula Contract

A default sysroot is an ordinary module selected by `crosscompile.Sysroot`:

```go
func Sysroot(targetOS, targetArch string) (module.Version, bool)
```

The returned `module.Version` is the exact ordinary formula selected by the
built-in target policy. The boolean is false only when that OS/architecture
pair has no built-in sysroot policy. `Sysroot` performs no module loading,
network access, artifact lookup, or build work.

The command composition layer extracts `os` and `arch` from the structured
matrix and compares them with the build platform. Native builds skip
`Sysroot`. Cross builds call it before ordinary module resolution, add the
returned version as a normal requirement, and retain that exact value for
later result lookup and artifact build-input recording. The module loader does
not import `crosscompile` or know that the requirement is a sysroot.

It uses the same target matrix as the requested build, so its `filter`, source
selection, and output can distinguish architectures.

The formula installs a development sysroot below its output directory and
publishes C/C++ metadata containing a parseable sysroot flag. For example:

```go
onBuild ctx => {
    sysrootDir := ctx.outputDir()
    // Install or extract the target development files into sysrootDir.
    ctx.setMetadata "--sysroot=" + sysrootDir
}
```

The sysroot may be a nested directory if its metadata points to that nested
directory. Consumers use the parsed path rather than assuming that the module
output root is itself the sysroot.

The existing `metadata/cc` parser owns interpretation of raw C/C++ metadata.
It returns the sysroot directory as structured data. Target projection then
chooses `--sysroot`, `-isysroot`, `CMAKE_SYSROOT`, or
`CMAKE_OSX_SYSROOT` as appropriate.

### Platform Meaning

For Linux, the default sysroot provides glibc headers, startup objects,
link-time libraries, the dynamic-loader ABI, and target library search roots.
It is used only while building. Ordinary library artifacts do not bundle
glibc.

For Darwin, the default sysroot is a macOS SDK. It provides headers,
frameworks, and `.tbd` link stubs. The produced Mach-O records canonical
system install names and is loaded by the target macOS runtime. LLAR does not
bundle `libSystem` or dyld.

For ESP32, the default sysroot is newlib from the
`github.com/goplus/newlib` source repository. It provides the target C library
and development files. The initial ESP32-C3 default remains an open policy
choice between a compatible newlib build and picolibc. Boot code and
board-specific final-link inputs remain application responsibilities.

Picolibc is a viable Xtensa and RISC-V alternative, but Phase 1 defines only
one default sysroot per built-in target and does not add a libc selection
mechanism.

### Resolution And Build Order

The default sysroot requirement participates in module resolution so its
version is visible as an ordinary module version.

After resolution, the selected sysroot is a platform prerequisite. LLAR must
build or restore it before every ordinary target module that consumes it. It
is not sufficient to append the sysroot only to the root module's dependency
list and rely on incidental DFS order.

The sysroot formula itself does not consume its own output. LLVM target
settings may be active while building a sysroot from source, but the default
sysroot becomes active only after that formula has produced or restored its
build result.

Every downstream artifact built with the sysroot records that sysroot module
version in its build inputs, even if the sysroot is not a source-level
dependency declared by that downstream formula.

## Phase 1 Toolchain Contract

Phase 1 receives an already prepared LLVM Toolchain. It does not acquire one.
Toolchains are concrete objects, such as `llvm.Toolchain`, `gcc.Toolchain`, or
`rust.Toolchain`; consumers define only the interface they need. The C-family
cross-compilation consumer requires:

```go
type Toolchain interface {
    CC() string
    CXX() string
    Archiver() string
    Ranlib() string
    NM() string
    Strip() string
}
```

For the Phase 1 LLVM policy, those methods identify prepared host executables
equivalent to:

```text
clang
clang++
llvm-ar
llvm-ranlib
llvm-nm
llvm-strip
lld target drivers, including ld64.lld for Darwin
```

Linux and Darwin targets use LLVM target support available in an ordinary
cross-capable LLVM distribution. Darwin linking selects LLD with
`-fuse-ld=lld`, causing Clang to use the Mach-O `ld64.lld` driver.

Classic ESP32 requires an LLVM build with Espressif Xtensa support. A generic
LLVM installation that does not register Xtensa does not satisfy the Phase 1
tool contract for `esp32`. ESP32-C3 requires the appropriate RISC-V target and
ESP ABI support.

For a built-in cross target, missing tools or missing target support is an
error. For an unsupported target, LLAR performs no LLVM validation because the
formula owns the build configuration.

The Toolchain does not return middleware, select a sysroot, or decide target
flags. Phase 2 will manage tool versions and dependencies while preserving the
target and sysroot projection defined here.

## Cross Information Injection

### Core Rule

For a built-in cross target, LLAR constructs one target configuration from:

```text
target OS and arch
+ target triple and CPU/ABI flags
+ resolved sysroot metadata
+ prepared LLVM Toolchain facts
```

After the selected sysroot has been built or restored, build prepares one
rewriter:

```go
func New(
    target formula.Matrix,
    toolchain Toolchain,
    sysrootMetadata string,
) (*CrossCompile, error)
```

`New` parses the selected formula's raw C/C++ metadata, derives target facts,
and performs fallible preparation before command execution. Build supplies the
metadata from the exact `module.Version` returned by `Sysroot`; it does not
search for a hard-coded `glibc` module or install process-global sysroot
metadata.

The prepared value rewrites commands through one neutral contract:

```go
type Command struct {
    Name string
    Args []string
    Env  []string
    Dir  string
}

type Patch struct {
    Name       string
    PrependArg []string
    AppendArg  []string
    SetEnv     map[string]string
    PrependEnv map[string][]string
}

func (c *CrossCompile) Use(cmd Command) Patch
```

`Use` does not execute the command or return an error. Build adapts the Patch
to scoped `execbroker` middleware for the current formula build. Formula
commands, gsh commands, and build-system helpers therefore see the same target
environment without process-global cross-compilation state.

`crosscompile` does not execute commands, download or prepare tools, resolve
module graphs, build sysroots, or understand artifact storage.

### Formula Precedence

Formula configuration wins field by field. LLAR supplies defaults only when a
formula has not supplied the corresponding setting.

The following are explicit formula configuration:

- a `CMAKE_TOOLCHAIN_FILE` supplied through `CMake.Toolchain` or configure
  arguments;
- explicit compiler, binutils, target, sysroot, `--host`, or `--build`
  settings in command arguments or environments;
- custom compiler paths or target-prefixed command names.

An explicit CMake toolchain file disables LLAR's generated CMake toolchain
file for that configure command. LLAR must not merge half of its compiler
policy into an arbitrary toolchain file.

The default sysroot module may already have been resolved before formula build
hooks reveal custom command configuration. Phase 1 guarantees precedence of
the emitted command settings; it does not define a generic mechanism for
removing an unused default sysroot requirement.

### CMake

Unless the formula supplies a toolchain file, LLAR adds a generated toolchain
file to CMake configure commands. The file is specific to the active build and
does not live inside a managed LLVM installation.

Common settings include:

```cmake
set(CMAKE_C_COMPILER clang)
set(CMAKE_CXX_COMPILER clang++)
set(CMAKE_AR llvm-ar)
set(CMAKE_RANLIB llvm-ranlib)
set(CMAKE_NM llvm-nm)
set(CMAKE_STRIP llvm-strip)
set(CMAKE_C_COMPILER_TARGET <target-triple>)
set(CMAKE_CXX_COMPILER_TARGET <target-triple>)
```

Linux adds:

```cmake
set(CMAKE_SYSTEM_NAME Linux)
set(CMAKE_SYSTEM_PROCESSOR <x86_64-or-aarch64>)
set(CMAKE_SYSROOT <sysroot>)
```

Darwin adds:

```cmake
set(CMAKE_SYSTEM_NAME Darwin)
set(CMAKE_OSX_ARCHITECTURES <x86_64-or-arm64>)
set(CMAKE_OSX_SYSROOT <sysroot>)
set(CMAKE_OSX_DEPLOYMENT_TARGET <policy-version>)
```

Darwin compiler-driver link flags select LLD. They apply to executable,
shared-library, and module-library links.

ESP32 and ESP32-C3 add:

```cmake
set(CMAKE_SYSTEM_NAME Generic)
set(CMAKE_SYSTEM_PROCESSOR <xtensa-or-riscv32>)
set(CMAKE_SYSROOT <sysroot>)
set(CMAKE_TRY_COMPILE_TARGET_TYPE STATIC_LIBRARY)
```

The static-library try-compile mode prevents CMake compiler checks from
requiring startup code, a board linker script, or a bootloader.

Cross CMake discovery must not fall back to host development roots. The
generated configuration sets find-root behavior so that programs are found on
the build host while libraries, headers, and packages are found only in the
target sysroot and target dependency prefixes.

No cross-compilation API is added to `x/cmake`; its existing commands pass
through the same scoped `execbroker` path.

### Autotools

For Autotools configure commands, LLAR supplies:

```text
CC=clang
CXX=clang++
AR=llvm-ar
RANLIB=llvm-ranlib
NM=llvm-nm
STRIP=llvm-strip
--host=<target canonical tuple>
--build=<build canonical tuple>
```

The target triple, CPU/ABI settings, and sysroot are added to the appropriate
compiler, preprocessor, and linker flags. An explicit formula value is not
duplicated or replaced.

The build tuple should come from a canonical host detector such as the
project's `config.guess`, not from concatenating Go OS and architecture names.

No cross-compilation API is added to `x/autotools`; its existing commands pass
through the same scoped `execbroker` path.

### pkg-config

Cross builds must isolate pkg-config from host defaults:

```text
PKG_CONFIG_SYSROOT_DIR=<sysroot>
PKG_CONFIG_LIBDIR=<target sysroot and target dependency pkg-config dirs>
```

`PKG_CONFIG_LIBDIR` excludes host default directories. If there are no target
pkg-config directories, the projection must still prevent fallback to the
host database; the implementation must verify the required representation for
each supported pkg-config implementation.

### Direct Compiler Commands

The command broker recognizes generic compiler and LLVM binutils command names
used directly by formulas. It rewrites only generic names covered by the
default policy and leaves absolute paths and target-prefixed custom commands
unchanged.

Compiler-driver commands receive:

```text
--target=<target-triple>
<target CPU/ABI flags>
<target-specific sysroot flag>
<target linker selection when required>
```

Darwin projects receive `-isysroot` and LLD selection. Linux and bare-metal
projects receive the compiler's `--sysroot` form. Direct invocation of a raw
platform linker is not required by Phase 1; compiler drivers own final linker
selection.

## Artifact Build Inputs

### Logical Key

The logical artifact lookup key remains:

```text
module + version + matrix
```

Sysroot versions are not appended to this public key.

### Variant Record

An artifact variant records a canonical, sorted build-input set. A serialized
record is conceptually:

```json
{
  "source": {"type": "...", "url": "..."},
  "type": "tar.gz",
  "checksum": "...",
  "build_inputs": [
    "goplus/glibc@2.17",
    "madler/zlib@v1.3.1"
  ]
}
```

The artifact module stores module-version facts. It does not classify an input
as a sysroot, tool, or ordinary library.

The build layer computes the expected inputs. The cache layer requests the
artifact variant whose recorded input set exactly matches. Input ordering does
not affect equality.

The comparison occurs before downloading a remote payload when the backend can
read the lightweight artifact record independently.

### Multiple Variants

One logical key may have multiple artifact variants. For example, the same
module, version, and matrix may have been built once with glibc 2.17 and once
with glibc 2.28.

Backends may use a digest of the canonical build-input set as an internal
variant identifier, but that digest is an artifact implementation detail, not
a new user-visible matrix or cache-key dimension.

If no candidate has matching build inputs, the result is a cache miss. A
mismatch is not a corrupted-artifact error.

Existing artifacts that do not record build inputs cannot prove compatibility
with a non-empty expected input set and therefore do not match such a request.

Tool identities are not synthesized from `clang --version` in Phase 1. When
tools become module dependencies in Phase 2, their selected module versions
join the same build-input set.

## Module Boundaries

### Relationship

```text
cmd/llar/internal
        |
        | crosscompile.Sysroot(targetOS, targetArch)
        |   -> (module.Version, bool)
        v
internal/modules
        |
        | ordinary resolution, including the selected version
        v
internal/build
        |
        | build/restore the exact sysroot result
        | prepare a concrete Toolchain
        | crosscompile.New(target, toolchain, result.Metadata())
        v
internal/build/crosscompile
        |
        | Use(Command) -> Patch
        v
internal/execbroker
```

The modules exchange only the minimum data required at each boundary:

- `cmd/llar/internal` passes an ordinary `module.Version` into module loading;
- module loading returns ordinary resolved modules and versions;
- build passes one Toolchain interface and one raw metadata string to
  `crosscompile.New`;
- `crosscompile.Use` returns a Patch containing only command changes.

### Command Composition

`cmd/llar/internal` is the composition root. It owns the order in which target
policy and ordinary module loading are combined. It extracts the target OS and
architecture, skips automatic policy for a native build, calls `Sysroot` for a
cross build, adds the returned version to the ordinary requirements, and
passes the exact selected version into build orchestration.

It does not own the built-in target table, parse sysroot metadata, prepare
tools, or rewrite commands.

### CrossCompile

`internal/build/crosscompile` owns:

- the built-in target and sysroot selection table;
- target triples, CPU/ABI flags, and build-system projection facts;
- parsing selected sysroot metadata during `New`;
- generated CMake toolchain content;
- CMake, Autotools, direct compiler, binutils, linker-driver, and pkg-config
  command patches returned by `Use`.

It does not load or build modules, prepare or download Toolchains, execute
commands, install middleware, or access artifacts.

### Module Loading

`internal/modules` receives the structured matrix and ordinary requirements.
It injects the matrix into formulas and resolves the selected sysroot through
the same MVS path as another module.

It does not import `crosscompile`, select a libc, inspect metadata, or treat the
selected version as a special module class.

### Build

The build layer owns:

- building or restoring the selected sysroot before its consumers;
- locating the result by the exact `module.Version` selected by `Sysroot`;
- preparing the concrete Toolchain used for this build;
- passing only that result's raw metadata to `crosscompile.New`;
- adapting `Use(Command) Patch` to scoped `execbroker` middleware and restoring
  it at the formula build boundary;
- computing artifact build inputs;
- passing target dependency roots to CMake, Autotools, and pkg-config.

Build does not select a sysroot Formula, contain target/libc mapping tables, or
make Toolchain objects own command rewriting.

### Toolchain Providers

Concrete Toolchains own tool preparation and, in Phase 2, tool dependency and
version facts. They may satisfy different consumer-defined interfaces for
different languages.

They do not import `crosscompile`, select target sysroots, return middleware,
or decide CMake and Autotools projection.

### Build-System Helpers

`x/cmake` and `x/autotools` continue to own their ordinary configure, build,
install, and dependency-use workflows. They issue commands through
`execbroker` and receive automatic cross settings there.

They do not select default sysroot formulas or tools and gain no new
cross-compilation API.

### Artifact And Cache

The artifact module persists source, checksum, type, and generic build-input
facts. The cache module matches expected build inputs. Neither module imports
target policy or recognizes libc names.

## Error Handling

| Condition | Behavior |
|---|---|
| Build platform equals target | Build normally with no automatic injection |
| Target is not in the built-in table | Pass matrix to formula and do not inject |
| Built-in cross target has no configured default sysroot | Fail before building ordinary target modules |
| Default sysroot cannot be resolved or built | Return the ordinary module resolution/build error with target context |
| Sysroot metadata is missing or malformed | Fail before building a consumer |
| Required Toolchain command is missing | Fail with the command and target named |
| LLVM lacks required target support | Fail with the Toolchain and target context |
| Formula supplies explicit cross configuration | Preserve formula configuration |
| Artifact build inputs differ | Treat as cache miss |
| Artifact checksum differs | Treat as artifact corruption and fail |

## Compatibility

The design is additive for native and unsupported targets:

- native builds retain their existing host-tool behavior;
- unsupported matrices continue into formula evaluation;
- formulas without cross-specific code remain unchanged for native builds;
- existing explicit CMake toolchain files retain control.

The previous experimental behavior that downloaded a managed LLVM toolchain is
not part of Phase 1 and is intentionally removed from the design.

Artifacts without build-input records remain usable only when the expected
build-input set is empty. This avoids silently reusing artifacts whose target
environment cannot be verified.

## Alternatives Considered

### Bundle Tools And Sysroot

Bundling LLVM and a target sysroot into one toolchain package simplifies one
known target but prevents independent libc/SDK updates and tool selection. It
also does not model GCC and LLVM consistently. Phase 1 keeps them independent;
Phase 2 will model tools as host dependencies.

### Special libc Formula Class

A `_libc.gox` class or global libc index would make LLAR discover providers,
but Phase 1 needs only one default provider per built-in target. An ordinary
formula plus a small internal mapping is sufficient.

### libc Matrix Dimension

Adding libc to the target matrix would expose a selection dimension that most
builds do not need and would require formulas to filter a larger product. Phase
1 keeps OS/arch as the target and uses one policy default.

### Always Use The Managed Sysroot

Using the default sysroot even when build and target platforms match could
enforce an older compatibility baseline. This proposal explicitly does not do
that; native builds remain native.

### Put Sysroot Version In The Logical Cache Key

Appending sysroot versions to cache paths prevents incorrect hits but gives
one special dependency a separate identity mechanism. Recording generic build
inputs in artifact variants also covers ordinary dependencies and future tool
dependencies.

## Testing Strategy

| Case | Required verification |
|---|---|
| Native Linux and Darwin | No default sysroot dependency and no command rewrite |
| Built-in matrix parsing | Read `os` and `arch` from structured `Matrix.Require` |
| Unsupported matrix | Formula sees selected values; LLAR does not inject or reject |
| Linux amd64/arm64 | Correct triple, glibc metadata, CMake, Autotools, compiler, and pkg-config settings |
| Darwin amd64/arm64 | Correct Apple target, SDK projection, deployment target, and `ld64.lld` selection |
| ESP32 | Xtensa target, `-mcpu=esp32`, Generic CMake mode, and newlib sysroot |
| ESP32-C3 | RISC-V target, ISA/ABI flags, Generic CMake mode, and the selected embedded libc sysroot |
| Formula CMake toolchain | Generated LLAR toolchain is not added |
| Explicit formula cross settings | Explicit command arguments and environment values take precedence |
| Host-path isolation | CMake and pkg-config cannot resolve a host-only test library |
| Sysroot build ordering | No ordinary target module runs before its active sysroot is available |
| Artifact input match | Matching input set restores the artifact |
| Artifact input mismatch | Different sysroot version produces a miss, not a restore |
| Multiple artifact variants | Two input sets remain independently retrievable |
| Linux real build | Cross-built ELF links and runs on the target ABI without workspace paths |
| Darwin real build | Cross-built Mach-O validates, relocates, and runs on target macOS |
| ESP real build | C library compiles and archives without requiring a bootloader link |

## Open Questions

The architecture does not depend on these policy values, but implementation
must not guess them:

1. What are the exact module paths and initial fixed versions for glibc, the
   macOS SDK, and newlib?
2. Should both ESP32 and ESP32-C3 initially use `goplus/newlib`, with picolibc
   left only as a later alternative?
3. What fixed macOS deployment targets should be paired with the initial SDK?
   The inspected macOS 14.5 SDK supports x86_64 back to 10.13; arm64 requires
   macOS 11.0 or later.
4. Does Phase 1 guarantee C++ standard-library availability, or only C plus
   C++ when the selected sysroot/tool installation already supplies a target
   C++ runtime? libc alone is not a complete Linux C++ development sysroot.
5. Where does `New` place generated CMake toolchain content, and which build
   scope owns its cleanup?
6. Does a later raw-linker use case require another Toolchain consumer method,
   or is compiler-driver linking sufficient for the supported Phase 1 targets?

## Summary Of Changes

| Area | Change |
|---|---|
| Matrix | Use structured `os`/`arch`; do not parse encoded matrix strings |
| Target policy | Add six built-in combinations and pass through all others |
| Formula resolution | Add one fixed ordinary sysroot formula for built-in cross targets |
| Build ordering | Prepare the selected sysroot before all consumers |
| Tools | Consume an already prepared LLVM Toolchain through a narrow interface |
| CMake | Generate target-specific Linux, Darwin, or Generic configuration |
| Autotools | Inject canonical host/build tuples, tools, target flags, and sysroot |
| pkg-config | Restrict lookup to target roots |
| Formula API | Add no cross-specific helper API; explicit command configuration wins |
| Modules | Compose `Sysroot`, ordinary resolution, build orchestration, Toolchain, and `Use` through narrow boundaries |
| Command execution | Apply target settings through scoped `execbroker` middleware |
| Artifact | Record generic build inputs and support multiple variants per logical key |
| Future work | Manage tool dependencies and detect unhandled matrices separately |
