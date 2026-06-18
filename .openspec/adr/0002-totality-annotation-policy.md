# ADR-0002: Totality Annotation Policy

**Status:** Accepted
**Date:** 2026-06-18
**Context:** MVL infers totality for functions that have no unbounded loops and no calls to `partial fn`. These appear as `total*` (implicit) in `mvl assurance`. The question is whether pkg-health should rely on inference or annotate explicitly, mirroring the decision made in pkg-http (pkg-http ADR-0002).

## Decision

**All functions that are total must carry the explicit `total fn` keyword. No implicit totality (`total*`) is permitted in source files.**

Rationale mirrors pkg-http ADR-0002:
- Explicit annotation is a contract: the author claims termination and exhaustiveness, and the checker verifies it.
- `total fn` on a function that calls a `partial fn` is a compile error — this is the intended safety net.
- The target assurance report state is `0 implicit total`.

## Application to pkg-health

| Function | Keyword | Reason |
|---|---|---|
| `status_string` | `total fn` | Exhaustive `match`, all branches return a literal |
| `status_reason` | `total fn` | Exhaustive `match`, all branches return `Option` |
| `health_to_json` | `total fn` | Calls only `total fn` helpers |
| `components_to_json` | `total fn` | `for` loop over a finite list — bounded by list length |
| `component_to_json` | `total fn` | Calls only `total fn` helpers |
| `health_to_response` | `total fn` | Exhaustive `match`, calls `health_to_json` |
| `check_component` | `total fn ! Clock` | Calls `now()` and a pure `fn() -> Bool`; terminates because no loops |
| `make_report` | `total fn ! Clock` | Calls `now()` and `format_instant()`; terminates because no loops |

## `for` loops over finite lists

MVL's `for c in list` loop is bounded by the list length — the compiler considers it total without a `decreases` annotation (unlike `while` loops which always require `decreases`). `components_to_json` is therefore `total fn` without any additional annotation beyond the keyword itself.

## Effects are orthogonal to totality

`check_component` and `make_report` call `now()` which requires `! Clock`. This does not prevent `total fn`: effects describe which side-channels are touched, not whether the function terminates. Both functions terminate unconditionally (straight-line code, no loops), so they carry `total fn` with `! Clock` in their signature:

```mvl
pub total fn check_component(name: String, check: fn() -> Bool) -> ComponentHealth ! Clock {
    ...
}
```

The `check` parameter is `fn() -> Bool` (pure, no effects). Effectful probes must be wrapped by the caller before passing in.

## What is not applicable in pkg-health

- No `partial fn` in the final implementation — all functions terminate.
- No unbounded loops — only `for` loops over concrete lists.

## Consequences

- `make assurance` will report `0 implicit total` — use this as the merge gate.
- Any new pure helper must carry `total fn`; omitting it will appear as `total*` and fail the policy check.
- Reviewers should reject PRs that introduce implicit totality without justification.

## Connected to

- MVL Req 3 (Totality): `mvl assurance` REQ3 verifies explicit vs. implicit counts
- MVL Req 8 (Termination): `total fn` fns must have provable termination
- ADR-0001: Health check model design — all serialisation helpers are `total fn`
- pkg-http ADR-0002: Same policy, adopted here by reference
