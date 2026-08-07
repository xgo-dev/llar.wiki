# Cross Compilation Proposal

## Summary

LLAR cross compilation composes three independent inputs:

- target information from the selected matrix;
- a prepared compiler toolchain available on the build host;
- an ordinary formula whose output is a target sysroot.

The command composition layer selects built-in target policy and performs
ordinary module resolution. Build restores or builds the selected sysroot,
prepares cross-command rewriting from its metadata and the prepared toolchain,
and applies that rewriting through `execbroker`.

This proposal defines those responsibilities and their boundaries. It does not
make the currently implemented target set the permanent scope of cross
compilation. Additional policies, including Darwin, can use the same design
without moving target knowledge into modules, artifacts, or toolchains.

## Design Rules

1. A sysroot is an ordinary formula, not a special formula class.
2. The module loader remains generic and resolves caller requirements with
   normal MVS.
3. A toolchain contains prepared tool facts only. It does not select a target
   or sysroot.
4. `cmd/llar` is the composition root. It selects default policy and prepares
   the concrete toolchain.
5. Build owns build order and scoped command middleware.
6. `crosscompile` owns target projection and command rewriting, not execution
   or module loading.
7. Cross compilation does not change the artifact API or logical cache key.

## Target Matrix

### Target Selection

Target OS and architecture use the existing `formula.Matrix.Require`
convention:

```go
target.require["os"]
target.require["arch"]
```

The command layer reads the structured matrix when it selects default policy.
Build continues to receive the existing encoded matrix through
`build.Options.MatrixStr`; this proposal does not add another structured
matrix field to `build.Options`.

A target equal to the build host is a native build and receives no automatic
cross policy. A target without a built-in policy is passed to the formula
unchanged.

Built-in target mappings are policy data owned by `crosscompile`. The set can
grow independently. This proposal does not guess unresolved policy values
such as a Darwin SDK formula, SDK version, or deployment target.

### The `libc` Key Convention

`libc` is a reserved `Matrix.Require` key, following the `os` and `arch`
convention:

```go
target.require["libc"]
```

The built-in default-selection layer checks only whether the key exists. It
does not normalize, parse, validate, or assign global meaning to its value.

The rule is:

| Condition | Built-in libc behavior |
|---|---|
| Native target | Do not inject a default libc |
| Target without a built-in libc policy | Do not inject a default libc |
| Cross target with a `libc` key | Do not inject a default libc |
| Cross target without a `libc` key and with built-in policy | Inject the fixed default libc requirement |

A formula implementing custom libc behavior must read the `libc` key. Future
matrix-use tracking may enforce that convention. Cross compilation does not
interpret the custom value or discover a provider from it.

The key is a target requirement, not a package option. Command and service
request parsing classify it with `os` and `arch`, not as an arbitrary
`Matrix.Options` entry.

## Sysroot Formulas

### Policy Lookup

The default sysroot lookup is a policy function:

```go
func Sysroot(targetOS, targetArch string) (module.Version, bool)
```

It returns the fixed formula selected by a built-in target policy. It performs
no module loading, network access, artifact lookup, build work, metadata
parsing, or tool preparation. A default policy never requests `latest`.

For an applicable cross target without a `libc` key, `cmd/llar` obtains the
default before `modules.Load` and adds it as an ordinary caller requirement.
The default can therefore participate in normal version resolution without
making `internal/modules` aware of libc or sysroots.

If the requested root is the selected sysroot formula itself, LLAR does not
add a self-requirement.

When a `libc` key exists, the command layer does not add the built-in default.
The formula owns its custom behavior; this proposal adds no interpretation or
fallback for that behavior.

### Formula Output

A sysroot formula installs target development files below its output directory
and publishes C/C++ metadata containing a parseable sysroot flag. For example:

```go
onBuild ctx => {
    sysrootDir := ctx.outputDir()
    ctx.setMetadata "--sysroot=" + sysrootDir
}
```

The path comes from metadata. Consumers must not assume that the formula
output root is itself the sysroot. `x/metadata/cc` owns parsing raw C/C++
metadata and exposes the sysroot path to the cross-compilation layer.

### Build Order And Visibility

The selected built-in sysroot is a build-only platform prerequisite. Build
must restore or build it before enabling target rewriting for modules that use
it. A local cache hit, remote restore, and source build all return the same
build result contract.

The sysroot is not an ordinary consumer dependency merely because LLAR used it
while building. It must not be exposed through formula `Proj.Deps`, install
dependency output, or client artifact dependency messages.

## Toolchain Contract

### Providers

Toolchain providers live under `internal/build/toolchain`:

```text
internal/build/toolchain/c.Toolchain
internal/build/toolchain/llvm.Toolchain
```

`c.Toolchain` contains prepared C-family command paths.
`llvm.Toolchain` embeds `c.Toolchain`. `llvm.New` resolves the prepared LLVM
commands from the build host's `PATH`.

