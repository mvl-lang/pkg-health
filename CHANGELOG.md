# Changelog

All notable changes to pkg-health are documented here.

Format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).
Versioning follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

---

## [0.4.1] - 2026-06-22

### Changed
- Bumped pkg-http dependency v0.4.0 → v0.5.0 (pkg-http renamed `is_success` → `is_2xx`; pkg-health doesn't use that function, so no source changes).

## [0.4.0] - 2026-06-21

### Changed (BREAKING)
- Renamed `status_string` → `health_status_string` and `status_reason` → `health_status_reason` to avoid name collisions with pkg-http (cross-package symbol resolution).
- Bumped pkg-http dependency v0.3.0 → v0.4.0 (HttpMethod rename, raw HTTP only scope).

### Fixed
- Rewrote `health_test.mvl` to use proper `use` imports from the `health` module instead of the old #96 redeclaration workaround. All 16 tests now run against the real source code.

### Migration
- `pkg.health.status_string(...)` → `pkg.health.health_status_string(...)`
- `pkg.health.status_reason(...)` → `pkg.health.health_status_reason(...)`

## [0.3.0] - 2026-06-20

### Changed
- Updated to pkg-http v0.3.0 — uses renamed `HttpStatus` instead of `Status`
- Bumped `requires-mvl` to `>=0.205.0`
- Added explicit `pkg-http` dependency in mvl.toml

## [0.2.0] - 2026-06-18

### Added

- `make_report` — convenience constructor that stamps a `HealthReport` with the
  current UTC timestamp via `format_instant`; requires `! Clock`.
- `src/health_test.mvl` — 21 unit tests covering `status_string`, `status_reason`,
  `component_to_json`, `components_to_json`, `health_to_json`, and `health_to_response`.
- `Makefile` with `check`, `test`, `coverage`, `prove`, `assurance`, `version`, and
  `clean` targets (mirrors pkg-http convention).
- `.openspec/adr/` with two ADRs documenting the health-check model design and the
  totality annotation policy adopted for this package.

### Changed

- Graduated all 8 functions to explicit `total fn`, eliminating all implicit totality
  (`total*`) in the assurance report (`make assurance` now reports `8 explicit, 0 implicit`).
- Fixed pre-existing syntax errors throughout `health.mvl`: added required type
  annotations on `let` bindings, corrected struct field binding patterns in `match`
  arms (`{ reason }` → `{ reason: r }`), and fixed `Timestamp` → `Instant` type
  (the correct `std.time` type).
- Replaced non-existent `elapsed_millis` helper (used `.secs`/`.nanos` on an opaque
  `Instant` — `Instant` is `struct {}` with no public fields) with a documented
  `latency_ms: None` placeholder. Full millisecond latency requires a future
  `duration_between` builtin (tracked in #807).
- `HealthReport.timestamp` changed from `Timestamp` (undefined) to `String`
  (pre-formatted ISO 8601 UTC via `format_instant`).
- Declared `[dependencies]` in `mvl.toml` and ran `mvl add` to install the
  `pkg-http` dependency needed for `Response` and `Status` types.

---

## [0.1.0] - 2026-06-10

### Added

- Initial release: `HealthStatus`, `ComponentHealth`, `HealthReport` types.
- `check_component` — wraps a check function and measures latency.
- `health_to_json` — serialises a `HealthReport` to a JSON string.
- `health_to_response` — maps a `HealthReport` to an HTTP `Response`
  (200 for Healthy/Degraded, 503 for Unhealthy).
- `elapsed_millis` — internal helper measuring wall-clock milliseconds.
