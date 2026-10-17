# Microservice GitOps operator runbook

This runbook covers the current multi-service delivery path: one private app
repository, one application path in the shared GitOps repository, and one Argo
CD Application in `demo-<app>`. Run commands from `END/Platform`. Replace the
examples in angle brackets; never paste secret values, kubeconfig contents, or
private keys into a terminal transcript or evidence file.

The live evidence linked at the end records earlier acceptance runs. A command
in this document is an operator procedure, not proof that it was run today.
The dated rerun section states the read-only checks that were actually repeated.

## Access and credential boundaries

| Credential | Holder and minimum scope | Must not appear in |
| --- | --- | --- |
| GitHub integration token | Backstage backend; create/read the fixed central owner's app repositories | Wizard input, generated repo, task output |
| Shared GitOps token | Backstage central updater; write the configured shared repo and branch | App Actions secrets or generated workflow |
| Docker Hub token | Backstage during provisioning, then app repo Actions secrets `DOCKERHUB_USERNAME` and `DOCKERHUB_TOKEN`; push only the central image namespace | GitOps repository and evidence |
| GitOps deploy key | Argo CD repository Secret; read-only for the single shared repository | App repository, command arguments, evidence |
| Kubeconfig | `doan-idp_k3s-config` volume; cluster administrator material | Git, screenshots, task output |

The app workflow authenticates to the central updater with GitHub Actions OIDC.
It receives no shared-repository token. Keep `Platform/.env` opaque: operators
may confirm that required variable names are configured through the deployment
process, but must not print or copy their values.

## Preflight and setup

1. Confirm the checked-out configuration and service state without rendering
   the Compose environment:

   ```sh
   git status --short
   docker compose ps
   docker compose exec -T k3s kubectl get nodes
   docker compose exec -T k3s kubectl -n argocd get pods
   ```

2. Confirm platform configuration supplies these names: `GITHUB_CENTRAL_OWNER`,
   `GITHUB_SHARED_GITOPS_REPOSITORY`, `GITHUB_SHARED_GITOPS_BRANCH`,
   `GITHUB_SHARED_GITOPS_TOKEN`, `DOCKERHUB_ACCOUNT`, and `DOCKERHUB_TOKEN`.
   Confirm the backend URLs and OIDC audience match the deployed public URL.
   Do not use `docker compose config`, because its output can expand secrets.

3. Validate the registered template from `END/Platform/backstage`:

   ```sh
   node scripts/validate-microservice-template.mjs
   yarn tsc --noEmit
   yarn workspace backend test --watch=false --runInBand \
     scaffolderMicroserviceApp.test.ts \
     scaffolderMicroserviceGitops.test.ts \
     scaffolderSharedGitops.test.ts
   ```

4. In Backstage, open **Create**, select **Multi-service application with
   shared GitOps**, and enter a DNS-compatible unique app name, owner Group,
   System, environment, and one or more uniquely named Node.js, Python, or Java
   services. The backend derives the central owner, namespace, shared repo, and
   image names; they are not user inputs.

5. Follow the task log by step. A successful task returns exactly one app repo,
   `apps/<app>` in the shared repo, the reservation commit, CI link, and catalog
   entity. Check that `.portal-ownership.json`, `kustomization.yaml`, and each
   `services/<service>/deployment.yaml` exist under only that app path. Initial
   `:bootstrap` images are a gate: do not create the Argo Application until CI
   publishes every service and the updater records immutable 40-hex SHA tags.

6. Provision a read-only shared-repo deploy key through
   `k3s/provision-argocd-repo-read-key.sh`, then bootstrap the app with
   `k3s/bootstrap-microservice-app.sh`. Supply its documented environment
   variables through the protected operator environment and the key through
   `ARGO_REPO_SSH_PRIVATE_KEY_FILE`; do not place credentials in arguments.
   The script validates path ownership, image naming and registry existence
   before it creates namespace, quota, AppProject, and Application. It is
   idempotent and rejects a conflicting existing resource.

7. Verify the result:

   ```sh
   APP=<app>
   docker compose exec -T k3s kubectl -n argocd get application "$APP" \
     -o custom-columns='NAME:.metadata.name,SYNC:.status.sync.status,HEALTH:.status.health.status,REVISION:.status.sync.revision'
   docker compose exec -T k3s kubectl -n "demo-$APP" get deploy,svc,pods -o wide
   docker compose exec -T k3s kubectl -n "demo-$APP" wait deployment --all \
     --for=condition=Available --timeout=5m
   ```

`Synced Healthy` and Available deployments are required. For the sample, test
`/health` through its configured ingress or from a temporary in-cluster client.

## Retry and recovery

Retry the failed step from the same Backstage task checkpoint. Starting a new
task with the same name can turn an owned partial result into a collision.

