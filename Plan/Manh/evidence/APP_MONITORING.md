# App monitoring in Backstage

**Date:** 2026-10-20. **Status:** Partial; live workload view, Kubernetes state
dashboard and new Pod log collection deployed; app HTTP/resource metrics remain open.

The Operations page and each authorized Component's Operations tab show a
separate **Live workload** card. It reads the selected service's Deployment
desired/ready/available replicas and Pods' phase, readiness and restart count
from the current K3s API. The user can refresh and request the selected Pod's
recent log tail. This card is separate from the **Analyze** button: AI Ops still
reports `missing` when Prometheus/Loki have no app telemetry.

The backend authenticates a Backstage user and resolves the app through the
protected project registry before issuing a Kubernetes request. It derives the
namespace from the registry, accepts only registered service names, and
checks the requested Pod against a namespaced list and service label before
reading logs. The observer has `get` on `pods/log` only in labelled app
namespaces; it cannot read Secrets or Pods/logs in `argocd`. Log responses are
bounded to 100 lines/64 KiB and passed through the existing secret redactor.
They are fetched on demand, not written to the report database.

Validation on the current `k05-rbac-1019a` app:

| Check | Result |
| --- | --- |
| Backend authorization/path/redaction tests | 4/4 passed |
| Repository TypeScript and Backstage image build | passed |
| Backstage with Kubernetes Compose overlay | healthy |
| K3s observer `pods/log` in app namespace / `argocd` | yes / no |
| Admin Keycloak browser session | Deployment 1/1, Pod Running, recent logs opened |
| Unrelated user B with authenticated Backstage token | status and logs both HTTP 403 |

The temporary live browser harness was removed after validation and did not
save credentials, browser state, screenshots or log bodies. The test's first
raw `fetch` returned 401 because it omitted the Backstage token; rerunning
with the authenticated request token verified the intended 403 boundary.

The **Microservices / K3s** Grafana dashboard is provisioned from
`Platform/monitoring/grafana/provisioning/dashboards/json/microservices.json`.
The Prometheus K3s exporter target was UP. For `demo-k05-rbac-1019a`, live
Prometheus queries returned one available/desired replica, one Running/Ready
Pod and zero container restarts over one hour. Grafana's dashboard API listed
the provisioned dashboard. Alloy forwarded one harmless probe line from the
current app Pod; a Loki query for its namespace returned one stream and one
line with app/service/environment/pod labels. The log body and credentials
were not saved to evidence. The log reader can get Pod logs in the demo app
namespace but not `argocd`, and cannot read Secrets. See
`Platform/monitoring/grafana/README.md` for the dashboard path and checks.

The app's `/metrics` currently returns 404. Prometheus still has no app HTTP
request/latency or CPU/memory usage series. The AI Ops `errors-log` query also
remains missing when the app emits no JSON log with `severity="error"`; new
plain text Pod log lines are visible in Grafana. It must not infer that a
missing series means the app is healthy. Older logs remain available on demand
through Backstage's Live workload panel.
