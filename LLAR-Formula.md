LLAR Formula
====

A formula describes how LLAR handles one module: which module it belongs to,
which source versions it covers, how direct dependencies are found, how the
project is built, and what usage information the built package exposes.

## Build a package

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

    out.setMetadata "-lz"
}
```

`ctx.SourceDir` is the source checkout. `ctx.outputDir()` is the install
directory for the current module. Build errors are reported through
`out.addErr`.

## Declare direct dependencies

```coffee
id "pnggroup/libpng"

fromVer "1.0.0"

onRequire (proj, deps) => {
    deps.require "madler/zlib", "v1.2.11"
}
```

`onRequire` declares only direct dependencies. LLAR resolves the full graph and
builds dependencies before dependents.

A module can declare more than one direct dependency:

```coffee
id "test/diamond"

fromVer "1.0.0"

onRequire (proj, deps) => {
    deps.require "test/liba", "1.0.0"
    deps.require "test/libb", "1.0.0"
}
```

A dependency version may be left empty when the formula only knows the module
name. LLAR can fill the version from `versions.json` when a matching entry
exists.

```coffee
onRequire (proj, deps) => {
    deps.require "towner/depmod", ""
}
```

## Parse CMake dependencies

```coffee
import "strings"

id "towner/cmakereq"

fromVer "1.0.0"

onRequire (proj, deps) => {
    content, err := proj.readFile("CMakeLists.txt")
    if err != nil {
        return
    }
    for _, line := range strings.Split(string(content), "\n") {
        line = strings.TrimSpace(line)
        if !strings.HasPrefix(line, "find_package(") {
            continue
        }
        inner := line[len("find_package("):]
        end := strings.IndexAny(inner, " )")
        if end <= 0 {
            continue
        }
        pkgName := strings.ToLower(inner[:end])
        deps.require "towner/" + pkgName, ""
    }
}
```

This pattern reads project files and converts upstream dependency names into
LLAR module ids.

## Parse Meson dependencies

```coffee
import "strings"

id "freetype/freetype"

fromVer "1.0.0"

onRequire (proj, deps) => {
    depMap := make(map[string]string)
    depMap["zlib"] = "madler/zlib"
    depMap["libpng"] = "pnggroup/libpng"

    data, err := proj.readFile("meson.build")
    if err != nil {
        return
    }
    content := string(data)

    needle := "dependency('"
    for {
        i := strings.index(content, needle)
        if i < 0 {
            break
        }
        content = content[i+len(needle):]
        j := strings.index(content, "'")
        if j < 0 {
            break
        }
        name := content[:j]
        content = content[j+1:]

        modPath, ok := depMap[name]
        if !ok {
            continue
        }

        wrapData, wrapErr := proj.readFile("subprojects/" + name + ".wrap")
        if wrapErr != nil {
            continue
        }

        # parse the wrap file and extract the pinned version
        ver := ...
        deps.require modPath, "v"+ver
    }
}
```

This pattern maps build-system dependency names to LLAR modules and reads
project metadata to choose versions.

## Use dependency outputs during build

```coffee
onBuild (ctx, proj, out) => {
    installDir, err := ctx.outputDir()
    if err != nil {
        out.addErr err
        return
    }

    c := cmake.new(ctx.SourceDir, ctx.SourceDir+"/_build", installDir)
    c.buildType "Release"

    for _, dep := range proj.Deps {
        depDir, err := ctx.outputDir(dep)
        if err != nil {
            out.addErr err
            return
        }
        c.use depDir
    }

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
}
```

`proj.Deps` contains dependency modules available to this build.
`ctx.outputDir(dep)` returns the install directory for a dependency. Build
helpers such as `cmake` and `autotools` can use that directory as an input
prefix.

## Emit consumer metadata

Build metadata is the information later formulae need to consume the built
package. It is not the dependency list.

```coffee
out.setMetadata "-lz"
out.setMetadata "-lpng"
```

A formula may compute metadata from installed files:

```coffee
c.use installDir
capout => {
    exec "pkg-config", "--libs", "freetype2"
}
out.setMetadata output
```

A formula may also compose metadata from dependency build results:

```coffee
onBuild (ctx, proj, out) => {
    if len(proj.Deps) > 0 {
        result, ok := ctx.buildResult(proj.Deps[0])
        if ok {
            out.setMetadata result.metadata() + " -lDR"
            return
        }
    }
    out.setMetadata "-lDR_NO_DEP"
}
```

Examples:

```text
zlib      -lz
libpng    -lpng
freetype  output of pkg-config --libs freetype2
```

Dependencies belong in `onRequire`; package usage information belongs in
`out.setMetadata`.

## Read project files during build

```coffee
id "test/readcfg"

fromVer "1.0.0"

onBuild (ctx, proj, out) => {
    data, err := proj.readFile("config.txt")
    if err != nil {
        out.addErr err
        return
    }
    out.setMetadata string(data)
}
```

`proj.readFile` can be used in both dependency discovery and build logic.

## Test the root build

```coffee
import "os"

id "test/cmaketest"

fromVer "1.0.0"

onBuild (ctx, proj, out) => {
    ...
    out.setMetadata "-lcmtadd"
}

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

`onTest` verifies the root build result. It reports failures through
`out.addErr` and does not emit metadata.

## Compare versions

Version comparison can be customized with a separate `*_cmp.gox` file.

```coffee
compareVer (a, b) => {
    return semver.Compare(a.Version, b.Version)
}
```

If no comparator file exists, LLAR uses GNU version comparison.
