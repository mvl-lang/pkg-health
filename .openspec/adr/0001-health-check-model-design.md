# ADR-0001: Health Check Model Design

**Status:** Accepted
**Date:** 2026-06-18
**Context:** pkg-health provides health status types and HTTP response helpers for the Kubernetes three-endpoint probe pattern (`/health`, `/health/live`, `/health/ready`). The design question is how to model health status — flat enum vs. nested struct, and how to aggregate component health into a single report.

## Decision

**Three-type model: `HealthStatus` (enum) + `ComponentHealth` (struct) + `HealthReport` (struct).**

### `HealthStatus`

An enum with three variants — `Healthy`, `Degraded { reason }`, `Unhealthy { reason }` — chosen over a flat `(status_code, reason)` pair because:

- Exhaustive `match` on `HealthStatus` in `health_to_response` is verified at compile time; adding a new variant forces all call sites to handle it.
- `Degraded` and `Unhealthy` both carry an optional reason string without requiring an `Option` field at the struct level.
- The three-state model maps cleanly to Kubernetes probe semantics: `Healthy` and `Degraded` both return HTTP 200 (the process is alive and accepting traffic); only `Unhealthy` returns 503.

### `ComponentHealth`

A record holding `name`, `status`, and `latency_ms: Option[Int]`. The `check_component` helper wraps a caller-supplied check function, runs it, and fills `latency_ms` automatically. Component results are collected into a list and embedded in `HealthReport`.

### `HealthReport`

A flat struct (not a map) so that all serialisation happens in `health_to_json` with no dynamic dispatch. The `version` field is included by convention so probes can confirm that the expected binary is running.

## Consequences

- Adding a new `HealthStatus` variant (e.g. `Starting`) requires updating `status_string`, `status_reason`, and `health_to_response` — the compiler enforces this.
- The JSON format is hand-assembled in `health_to_json` / `components_to_json` / `component_to_json`; if `std.json.encode` is later marked `total fn`, those helpers can delegate to it.
- `check_component` inherits the caller's effect set via the `[E]` type parameter; it does not introduce new effects itself.

## Connected to

- Issue #806 — Original design ticket
- ADR-0002: Explicit `total fn` annotation policy — the serialisation helpers are all `total fn`
- pkg-http: `Response`, `Status` — `health_to_response` returns a `Response` value directly
