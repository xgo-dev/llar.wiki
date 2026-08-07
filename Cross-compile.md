# Cross Compilation Proposal

## Summary

LLAR will derive cross-compilation behavior from the selected matrix and apply
one consistent target configuration to CMake, Autotools, pkg-config, compiler,
and binutils commands issued by a formula.

Cross compilation composes three independent inputs:

- target information from the matrix;
- a prepared compiler toolchain available on the build host;
- an ordinary formula whose output is a target sysroot.

`cmd/llar` is the composition root. It selects built-in target policy, adds the
default sysroot to ordinary module resolution when applicable, prepares a
concrete toolchain, and passes the resolved modules and toolchain to build.
Build restores or builds the sysroot before its consumers and applies scoped
command rewriting through `execbroker`.

Target policy, compiler preparation, and module resolution remain independent:

- `crosscompile` owns target and sysroot projection;
- `llvm.Toolchain` prepares LLVM commands;
- `c.Toolchain` contains the common C-family tool facts;
- `modules.Load` continues to perform ordinary formula loading and MVS.

The proposal is not limited to the currently implemented target policies.
Additional policies, including Darwin, use the same module contracts. Policy
values that have not been decided are not defined here.

## Implementation

### Target Selection

The command reads target OS and architecture from the existing
`formula.Matrix.Require`:

```go
target.require["os"]
target.require["arch"]
```

The command passes the structured matrix to build through
`build.Options.Matrix`. Build derives the existing variant string with
`Matrix.Combinations()[0]` wherever that representation is required.

Automatic behavior is selected as follows:

| Condition | Behavior |
|---|---|
| Target equals the build host | Native build; do not apply automatic cross policy |
| Target has no built-in policy | Pass the matrix to the formula unchanged |
| Target has built-in policy | Resolve its default sysroot and prepare its target configuration |

Built-in policy maps a target OS and architecture to target facts such as a
compiler triple, processor, sysroot formula, and build-system projection. The
mapping is owned by `crosscompile`, not by the toolchain or module loader.

### `libc` Matrix Convention

`libc` is a reserved `Matrix.Require` key following the `os` and `arch`
convention:

```go
target.require["libc"]
```

LLAR checks only whether the key exists. It does not normalize, parse,
validate, or assign global meaning to the value.

| Condition | Default libc injection |
|---|---|
| Native target | Do not inject |
| Target without a built-in libc policy | Do not inject |
| Cross target with a `libc` key | Do not inject |
| Cross target without a `libc` key and with built-in policy | Inject the fixed default libc |

When the key exists, custom libc behavior belongs to the formula and the
built-in default is not added.

The key is a target requirement, not a package option. Command and service
request parsing classify it with `os` and `arch`.

### Sysroot Resolution

A built-in sysroot is selected by policy as an exact `module.Version`. The
default is fixed and is never resolved through `latest`.

For an applicable cross target without a `libc` key, `cmd/llar` selects the
sysroot before `modules.Load` and adds it as an ordinary caller requirement.
It therefore participates in normal MVS without teaching `internal/modules`
about libc or sysroots.

The sysroot formula is an ordinary formula. It installs target development
files and publishes C/C++ metadata containing a parseable sysroot flag:

```go
onBuild ctx => {
	sysrootDir := ctx.outputDir()
	ctx.setMetadata "--sysroot=" + sysrootDir
}
```

The sysroot path is read from metadata. The path may point below the formula
output root, so consumers do not infer it from the output directory.
`x/metadata/cc` owns parsing this metadata.

### Build Orchestration

`cmd/llar` prepares a concrete LLVM toolchain and passes it into the existing
build entry point. Build does not call `llvm.New`.

Build orders the selected built-in sysroot before modules that consume the
target configuration. The sysroot may be restored from a local cache, restored
from a remote cache, or built from source. Each path returns the same metadata
needed by `crosscompile.New`.

After the sysroot result is available, build prepares one `CrossCompile` value
from:

```text
selected `formula.Matrix`
+ prepared Toolchain
+ resolved sysroot metadata
```

Build adapts `CrossCompile.Use` to scoped `execbroker` middleware for the
remaining formula commands. `crosscompile` returns command changes but does
not execute commands or install middleware.

### Formula Precedence

Cross-compilation values are defaults. Formula configuration wins when it
already specifies the same fact.

