LLAR Formula
====

A formula is the `_llar.gox` file that tells LLAR how to discover direct
dependencies, build the source tree, emit package metadata, and test the
installed output.

```coffee
id "pnggroup/libpng"  # module id

fromVer "1.0.0"

onRequire (proj, deps) => {  # extract direct deps from this project
    deps.require "madler/zlib", "v1.2.11"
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

`onRequire` declares direct deps only. LLAR resolves transitives outside the
formula. `proj.Deps` is the resolved direct dependency list available to
`onBuild`. `ctx.outputDir(dep)` returns a dependency install directory.
`cmake.use` and `autotools.use` inject that directory into the build
environment.

## Build without deps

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

`ctx.SourceDir` is the source checkout. `ctx.outputDir()` is the current module
install directory. `out.addErr` reports build failure.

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

Metadata is package usage information. It is not the dependency list.

## Target Selection

Formulae do not declare a matrix schema. A formula reads the active target
selection in the places where it affects dependency selection or build
behavior:

```coffee
onRequire (proj, deps) => {
    if target.options["zlib"] == "ON" {
        deps.require "madler/zlib", "v1.3.1"
    }
}

onBuild (ctx, proj, out) => {
    debug := target.options["debug"]
    os := target.require["os"]

    if debug == "ON" {
        ...
    }
    if os == "linux" {
        ...
    }
}
```

`target.require` contains required build dimensions, such as `os`, `arch`,
libc, ABI, or toolchain. Required values are propagated through dependency
resolution. Dependencies build under the same required values, may ignore keys
they do not read, and must not select conflicting values.

`target.options` contains optional feature selections for the current module,
such as `debug`, `shared`, `zlib`, or `tests`. Options are not global
requirements. A dependency may read the same option key if it supports that
option; otherwise the option has no effect on that dependency. It is valid for
a dependency to share no option keys with its dependent.

LLAR tracks the target keys that are actually read by the formula. Keys that
are not read are not part of that formula's target selection semantics.

`defaultOptions` declares option defaults for initialization prebuilds. It is
not a target schema:

```coffee
target defaultOptions = {
    "debug": ["OFF"],
    "tests": ["OFF"],
}
```

If `defaultOptions` is absent, LLAR does not schedule initialization prebuilds
for the formula. Requested builds still work normally.

Use `filter target` to remove invalid combinations:

```coffee
filter target => {
    if target.require["os"] == "darwin" && target.require["arch"] == "mips" {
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
