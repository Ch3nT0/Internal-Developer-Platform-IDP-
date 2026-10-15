# Microservice infrastructure preparation evidence

Observed at 2026-10-13T09:02:21.646852+07:00 (Asia/Bangkok).

## Host and coexistence

- Ubuntu 24.04.5 LTS, Linux 6.8.0-139-generic, amd64, 8 logical CPUs.
- RAM: 24,031 MiB total; 18,095 MiB available at inspection; no swap.
- Root/Docker filesystem: 290 GiB total, 41 GiB used, 249 GiB available.
- K3s node `7405d9dfc11f` Ready; MemoryPressure/DiskPressure/PIDPressure false.
- K3s v1.37.1+k3s1, containerd 2.3.4-k3s1; 7 Argo CD pods Running/Ready.
- Argo CD đã cài trong namespace `argocd`; truy vấn
  `kubectl -n argocd get applications.argoproj.io` ngày 2026-10-13 không trả
  Application nào. K05 cần đăng ký GitOps repo và tạo Application cho từng app,
  không cần cài lại Argo CD.
- CoreDNS, metrics-server, local-path provisioner Running/Ready.
- Docker network 172.31.0.0/24; K3s pod CIDR 10.42.0.0/24; service CIDR baseline 10.43.0.0/16.
- GitHub API outbound HTTP 200; Docker Hub registry HTTP 401 with bearer challenge
  (network reachable; no push credential/namespace demonstrated).

| Docker service | Image | Published host ports | Observed state |
| --- | --- | --- | --- |
| alertmanager | prom/alertmanager:v0.28.1 | 127.0.0.1:9093->9093/tcp | Up 24 hours |
| backstage | doan-idp-backstage | 127.0.0.1:7007->7007/tcp | Up 17 hours (healthy) |
| cadvisor | gcr.io/cadvisor/cadvisor:v0.52.1 | 8080/tcp | Up 24 hours (healthy) |
| grafana | grafana/grafana:12.1.1 | 127.0.0.1:3001->3000/tcp | Up 17 hours |
| k3s | rancher/k3s:v1.37.1-k3s1 | 127.0.0.1:6443->6443/tcp, 127.0.0.1:8082->30080/tcp | Up 24 hours |
| keycloak | quay.io/keycloak/keycloak:26.3.3 | 8443/tcp, 9000/tcp, 127.0.0.1:8081->8080/tcp | Up 17 hours |
| node-exporter | prom/node-exporter:v1.9.1 | 9100/tcp | Up 24 hours |
| oidc-metadata | doan-idp-oidc-metadata | none | Up 17 hours (healthy) |
| postgres | postgres:17.6-alpine | 5432/tcp | Up 24 hours (healthy) |
| prometheus | prom/prometheus:v3.5.0 | 127.0.0.1:9090->9090/tcp | Up 24 hours |
| proxy | caddy:2.11.7-alpine | 0.0.0.0:80->80/tcp, [::]:80->80/tcp, 0.0.0.0:443->443/tcp, [::]:443->443/tcp, 443/udp, 2019/tcp | Up 17 hours |
| vault | hashicorp/vault:1.20.3 | 127.0.0.1:8200->8200/tcp | Up 24 hours |

## Selected local preparation defaults

These decisions define the local sample contract. The central owner and private
repository visibility were verified by live publication; registry values remain
pending operator input.

| Setting | Decision |
| --- | --- |
| Namespace | `demo-<application-name>`; matches restricted demo AppProject |
| App runtime/port | Node 22 HTTP sample, container 8080, `/health` |
| Service exposure | ClusterIP for initial sample; health via kubectl port-forward |
| Public ingress | No ingress controller installed; explicit Caddy route is a later deployment step |
| Storage | Stateless sample; no PVC. Existing default local-path for future stateful needs |
| Pod request/limit | Suggested starting request 100m/128Mi, limit 500m/256Mi |
| Namespace budget | Proposed quota requests 500m/512Mi; limits 2CPU/1Gi; pods 5 |
| Host ports | Existing Caddy alone owns public 80/443; no new public host port |
| Repo naming | `<name>`, `<name>-gitops`; primary branch `main` |
| Repo/image visibility | Private repositories verified; registry visibility needs operator agreement |
| Image update | Immutable source-SHA image tag; one GitOps image field to be selected at K01 |
| Kubernetes admin access | `docker exec -it doan-idp-k3s-1 kubectl ...`; kubeconfig in private Docker volume |
| Secrets | Publish, CI GitOps write, Argo read and image pull use separate scoped credentials |

Quota/LimitRange and destination namespaces are proposals, not applied resources.
Sample resource values require measurement after deployment. K05 is not complete
merely because the existing cluster is healthy.

## Credential and dependency blockers

At initial inspection, the GitHub credential and central owner were absent.
The operator subsequently configured a private token and `Ch3nT0` as central
owner. Read-only GitHub API authentication and classic `repo`/`workflow` scopes
were verified without printing the token. Backstage published two private
repositories and registered their component successfully; see
[S01 evidence](S01-MICRO.md). Docker Hub namespace and image visibility remain open.
No Actions secret provisioning or Docker Hub push is attested by this inventory.

## Reproducible read-only inspection

```sh
nproc
free -m
df -h / /var/lib/docker
docker compose ps
docker network inspect doan-idp_platform
docker volume ls --filter label=com.docker.compose.project=doan-idp
docker exec doan-idp-k3s-1 kubectl get nodes -o wide
docker exec doan-idp-k3s-1 kubectl get pods -A
docker exec doan-idp-k3s-1 kubectl get storageclass
curl -I https://api.github.com
curl -I https://registry-1.docker.io/v2/
```

Persistent volumes: postgres-data, vault-data, vault-logs, prometheus-data,
alertmanager-data, grafana-data, k3s-server, k3s-config, caddy-data, caddy-config
(each with the `doan-idp_` prefix). Public routes and private bindings are recorded
in [proxy README](../../../Platform/proxy/README.md). Private environment and
recovery secrets are deliberately excluded from this inventory.
