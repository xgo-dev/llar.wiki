LLAR Formula
====

A formula describes how LLAR handles one module: which module it belongs to,
which source versions it covers, how direct dependencies are found, how the
project is built, and what usage information the built package exposes.

## Build a package with no dependencies

```coffee
id "madler/zlib"  # module id

fromVer "1.0.0"  # run formula from this version

onBuild (ctx, proj, out) => {  # build this project
    installDir, err := ctx.outputDir()
    if err != nil {
        out.addErr err
        return
    }

    c := cmake.new(ctx.SourceDir, ctx.SourceDir+"/_build", installDir)
    c.buildType "Release"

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

    # Consumer metadata for later formulae.
    out.setMetadata "-lz"
}
```

## Build a package with declared dependencies

```coffee
id "pnggroup/libpng"

fromVer "1.0.0"

onRequire (proj, deps) => {  # declare direct deps
    deps.require "madler/zlib", "v1.2.11"
}

onBuild (ctx, proj, out) => {
    installDir, err := ctx.outputDir()
    if err != nil {
        out.addErr err
        return
    }

    a := autotools.new(ctx.SourceDir, ctx.SourceDir+"/_build", installDir)

    # LLAR builds dependencies first. The formula receives dependency modules
    # in proj.Deps and asks LLAR for their install directories.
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

## Discover dependencies from source files

```coffee
id "DaveGamble/cJSON"

fromVer "v1.0.0"

onRequire (proj, deps) => {  # extract direct deps from this project
    cmake := proj.readFile("CMakeLists.txt")

    # find_package(re2c 2.0 REQUIRED)  -> {name: "re2c", version: "2.0"}
    # find_package(zlib REQUIRED)      -> {name: "zlib", version: ""}
    matches := findDeps(cmake)

    for m in matches {
        if m.Version == "" {
            # The formula can map a dependency name to a default or pinned
            # version before passing it to LLAR.
            ...
        }
        deps.require(pkgID(m.Name), m.Version)
    }
}
```

`onRequire` only declares direct dependencies. LLAR resolves the full module
graph and decides the build order.

## Emit consumer metadata

Build metadata is the information later formulae need to consume the built
package. It is not the dependency list.

```coffee
out.setMetadata "-lz"
out.setMetadata "-lpng"
```

A formula may also compute metadata from installed files:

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

Dependencies belong in `onRequire`; package usage information belongs in
`out.setMetadata`.
