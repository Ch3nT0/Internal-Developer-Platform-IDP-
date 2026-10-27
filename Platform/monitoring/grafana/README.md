# Microservice dashboard

The provisioned **Microservices / K3s** dashboard has an **Application namespace**
selector for `demo-*` namespaces. It shows ready/desired replicas, running Pods,
Pod readiness and phase, container restarts, and recent Pod logs. New application namespaces
appear automatically after the next Prometheus scrape and Grafana variable
refresh. Open Grafana at the configured `GRAFANA_URL`, then **Dashboards →
Microservices → Microservices / K3s**. The direct dashboard path is
`/d/microservices-k3s/microservices-k3s`.

From `END/Platform`, install the read-only Kubernetes state exporter and reload
Prometheus after updating this repository:

```sh
docker compose exec -T k3s kubectl apply -f - < k3s/microservice-metrics.yaml
docker compose exec -T k3s kubectl -n platform-monitoring rollout status deployment/microservice-kube-state-metrics
sh k3s/provision-microservice-metrics-reader.sh
docker compose -f docker-compose.yml -f k3s/compose-prometheus-microservice-metrics.yml run --rm --no-deps --entrypoint /bin/promtool prometheus check config /etc/prometheus/prometheus.yml
docker compose -f docker-compose.yml -f k3s/compose-prometheus-microservice-metrics.yml up -d --force-recreate prometheus
sh k3s/provision-microservice-log-reader.sh
docker compose -f docker-compose.yml -f aiops/compose.aiops.yml up -d alloy
docker compose restart grafana
```

Prometheus reaches the exporter through `k3s:30091` on the private Compose
network. No host port is published for it. The exporter reads Pods and
Deployments, never Secrets; Prometheus keeps only namespace-labelled `demo-*`
series from this job. Alloy uses a dedicated token that can discover Pod
metadata cluster-wide but can read Pod logs only in labelled demo app
namespaces. `bootstrap-microservice-app.sh` adds the namespaced binding for
new apps. Loki and Alloy stay on the private Compose network. Verify
`up{job="microservice-kube-state-metrics"} == 1`
and `kube_deployment_status_replicas_available{namespace="demo-<app>"}` in
Prometheus before troubleshooting Grafana.

Application metrics use a separate least-privilege path. The provisioner finds
only namespaces whose `demo-<app>` name and `app.kubernetes.io/part-of` label
agree, then selects Services with the exact template annotations, metrics port
and app label. It writes file-discovery targets and grants the Prometheus
ServiceAccount `get services/proxy` for those exact Service names in each app
namespace. It has no discovery permission, Secret access or access in
`argocd`; Prometheus and its token remain on the private Compose network and
loopback host port. Its non-secret file_sd targets are mounted as a directory,
so the provisioner's atomic replacement becomes visible to the running
Prometheus process at the next 30-second refresh. An individual file bind mount
would retain the old inode. Token/CA rotation still requires recreating
Prometheus. Set `PROVISION_MICROSERVICE_METRICS=true` when running the protected
operator `bootstrap-microservice-app.sh` to provision initial targets after the
Application is Healthy; a monitoring failure only emits a warning and does not
turn healthy app delivery into failure. Backstage receives no kubeconfig or
cluster-wide permission. Rerun the provisioner after later service additions/
removals; each run rebuilds exact grants and revokes stale managed RBAC. Then
check `up{job="microservice-app-metrics"}` and
`http_requests_total{app="<app>",service="<service>"}`.

Before calling Analyze, also compare the emitted `environment` label with the
authorized project registry. `APP_ENVIRONMENT` must match the registry value
selected at scaffolding, not an assumed production default. A target can be up
while project-scoped queries return missing data when these labels disagree.
Check the selector with app, service **and environment**, then validate request
and duration series after at least two scrapes. Existing series with the old
environment can remain in the historical time window after a correction.

The log panel shows new lines from Alloy startup onward; it does not backfill
older Pod logs. Backstage's **Operations → Live workload** panel can still fetch
a bounded recent tail directly from Kubernetes. The dashboard does not yet show
CPU/memory usage because kubelet usage is not scraped. The app template exposes
HTTP metrics; the live k05-rbac-1019a target and authenticated healthy analysis
were verified on 2026-10-27 (see APP_MONITORING evidence). That normal HTTP
acceptance does not prove project-scoped Grafana access or CPU/memory usage.
Granting `nodes/proxy` would expose node-wide kubelet data across projects, so
it is deliberately not part of this source change. A namespace-filtering
collector and monitoring access policy must be approved before the AI03 CPU and
memory queries can be accepted at runtime. The AI Ops `errors-log`
query additionally needs JSON logs with `severity="error"`; plain text logs
remain visible in Grafana but do not satisfy that query. Keep cross-project
Grafana access separate until the remaining RBAC tasks are implemented.

For a non-cluster integration check, run
`sh monitoring/prometheus/tests/run-template-prometheus-fixture.sh` from
`Platform`. It builds the real Node template, scrapes it with Prometheus 3.5,
checks request/error/latency and missing-series PromQL behavior, and removes its
dedicated containers, network and image on exit. It uses loopback ports 18080
and 19090 and must not be reported as live K3s acceptance.
The script also runs the focused backend integration test so the real
`TelemetryAdapters.collect` implementation, rather than only hand-issued
PromQL, must classify available HTTP metrics and missing resource metrics.

For accelerated incident-signal checks, run
`sh monitoring/prometheus/tests/run-seeded-incidents-fixture.sh`. Its separate
test-only harness emits one bounded 500 and one delayed response, then verifies
baseline/error/latency/recovery PromQL over six-second windows. It never adds
fault routes to the production template. The test also checks missing-series
behavior and only simulates the `>120s` freshness comparison with a future
evaluation timestamp; it does not claim a real stale target or AI analysis.

Both fixture scripts also exercise the production telemetry-to-report classes
with a deterministic schema-valid model transport. To additionally evaluate
the configured local Ollama model through a temporary loopback proxy, use
`AI_OPS_RUN_OLLAMA=1 sh <fixture-script>`. This requires the existing
`doan-idp_platform` network and Ollama service. A model timeout, incomplete
response or invalid evidence is a failed evaluation; the script does not turn
it into a pass. The proxy is removed by the same cleanup trap.
