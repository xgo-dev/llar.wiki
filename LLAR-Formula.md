LLAR Formula
====

A formula tells LLAR how to build one module. It gives the module id, the
source versions covered by the formula, the module's direct dependencies, the
build steps, and the metadata consumers need after the package is installed.

When LLAR builds `pnggroup/libpng@v1.6.47`, the flow is:

```mermaid
flowchart TD
    Start([Build target<br/>pnggroup/libpng@v1.6.47])

    subgraph Select["Formula selection"]
        FormulaDir["Open formula directory<br/>pnggroup/libpng"]
        Formula["Choose max fromVer<br/>not greater than target version"]
    end

    subgraph Resolve["Dependency resolution"]
        Require{"onRequire returns deps?"}
        StaticDeps["Use versions.json<br/>deps[target version]"]
        FillDeps["Fill empty dependency versions<br/>from versions.json"]
        MVS["Resolve full graph<br/>with MVS"]
    end

    subgraph Build["Dependency-first build"]
        Order["Build list<br/>dependencies before dependents"]
        CacheHit{"Cache hit<br/>for module + version + matrix?"}
        UseCache["Use cached install result"]
        RunBuild["Run onBuild"]
        Save["Save install directory<br/>and metadata"]
    end

    Done([Build result])

    Start --> FormulaDir --> Formula --> Require
    Require -->|"no"| StaticDeps --> MVS
    Require -->|"yes"| FillDeps --> MVS
    MVS --> Order --> CacheHit
    CacheHit -->|"yes"| UseCache --> Done
    CacheHit -->|"no"| RunBuild --> Save --> Done
```

## Formula directory

A formula directory is rooted by module id:

```text
pnggroup/libpng/
  versions.json
  *_cmp.gox               # optional version comparator
  1.0.0/
    Libpng_llar.gox       # formula whose fromVer is 1.0.0
  1.5.0/
    Libpng_llar.gox       # formula whose fromVer is 1.5.0
```

`versions.json` records the module path and a static direct-dependency table:

```json
{
  "path": "pnggroup/libpng",
  "deps": {
    "1.0.0": [
      {"path": "madler/zlib", "version": "v1.2.11"}
    ]
  }
}
```

The `path` field identifies the module. The `deps` field is keyed by source
version. Each entry is a direct dependency of that source version.

LLAR uses `versions.json` in two cases:

- If `onRequire` is absent or returns no dependencies, LLAR uses
  `deps[<target version>]`.
- If `onRequire` returns a dependency with an empty version, LLAR fills that
  version from the matching entry in `deps[<target version>]`.

If no matching entry exists for an empty-version dependency, LLAR does not
invent a version. `versions.json` is dependency metadata for module resolution.
It is not build output metadata.

## Formula selection

`fromVer` is the first source version served by a formula:

```coffee
id "pnggroup/libpng"

fromVer "1.0.0"
```

If a module has formulae at `1.0.0` and `1.5.0`, then
`pnggroup/libpng@1.7.0` uses the `1.5.0` formula. A target version lower than
all available `fromVer` values has no matching formula.

By default LLAR compares versions with GNU version comparison. A module can
provide a `*_cmp.gox` file when its source tags need another ordering:

```coffee
compareVer (a, b) => {
    return semver.Compare(a.Version, b.Version)
}
```

## Minimal build formula

This is the shape of a package with no dependencies:

```coffee
id "madler/zlib"

fromVer "1.0.0"

onBuild (ctx, proj, out) => {
    installDir, err := ctx.outputDir()
    if err != nil {
        out.addErr err
        return
    }

    c := cmake.new(ctx.SourceDir, ctx.SourceDir+"/_build", installDir)
    c.buildType "Release"
    c.define "CMAKE_POLICY_VERSION_MINIMUM", "3.5"

    err = c.configure()
    if err != nil {
        out.addErr err
        return
    }
    err = c.build()
    if err != nil {
        out.addErr err
        return
    }
    err = c.install()
    if err != nil {
        out.addErr err
        return
    }

    out.setMetadata "-lz"
}
```

`ctx.SourceDir` is the source checkout. `ctx.outputDir()` returns the install
directory for the current module. Build failures are reported through
`out.addErr`. Consumer metadata is set with `out.setMetadata`.

## Direct dependencies

`onRequire` declares direct dependencies only. LLAR resolves transitive
dependencies with MVS and builds dependencies before the module that requires
them.

```coffee
id "pnggroup/libpng"

fromVer "1.0.0"

onRequire (proj, deps) => {
    deps.require "madler/zlib", "v1.2.11"
}
```

A module may declare more than one direct dependency:

