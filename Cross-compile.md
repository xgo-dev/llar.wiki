# Proposal: Cross-Compilation Sysroots and Command Rewriting

## 1. Summary

This proposal adds the minimum cross-compilation policy needed by LLAR:

- select one ordinary Formula that provides the target sysroot;
- combine the resolved sysroot metadata with a caller-provided Toolchain;
- rewrite build commands for the selected target through scoped
  `execbroker` middleware.

The `crosscompile` package owns target policy and command rewriting. It does not
resolve modules, build sysroots, acquire tools, execute commands, or manage
artifacts. The first implementation uses LLVM supplied by the caller. Managed
tool versions and downloads are a separate second phase.

## 2. Motivation

The design must support these workflows without requiring every Formula to
repeat the same cross-compilation setup:

1. Build a Linux arm64 library on Linux amd64 using a fixed compatibility glibc
   sysroot and an LLVM toolchain.
2. Build a Darwin arm64 library on another supported host using a fixed macOS
   SDK sysroot and an LLVM toolchain.
3. Let a Formula provide its own CMake toolchain file, Autotools variables, or
   compiler flags without LLAR overwriting that configuration.
4. Pass unknown OS and architecture matrix values through to a Formula even
   when LLAR has no built-in cross-compilation policy for them.

Today, a Formula can configure each build system manually. That works, but it
duplicates target triples, sysroot handling, tool selection, and host-path
isolation across Formulas. The common need is one built-in policy that can fill
in missing cross-compilation information while preserving explicit Formula
configuration.

## 3. Goals

- Select a fixed sysroot Formula from the active target matrix.
- Treat sysroots as ordinary modules with ordinary transitive dependencies.
- Rewrite CMake, Autotools, direct compiler and binutils commands, linker-driver
  invocations, and `pkg-config` for supported cross targets.
- Keep Toolchain preparation independent from target policy.
- Apply rewriting only within the active build execution scope.
- Preserve native-build behavior and explicit Formula configuration.
- Record the exact selected sysroot version as a generic artifact build input.

## 4. Out of Scope

- Downloading, installing, selecting, or upgrading compiler toolchains.
- Defining Toolchain Formula files or a universal tool-component schema.
- Producing or automatically uploading prebuilt sysroot artifacts.
- Running target binaries or providing emulators.
- Adding cross-compilation APIs to `x/cmake` or `x/autotools`.
- Rejecting every unknown target before matrix tracking can determine whether a
  Formula handled it.
- Implementing ESP32 and ESP32-C3 rewriting in the first implementation.

## 5. Target Policy

The active matrix remains the source of target OS and architecture. Formula
matrix declarations are not expanded into a global libc matrix.

| Target | Phase-one behavior | Sysroot kind |
|---|---|---|
| Host OS and host architecture | No automatic rewrite | None |
| Linux amd64, when host differs | Built-in policy | Fixed glibc compatibility sysroot |
| Linux arm64, when host differs | Built-in policy | Fixed glibc compatibility sysroot |
| Darwin amd64, when host differs | Built-in policy | Fixed macOS SDK sysroot |
| Darwin arm64, when host differs | Built-in policy | Fixed macOS SDK sysroot |
| No OS, `esp32` | Deferred | `github.com/goplus/newlib` |
| No OS, `esp32c3` | Deferred | Not yet selected |
| Any other target | Pass through without automatic policy | None |

Compatibility sysroot versions are fixed policy values. `Sysroot` must never
resolve `latest`, because a newer libc or SDK can raise the minimum runtime
version of produced binaries.

For the phase-one compiler policy, Linux uses the conventional
`x86_64-linux-gnu` and `aarch64-linux-gnu` target triples. Darwin uses
`x86_64-apple-darwin` and `arm64-apple-darwin`. Deployment-version flags and the
exact sysroot Formula versions remain open decisions.

An unsupported target is not an immediate error. LLAR continues to pass its OS
and architecture matrix values to the Formula, and `Use` returns an empty
patch. A later matrix tracker can reject the build when it can prove that
neither LLAR nor the Formula handled the target.

## 6. Sysroot Formula Contract

A sysroot is an ordinary Formula. It does not use `_libc.gox`, a special module
class, or a separate dependency resolver.

