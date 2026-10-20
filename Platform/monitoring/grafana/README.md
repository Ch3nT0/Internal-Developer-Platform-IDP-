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
docker compose exec -T prometheus promtool check config /etc/prometheus/prometheus.yml
curl -fsS -X POST http://127.0.0.1:9090/-/reload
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

The log panel shows new lines from Alloy startup onward; it does not backfill
older Pod logs. Backstage's **Operations → Live workload** panel can still fetch
a bounded recent tail directly from Kubernetes. The dashboard does not yet show
HTTP requests, latency or CPU/memory usage because the application templates do
not expose `/metrics` and kubelet usage is not scraped. The AI Ops `errors-log`
query additionally needs JSON logs with `severity="error"`; plain text logs
remain visible in Grafana but do not satisfy that query. Keep cross-project
Grafana access separate until the remaining RBAC tasks are implemented.