The command composition layer calls `llvm.New` and passes the result to build.
Build must not create an LLVM toolchain or search `PATH` itself.

The cross-compilation consumer defines the narrow interface it needs:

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

The toolchain does not select a target or sysroot, return middleware, or own
CMake, Autotools, linker, or pkg-config policy.

Tool download, installation, update, and version management are separate from
this proposal.

## Cross-Command Rewriting

### Boundary

`internal/build/crosscompile` prepares command changes from:

```text
selected target
+ prepared Toolchain
+ resolved sysroot metadata
```

It owns target triples and target-specific projection facts, generated CMake
toolchain content, and command rewriting. It does not execute commands, install
middleware, load modules, build sysroots, prepare compiler tools, or access
artifacts.

Build owns the lifecycle. Once the sysroot result is available, build creates
one rewriter, adapts it to scoped `execbroker.Middleware`, and closes generated
temporary resources after the build.

`Build` remains the only build entry point. Cross compilation does not add a
`BuildCross` method.

The neutral command contract is:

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
    Env        []string
}

func (c *CrossCompile) Use(cmd Command) Patch
```

`Env` remains `[]string`, matching `execbroker`. No environment map or
field-level environment patch abstraction is introduced.

### Formula Precedence

LLAR supplies defaults only when a formula has not supplied the same setting.
Explicit compiler paths, target flags, sysroot flags, Autotools environment
variables, `--host`, and CMake toolchain arguments are preserved.

An explicit CMake toolchain file disables LLAR's generated toolchain file for
that configure command.

### CMake

For a CMake configure command without an explicit toolchain file, LLAR passes
a generated temporary file through `CMAKE_TOOLCHAIN_FILE`.

The file contains toolchain and target facts such as:

```cmake
set(CMAKE_SYSTEM_NAME <target-system>)
set(CMAKE_SYSTEM_PROCESSOR <target-processor>)
set(CMAKE_SYSROOT <sysroot>)
set(CMAKE_C_COMPILER <compiler>)
set(CMAKE_CXX_COMPILER <compiler>)
set(CMAKE_AR <archiver>)
set(CMAKE_RANLIB <ranlib>)
set(CMAKE_NM <nm>)
set(CMAKE_STRIP <strip>)
set(CMAKE_C_COMPILER_TARGET <target-triple>)
set(CMAKE_CXX_COMPILER_TARGET <target-triple>)
```

Target policies may use the target-specific CMake sysroot field required by
that platform. For example, a Darwin policy can use `CMAKE_OSX_SYSROOT` instead
of assuming Linux `CMAKE_SYSROOT`. Exact Darwin SDK and deployment values are
policy decisions, not toolchain-provider responsibilities.

The generated file also configures find-root modes so target headers,
libraries, and packages do not fall back to host roots while build-host
programs remain discoverable.

Formula dependency roots are not toolchain facts. `CMake.Use` owns dependency
prefixes and reads `CMAKE_FIND_ROOT_PATH` from the current environment when it
constructs the configure command. Cross compilation must not retain a stale
copy of that environment-derived value.

No cross-specific API is added to `x/cmake`.

### Autotools

For a generic `configure` command, LLAR supplies missing tool environment
variables:

```text
CC=<compiler>
CXX=<compiler>
AR=<archiver>
RANLIB=<ranlib>
NM=<nm>
STRIP=<strip>
```

It adds `--host=<target-triple>` when absent and adds target/sysroot flags to
`CFLAGS`, `CXXFLAGS`, `CPPFLAGS`, and `LDFLAGS` without replacing explicit
formula values.

Autotools conventions cannot force a project to honor these variables. The
cross-compilation layer supplies the conventional interface and preserves
explicit formula behavior. It does not add speculative `config.guess` or
`--build` handling.

No cross-specific API is added to `x/autotools`.

### pkg-config

`x/pkgconfig` remains the generic formula-facing pkg-config integration.
`Autotools.Use` uses it because Autotools dependency discovery commonly relies
on pkg-config.

For a cross build, command rewriting supplies missing target isolation:

```text
PKG_CONFIG_SYSROOT_DIR=<sysroot>
PKG_CONFIG_LIBDIR=<target pkg-config directories>
```

Explicit formula environment values remain authoritative. Cross compilation
does not move generic pkg-config ownership into CMake or Autotools.

### Direct Commands

Generic compiler commands receive the prepared compiler path and missing
target/sysroot flags. Generic binutils names covered by the toolchain contract
are rewritten to prepared tool paths.

Absolute paths and target-prefixed custom commands are left unchanged. Target
policies can extend compiler-driver projection without making raw linker
execution a toolchain-provider responsibility.

## Module Boundaries

```text
cmd/llar/internal
        |
        | read Matrix.Require os/arch/libc
        | select and add the built-in default sysroot requirement
        | prepare a concrete Toolchain
        v
internal/modules
        |
        | ordinary formula loading and MVS
        v
internal/build
        |
        | build/restore the selected sysroot first
        | own scoped middleware lifecycle
        v