Its build result must expose parseable C/C++ metadata containing the restored
sysroot directory. The canonical form is:

```text
--sysroot=<dir>
```

The existing `metadata/cc` parser extracts the directory. Other metadata flags
remain normal Formula metadata; `crosscompile` receives only the selected
sysroot Formula's raw metadata, not a merged dependency metadata string.

Sysroot selection has one explicit API:

```go
func Sysroot(target formula.Matrix) (module.Version, bool)
```

`target` is the active, resolved build matrix. The returned `module.Version` is
the exact ordinary Formula selected by built-in policy. The boolean is false
for a native build, an unsupported target, or a deferred target. `Sysroot` is a
pure policy lookup: it performs no module loading, network access, artifact
lookup, or build work.

The caller adds the returned version to ordinary module resolution and retains
that exact value. Build must later locate the result by that value. It must not
search for a hard-coded module path such as `glibc`, infer the sysroot from an
arbitrary dependency, or install process-global default metadata.

## 7. Toolchain Contract

Toolchains are concrete objects, such as `llvm.Toolchain`, `gcc.Toolchain`, or
`rust.Toolchain`. Each consumer defines the smallest interface it needs. The
same concrete object may therefore satisfy a dependency-management interface
and a separate build-consumer interface without a shared universal schema.

For C-family command rewriting, `crosscompile` consumes only these facts:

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

These methods identify already prepared host executables. They do not download
tools, describe tool versions, return middleware, or decide target flags.
Compiler and linker version management belongs to the later tool-dependency
phase.

The interface intentionally does not model every possible tool or language.
Another consumer can define another narrow interface against the same concrete
Toolchain. A raw-linker method is not included until its use is settled; the
phase-one LLVM policy links through the compiler driver and may select LLD with
`-fuse-ld=lld`.

## 8. Prepared Rewriter API

After the exact sysroot result has been built or restored, build constructs a
prepared rewriter. When `Sysroot` reports false, build skips Toolchain
preparation, `New`, and middleware installation entirely.

```go
func New(
	target formula.Matrix,
	toolchain Toolchain,
	sysrootMetadata string,
) (*CrossCompile, error)
```

`New` performs all fallible preparation. It validates the selected target,
parses `sysrootMetadata` through `metadata/cc`, derives target and host facts,
and prepares any generated CMake toolchain content. This keeps `Use` free of
errors and filesystem preparation.

Commands and patches use a build-system-neutral contract:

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

An empty field means no change. `Use` does not execute the command and does not
mutate `cmd`. Build adapts the patch to a scoped `execbroker` middleware:

1. replace the executable when `Name` is non-empty;
2. prepend and append arguments in the order returned;
3. prepend list-valued environment entries;
4. apply scalar environment values from `SetEnv`.

The middleware is installed only for the current Formula build and restored at
that boundary. Toolchain objects never own or return this middleware.

## 9. Module Relationships and Execution Flow

```text
cmd/llar/internal              composition root
        |
        | crosscompile.Sysroot(target) -> (module.Version, bool)
        v
internal/modules               ordinary module resolution
        |
        | resolved sysroot requirement as module.Version data
        v
internal/build                 build orchestration
        |
        | build/restore exact sysroot result
        | prepare concrete Toolchain
        | crosscompile.New(target, toolchain, metadata)
        v
internal/build/crosscompile    target policy and command rewriting
        |
        | Use(Command) -> Patch
        v
internal/execbroker            scoped command execution
```

The dependency direction is deliberate:

| Module | Owns | Must not own |
|---|---|---|
| `cmd/llar/internal` | Composition and passing the selected version | Target/libc mapping tables |
| `internal/modules` | Ordinary resolution and exact module versions | `crosscompile` imports or libc knowledge |
| `internal/build` | Build order, exact result lookup, Toolchain preparation, patch composition, artifact inputs | Target/sysroot selection policy |
| `internal/build/crosscompile` | Target triples, CPU/ABI policy, sysroot selection, generated CMake content, command patches | Module loading, downloads, execution, artifact access |
| Concrete Toolchain | Prepared tool locations and later version/dependency facts | Target policy, sysroot selection, middleware |
| Artifact/cache code | Generic build-input records and cache validation | libc-specific fields or target policy |