| Last durable result or symptom | Diagnosis and safe recovery |
| --- | --- |
| No app repo | Correct authorization or fixed backend configuration, then retry the task. |
| App repo exists, shared path absent | Use the task's app repo URL; fix the reported shared-repo access/ref failure and retry reservation. Do not republish the repo. |
| Exact owned path exists | Identical content and repository identity returns `already-reserved`; continue the same task. |
| Repo name or path contains a different ownership marker/content | Treat it as a collision. Choose another app name or have an owner resolve it manually. Never overwrite or delete it as recovery. |
| Secret provisioning or bootstrap dispatch failed | Confirm secret metadata and `IMAGE_CI_ENABLED` state without reading values, then retry the idempotent provisioning action. |
| Catalog registration failed after publication | Keep the app repo/path and retry registration against the published repo's `/catalog-info.yaml`. |
| Build/test failed | Read the failing service job. Fix via a reviewed app-repo change; no image or GitOps update should exist for the failed SHA. |
| Docker login/push failed | Check secret names, update times, token scope and registry quota. Rotate through the backend provisioning path; do not expose the token. |
| Updater returns 403 | Check OIDC issuer, audience, repository ID, `refs/heads/main`, workflow run ID and SHA binding. A raw token or app-side GitOps token is not a workaround. |
| Updater conflict/stale response | Let its bounded non-force retry reread HEAD. Rerun the current CI only if still needed; never force-push or let an older SHA replace a newer one. |
| `ImagePullBackOff` | Inspect pod events, confirm exact image/tag exists and pull access is valid. Repair registry access, then let Argo/self-heal roll out. |
| Argo `ComparisonError`/`OutOfSync`/`Degraded` | Read Application conditions, source revision, resource status and namespace events. Fix or revert Git; do not patch the Deployment as the lasting repair. |

Useful read-only diagnostics:

```sh
APP=<app>
NS="demo-$APP"
docker compose exec -T k3s kubectl -n argocd get application "$APP" -o yaml
docker compose exec -T k3s kubectl -n "$NS" get events --sort-by=.lastTimestamp
docker compose exec -T k3s kubectl -n "$NS" describe deployment
docker compose exec -T k3s kubectl -n "$NS" logs deployment/<deployment> --tail=200
```

Review output before saving it. Do not capture Kubernetes Secrets, rendered
Compose configuration, environment dumps, authorization headers, or URLs with
embedded credentials.

## Trace source SHA to the running pod

Create one evidence row per changed service:

`app; service; source SHA; Actions run; image digest; GitOps commit/PR; Argo revision; pod image; imageID; health; timestamps`.

1. Record the merge commit on app `main` and the Actions run for that SHA.
   Confirm only intended services built. The successful push step/job summary
   supplies the registry digest; independently query Docker Hub tag metadata
   when available.
2. In the shared repository, find the updater commit whose message identifies
   app/service/SHA. Its diff must change only
   `apps/<app>/services/<service>/deployment.yaml` and only the `image:` field.
   Record the commit merged to the protected `main`; do not bypass its policy.
3. Compare Git and cluster state:

   ```sh
   APP=<app>
   SERVICE=<service>
   NS="demo-$APP"
   docker compose exec -T k3s kubectl -n argocd get application "$APP" \
     -o jsonpath='{.status.sync.status}{" "}{.status.health.status}{" "}{.status.sync.revision}{"\n"}'
   docker compose exec -T k3s kubectl -n "$NS" get deployment "$APP-$SERVICE" \
     -o jsonpath='{.spec.template.spec.containers[0].image}{"\n"}'
   docker compose exec -T k3s kubectl -n "$NS" get pods \
     -l "app.kubernetes.io/name=$SERVICE" \
     -o custom-columns='NAME:.metadata.name,READY:.status.containerStatuses[0].ready,IMAGE:.status.containerStatuses[0].image,IMAGE_ID:.status.containerStatuses[0].imageID,RESTARTS:.status.containerStatuses[0].restartCount'
   ```

The Deployment tag must equal the source SHA. The runtime `imageID` is the
strong digest check. All Applications share GitOps `main`, so an unrelated
app's reported Argo revision may advance. Prove isolation with the path diff,
Deployment image, UID/generation, availability, and health.

## Demo and service rollback

Run this only after the O03 baseline is healthy and choose a harmless change in
one service. Submit it through the app repo's normal review policy. Record the
pre-change images and Deployment UID/generation for the changed service, its
siblings, and another app. After merge, fill the trace above and confirm health.

Rollback is a reviewed GitOps change that restores the last known healthy
immutable image tag in only the affected service's Deployment. Revert the
updater commit or submit an equivalent one-field change under normal shared
repo protection. After merge, wait for `Synced Healthy` and Available, then
check `/health`. Confirm sibling/other-app images and Deployment generations
did not change. Do not use `kubectl set image` as the rollback: self-heal will
undo it, and it does not produce the required Git history.

