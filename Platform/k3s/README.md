# K3s and Argo CD Baseline

Compose runs a pinned, single-node K3s server with durable state. Traefik runs
inside the cluster as a NodePort service on 30081; ServiceLB stays disabled, so
Kubernetes does not claim public 80/443. Caddy terminates public HTTPS and
forwards app hostnames to Traefik. The API and Argo CD NodePort are published
on loopback only. The node name is fixed as `k3s` so a Compose recreation does
not orphan workloads under a new Docker container ID. Apply
`traefik-config.yaml` before recreating K3s so the packaged chart installs
with the private NodePort configuration.

The sample app uses `ingress-k03live-1014b.yaml` and the matching Caddy host
`k03live-1014b.{$PUBLIC_TOOLS_DOMAIN}`. For another app, create its own Ingress
host and Caddy route; keep the backend Service as ClusterIP. Verify with
`kubectl get ingress -A` and `curl -I https://<app>.<PUBLIC_TOOLS_DOMAIN>/health`.
The sample Ingress is stored as a cluster-operations manifest and is not yet
part of the application's GitOps path. Reapply it with
`kubectl apply -f k3s/ingress-k03live-1014b.yaml` after rebuilding the cluster.
The second live app uses `ingress-thuc-live-1015.yaml` and Caddy host
`thuc-live-1015.{$PUBLIC_TOOLS_DOMAIN}`. Its public API health URL is
`https://thuc-live-1015.161.97.177.77.nip.io/health`; reapply its Ingress
after rebuilding the cluster. Both hosts route through Caddy TLS to Traefik;
the `k03live-1014b-worker` Service remains internal.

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