Passing `module.Version` and raw metadata across these boundaries avoids
injecting a resolver, Formula, build result, or artifact store into
`crosscompile`.

## 10. Rewrite Behavior

### 10.1 Common Rules

- Native and unsupported targets do not install a rewriter.
- Existing unrelated command arguments and environment values are preserved.
- Automatic values fill missing cross-compilation facts; they do not duplicate
  an equivalent target, sysroot, host, or toolchain setting.
- Explicit Formula configuration has priority over automatic policy.
- Target and sysroot flags are applied to both compilation and compiler-driver
  link invocations.

### 10.2 CMake

For a CMake configure invocation, `Use` appends one generated
`CMAKE_TOOLCHAIN_FILE` when the Formula has not supplied one. CMake build,
install, and script invocations are not configure invocations and are left
unchanged.

The generated content carries the target system and processor, compiler and
binutils paths from `Toolchain`, compiler target, sysroot, and compiler-driver
linker selection required by built-in policy. If the Formula supplies
`CMAKE_TOOLCHAIN_FILE`, that file owns the cross-compilation configuration and
LLAR does not add another one.

No `CMake.Sysroot` API is added. Existing `x/cmake` calls continue to reach the
same scoped `execbroker` path as Formula-issued commands.

### 10.3 Autotools

For a configure invocation, `Use` supplies missing `--host` and `--build`
arguments. It supplies missing `CC`, `CXX`, `AR`, `RANLIB`, `NM`, and `STRIP`
environment values from `Toolchain`, and adds target and sysroot flags to the
appropriate compile and link flag variables without discarding Formula flags.

An explicitly supplied argument or tool variable is preserved. No
`AutoTools.Sysroot` API is added.

### 10.4 Direct Commands

For recognized generic C/C++ compiler and binutils invocations, `Use` maps the
command to the corresponding Toolchain executable. Compiler-driver commands
receive the target, sysroot, and linker-selection flags that are not already
present. Archiver, ranlib, nm, and strip commands are replaced by their
Toolchain equivalents without compiler-only flags.

A command outside the recognized roles is unchanged. Raw `ld` rewriting is not
part of this phase until the raw-linker contract is decided.

### 10.5 pkg-config

For `pkg-config`, `Use` scopes lookup to the selected sysroot. It supplies
`PKG_CONFIG_SYSROOT_DIR` and, when the Formula has not supplied it,
`PKG_CONFIG_LIBDIR` containing target package-metadata directories inside the
sysroot. This prevents a cross build from resolving host `.pc` files.

Formula-provided values take priority. The exact default directory set is an
open decision because Linux multiarch sysroots and Darwin SDK layouts are not
identical.

## 11. Formula Precedence

Formula precedence is evaluated on the actual command passed to `Use`:

| Formula configuration | Automatic behavior |
|---|---|
| CMake has `CMAKE_TOOLCHAIN_FILE` | Do not add or replace a toolchain file |
| Autotools has `--host` or `--build` | Preserve each supplied argument; fill only the missing one |
| Autotools has a tool variable such as `CC` | Preserve that executable; the Formula owns tool-specific flags for that role |
| Compiler command already has a target or sysroot flag | Preserve it and do not append an equivalent flag |
| `pkg-config` variable is set | Preserve that variable; fill only missing variables |
| Command is not recognized | Return an empty patch |

Precedence is local to the command. It requires no Formula capability registry
or cross-compilation declaration.

## 12. Artifact Build Inputs and Cache Behavior

When `Sysroot` selects a Formula, the produced artifact records that exact
`module.Version` as a generic build input. Sysroot identity is not encoded into
the logical cache key and does not receive a libc-specific artifact field.

Cache lookup continues to use the existing logical identity. Before reusing a
candidate artifact, generic build-input validation compares its recorded
sysroot version with the version selected for the current build. A changed
sysroot therefore invalidates reuse without changing key composition. A build
with no selected sysroot records no sysroot input.

The sysroot Formula's transitive dependencies remain ordinary module
dependencies and follow the same artifact-input rules as other dependencies.

## 13. Error Handling