Stop and recover the baseline if any unrelated file, service, or app changes.
The historical K06 example is evidence that this procedure worked once; O04
requires a new demo plus an independent operator rerun before completion.

## Backup, restore, and uninstall

Before an infrastructure change, record the config Git revision, pinned image
versions, node/pod health, Applications and revisions, workload image/imageID,
and PVC inventory. Export no Secret bodies.

This single-node K3s uses SQLite. In a maintenance window, stop only the `k3s`
Compose service, make an encrypted restricted copy of the complete
`doan-idp_k3s-server` volume (including datastore and server token), then start
K3s and verify node/Argo/application health. A live SQLite copy is not a valid
atomic backup. Back up local-path PVC contents separately. Back up Argo
declarative configuration and Git revisions; store credentials through the
approved secret store, outside Git and separately from cluster data.

Restore into a controlled maintenance window using the matching K3s version:
restore the full server volume and any PVC data as one recovery point, start
K3s, rerun the idempotent Argo bootstrap, restore/reprovision repository access,
then compare Applications, revisions, images and health with the inventory.
Test restore in an isolated environment before calling a backup usable. The
current project documents this procedure; it has not recorded a disaster
restore exercise.

To remove one app, first preserve its Git history/evidence, then remove the
Argo Application through the approved ownership policy, its AppProject and
`demo-<app>` namespace. Remove `apps/<app>` only through a reviewed shared-repo
change if retention policy permits. Removing one app never requires deleting
K3s, Argo CD, the shared repository credential, or Docker volumes. Never use
`docker compose down -v` for app removal.

For a full platform uninstall, schedule downtime and retain verified backups
first. K3s/Argo volumes belong to the platform; PostgreSQL, Vault, monitoring,
proxy, and their volumes are separate and must remain unless their owners have
explicitly approved removal.

## Known limits and evidence

- O03's complete failure matrix and post-fix reruns are still prerequisites for
  O04 acceptance.
- K05's ordinary creator/user-B/admin Argo authorization matrix is still open.
- K06's catalog Argo links await independent PR review/merge and live refresh.
- Newly scaffolded apps render public routes inside their GitOps paths. The
  older sample apps and their one-off Ingress resources have been removed from
  the live cluster; their historical evidence remains below.
- The backup procedure has no recorded isolated restore drill.

Historical implementation and live-run evidence: [K02](../../../Plan/Manh/evidence/K02.md),
[K03](../../../Plan/Manh/evidence/K03.md),
[K04](../../../Plan/Manh/evidence/K04.md),
[K05](../../../Plan/Manh/evidence/K05.md), and
[K06](../../../Plan/Manh/evidence/K06.md). Preparation recovery boundaries are
in [microservice-preparation-recovery.md](microservice-preparation-recovery.md).

## Read-only rerun on 2026-10-17

The following checks were newly rerun from this checkout; they did not mutate
GitHub, Docker Hub, Kubernetes, credentials, or branch protection:

- Compose reported the existing K3s container running, with API `6443` and Argo
  NodePort `8082` bound to loopback; the public proxy retained ports 80/443.
- Node `k3s` was `Ready` on `v1.37.1+k3s1`.
- Applications `k03live-1014b` and `thuc-live-1015` were `Synced Healthy` at
  shared revision `36d064e6237f24e98c9c8dc7aa2124942a5e9ef4`.
- All three managed Deployments were 1/1 Available. The API rollback tag was
  `836386260ddc42df0ff69e2e7b7f06e1a3203b43`; the sibling worker and second
  app retained their previously documented immutable SHA tags.

These checks recorded the baseline before the teardown below. They do not
substitute for a new O04 code-change demo, destructive restore test, O03
matrix, or independent operator rerun.

## Public-route retest and sample teardown on 2026-10-17

- Removed the `k03live-1014b` and `thuc-live-1015` Argo Applications with
  their resource finalizers, AppProjects, and `demo-*` namespaces. Removed their
  one-off Caddy host routes and ingress manifests. Their GitHub repositories
  and shared GitOps history were retained.
- Rendered a fresh `orders` fixture with the new multi-service action. Its
  `api` service generated a Service, Deployment, Ingress, and Traefik
  strip-prefix Middleware; its `worker` service generated no public route.
  `kubectl kustomize` accepted the generated API path.
- In temporary namespace `demo-orders`, applied the generated API resources
  with the previously verified `k03live-1014b-api` image in place of the
  bootstrap placeholder. The Deployment became Available and
  `https://161.97.177.77/apps/orders/api/health` returned HTTP 200 through
  Caddy and Traefik. Deleted the temporary namespace afterward.
- Final read-only check found no Argo Applications or namespaces/Ingresses for
  either old app or `orders`; the portal root returned HTTP 200.

This retest proves generated ingress routing on the live cluster. It does not
exercise publication of a new GitHub repository, Docker Hub CI, or the K05
Argo bootstrap for a new app.
