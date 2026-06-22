LLAR Formula
====

A formula tells LLAR how to resolve and build one module.

```text
pnggroup/libpng/
  versions.json
  *_cmp.gox                 # optional version comparator
  1.0.0/
    Libpng_llar.gox         # formula from version 1.0.0
  1.5.0/
    Libpng_llar.gox         # formula from version 1.5.0
```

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

`versions.json` gives LLAR the module path and a static direct-dependency
table:

- `path` is the module id for this formula directory.
- `deps[version]` is the direct dependency list for that source version.
- If `onRequire` is missing or returns no deps, LLAR uses `deps[version]`.
- If `onRequire` returns a dep with an empty version, LLAR fills it from
  `deps[version]`.
- If the empty-version dep is not in `deps[version]`, LLAR does not invent a
  version.

Formula loading:

```mermaid
flowchart TD
    Target["target: pnggroup/libpng@v1.6.47"]
    Select["select formula: max fromVer <= target version"]
    Require{"onRequire returns deps?"}
    Static["use versions.json deps[target version]"]
    Fill["fill empty dep versions from versions.json"]
    MVS["resolve full graph with MVS"]
    Order["build deps before dependents"]
    Hit{"cache hit for module/version/matrix?"}
    Cached["use cached install result"]
    Build["run onBuild"]
    Save["save installDir + metadata"]
    Result["build result"]

    Target --> Select --> Require
    Require -->|"no"| Static --> MVS
    Require -->|"yes"| Fill --> MVS
    MVS --> Order --> Hit
    Hit -->|"yes"| Cached --> Result
    Hit -->|"no"| Build --> Save --> Result
```

`fromVer` selects the formula. If formulae exist at `1.0.0` and `1.5.0`,
`pnggroup/libpng@1.7.0` uses the `1.5.0` formula.

## Build without deps

```coffee
id "madler/zlib"        # module id

fromVer "1.0.0"         # run formula from this version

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

`ctx.SourceDir` is the source checkout. `ctx.outputDir()` is the current
module install directory. `out.addErr` reports build failure.

## Build with deps

```coffee
id "pnggroup/libpng"

fromVer "1.0.0"

onRequire (proj, deps) => {
    deps.require "madler/zlib", "v1.2.11"
}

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

`onRequire` declares direct deps only. LLAR resolves transitives with MVS.
`proj.Deps` is the resolved direct dependency list available to `onBuild`.
`ctx.outputDir(dep)` returns a dependency install directory. `cmake.use` and
`autotools.use` inject that directory into the build environment.

## Parse upstream deps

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
    cmake, err := proj.readFile("CMakeLists.txt")
    if err != nil {
        return
    }

    # find_package(zlib REQUIRED) -> {name: "zlib", version: ""}
    matches := findDeps(cmake)

    for m in matches {
        id := pkgID(m.Name)
        if id == "" {
            continue
        }
        deps.require id, m.Version
    }
}
```

`proj.readFile` reads from the source project. `findDeps` and `pkgID` are
formula-local helpers; LLAR does not guess how an upstream name maps to a
module id.

For Meson, read `meson.build`, then read `.wrap` if the version is pinned
there:

```coffee
onRequire (proj, deps) => {
    meson, err := proj.readFile("meson.build")
    if err != nil {
        return
    }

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

## Metadata

```coffee
out.setMetadata "-lz"
out.setMetadata "-lpng"
```

or:

```coffee
c.use installDir
capout => {
    exec "pkg-config", "--libs", "freetype2"
}
out.setMetadata output
```

Metadata is package usage information. It is not the dependency list and it is
not `versions.json`.

## Matrix

```coffee
matrix require = {
    "arch": ["amd64", "arm64"],
    "os": ["linux"],
    "lang": ["c"],
}, options = {
    "debug": ["OFF", "ON"],
    "tests": ["OFF", "ON"],
}
```

`require` is propagated to dependencies. `options` belongs to the current
module. LLAR uses the active matrix string in the build cache key and install
directory. `ctx.currentMatrix()` returns that string inside build/test hooks.

Use `filter matrix` to remove invalid combinations:

```coffee
filter matrix => {
    if matrix.require["os"] == "darwin" && matrix.require["arch"] == "mips" {
        return false
    }
    return true
}
```

## Test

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

`onTest` verifies the installed output. It reports failures through
`out.addErr` and does not emit metadata.

## Version comparator

```coffee
compareVer (a, b) => {
    return semver.Compare(a.Version, b.Version)
}
```

Without `*_cmp.gox`, LLAR uses GNU version comparison.
