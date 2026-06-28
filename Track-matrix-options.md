## Summary

LLAR needs to know which `target.options` can affect a formula. Instead of asking formula authors to declare every option, LLAR rewrites XGo AST for `target.options[...]` reads, records option keys during formula execution, and probes until the discovered option set is stable.

## Background

The starting problem is option discovery.

We considered three designs:

| Design | Problem |
|---|---|
| Explicit declaration | Formula authors must write options twice: once in declaration, once in formula logic. They also may not know the full supported option range. |
| Static analysis | Dynamic keys, helpers, loops, and normal XGo control flow make complete inference unreliable. |
| XGo AST rewrite | Tracks formula behavior directly without duplicated declarations. |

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