The following are preserved:

- explicit compiler and binutils command paths;
- explicit target and sysroot flags;
- explicit Autotools tool variables and `--host`;
- an explicit CMake toolchain file;
- explicit pkg-config environment values.

Absolute command paths and target-prefixed custom commands are not rewritten.

### CMake

For a CMake configure command without an explicit toolchain file, LLAR passes
a generated toolchain file through `CMAKE_TOOLCHAIN_FILE`.

The generated file contains toolchain and target facts:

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

A target policy can choose the platform-specific sysroot field. For example,
a Darwin policy can use `CMAKE_OSX_SYSROOT`; its SDK and deployment values are
separate policy decisions.

Target discovery must not fall back to host development roots:

```cmake
set(CMAKE_FIND_ROOT_PATH_MODE_PROGRAM NEVER)
set(CMAKE_FIND_ROOT_PATH_MODE_LIBRARY ONLY)
set(CMAKE_FIND_ROOT_PATH_MODE_INCLUDE ONLY)
set(CMAKE_FIND_ROOT_PATH_MODE_PACKAGE ONLY)
```

Formula dependency roots are owned by `CMake.Use`, not by the generated
toolchain. `CMake.Use` records dependency roots in the environment, and CMake
reads the current `CMAKE_FIND_ROOT_PATH` when constructing the configure
command. This ensures that dependencies added after target preparation are
not lost through stale copied state.

### Autotools

For a generic `configure` command, LLAR supplies missing tool variables:

```text
CC=<compiler>
CXX=<compiler>
AR=<archiver>
RANLIB=<ranlib>
NM=<nm>
STRIP=<strip>
```

It adds `--host=<target-triple>` when absent and appends target/sysroot flags
to:

```text
CFLAGS
CXXFLAGS
CPPFLAGS
LDFLAGS
```

These are Autotools conventions. A project can ignore or replace them, so an
explicit formula remains authoritative.

### pkg-config

For cross commands, LLAR supplies missing pkg-config isolation:

```text
PKG_CONFIG_SYSROOT_DIR=<sysroot>
PKG_CONFIG_LIBDIR=<target pkg-config directories>
```

`PKG_CONFIG_SYSROOT_DIR` relocates returned paths through the target sysroot.
`PKG_CONFIG_LIBDIR` prevents lookup from falling back to the host database.
Target dependency directories prepared through `x/pkgconfig` are included in
the target lookup path.

### Direct Commands

Generic compiler names receive the prepared compiler path and missing target
and sysroot flags. Generic binutils names receive the corresponding prepared
tool path.

```text
cc gcc clang
c++ g++ clang++
ar llvm-ar
ranlib llvm-ranlib
nm llvm-nm
strip llvm-strip
```

Target policies may add compiler-driver flags required by that platform.

### Failure Behavior

| Condition | Result |
|---|---|
| Default sysroot cannot be resolved or built | Return the contextual module resolution or build error |
| Sysroot metadata is missing or malformed | Fail before building a consumer |
| A required prepared tool is missing | Fail while preparing the concrete toolchain |
| Target configuration cannot be prepared | Fail before installing cross-command middleware |

### Deferred Target Policy

Target-specific values are added only after they are decided. Darwin remains a
target of this design, but its SDK formula, SDK version, deployment target,
linker projection, and validation rules are not guessed by this proposal.

Adding target policy changes `crosscompile` target facts and projections; it
does not change the `c.Toolchain` or `llvm.Toolchain` contracts.

## Module Specification

### `internal/build/toolchain/c`

#### Boundary

Owns:

- prepared C and C++ compiler command paths;
- prepared archiver, ranlib, nm, and strip command paths;
- common tool facts embedded by a concrete provider.

Does not own:

- command discovery or tool installation;
- target or sysroot selection;
- target flags, build-system configuration, or command rewriting.

#### API

```go
package c

type Toolchain struct {
	// internal state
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

### `internal/build/toolchain/llvm`

#### Boundary

Owns:

- preparation of LLVM commands required by the C-family contract;
- composition of those commands into an embedded `c.Toolchain`.

Does not own:

- target or sysroot selection;
- CMake, Autotools, pkg-config, or compiler flag policy;
- command rewriting or middleware.

#### API

```go
package llvm

type Toolchain struct {
	c.Toolchain
}

