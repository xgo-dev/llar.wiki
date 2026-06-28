# Proposal: Discover Formula Matrix with XGo AST Rewrite

## Summary

LLAR needs the complete matrix set that a formula can produce. Requiring formula maintainers to declare that set is the wrong abstraction: a formula maintainer is usually not the upstream library author and often cannot know every supported platform, ABI, toolchain, and option combination in advance. This proposal makes formula code the source of truth. LLAR rewrites XGo AST for matrix reads, records the keys used during execution, and probes until the discovered matrix surface is stable.

## Background

The problem is matrix discovery.

LLAR needs a matrix set for cache keys, artifact keys, and prebuild candidates. We considered three designs.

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

This was rejected because it assumes the formula maintainer knows the full matrix supported by the upstream library. That is often false. Formula maintainers are not necessarily library authors. Support for platforms, ABIs, toolchains, and options is often learned by building, patching, and fixing edge cases over time. Asking the formula maintainer to provide the complete set up front makes matrix correctness depend on manual guesses.

It also duplicates formula logic. The same option still appears in the code that actually changes dependency or build behavior:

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

A static scanner cannot reliably infer the complete matrix from normal XGo control flow without becoming another interpreter.

### XGo AST Rewrite

The accepted direction is to observe formula execution. Formula code remains normal. LLAR rewrites matrix reads in XGo AST, records what is read, and probes candidate matrix values until no new matrix keys are discovered.

## Proposal

LLAR rewrites XGo AST, not Go AST and not source text.

The rewrite happens after `_llar.gox` is parsed into `github.com/goplus/xgo/ast`, and before XGo compiles that AST into generated Go source for ixgo:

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

The same pattern can be used for `target.require[key]` if required dimensions need the same observation path.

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

One run only discovers the reads on that execution path. LLAR probes until discovery is stable.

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

An initial run may discover `ssl`. Probing `ssl=openssl` can enter the nested branch and discover `shared`.

## Boundaries

- Formula code is the source of truth.
- Explicit matrix declaration is not the source of truth for the complete matrix.
- The rewrite operates on `github.com/goplus/xgo/ast`.
- The tracker records reads and preserves original lookup behavior.
- The proposal does not define a general static analyzer.
- Values still need seeds from request input, defaults, or recognized predicates.
