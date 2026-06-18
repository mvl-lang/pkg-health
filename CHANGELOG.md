# Changelog

All notable changes to pkg-health are documented here.

Format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).
Versioning follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

---

## [0.2.0] - 2026-06-18

### Changed

- Graduated `status_string`, `status_reason`, `component_to_json`, `health_to_json`,
  and `health_to_response` from implicit-total `fn` to explicit `total fn`, eliminating
  all implicit totality (`total*`) in the assurance report.
- Added `decreases` annotation to the `for` loop in `components_to_json`, making
  termination explicit and machine-verifiable.
- Added `Makefile` with `check`, `test`, `coverage`, `prove`, `assurance`, `version`,
  and `clean` targets (mirrors pkg-http convention).
- Added `.openspec/adr/` with two ADRs documenting the health-check model design and
  the totality annotation policy adopted for this package.

---

## [0.1.0] - 2026-06-10

### Added

- Initial release: `HealthStatus`, `ComponentHealth`, `HealthReport` types.
- `check_component` — wraps a check function and measures latency.
- `health_to_json` — serialises a `HealthReport` to a JSON string.
- `health_to_response` — maps a `HealthReport` to an HTTP `Response`
  (200 for Healthy/Degraded, 503 for Unhealthy).
- `elapsed_millis` — internal helper measuring wall-clock milliseconds.
