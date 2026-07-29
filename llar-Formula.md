LLAR Formula
====

A formula is a `_llar.gox` build description for an upstream GitHub repository.
It declares how that repository discovers direct dependencies, builds source,
emits metadata, selects matrix variants, and tests installed output. A formula
does not create a new package identity: its module id is the repository's
`<owner>/<repo>` path. For example, a formula for `github.com/madler/zlib` uses
the module id `madler/zlib`.

## Formula Classfile

`_llar.gox` is the registered XGo classfile extension for an LLAR formula. The
class framework maps it to `formula.ModuleF` and exposes the formula API inside
the file. For example, `Libpng_llar.gox` is loaded as a class embedding
`formula.ModuleF`.

The generated class entrypoint calls `MainEntry` through
`formula.XGot_ModuleF_Main`. Formula authors use the DSL declarations below;
they do not call the generated entrypoint directly.

| Surface | Purpose |
|---|---|
| `id` | declare the module path served by this formula |
| `fromVer` | declare the first module version served by this formula |
| `target` | read the active build matrix |
| `defaults` | set default option selections |
| `filter` | reject invalid matrix selections |
| `onRequire` | register direct dependency discovery |
| `onBuild` | register the build and install callback |
| `onTest` | register the installed-output test callback |

The callbacks run in separate phases: `onRequire` discovers direct dependencies,
`onBuild` builds a module when its artifact is needed, and `onTest` verifies the
root module when testing is requested.

## Shape

```coffee
import "slices"

id "pnggroup/libpng"  // module id

fromVer "1.0.0"  // first version served by this formula

defaults {
    "zlib": "OFF",
}

onRequire (proj, deps) => {  // discover direct dependencies
    if slices.contains(target.options["zlib"], "ON") {
        deps.require "madler/zlib", "v1.3.1"
    }
}

onBuild ctx => {  // build and install
    ...
}

onTest ctx => {  // verify installed output
    ...
}
```

`id` is the upstream GitHub repository's `<owner>/<repo>` path served by this
formula.

`fromVer` is the first module version served by this formula file. If a later
formula for the same module has a higher `fromVer`, that later formula takes
over from its version.

## Matrix Selection

Formulae use `target` for the build matrix. They read the active matrix
selection where it affects dependency discovery or build behavior.

```coffee
import "slices"

defaults {
    "debug": "OFF",
    "zlib": "OFF",
}

onRequire (proj, deps) => {
    if slices.contains(target.options["zlib"], "ON") {
        deps.require "madler/zlib", "v1.3.1"
    }
}

onBuild ctx => {
    if slices.contains(target.require["os"], "linux") {
        ...
    }
    if slices.contains(target.options["debug"], "ON") {
        ...
    }
}
```

The build matrix space and the active target selection are different.

```go
type Matrix struct {
    Require        map[string][]string
    Options        map[string][]string
    DefaultOptions map[string][]string
}
```

| Name | Meaning |
|---|---|
| `Matrix` | Describes possible build matrix values. |
| `target` | Exposes the selected values for one formula invocation. |
| `target.require` | `map[string][]string`. Required dimensions such as `os`, `arch`, libc, ABI, or toolchain. Required values propagate through dependency resolution. |
| `target.options` | `map[string][]string`. Option selections for the current module, such as `debug`, `shared`, `zlib`, or `tests`. Options are not global requirements. |

Use `slices.contains` to test whether a value is selected.

`defaults {}` sets default selected values for `target.options` only. It is a
prebuild hint, not a schema. It does not declare legal values and does not set
`target.require`.

Use `filter` to remove invalid selections:

```coffee
filter => {
    if slices.contains(target.require["os"], "darwin") &&
        slices.contains(target.require["arch"], "mips") {
        return false
    }
    return true
}
```

LLAR tracks the matrix keys actually read by the formula. Unread keys are not
part of that formula's matrix semantics.

## Discover Dependencies

`onRequire` receives the project and a dependency collector. Read upstream build
files, translate dependency names to LLAR module ids, and declare direct deps;
LLAR resolves transitives outside the formula.

```coffee
onRequire (proj, deps) => {
    cmake, err := proj.readFile("CMakeLists.txt")
    if err != nil {
        return
    }

    // findDeps is a formula-local parser for the upstream build file.
    matches := findDeps(string(cmake))
    for m in matches {
        id := pkgID(m.Name)
        if id == "" {
            continue
        }
        deps.require id, m.Version
    }
}
```

| Name | Type |
|---|---|
| `proj` | `*Project` |
| `proj.readFile(path)` | `func(string) ([]byte, error)` |
| `deps` | `*ModuleDeps` |
| `deps.require(path, version)` | `func(string, string)` |

For Meson, read `meson.build`, then read `.wrap` when the version is pinned
there:

```coffee
onRequire (proj, deps) => {
    meson, err := proj.readFile("meson.build")
    if err != nil {
        return
    }

    matches := findDeps(string(meson))
    for m in matches {
        if m.Version == "" {
            wrap, err := proj.readFile("subprojects/" + m.Name + ".wrap")
            if err != nil {
                continue
            }
            m.Version = findWrapVersion(wrap)
        }

        id := pkgID(m.Name)
        if id == "" {
            continue
        }
        deps.require id, m.Version
    }
}
```

`findDeps`, `findWrapVersion`, and `pkgID` are formula-local helpers. LLAR does
not guess how an upstream name maps to a module id.

## Build With CMake

`cmake.CMake` wraps CMake configure, build, and install commands. The current
formula context exposes the module's install directory as `ctx.outputDir` and a
dependency's install directory as `ctx.outputDir(dep)`.