```coffee
onRequire (proj, deps) => {
    deps.require "test/liba", "1.0.0"
    deps.require "test/libb", "1.0.0"
}
```

A dependency version may be left empty when the formula only knows the module
name and `versions.json` has the pinned version for the current target:

```coffee
onRequire (proj, deps) => {
    deps.require "towner/depmod", ""
}
```

## Reading project files

`proj.readFile` reads files from the source project. In `onRequire`, this is
used to discover dependencies from upstream build files. The formula author is
responsible for mapping upstream package names to LLAR module ids.

```coffee
func pkgID(name string) string {
    switch name {
    case "zlib":
        return "madler/zlib"
    case "libpng":
        return "pnggroup/libpng"
    }
    return ""
}

onRequire (proj, deps) => {
    data, err := proj.readFile("CMakeLists.txt")
    if err != nil {
        return
    }

    # find_package(zlib REQUIRED) -> {name: "zlib", version: ""}
    matches := findDeps(data)

    for m in matches {
        id := pkgID(m.Name)
        if id == "" {
            continue
        }
        deps.require id, m.Version
    }
}
```

`findDeps` and `pkgID` are formula-local helpers. They are not LLAR built-ins.

For Meson projects, the same pattern applies: discover dependency names from
`meson.build`, then read `.wrap` files when the version is pinned there.

```coffee
onRequire (proj, deps) => {
    meson, err := proj.readFile("meson.build")
    if err != nil {
        return
    }

    # dependency('zlib') -> {name: "zlib", version: ""}
    matches := findDeps(meson)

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

`findWrapVersion` is also a formula-local helper. Keeping the helper local
makes the formula explicit about how upstream dependency names become LLAR
module ids.

## Building with dependencies

During `onBuild`, resolved direct dependencies are available through
`proj.Deps`. Use `ctx.outputDir(dep)` to get a dependency's install directory
and pass it to the build helper.

```coffee
onBuild (ctx, proj, out) => {
    installDir, err := ctx.outputDir()
    if err != nil {
        out.addErr err
        return
    }

    a := autotools.new(ctx.SourceDir, ctx.SourceDir+"/_build", installDir)

    for _, dep := range proj.Deps {
        depDir, err := ctx.outputDir(dep)
        if err != nil {
            out.addErr err
            return
        }
        a.use depDir
    }

    err = a.configure()
    if err != nil {
        out.addErr err
        return
    }
    err = a.build()
    if err != nil {
        out.addErr err
        return
    }
    err = a.install()
    if err != nil {
        out.addErr err
        return
    }

    out.setMetadata "-lpng"
}
```

The dependency list belongs in `onRequire`. The dependency install directories
are used in `onBuild`.

## Build metadata

Build metadata is usage information for the installed package. It is not the
dependency list and it is not `versions.json`.

For simple C/C++ libraries, metadata may be a linker flag:

```coffee
out.setMetadata "-lz"
out.setMetadata "-lpng"
```

A formula may compute metadata from the installed package:

```coffee
c.use installDir
capout => {
    exec "pkg-config", "--libs", "freetype2"
}
out.setMetadata output
```

Examples:

```text
zlib      -lz
libpng    -lpng
freetype  output of pkg-config --libs freetype2
```

## Build matrix

A formula may declare a build matrix:

```coffee
matrix Matrix{
    Require: map[string][]string{
        "arch": {"amd64", "arm64"},
        "os":   {"linux"},
    },
    Options: map[string][]string{
        "debug": {"false", "true"},
    },
}
```

LLAR turns the selected matrix values into the matrix string used by the build
cache and install directory. In a build hook, `ctx.currentMatrix()` returns the
active matrix string. Use it only when the build command itself needs to branch
on the selected matrix.

## Tests

`onTest` verifies the root build result. It reports failures through
`out.addErr` and does not emit metadata.

```coffee
onTest (ctx, proj, out) => {
    installDir, err := ctx.outputDir()
    if err != nil {
        out.addErr err
        return
    }

    testSrc := ctx.SourceDir + "/tests"
    testBuild := ctx.SourceDir + "/_testbuild"

    tc := cmake.new(testSrc, testBuild, testBuild+"/_out")
    tc.buildType "Release"
    tc.define "CMAKE_POLICY_VERSION_MINIMUM", "3.5"
    tc.use installDir

    err = tc.configure()
    if err != nil {
        out.addErr err
        return
    }
    err = tc.build()
    if err != nil {
        out.addErr err
        return
    }

    exec testBuild + "/cmtadd_check"
    if lastErr != nil {
        out.addErr lastErr
    }
}
```

`onTest` should build and run test code against the installed output, not rely
on temporary build directories created by `onBuild`.