| Condition | Behavior |
|---|---|
| Native target | No selected sysroot or middleware |
| Unknown or deferred target | No selected sysroot or middleware; Formula still receives the matrix |
| Selected sysroot cannot resolve, build, or restore | Return the ordinary module/build error |
| Selected result has invalid C/C++ metadata | `New` returns an error; build adds the selected module identity as context |
| Selected result has no parseable sysroot | `New` returns an error |
| Required Toolchain fact is empty for a supported rewrite | `New` returns an error |
| Generated CMake content cannot be prepared | `New` returns an error |
| `Use` receives an unrecognized command | Return an empty patch |

There is no silent fallback from one libc, SDK, or compiler tool to another.

## 14. Alternatives Considered

### 14.1 Manage Tool Downloads in `crosscompile`

Rejected because acquisition/version policy and target command rewriting are
independent responsibilities. It also prevents the same prepared Toolchain from
serving other language consumers.

### 14.2 Make Toolchain Own `Use` or Middleware

Rejected because a Toolchain describes prepared tools; it does not own target
sysroot selection or build-system command policy.

### 14.3 Add a Universal Toolchain Struct or Component Map

Rejected because fields such as CXX do not apply to every language, while a
generic component map removes the common contract entirely. Consumer-defined
interfaces express only facts with current callers.

### 14.4 Add a Special libc Formula Class or `Deps` API

Rejected because sysroots already fit ordinary Formula resolution and artifact
handling. Returning a generic dependency collection also hides the one fact the
caller needs: which exact sysroot was selected.

### 14.5 Put Sysroot APIs in CMake and Autotools Helpers

Rejected because those helpers already execute through `execbroker`. Adding
parallel APIs would duplicate policy and would miss direct commands.

### 14.6 Use Process-Global Sysroot Metadata

Rejected because it leaks one build's context into unrelated command paths and
cannot represent concurrent or nested build scopes cleanly.

### 14.7 Encode Sysroot Identity in the Cache Key

Rejected because the sysroot is a build input, not part of the Formula's
logical module identity. Generic artifact input validation handles changes
without a cross-compilation-specific key format.

## 15. Testing Strategy

| Test | Expected result |
|---|---|
| Native target policy | `Sysroot` reports false and build installs no middleware |
| Each supported Linux/Darwin target | `Sysroot` returns its exact fixed `module.Version` |
| Unknown and deferred targets | No selection or patch; matrix remains available to Formula code |
| Sysroot metadata parsing | Joined and separated supported sysroot forms resolve to the same directory |
| Invalid or missing sysroot metadata | `New` returns a focused error before command execution |
| CMake configure | One generated toolchain argument with expected target/tool facts |
| CMake with explicit toolchain file | Formula argument is unchanged and no second file is added |
| Autotools configure | Missing host/build, tools, target, and sysroot facts are added |
| Autotools explicit configuration | Existing values are preserved without duplicate facts |
| Direct compiler and binutils commands | Correct Toolchain executable and role-specific flags are returned |
| `pkg-config` | Host search paths are excluded and Formula overrides are preserved |
| Scoped `execbroker` integration | Rewrite applies during the Formula build and is restored afterward |
| Exact sysroot result lookup | Metadata comes from the selected `module.Version`, not another dependency with a similar path |
| Artifact input validation | Changing selected sysroot version rejects reuse under the same logical cache key |
| Linux cross-build integration | Produced object/library reports the requested ELF architecture and expected dynamic loader contract |
| Darwin cross-build integration | Produced object/library reports the requested Mach-O architecture and deployment policy |

Go unit tests cover policy and patch construction. Integration tests use
pre-provisioned tools and sysroots; they do not download toolchains as a side
effect of `crosscompile` tests.

## 16. Open Questions

1. Which exact Formula paths and fixed versions provide the Linux amd64, Linux
   arm64, Darwin amd64, and Darwin arm64 compatibility sysroots?
2. Which minimum macOS deployment version is part of Darwin built-in policy?
3. Where is generated CMake toolchain content stored, and which build scope owns
   its cleanup?
4. Does a later phase need a raw-linker Toolchain method, or is compiler-driver
   linking sufficient for all supported phase-one workflows?
5. Which target-specific directories form the default `PKG_CONFIG_LIBDIR` for
   each supported sysroot layout?
6. Will ESP32-C3 use newlib or picolibc when bare-metal support is implemented?
