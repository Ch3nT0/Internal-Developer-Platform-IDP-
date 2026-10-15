# K3s and Argo CD Baseline

Compose runs a pinned, single-node K3s server with durable state. It disables
Traefik and ServiceLB so Kubernetes does not claim host ports 80/443. The API
and Argo CD NodePort are published on loopback only.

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