```coffee
id "madler/zlib"

fromVer "1.0.0"

onBuild ctx => {
    installDir := ctx.outputDir

    c := cmake.new(ctx.SourceDir, ctx.SourceDir+"/_build", installDir)
    c.buildType "Release"
    c.define "CMAKE_POLICY_VERSION_MINIMUM", "3.5"

    c.configure
    c.build
    c.install

    ctx.setMetadata "-lz"
}
```

| Name | Type |
|---|---|
| `ctx` | `*Context` |
| `ctx.SourceDir` | `string` |
| `ctx.outputDir` | `string` |
| `ctx.outputDir(dep)` | `string` |
| `ctx.setMetadata(metadata)` | `func(string)` |
| `cmake.new(sourceDir, buildDir, installDir)` | `func(string, string, string) *cmake.CMake` |

The CMake wrapper methods return no error. `configure`, `build`, and `install`
panic when their command fails; LLAR converts a panic from a formula hook into a
build error. XGo command-style calls omit parentheses when there are no
arguments.

Common CMake methods:

| Method | Type |
|---|---|
| `c.use(root)` | `func(string)` |
| `c.buildType(name)` | `func(string)` |
| `c.define(key, value)` | `func(string, string)` |
| `c.defineBool(key, value)` | `func(string, bool)` |
| `c.configure(args...)` | `func(...string)` |
| `c.build(args...)` | `func(...string)` |
| `c.install(args...)` | `func(...string)` |

`c.use(root)` adds include, library, pkg-config, and CMake search paths for a
dependency installed under `root`.

## Build With Autotools

`autotools.AutoTools` wraps `configure`, `make`, and `make install`.

```coffee
id "pnggroup/libpng"

fromVer "1.0.0"

onRequire (proj, deps) => {
    deps.require "madler/zlib", "v1.2.11"
}

onBuild ctx => {
    installDir := ctx.outputDir
    a := autotools.new(ctx.SourceDir, ctx.SourceDir+"/_build", installDir)

    for _, dep := range ctx.Proj.Deps {
        a.use ctx.outputDir(dep)
    }

    a.configure
    a.build
    a.install

    ctx.setMetadata "-lpng"
}
```

| Name | Type |
|---|---|
| `ctx.Proj.Deps` | `[]module.Version` |
| `ctx.outputDir(dep)` | `string` |
| `autotools.new(sourceDir, buildDir, installDir)` | `func(string, string, string) *autotools.AutoTools` |
| `module.Version` | `struct { Path string; Version string }` |

Common Autotools methods:

| Method | Type |
|---|---|
| `a.use(root)` | `func(string)` |
| `a.configure(args...)` | `func(...string)` |
| `a.build(args...)` | `func(...string)` |
| `a.install(args...)` | `func(...string)` |

`a.configure()` passes `--prefix=<installDir>` when `installDir` is set.

## Metadata

Metadata describes how consumers link to the built package. It is separate from
the dependency list and is set on the context:

```coffee
ctx.setMetadata "-lz"
```

`setMetadata` replaces the current metadata value. Set it once after the build
has produced the final value.

For metadata generated by `pkg-config`, use the shell capture form:

```coffee
c.use installDir
capout => {
    exec "pkg-config", "--libs", "freetype2"
}
if lastErr != nil {
    panic lastErr
}
ctx.setMetadata output
```

| Name | Type |
|---|---|
| `exec name, args...` | `func(string, ...string) error` |
| `capout => { ... }` | captures command output in `output` |
| `output` | `string` |
| `lastErr` | `error` from the captured command |

## Dependency Build Results

When a formula needs metadata produced by a dependency, use
`ctx.buildResult(dep)`:

```coffee
onBuild ctx => {
    if len(ctx.Proj.Deps) > 0 {
        result, ok := ctx.buildResult(ctx.Proj.Deps[0])
        if ok {
            ctx.setMetadata result.metadata() + " -lDR"
            return
        }
    }
    ctx.setMetadata "-lDR_NO_DEP"
}
```

`ctx.buildResult(dep)` returns `(BuildResult, bool)`. The boolean reports whether
LLAR has a result for that dependency, and `result.metadata()` returns its
metadata string.

## Test

`onTest` receives the same `*Context` used for the module build. When testing is
requested, LLAR runs the root formula's `onTest` after a successful build or
after reusing a cached install result. `onTest` does not change the cached build
metadata.

```coffee
onTest ctx => {
    installDir := ctx.outputDir
    testSrc := ctx.SourceDir + "/tests"
    testBuild := ctx.SourceDir + "/_testbuild"

    tc := cmake.new(testSrc, testBuild, testBuild+"/_out")
    tc.buildType "Release"
    tc.define "CMAKE_POLICY_VERSION_MINIMUM", "3.5"
    tc.use installDir

    tc.configure
    tc.build

    exec testBuild + "/cmtadd_check"
    if lastErr != nil {
        panic lastErr
    }
}
```

The callback surface is:

| Name | Type |
|---|---|
| `onBuild` | `func(*Context)` |
| `onTest` | `func(*Context)` |
| `ctx.outputDir` | `string` |
| `ctx.outputDir(dep)` | `string` |

Use `panic lastErr` after an external `exec` when a non-zero exit status should
fail the formula hook.

## Version Comparator

```coffee
compareVer (a, b) => {
    return semver.Compare(a.Version, b.Version)
}
```

Without `*_cmp.gox`, LLAR uses GNU version comparison.
