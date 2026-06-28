# Proposal: Discover Formula Options with XGo AST Rewrite

## Summary

LLAR needs to know which `target.options` can affect a formula. Instead of asking formula authors to declare every option, LLAR rewrites XGo AST for `target.options[...]` reads, records option keys during formula execution, and probes until the discovered option set is stable.

## Background

The starting problem is option discovery.

LLAR needs the option set to produce cache keys, artifact keys, and prebuild candidates. We discussed three ways to get that set.

The first idea was explicit matrix declaration:

```coffee
matrix Matrix{
    Options: {
        "zlib": ["ON", "OFF"],
        "debug": ["ON", "OFF"],
    },
}
```

This was rejected as the source of truth. Formula authors would have to maintain the option list once in `matrix` and again in formula logic. It also asks formula authors to declare the full supported option range up front, even when the formula only knows how the current library reacts to selected options.

The second idea was static analysis. That was also rejected because formula code can use dynamic keys, helpers, loops, and ordinary XGo control flow.

The accepted direction is XGo AST rewrite: keep the formula body as the source of truth and let LLAR observe option reads during formula execution.

| Design | Problem |
|---|---|
| Explicit matrix declaration | Rejected. It duplicates formula logic and forces maintainers to declare a complete option range. |
| Static analysis | Rejected. It cannot reliably handle dynamic keys and normal XGo control flow. |
| XGo AST rewrite | Accepted. It tracks formula behavior directly without duplicated declarations. |

Example formula logic:

```coffee
if slices.contains(target.options["zlib"], "ON") {
    deps.require "madler/zlib", "v1.3.1"
}
```

LLAR should discover that this formula reads option `zlib`.

## Proposal

LLAR rewrites XGo AST, not Go AST.

The rewrite happens after `_llar.gox` is parsed into `github.com/goplus/xgo/ast`, and before XGo compiles that AST into generated Go source for ixgo.

```text
_llar.gox source
  -> XGo AST
  -> rewritten XGo AST
  -> generated Go source
  -> ixgo
```

The rewrite changes `target.options[key]` into `tracker.option(target.options, key)`.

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

The key expression is reused as the second argument, so it is evaluated once.

## Tracker Rule

`tracker.option` records the key and returns the same value as the original map lookup.

```go
func option(values map[string][]string, key string) []string {
    record(key)
    return values[key]
}
```

It must not change formula behavior.

## Discovering Options

One run only discovers options read on that path. LLAR probes until no new option keys appear.

1. Run formula with an initial target.
2. Record read option keys.
3. Build candidate targets from discovered keys and seeded values.
4. Run again.
5. Stop when no new option keys appear.

Example:

```coffee
if slices.contains(target.options["ssl"], "openssl") {
    if slices.contains(target.options["shared"], "ON") {
        ...
    }
}
```

A first run may discover `ssl`. Probing `ssl=openssl` can discover `shared`.

## Boundaries

- Only `target.options[...]` is tracked.
- `target.require` is not part of this proposal.
- No duplicated explicit option declaration.
- No general static analyzer.
- Values still need seeds from request, defaults, or recognized predicates.
