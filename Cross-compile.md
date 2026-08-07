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
compilation. Additional policies, including Darwin, can use the same design.

## User Stories

### Built-In Cross Target

A user selects a cross target and does not provide a `libc` key.

1. The command reads `os` and `arch` from `Matrix.Require`.
2. The command calls `crosscompile.Sysroot` and adds the returned
   `module.Version` to ordinary module resolution.
3. The command calls `llvm.New` and passes the prepared toolchain into build.
4. Build restores or builds the selected sysroot before its consumers.
5. Build calls `crosscompile.New` with the encoded matrix, the prepared
   toolchain, and the sysroot result metadata.
6. Each formula command is passed to `CrossCompile.Use`; build applies the
   returned patch through `execbroker`.
7. Build calls `CrossCompile.Close` after the build.

The cross-specific calls are:

```go
sysroot, ok := crosscompile.Sysroot(targetOS, targetArch)
toolchain, err := llvm.New()

rewriter, err := crosscompile.New(
	matrixStr,
	toolchain,
	sysrootResult.Metadata,
)
defer rewriter.Close()

patch := rewriter.Use(crosscompile.Command{
	Name: command.Name,
	Args: command.Args,
	Env:  command.Env,
	Dir:  command.Dir,
})
```

### Custom libc Requirement

A user provides a `libc` key in `Matrix.Require`. The command does not add the
built-in libc returned by `crosscompile.Sysroot`. The formula receives the
matrix and owns the custom behavior. LLAR does not interpret the key's value.

### Additional Target Policy

When another target policy is added, the caller still uses
`crosscompile.Sysroot`, a prepared value satisfying `crosscompile.Toolchain`,
and `crosscompile.New`. Target-specific facts change inside `crosscompile`;
the `c.Toolchain` and `llvm.Toolchain` contracts do not change.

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

## Target Matrix

### Target Selection

Target OS and architecture use the existing `formula.Matrix.Require`
convention:

```go
target.require["os"]
target.require["arch"]
```

The command layer reads the structured matrix when it selects default policy.
Build receives the encoded matrix through `build.Options.MatrixStr`.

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

The default sysroot lookup returns the fixed formula selected by a built-in
target policy. A default policy never requests `latest`.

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

### Build Order

The selected built-in sysroot is a build-only platform prerequisite. Build
must restore or build it before enabling target rewriting for modules that use
it. A local cache hit, remote restore, and source build all return the same
build result contract.

## Cross-Command Rewriting

### Boundary

`internal/build/crosscompile` prepares command changes from:

```text
selected target
+ prepared Toolchain
+ resolved sysroot metadata
```

It owns target triples and target-specific projection facts, generated CMake
toolchain content, and command rewriting.

Build owns the lifecycle. Once the sysroot result is available, build creates
one rewriter, adapts it to scoped `execbroker.Middleware`, and closes generated
temporary resources after the build.

The command contract is specified below; `Env` remains `[]string`, matching
`execbroker`.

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
explicit formula behavior.

### pkg-config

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

### `c.Toolchain`

Owns:

- prepared C and C++ compiler command paths;
- prepared archiver, ranlib, nm, and strip command paths;
- the common tool facts embedded by a concrete provider.

Does not own:

- command discovery or tool installation;
- target or sysroot selection;
- target flags, build-system configuration, or command rewriting.

### `llvm.Toolchain`

Owns:

- preparation of the LLVM commands required by the C toolchain contract;
- composition of those commands into an embedded `c.Toolchain`.

Does not own:

- target or sysroot selection;
- CMake, Autotools, pkg-config, or compiler flag policy;
- command rewriting or middleware.

### `crosscompile`

Owns:

- built-in target and default sysroot policy lookup;
- target triples and target-specific projection facts;
- parsing sysroot metadata used by target projection;
- generated CMake toolchain content;
- CMake, Autotools, pkg-config, compiler, and binutils command patches;
- cleanup of resources prepared by `New`.

Does not own:

- preparation or installation of a concrete compiler toolchain;
- module loading, MVS, sysroot builds, or cache restore;
- command execution or middleware installation;
- formula dependency discovery.

## Module Specification

### `internal/build/toolchain/c`

```go
package c

type Toolchain struct {
	// unexported fields
}

func New(
	cc string,
	cxx string,
	archiver string,
	ranlib string,
	nm string,
	strip string,
) Toolchain

func (t Toolchain) CC() string
func (t Toolchain) CXX() string
func (t Toolchain) Archiver() string
func (t Toolchain) Ranlib() string
func (t Toolchain) NM() string
func (t Toolchain) Strip() string
```

`c.Toolchain` is the base C-family toolchain contract. It contains prepared
tool facts and no target or sysroot policy.

### `internal/build/toolchain/llvm`

```go
package llvm

type Toolchain struct {
	c.Toolchain
}

func New() (*Toolchain, error)
```

`llvm.Toolchain` embeds `c.Toolchain`. `New` prepares the LLVM implementation
of the base contract; it does not select a target or sysroot.

### `internal/build/crosscompile`

```go
package crosscompile

type Toolchain interface {
	CC() string
	CXX() string
	Archiver() string
	Ranlib() string
	NM() string
	Strip() string
}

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

type CrossCompile struct {
	// unexported fields
}

func Sysroot(targetOS, targetArch string) (module.Version, bool)

func New(
	matrix string,
	toolchain Toolchain,
	sysrootMetadata string,
) (*CrossCompile, error)

func (c *CrossCompile) Use(cmd Command) Patch
func (c *CrossCompile) Close() error
```

The dependency direction is defined by the consumer interface:

```go
var _ crosscompile.Toolchain = c.Toolchain{}
var _ crosscompile.Toolchain = (*llvm.Toolchain)(nil)
```

`crosscompile` depends on tool facts, not on the LLVM provider. `Sysroot` is a
target-policy lookup. `New` combines the selected target, a compatible
toolchain, and sysroot metadata into `Use(Command) Patch` rewriting.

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

## Deferred Policy

This proposal intentionally leaves target-specific values out when they have
not been decided. In particular, a Darwin policy still belongs in this design,
but its SDK formula, SDK version, deployment target, linker projection, and
validation rules must be based on an approved policy rather than guessed here.

The same rule applies to any additional target family: adding policy data is
separate from changing the architecture described by this proposal.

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
| Additional target policy | Uses the same toolchain and crosscompile contracts |

## Summary Of Changes

| Area | Proposed behavior |
|---|---|
| Matrix | Existing `os`/`arch`, plus reserved `libc` key-presence convention |
| Sysroot | Fixed policy lookup returning an ordinary `module.Version` |
| C toolchain | Add the base prepared command contract |
| LLVM toolchain | Embed the C toolchain and prepare LLVM commands |
| Crosscompile | Add target policy and `Use(Command) Patch` rewriting |
| CMake | Generated target-specific toolchain file |
| Autotools | Conventional environment, `--host`, and target flags |
| pkg-config | Separate generic helper plus cross sysroot isolation |
| Targets | Policy grows independently; undecided values are not guessed |
