# Proposal: Discover Formula Matrix by Execution

## Summary

LLAR needs the complete matrix set that a formula can produce. Requiring
formula maintainers to declare that set is the wrong abstraction: a formula
maintainer is usually not the upstream library author and often cannot know
every supported platform, ABI, toolchain, and option combination in advance.
This proposal makes formula code the source of truth.

The initial design rewrote XGo AST for matrix reads. The current design keeps
the same runtime-observation model but instruments generated Go SSA instead.

## Background

The problem is matrix discovery.

LLAR needs a matrix set for cache keys, artifact keys, and prebuild candidates.
We considered three designs.

### Explicit Matrix Declaration

One option was to ask formula authors to declare the matrix directly:

```coffee
matrix Matrix{
    Require: {
        "os": ["linux"],
        "arch": ["amd64", "arm64"],
    },
    Options: {
        "zlib": ["ON", "OFF"],
        "debug": ["ON", "OFF"],
    },
}
```

The explicit declaration was later removed because it assumes the formula
maintainer knows the full matrix supported by the upstream library. That is
often false. Formula maintainers are not necessarily library authors. Support
for platforms, ABIs, toolchains, and options is often learned by building,
patching, and fixing edge cases over time. Asking the formula maintainer to
provide the complete set up front makes matrix correctness depend on manual
guesses.

It also duplicates formula logic. The same option still appears in the code
that actually changes dependency or build behavior:

```coffee
if slices.contains(target.options["zlib"], "ON") {
    deps.require "madler/zlib", "v1.3.1"
}
```

### Static Analysis

Static analysis was also rejected. Simple reads are easy:

```coffee
target.options["zlib"]
```

But formula code can use helpers, branches, loops, and dynamic keys:

```coffee
key := pickOption()
target.options[key]
```

A static scanner cannot reliably infer the complete matrix from normal XGo
control flow without becoming another interpreter.

### XGo AST Rewrite

The accepted direction was to observe formula execution. Formula code remains
normal. LLAR initially rewrote matrix reads in XGo AST, recorded what was read,
and probed candidate matrix values until no new matrix keys were discovered.

## Initial Proposal

LLAR rewrites XGo AST, not Go AST and not source text.

The rewrite happens after `_llar.gox` is parsed into
`github.com/goplus/xgo/ast`, and before XGo compiles that AST into generated
Go source for ixgo:

```text
_llar.gox source
  -> XGo AST
  -> rewritten XGo AST
  -> generated Go source
  -> ixgo
```

The rewrite changes matrix reads into tracker calls:

```coffee
target.options[key]
```

becomes:

```coffee
tracker.option(target.options, key)
```

The same pattern can be used for `target.require[key]` if required dimensions
need the same observation path.

## AST Rewrite

Original:

```coffee
target.options["zlib"]
```

```text
IndexExpr
  X:
    SelectorExpr
      X:   Ident("target")
      Sel: Ident("options")
  Index:
    BasicLit("zlib")
```

Rewritten:

```coffee
tracker.option(target.options, "zlib")
```

```text
CallExpr
  Fun:
    SelectorExpr
      X:   Ident("tracker")
      Sel: Ident("option")
  Args:
    SelectorExpr
      X:   Ident("target")
      Sel: Ident("options")
    BasicLit("zlib")
```

Dynamic key:

```coffee
target.options[pickKey()]
```

```text
IndexExpr
  X:
    SelectorExpr
      X:   Ident("target")
      Sel: Ident("options")
  Index:
    CallExpr
      Fun: Ident("pickKey")
```

Rewritten:

```coffee
tracker.option(target.options, pickKey())
```

```text
CallExpr
  Fun:
    SelectorExpr
      X:   Ident("tracker")
      Sel: Ident("option")
  Args:
    SelectorExpr
      X:   Ident("target")
      Sel: Ident("options")
    CallExpr
      Fun: Ident("pickKey")
```

The key expression is reused as the tracker argument, so it is evaluated once.

## Tracker Rule

The tracker records the key and returns the original map lookup result.

```go
func option(values map[string][]string, key string) []string {
    record(key)
    return values[key]
}
```

