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
