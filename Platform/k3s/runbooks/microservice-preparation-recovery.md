# Microservice preparation: backup and recovery boundaries

This preparation runbook does not claim K05 or GitOps deployment acceptance.
Run commands from `END/Platform`. Recovery operations below require a planned
maintenance window; they were documented, not exercised in this preparation.

## Ownership and access

Compose owns the K3s server container and `doan-idp_k3s-server` and
`doan-idp_k3s-config` volumes. Kubernetes owns Argo CD resources in `argocd`;
future generated applications belong in their own `demo-<name>` namespaces.
Docker portal/database/Vault/monitoring/proxy volumes are separate and must be
retained when removing an application or Kubernetes components.

Use `docker compose exec k3s kubectl` for administration. The config volume
contains administrative kubeconfig material: never commit it or include its
contents in evidence. Keep backups encrypted outside this server with restricted
access. Store Vault recovery shares and database credentials separately.

## Backup before infrastructure changes

1. Record Git revision, pinned images, node/pod health, Application revisions,
   image digests and PVC inventory. Exclude Secret contents from status exports.
2. Back up PostgreSQL logically using its operator account; verify the dump can
   restore in an isolated database before treating it as a recovery point.
3. This single-node K3s uses its default SQLite datastore. Take a consistent
   offline backup: stop only `k3s` during the maintenance window, copy the entire
   server volume including datastore and server token to restricted encrypted
   backup storage, then restart K3s and check health. Do not copy a live SQLite
   database as though it were an atomic snapshot. For future embedded-etcd
   topology, use the K3s etcd snapshot procedure instead.
4. Back up local-path PVC data separately; restoring cluster metadata does not
   restore application volume contents. The initial stateless sample has no PVC.
5. Record Argo CD declarative config and Git source revisions. Back up credentials
   separately through the approved secret store; do not write plaintext Secret
   manifests into the app/GitOps roots.

## Configuration rollback

Restore the last reviewed Compose/config Git revision without overwriting the
private `.env`, then recreate only affected services. Preserve named volumes.
Keep Kubernetes version downgrade separate from configuration rollback: restore
a verified backup using its matching K3s version rather than downgrading an
existing datastore in place. Recheck nodes, DNS, storage and all Docker service
health after a change.

For applications, rollback is a GitOps revert to a known healthy immutable image,
followed by Argo CD sync and rollout verification. Direct `kubectl set image` is
diagnostic only and does not satisfy the K06 GitOps rollback requirement.

## Scoped removal

- Remove an application only after recording its ownership, Argo Application,
  namespace, PVCs and recovery point. Disable automated sync first so Argo does
  not recreate removed resources. Decide cascade/prune explicitly; do not assume
  namespace deletion is reversible for local-path data.
- Remove Argo CD only within the `argocd` namespace after deciding whether managed
  workloads must stay. Review Application finalizers before deleting controllers.
- Stop K3s with `docker compose stop k3s`; keep its volumes for recovery.
  Permanent volume deletion is a separate destructive operator decision.
- Never use `docker compose down -v` to remove just a microservice: it deletes
  shared platform state including PostgreSQL, Vault and monitoring volumes.

## Post-change checks

```sh
docker compose exec k3s kubectl get nodes
docker compose exec k3s kubectl get pods -A
docker compose exec k3s kubectl get storageclass
docker compose exec k3s kubectl get events -A --sort-by=.lastTimestamp
docker compose ps
curl --fail https://161.97.177.77/.backstage/health/v1/readiness
```

Once actual generated resources exist, additionally verify repo access, immutable
image pull, probes, Service health and Argo Application Synced/Healthy. Current
inventory and pending external inputs: [preparation evidence](../../../Plan/Manh/evidence/PREPARATION.md).
