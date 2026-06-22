LLAR Formula
====

```text
pnggroup/libpng/
  versions.json
  *_cmp.gox                 # optional version comparator
  1.0.0/Libpng_llar.gox     # formula from version 1.0.0
  1.5.0/Libpng_llar.gox     # formula from version 1.5.0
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

`versions.json` provides the module path and the static dependency table.
LLAR uses it when `onRequire` is missing, returns no deps, or returns a dep
with an empty version.

```mermaid
flowchart LR
    Target["pnggroup/libpng@v1.6.47"]
    Formula["select max fromVer <= target"]
    Deps["onRequire + versions.json"]
    MVS["MVS build list"]
    Build["deps first; onBuild on cache miss"]
    Cache["installDir + metadata cache"]

    Target --> Formula --> Deps --> MVS --> Build --> Cache
```

```coffee
id "pnggroup/libpng"  # module id

fromVer "1.0.0"  # run formula from this version

func pkgID(name string) string {
    switch name {
    case "zlib":
        return "madler/zlib"
    }
    return ""
}

onRequire (proj, deps) => {  # extract direct deps from this project
    cmake, err := proj.readFile("CMakeLists.txt")
    if err != nil {
        return
    }

    # find_package(zlib REQUIRED) -> {name: "zlib", version: ""}
    matches := findDeps(cmake)

    for m in matches {
        if m.Version == "" {
            # LLAR may fill this from versions.json
        }
        id := pkgID(m.Name)
        if id == "" {
            continue
        }
        deps.require id, m.Version
    }
}

onBuild (ctx, proj, out) => {  # build this project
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

`fromVer` selects the formula: if formulae exist at `1.0.0` and `1.5.0`,
`pnggroup/libpng@1.7.0` uses the `1.5.0` formula.

`onRequire` declares direct deps only. `proj.Deps` is used during build.
`ctx.outputDir(dep)` returns a dependency install directory.

`out.setMetadata` records package usage information. It is not the dependency
list.

```coffee
c.use installDir
capout => {
    exec "pkg-config", "--libs", "freetype2"
}
out.setMetadata output
```

For Meson, the same pattern applies:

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
        deps.require pkgID(m.Name), m.Version
    }
}
```

`findDeps`, `findWrapVersion`, and `pkgID` are formula-local helpers.

## Matrix

```coffee
matrix Matrix{
    Require: map[string][]string{
        "arch": []string{"amd64", "arm64"},
        "os":   []string{"linux"},
    },
    Options: map[string][]string{
        "debug": []string{"false", "true"},
    },
}
```

`ctx.currentMatrix()` returns the active matrix string.

## Test

```coffee
onTest (ctx, proj, out) => {
    installDir, err := ctx.outputDir()
    if err != nil {
        out.addErr err
        return
    }

    tc := cmake.new(ctx.SourceDir+"/tests", ctx.SourceDir+"/_testbuild", ctx.SourceDir+"/_testbuild/_out")
    tc.use installDir
    ...

    exec ctx.SourceDir + "/_testbuild/cmtadd_check"
    if lastErr != nil {
        out.addErr lastErr
    }
}
```

## Version comparator

```coffee
compareVer (a, b) => {
    return semver.Compare(a.Version, b.Version)
}
```

Without `*_cmp.gox`, LLAR uses GNU version comparison.
