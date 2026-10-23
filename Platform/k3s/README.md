# K3s and Argo CD Baseline

Compose runs a pinned, single-node K3s server with durable state. Traefik runs
inside the cluster as a NodePort service on 30081; ServiceLB stays disabled, so
Kubernetes does not claim public 80/443. Caddy terminates public HTTPS and
forwards app hostnames to Traefik. The API and Argo CD NodePort are published
on loopback only. The node name is fixed as `k3s` so a Compose recreation does
not orphan workloads under a new Docker container ID. Apply
`traefik-config.yaml` before recreating K3s so the packaged chart installs
with the private NodePort configuration. That config also publishes the Caddy
host IP as Traefik's Ingress status endpoint; without it, the intentional
NodePort Service has no load-balancer address and Argo leaves otherwise healthy
Ingress applications in `Progressing`.

New apps rendered by the Backstage multi-service template include their own
Ingress and Traefik strip-prefix Middleware in the shared GitOps app path.
The public proxy routes `/apps/*` on `PUBLIC_HOST` to Traefik. After K05
bootstraps an app, its public services use
`https://<PUBLIC_HOST>/apps/<app>/<service>/health`; `api` is public by
default, other service names remain internal unless explicitly enabled in the
wizard. The older `k03live-1014b` and `thuc-live-1015` deployments and their
one-off hostname routes were removed; their GitHub repositories and shared
GitOps history remain for comparison.

The one-shot `argocd-bootstrap` service applies the exact Argo CD version in
`docker-compose.yml`, then applies `argocd-project.yaml`. It is safe to rerun:

```sh
docker compose run --rm argocd-bootstrap
docker compose exec k3s kubectl get nodes
docker compose exec k3s kubectl -n argocd get pods
```

Baseline requirements:

- reserve pod/service CIDRs that do not overlap Docker networks
- keep Kubernetes API private
- configure ingress so it does not bind public 80/443 directly
- replace the central repository owner placeholder before creating Applications
- restrict AppProjects by repository, namespace, and resource kind
- validate restart persistence and resource pressure behavior

For an app whose initial images already exist, run the idempotent app bootstrap
with `APP_NAME`, `GITOPS_REPO_URL`, `EXPECTED_GITOPS_REPO_URL`,
`GITOPS_REPO_SLUG`, `GITOPS_REPO_USERNAME`, `GITOPS_REPO_PASSWORD` and
`DOCKERHUB_ACCOUNT`, `ARGO_REPO_SSH_PRIVATE_KEY_FILE` set. The username/password are used only for
GitHub API preflight checks; Argo reads the repository with the separate
read-only SSH deploy key. Keep both credentials out of command arguments and
Git. See `bootstrap-microservice-app.sh`.

Create the shared repository's read-only SSH deploy key with
`provision-argocd-repo-read-key.sh`. Keep its output path under `.secrets` and
mount that file when running the app bootstrap. Configure Keycloak OIDC and
Argo's default-deny policy with `configure-argocd-access.sh`; pass the client
secret by protected file. Project reader groups must remain empty until the
backend has an audited immutable `createdBySub` mapping. Export the matching
full project record from the authenticated registry to a mode-0600 file and
pass it as `PORTAL_PROJECT_RECORD_FILE` to
`provision-argocd-project-reader.sh`. The provisioner verifies its app, issuer,
state and immutable Keycloak UUID before changing membership. Supply the
Keycloak operator password only through a mode-0600
`KEYCLOAK_ADMIN_PASSWORD_FILE`.

For an operator on this Compose host, export one record without displaying its
JSON. Validate `APP` first, source the protected Compose environment, and pipe
the single registry row directly into an ignored file:

```bash
set -euo pipefail
APP=<app>
printf %s "$APP" | grep -Eq '^[a-z][a-z0-9]*(-[a-z0-9]+)*$'
set -a; . ./.env; set +a
umask 077
docker compose exec -T postgres psql -X -qAt -U "$POSTGRES_USER" \
  -d backstage -v ON_ERROR_STOP=1 \
  -c "copy (select data from \"portal-registry\".portal_projects where app_name = '$APP') to stdout" \
  | jq -ce --arg app "$APP" 'select(.appName == $app)' \
  | install -m 600 /dev/stdin ".secrets/$APP-project.json"
test "$(wc -l < ".secrets/$APP-project.json")" -eq 1
```

Run this only after the app name has passed the shown DNS-label validation;
the output stays in `.secrets` and must not be copied into logs or evidence.

## Backstage Kubernetes status (read-only)

From `END/Platform`, provision the dedicated observer and start Backstage with
the observer override:

```sh
sh k3s/provision-backstage-kubernetes-observer.sh
docker compose -f docker-compose.yml -f k3s/compose-backstage-kubernetes.yml up -d --build backstage
```

The script creates a ServiceAccount in `backstage-observer`, a ClusterRole with
Pod, Service, Deployment and ReplicaSet `get/list/watch` plus Pod log `get`, and
RoleBindings only in labelled `demo-<app>` namespaces. The Operations page uses
this account for live workload status and bounded recent logs after checking
the caller against the project registry. It verifies that the account cannot
read Secrets or Argo CD Pods. Its token and the K3s CA are written under the
ignored `.secrets` directory; do not print them or mount the cluster-admin
kubeconfig into Backstage. Run the same override on later Compose updates.
A base-file-only recreate drops the Kubernetes config and observer mounts,
causing `/api/kubernetes/clusters` to return 404. Rerun the two-file Compose
command above and wait for readiness to recover.
On a host where the observer has already been provisioned, set
`COMPOSE_FILE=docker-compose.yml:k3s/compose-backstage-kubernetes.yml` in the
ignored `Platform/.env`. Then ordinary `docker compose build/up/exec` commands
include the observer override. Check `docker compose config` before recreating
Backstage; its command must include `app-config.kubernetes.yaml` and its volumes
must include the observer token and CA. Do not add this setting before the
observer files exist.
Re-run the script to refresh the local token copy or bind existing namespaces;
rotating the Kubernetes Secret itself requires a planned delete/recreate and
Backstage restart because configuration is read only at startup.
`bootstrap-microservice-app.sh` adds the binding for newly created app
namespaces after the observer exists.

Generated catalog Components now declare a namespace and a selector for
`app.kubernetes.io/part-of=<app>`. Existing app repositories need reviewed
catalog descriptor updates before their live Components use this selector.
Backstage's permission policy allows registered identities to read Kubernetes
resources through catalog entities they can see and denies the generic
Kubernetes proxy. Test the cross-project user A/B boundary before claiming O01
complete.

## Grafana microservice dashboard

Install the Kubernetes state exporter and provision the namespaced Pod log
reader with `monitoring/grafana/README.md`. Prometheus then supplies
Deployment/Pod metrics and Alloy sends new app Pod logs to Loki. Grafana
provisions **Microservices / K3s** with an application namespace selector.
The log reader can discover Pod metadata cluster-wide, while `pods/log` is
bound only in labelled demo app namespaces; the app bootstrap adds this
binding for new namespaces.