func New() (*Toolchain, error)
```

### `internal/build/crosscompile`

#### Boundary

Owns:

- built-in target and default sysroot policy lookup;
- target triples and target-specific projection facts;
- deriving sysroot facts from resolved C/C++ metadata;
- generated CMake toolchain content;
- CMake, Autotools, pkg-config, compiler, and binutils command patches.

Does not own:

- preparation or installation of a concrete compiler toolchain;
- module loading, MVS, sysroot builds, or cache restore;
- command execution or middleware installation;
- formula dependency discovery.

#### API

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
	// internal state
}

func Sysroot(targetOS, targetArch string) (module.Version, bool)

func New(
	matrix formula.Matrix,
	toolchain Toolchain,
	sysrootMetadata string,
) (*CrossCompile, error)

func (c *CrossCompile) Use(cmd Command) Patch
```

The consumer interface defines the dependency direction:

```go
var _ crosscompile.Toolchain = c.Toolchain{}
var _ crosscompile.Toolchain = (*llvm.Toolchain)(nil)
```

`crosscompile` consumes the tool facts it needs and does not depend on the
LLVM provider.

## User Stories

### 1. Build With Built-In Target Policy

A user selects a target through the existing CLI matrix flags:

```text
llar make madler/zlib@v1.3.1 --os linux --arch arm64
```

The CLI places `os=linux` and `arch=arm64` in `Matrix.Require`. On a build host
other than Linux ARM64, the target has built-in policy and no `libc` key, so
the command uses the default sysroot and toolchain without requiring
cross-compilation setup in the formula.

1. `cmd/llar` reads `os` and `arch` from `Matrix.Require`.
2. It calls `crosscompile.Sysroot` and adds the returned `module.Version` to
   ordinary module resolution.
3. It calls `llvm.New` and passes the resulting toolchain to
   `build.NewBuilder`.
4. It calls `Builder.Build` with the resolved modules.
5. Build restores or builds the selected sysroot.
6. Build calls `crosscompile.New` with the selected matrix, toolchain, and
   sysroot metadata.
7. Build calls `CrossCompile.Use` for formula commands and applies each
   returned patch through `execbroker`.

The cross-compilation-specific call flow is:

```text
crosscompile.Sysroot
        -> modules.Load
        -> llvm.New
        -> build.NewBuilder
        -> Builder.Build
        -> crosscompile.New
        -> CrossCompile.Use
        -> execbroker
```

### 2. Build With Formula-Selected libc

A formula supports a libc selection through a required matrix key. The user
selects it with the explicit matrix syntax:

```text
llar make <module>@<version> --os linux --arch arm64 \
  --require libc=glibc-2.13
```

The CLI places `libc=glibc-2.13` in `Matrix.Require`. `cmd/llar` checks only
that the key exists and does not add the built-in libc. `modules.Load` passes
the selected matrix to the formula, which owns the libc dependency selection.
The value is otherwise opaque to LLAR.

After module resolution, `cmd/llar` prepares the same `llvm.Toolchain`, passes
it to `build.NewBuilder`, and calls `Builder.Build`. Build uses the sysroot
metadata selected by the formula when it calls `crosscompile.New`; no separate
cross-compilation path is added for a custom libc.

### 3. Preserve Formula Configuration

A formula already configures one or more target facts explicitly. For example,
it may supply a CMake toolchain file, compiler path, target or sysroot flag,
Autotools variable, or pkg-config environment value.

The user invokes the formula with the same target flags:

```text
llar make <module>@<version> --os linux --arch arm64
```

Build still calls `CrossCompile.Use` for each command. The returned patch keeps
the formula's explicit values and supplies only missing target defaults. The
formula does not need to disable cross compilation in order to override one
setting.

### 4. Add Another Target Policy

A maintainer adds a target policy by defining its sysroot formula, compiler
target, and build-system projection in `crosscompile`. The CLI continues to
express the target through matrix flags, and the command and build layers keep
the same call flow:

```text
crosscompile.Sysroot
        -> modules.Load
        -> llvm.New
        -> build.NewBuilder
        -> Builder.Build
        -> crosscompile.New
        -> CrossCompile.Use
```

The new policy does not add target-specific methods to `c.Toolchain` or
`llvm.Toolchain`. Undecided policy values, including Darwin SDK and deployment
selection, remain outside this user story.