The tracker must not change formula behavior.

## Matrix Discovery

One run only discovers the reads on that execution path. The original probe
design repeated discovery until it became stable.

1. Run the formula with an initial matrix.
2. Record matrix keys read by tracker calls.
3. Build candidate matrices from discovered keys and seeded values.
4. Run the formula again with candidate matrices.
5. Repeat until a full probing round discovers no new keys.

Example:

```coffee
if slices.contains(target.options["ssl"], "openssl") {
    if slices.contains(target.options["shared"], "ON") {
        ...
    }
}
```

An initial run may discover `ssl`. Probing `ssl=openssl` can enter the nested
branch and discover `shared`.

## Initial Boundaries

- Formula code is the source of truth.
- Explicit matrix declaration is not the source of truth for the complete
  matrix.
- The rewrite operates on `github.com/goplus/xgo/ast`.
- The tracker records reads and preserves original lookup behavior.
- The proposal does not define a general static analyzer.
- Values still need seeds from request input, defaults, or recognized
  predicates.

## Design Adjustment

The XGo AST rewrite worked for direct reads, but complete coverage required
handling more than one `IndexExpr` shape:

- a Require or Options map may be assigned to another variable;
- the map may be passed through a helper or returned from one;
- map index expressions have single-value and comma-ok forms;
- an `IndexExpr` may refer to a map, slice, array, or string;
- preserving evaluation order requires parent-context-aware rewrites.

Following aliases and helper arguments in AST would reintroduce the data-flow
analysis that runtime observation was intended to avoid. Generated Go SSA
already provides resolved call targets, concrete types, and normalized
`ssa.Lookup` instructions. The observation point therefore moved from XGo AST
to Go SSA.

## Current Design

### Pipeline

```text
_llar.gox source
  -> generated Go source
  -> ixgo LoadFile builds Go SSA
  -> tracker inserts SSA calls
  -> ixgo interpreter
```

Instrumentation runs after the SSA builder finishes and before
`Context.NewInterp`. It does not modify XGo AST or ixgo.

### SSA Instrumentation

Consider a formula helper:

```coffee
func read(values map[string][]string, key string) []string {
    return values[key]
}

options := target.options
_ = read(options, "shared")
```

The tracker inserts:

```text
options = target.Options()
__internalOptionsTracker(options)

read(options, "shared"):
    __internalLookupTracker(options, "shared")
    value = lookup options["shared"]
```

`__internalOptionsTracker` and `__internalRequireTracker` register the
runtime identity of maps returned by the target accessors.
`__internalLookupTracker` observes each matching `ssa.Lookup` before the
original lookup executes.

Map identity survives assignment and function arguments. A lookup inside a
helper therefore remains associated with Options or Require. An ordinary map
passed to the same helper has a different identity and is ignored.

### Probe

`LoadFS` temporarily replaces the target with fresh non-nil empty Require and
Options maps, then executes `OnRequire` and `OnBuild`.

```coffee
if slices.contains(target.options["zlib"], "ON") {
    ...
}
shared := slices.contains(target.options["shared"], "ON")
```

The empty lookups return no selected value, but the tracker records `zlib` and
`shared` before the hook succeeds or fails. Probe panics are isolated between
hooks, and the original target is restored afterward.

`Filter` is intentionally not executed during probe. It validates the real
selected target later in module loading.

### Result

The current tracker records keys only:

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

The discovered keys are used later to fill same-named selected values into
Require or Options. The real target is then injected before `Filter` and the
real `OnRequire` execution.

```text
LoadFS: discover keys with fake target
  -> fill selected values by key
  -> inject real target
  -> Filter
  -> OnRequire
```

The tracker does not infer every value accepted by a formula.

### Current Boundaries

The current tracker covers direct lookups, aliases, helper parameters and
returns, dynamic keys, comma-ok lookups, closures, interfaces, structs, map
pointers, and named map types with the same underlying type.

It does not currently follow a matrix map copied into a new map, observe keys
read only through map iteration, or instrument lookups inside functions without
an SSA body.