internal/build/crosscompile
        |
        | Use(Command) -> Patch
        v
internal/execbroker
```

### `cmd/llar`

Owns target detection, the `libc` key-presence rule, default sysroot selection,
caller requirement composition, and concrete toolchain preparation.

### `internal/modules`

Owns generic formula loading and MVS. It receives caller requirements and the
selected matrix but imports no cross-compilation policy and recognizes no libc
or sysroot type.

### `internal/build`

Owns build ordering, cache restore/build behavior, build results, scoped
middleware, and rewriter cleanup. It consumes a prepared toolchain and does
not call a concrete provider such as `llvm.New`.

### `internal/build/crosscompile`

Owns target policy facts and pure command-rewrite preparation. It does not own
toolchain providers, module resolution, build orchestration, or artifacts.

### Build-System Helpers

`x/cmake`, `x/autotools`, and `x/pkgconfig` keep their existing dependency and
command responsibilities. Cross policy reaches their commands through
`execbroker`; the helpers do not select sysroots or compiler distributions.

## Artifacts And Cache

The logical cache and artifact identity remains:

```text
module + version + matrix
```

This proposal adds no artifact build-input field, artifact requirements,
sysroot-specific cache dimension, variant store, or new artifact metadata
schema.

Existing binary dependency metadata in `.llar/metadata.json` remains
unchanged. Ordinary dependencies can come from a source build, local cache, or
remote restore before a consumer runs. A built-in default is fixed by target
policy. Custom libc behavior uses the `libc` matrix key, so its selected matrix
already participates in the existing artifact identity.

The sysroot artifact is needed by the build service to prepare the target
environment. It is not returned to clients as an ordinary install dependency.

## Error Handling

| Condition | Behavior |
|---|---|
| Target equals build host | Build normally with no automatic cross policy |
| Target has no built-in policy | Pass the matrix to the formula unchanged |
| `libc` key exists | Do not inject the built-in libc |
| Default sysroot cannot be resolved or built | Return the ordinary contextual resolution/build error |
| Sysroot metadata is missing or malformed | Fail before building a consumer |
| Prepared tool command is missing | Fail while the command layer prepares the toolchain |
| Formula supplies an explicit setting | Preserve the formula setting |
| Artifact checksum differs | Preserve existing artifact corruption behavior |

## Compatibility

Native and unsupported targets retain existing behavior. Existing explicit
CMake toolchain files and command configuration remain authoritative. Artifact
and cache contracts do not change.

Adding another target policy does not require changes to module loading,
artifact storage, toolchain ownership, or formula APIs.

## Deferred Policy

This proposal intentionally leaves target-specific values out when they have
not been decided. In particular, a Darwin policy still belongs in this design,
but its SDK formula, SDK version, deployment target, linker projection, and
validation rules must be based on an approved policy rather than guessed here.

The same rule applies to any additional target family: adding policy data is
separate from changing the architecture described by this proposal.

## Out Of Scope

- Downloading, installing, updating, or selecting compiler distributions.
- Modeling compiler tools as host module dependencies.
- Interpreting or normalizing custom `libc` values and providers.
- Implementing matrix-use tracking.
- Packaging a target libc or SDK for runtime deployment.
- Adding artifact variants or dependency-sensitive cache keys.

## Testing Strategy

| Case | Required verification |
|---|---|
| Native target | No default sysroot and no command rewrite |
| Target without policy | Formula sees the matrix; no automatic policy is applied |
| Built-in target without `libc` | Fixed default sysroot is selected and resolved |
| Built-in target with `libc` | Default sysroot is not injected; value is not interpreted |
| Sysroot cache hit | Metadata prepares rewriting without rebuilding the sysroot |
| Sysroot cache miss | Sysroot builds before its consumers |
| CMake configure | Generated toolchain file contains the selected target facts |
| Explicit CMake toolchain | LLAR does not add its generated toolchain file |
| Autotools configure | Missing tools, `--host`, and target flags are supplied |
| pkg-config | Target sysroot isolation is applied and explicit env is preserved |
| Direct compiler/binutils | Generic names are rewritten; explicit paths are preserved |
| Artifact output | Sysroot is not exposed as an ordinary client dependency |
| Additional target policy | Uses the same module, build, toolchain, and artifact boundaries |

## Summary Of Changes

| Area | Proposed behavior |
|---|---|
| Matrix | Existing `os`/`arch`, plus reserved `libc` key-presence convention |
| Sysroot | Fixed policy lookup returning an ordinary `module.Version` |
| Modules | Generic caller requirements and MVS only |
| Toolchain | Prepared in the command layer and consumed by build |
| Build | Single entry point; owns ordering and middleware lifecycle |
| CMake | Generated target-specific toolchain file |
| Autotools | Conventional environment, `--host`, and target flags |
| pkg-config | Separate generic helper plus cross sysroot isolation |
| Artifacts | No API, metadata, or logical-key changes |
| Targets | Policy grows independently; undecided values are not guessed |
