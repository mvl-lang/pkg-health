# pkg-health

MVL health check package — liveness, readiness, and component health types.

## Installation

Add to your `mvl.toml`:

```toml
[dependencies]
health = { git = "https://github.com/mvl-lang/pkg-health" }
```

## Usage

```mvl
use pkg.health.{HealthReport, HealthStatus, check_component, health_to_response}
use std.runtime.{manifest}

fn health_endpoint() -> Response ! DB {
    let db = check_component("database", check_db);
    
    let status = match db.status {
        HealthStatus::Healthy => HealthStatus::Healthy,
        _ => HealthStatus::Unhealthy { reason: "database down" },
    };
    
    health_to_response(HealthReport {
        status: status,
        components: [db],
        timestamp: now(),
        version: manifest().app_version,
    })
}
```

## Features

- **Three-endpoint pattern**: `/health`, `/health/live`, `/health/ready`
- **Component health**: Check individual dependencies (DB, cache, etc.)
- **Kubernetes-compatible**: JSON format matches K8s probe expectations
- **Timing helpers**: `check_component()` measures latency automatically

## HTTP Status Codes

| Status | Code | Meaning |
|--------|------|---------|
| Healthy | 200 | All systems operational |
| Degraded | 200 | Operational but impaired |
| Unhealthy | 503 | Cannot serve traffic |

## Related

- [#806](https://github.com/LAB271/mvl_language/issues/806) — Original design ticket
- [pkg-metrics](https://github.com/mvl-lang/pkg-metrics) — Metrics
- [pkg-trace](https://github.com/mvl-lang/pkg-trace) — Distributed tracing

## License

Apache-2.0
