# K3s and Argo CD Baseline

Compose runs a pinned, single-node K3s server with durable state. Traefik runs
inside the cluster as a NodePort service on 30081; ServiceLB stays disabled, so
Kubernetes does not claim public 80/443. Caddy terminates public HTTPS and
forwards app hostnames to Traefik. The API and Argo CD NodePort are published
on loopback only. The node name is fixed as `k3s` so a Compose recreation does
not orphan workloads under a new Docker container ID. Apply
`traefik-config.yaml` before recreating K3s so the packaged chart installs
with the private NodePort configuration.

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
backend has an audited immutable `createdBySub` mapping.

## Backstage Kubernetes status (read-only)

From `END/Platform`, provision the dedicated observer and start Backstage with
the observer override:

```sh
sh k3s/provision-backstage-kubernetes-observer.sh
docker compose -f docker-compose.yml -f k3s/compose-backstage-kubernetes.yml up -d --build backstage
```

The script creates a ServiceAccount in `backstage-observer`, a ClusterRole with
only Pod, Service, Deployment and ReplicaSet `get/list/watch`, and RoleBindings
only in labelled `demo-<app>` namespaces. It verifies that the account cannot
read Secrets or Argo CD Pods. Its token and the K3s CA are written under the
ignored `.secrets` directory; do not print them or mount the cluster-admin
kubeconfig into Backstage. Run the same override on later Compose updates.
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
