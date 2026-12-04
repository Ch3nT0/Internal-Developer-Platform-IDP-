# Monolithic telemetry handoff — 2026-10-23

**Status:** template instrumentation prepared; live collection and AI Ops
acceptance remain open.

The Node.js, Python and Java Monolithic skeletons now start a separate
Prometheus HTTP server on port 9090 (`METRICS_PORT`). It exports
`http_requests_total` and `http_request_duration_seconds` histogram with
constant per-container labels `app`, `service=app`, `environment`, `version`
and bounded HTTP `status`. The generated Dockerfiles set `APP_NAME` from the
validated scaffold name, `APP_ENVIRONMENT=development`, and `APP_VERSION` from
CI's source SHA. Health probes are excluded from request metrics. An explicit
zero 500 series lets a successful scrape report no 5xx errors instead of
returning no series. Request logs carry the same identity, a UTC timestamp,
status, duration and a random request ID; query strings and headers are not
logged or used as metric labels. The application port remains 8080; the host
helper publishes only that port, so metrics need an internal trusted scrape
route before they appear in Prometheus/Grafana.

Validation:

- Node `node --test`: **3/3**, including `/health`, `/version`, metrics,
  query-string omission and SIGTERM.
- Python `unittest`: **3/3**, including metrics and query-string omission.
- Java Docker `test` stage and final image: pass; final container served
  `/health`, `/version` and `/metrics` with expected source/version labels.
- Node.js and Python Docker CI `test` stages: pass with the rendered app name.
- `promtool check metrics` accepted Node, Python and Java samples.
- Backstage renderer test for Node/Python/Java: **6/6**, including rendered
  `APP_NAME`, metrics port and metric source. TypeScript, targeted lint,
  Prettier and `git diff --check` passed. The running Backstage container's
  mounted template contains the new files; readiness returned HTTP 200.

This does not change already generated repositories or the running Python
image. The live app still reports its first source SHA and prior digest.
Thực must confirm telemetry schema, collection, retention and project
isolation before this is marked complete. A future reviewed app release must
provide a reachable internal scrape target and prove fresh request/error
samples, timestamps and source SHA correlate with Docker deployment status.

## Collection handoff review — 2026-11-01

The checked-in base Prometheus configuration has platform/host exporters;
the microservice overlay adds Kubernetes workload targets. Neither declares
a Monolithic application scrape job. The Alloy override mounts
`monitoring/alloy/microservice-logs.alloy`, so it does not establish collection
of Docker Monolithic application logs. These are source configuration checks,
not a claim that every runtime target has been inspected.

The next Monolithic release must first include the instrumented runtime. Then
Thuận and Thực must agree on a private reachable metrics route and Docker log
collection with the existing `app/service/environment/version` labels. Verify
fresh request/error/latency samples and matching release SHA before running
authenticated Analyze and report-access tests. Publishing port 9090 publicly,
assuming container metrics replace HTTP metrics, or reusing Microservice
evidence does not close this handoff. No collector or live workload was changed
in this review; AI telemetry integration for Monolithic remains open.
