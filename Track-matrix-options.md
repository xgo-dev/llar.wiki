# Proposal: Discover Formula Matrix by Execution

## Summary

LLAR discovers the Require and Options keys used by a formula instead of asking
the formula author to maintain a separate matrix declaration. Formula code
remains unchanged. LLAR instruments the generated Go SSA, runs the formula
hooks with an empty target, and records the matrix keys that are actually read.

## Background

The original formula model separated the possible build matrix from the active
target selection. A formula declared the possible matrix values, while
callbacks read the selected values through `target`.

As the formula model evolved, `defaults` became a prebuild hint rather than a
schema of legal values, and the keys actually read through `target` became the
formula's matrix semantics. This created the need to discover those reads.

## Options Considered

### 1. Explicit Matrix Declaration

The original design represented the possible build space directly:

```coffee
matrix Matrix{
    Require: {
        "os": ["linux", "darwin"],
        "arch": ["amd64", "arm64"],
    },
    Options: {
        "shared": ["ON", "OFF"],
        "ssl": ["openssl", "boringssl"],
    },
}
```

The explicit block was later removed because it assumes the formula maintainer
knows the full matrix supported by the upstream library. That is often false.
Formula maintainers are not necessarily library authors, and support for
platforms, ABIs, toolchains, and options is often learned by building,
patching, and fixing edge cases over time. Requiring the complete set up front
makes matrix correctness depend on manual guesses.

It also duplicates formula logic. The same option still appears in the code
that changes dependency or build behavior:

```coffee
if slices.contains(target.options["ssl"], "openssl") {
    ...
}
```

### 2. Static Data-Flow Analysis

Find every value derived from `target.require` or `target.options` and follow
it through the program.

Direct reads are easy:

```coffee
target.options["shared"]
```

Normal formula code can also pass the map through aliases and helpers:

```coffee
func enabled(values map[string][]string, key string) bool {
    return slices.contains(values[key], "ON")
}

options := target.options
_ = enabled(options, "shared")
```

A complete analysis would need to follow parameters, returns, closures,
interfaces, memory stores, and dynamic calls. Shared helpers can also receive
both matrix maps and ordinary maps, so a context-insensitive analysis produces
false matches. This approach was rejected as the primary mechanism.

### 3. XGo AST Rewrite

The first runtime-observation design rewrote:

```coffee
target.options[key]
```

into a tracker call that recorded the key and returned the original value:

```coffee
trackOptions(target.options, key)
```

This kept formula behavior observable at runtime and avoided requiring an
explicit declaration. It was initially selected.

## Design Adjustment

The AST rewrite handled direct reads, but complete coverage required much more
than replacing one `IndexExpr`:

- an Options or Require map may be assigned to another variable;
- the map may be passed through a helper or returned from one;
- map index expressions have single-value and comma-ok forms;
- an `IndexExpr` may refer to a map, slice, array, or string;
- preserving evaluation order requires parent-context-aware rewrites.

Solving these cases in XGo AST would reintroduce type and data-flow analysis.
The generated Go SSA already contains resolved call targets, concrete types, and
normalized `ssa.Lookup` instructions, so tracking moved from XGo AST to Go SSA.

## Current Design

### Pipeline

```text
_llar.gox source
  -> generated Go source
  -> ixgo LoadFile builds Go SSA
  -> tracker inserts SSA calls
  -> ixgo interpreter
```

The tracker runs after the SSA builder finishes and before
`Context.NewInterp`. It does not modify XGo AST or ixgo.

### SSA Instrumentation

Consider:

```coffee
func read(values map[string][]string, key string) []string {
    return values[key]
}

options := target.options
_ = read(options, "shared")
```

The tracker inserts three synthetic external calls:

```text
options = target.Options()
__internalOptionsTracker(options)

read(options, "shared"):
    __internalLookupTracker(options, "shared")
    value = lookup options["shared"]
```

`__internalOptionsTracker` and `__internalRequireTracker` register the
runtime identity of maps returned by the target accessors.
`__internalLookupTracker` runs before each matching `ssa.Lookup`.

Map identity survives assignment and function arguments, so the lookup inside
`read` is still associated with Options. A normal map passed to the same
helper has a different identity and is ignored. The original lookup remains
unchanged.

### Probe

`LoadFS` temporarily replaces the formula target with fresh non-nil empty
Require and Options maps, then executes `OnRequire` and `OnBuild`.

```coffee
if slices.contains(target.options["zlib"], "ON") {
    ...
}
shared := slices.contains(target.options["shared"], "ON")
```

The empty lookups return no selected value, but the tracker records the
`zlib` and `shared` keys before the hook succeeds or fails. Probe panics are
isolated between hooks, and the original target is restored afterward.

`Filter` is intentionally not executed during probe. It validates a real
selected target later in module loading.

### Result and Value Filling

The tracker records keys only:

```go
Matrix{
    Require: map[string][]string{
        "os": nil,
    },
    Options: map[string][]string{
        "shared": nil,
        "ssl":    nil,
    },
}
```

The discovered keys classify values from the selected flat matrix. A later
module-loading step copies same-named values into Require or Options, merges
defaults, injects the real target, and then executes `Filter` and the real
`OnRequire`.

```text
LoadFS: discover keys with fake target
  -> fill selected values by key
  -> inject real target
  -> Filter
  -> OnRequire
```

The tracker does not infer every value accepted by a formula.

## Boundaries

The current tracker covers:

- direct Require and Options lookups;
- aliases and helper parameters or returns;
- dynamic keys and comma-ok lookups;
- closures, interfaces, structs, and map pointers;
- named map types with the same underlying type;
- the same helper receiving both matrix maps and ordinary maps.

The current tracker does not cover:

- a matrix map copied into a new map, such as with `maps.Clone`;
- keys read through map iteration rather than `ssa.Lookup`;
- lookups performed inside functions without an SSA body.

These cases are separate extensions. They do not change the key-only result or
the value-filling boundary.
