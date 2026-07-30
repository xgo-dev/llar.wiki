LLAR Module
====

A module is a package or library unit that is released, versioned, and
distributed together. Its module id comes from the upstream GitHub repository:
`github.com/<owner>/<repo>` becomes `<owner>/<repo>`. For example, the upstream
repository `github.com/madler/zlib` has the LLAR module id `madler/zlib`.

LLAR does not assign a separate package name or namespace. Formulae and
artifacts use this repository-derived module id throughout the system.

The formula store keeps one directory for each module:

```text
pnggroup/libpng/
  versions.json
  Libpng_cmp.gox           # optional version comparator
  1.0.0/
    Libpng_llar.gox        # formula from version 1.0.0
  1.5.0/
    Libpng_llar.gox        # formula from version 1.5.0
```

`versions.json` gives LLAR the module path and a fallback direct-dependency
table:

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

- `path` is the module id for this directory.
- `deps[version]` is the conservative fallback dependency list for that exact
  source version. It may intentionally use an older dependency version known
  to work throughout the selected formula range.
- If `onRequire` is missing or returns no deps, LLAR uses `deps[version]`.
- If `onRequire` returns a dep with an empty version, LLAR fills it from
  `deps[version]`.
- If the empty-version dep is not in `deps[version]`, LLAR does not invent a
  version.

`fromVer` selects one formula for a range of upstream versions. Dependency
versions can change inside that range without changing the build recipe.
`onRequire` is therefore the preferred dependency source: LLAR runs it against
the exact requested upstream version so it can read that version's build files
or lock files and stay synchronized without adding a new formula for every
dependency release. `versions.json` remains the verified conservative fallback,
not a snapshot that must always follow the newest dependency.

Module loading:

```mermaid
flowchart TD
    Target["target: pnggroup/libpng@v1.6.47"]
    Module["open module directory: pnggroup/libpng"]
    Formula["select formula: max fromVer <= target version"]
    Require{"onRequire returns deps?"}
    Static["use conservative versions.json fallback for target version"]
    Fill["fill empty dep versions from versions.json"]
    MVS["resolve full graph with MVS"]
    Order["build deps before dependents"]
    Hit{"cache hit for module/version/matrix?"}
    Cached["use cached install result"]
    Build["run onBuild: build and install into ctx.outputDir"]
    Save["save installDir + metadata"]
    Result["build result"]

    Target --> Module --> Formula --> Require
    Require -->|"no"| Static --> MVS
    Require -->|"yes"| Fill --> MVS
    MVS --> Order --> Hit
    Hit -->|"yes"| Cached --> Result
    Hit -->|"no"| Build --> Save --> Result
```

`fromVer` selects the formula. If formulae exist at `1.0.0` and `1.5.0`,
`pnggroup/libpng@1.7.0` uses the `1.5.0` formula. A target version lower than
all available `fromVer` values has no matching formula.

## Version comparator

```coffee
compareVer (a, b) => {
    return semver.Compare(a.Version, b.Version)
}
```

Without `*_cmp.gox`, LLAR uses GNU version comparison.
