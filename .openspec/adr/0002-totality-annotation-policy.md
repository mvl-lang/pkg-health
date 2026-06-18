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
| `components_to_json` | `total fn` | `for` loop over a finite list with `decreases` |
| `component_to_json` | `total fn` | Calls only `total fn` helpers |
| `health_to_response` | `total fn` | Exhaustive `match`, calls `health_to_json` |
| `check_component` | `fn` | Calls a caller-supplied `fn() -> Bool ! E`; callee totality is unknown |
| `elapsed_millis` | `fn` | Calls `now()`, an effectful function; declared without effect annotation |

## `decreases` on `for` loops

MVL requires an explicit `decreases` expression on any loop inside a `total fn` to make termination machine-verifiable. For a `for c in components` loop, the bound is `components.len()` — the list shrinks by one element per iteration.

```mvl
total fn components_to_json(components: List[ComponentHealth]) -> String {
    ...
    for c in components decreases components.len() {
        ...
    }
    ...
}
```

## What legitimately stays as `fn` in pkg-health

- `check_component` — the generic `check: fn() -> Bool ! E` parameter may itself be a `partial fn`; the caller decides.
- `elapsed_millis` — calls `now()` which carries a time-read effect; totality annotation requires the effect to be declared in the signature. This is a pending clean-up item (#TBD).

## Consequences

- `make assurance` will report `0 implicit total` — use this as the merge gate.
- Any new pure helper must carry `total fn`; omitting it will appear as `total*` and fail the policy check.
- Reviewers should reject PRs that introduce implicit totality without justification.

## Connected to

- MVL Req 3 (Totality): `mvl assurance` REQ3 verifies explicit vs. implicit counts
- MVL Req 8 (Termination): `total fn` fns must have provable termination
- ADR-0001: Health check model design — all serialisation helpers are `total fn`
- pkg-http ADR-0002: Same policy, adopted here by reference
