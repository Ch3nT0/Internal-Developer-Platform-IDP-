# Microservice GitOps operator runbook

This runbook covers the current multi-service delivery path: one private app
repository, one application path in the shared GitOps repository, and one Argo
CD Application in `demo-<app>`. Run commands from `END/Platform`. Replace the
examples in angle brackets; never paste secret values, kubeconfig contents, or
private keys into a terminal transcript or evidence file.

The live evidence linked at the end records earlier acceptance runs. Commands
labelled **verified 2026-10-19** were repeated without changing external state.
Commands labelled **procedure only** were syntax-reviewed but were not executed
because they provision, change, stop, restore, or delete resources. Do not treat
an unlabelled historical example as proof of a current run.

## Access and credential boundaries

| Credential | Holder and minimum scope | Must not appear in |
| --- | --- | --- |
| `GITHUB_TOKEN` | Backstage backend; classic PAT `repo` and `workflow` scopes for the fixed central owner, including repository creation, Actions-secret provisioning and workflow publication | Wizard input, generated repo, task output |
| `GITHUB_SHARED_GITOPS_TOKEN` | Backstage central updater; contents read/write only for the configured shared repo and branch, plus PR permission if branch policy requires PRs | App Actions secrets or generated workflow |
| `DOCKERHUB_TOKEN` | Backstage during provisioning, then app repo Actions secrets `DOCKERHUB_USERNAME` and `DOCKERHUB_TOKEN`; push only the central image namespace | GitOps repository and evidence |
| `GITHUB_API_TOKEN` / `GITOPS_REPO_PASSWORD` | Protected operator environment; repository-key administration / read-only GitHub API preflight for the one shared repository | Arguments, Git, evidence |
| Argo deploy key | Argo CD repository Secret; read-only for the single shared repository; private half passed by `ARGO_REPO_SSH_PRIVATE_KEY_FILE` | App repository, command arguments, evidence |
| Kubeconfig | `doan-idp_k3s-config` volume; cluster administrator material | Git, screenshots, task output |

The app workflow authenticates to the central updater with GitHub Actions OIDC.
It receives no shared-repository token. Keep `Platform/.env` opaque: operators
may confirm that required variable names are configured through the deployment
process, but must not print or copy their values.

## Preflight and setup

1. Confirm the checked-out configuration and service state without rendering
   the Compose environment:

   **Verified 2026-10-19 (read-only):**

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

   Keep the provisioned overrides in the private Platform `.env`. For the
   current installation, after the observer/metrics files exist, use:

   ```dotenv
   COMPOSE_FILE=docker-compose.yml:aiops/compose.aiops.yml:k3s/compose-backstage-kubernetes.yml:k3s/compose-prometheus-microservice-metrics.yml
   ```

   Validate without printing expanded credentials, then use the same resolved
   configuration for build and recreation:

   ```sh
   docker compose config --quiet
   docker compose up -d --build --no-deps backstage
   ```

   `scripts/deploy-thuc.sh` now uses that same configuration for validation,
   backup, build and recreation. Do not override it with a shorter `-f` list.
   The previous helper built with the current overrides but recreated with only
   base + AI Ops; real config comparison showed that this dropped all three
   observer mounts and its config argument. A base-only recreate has the same
   effect. If the integration is lost, restore the configured overrides and
   recreate Backstage, then check readiness and unauthenticated cluster API
   status (401 when protected, rather than an unconfigured-route 404).

3. Validate the registered template from `END/Platform/backstage`:

   **Verified 2026-10-19 (read-only):**

   ```sh
   node scripts/validate-microservice-template.mjs
   yarn tsc --noEmit
   CI=true yarn workspace backend test --runInBand --forceExit \
     src/scaffolderMicroserviceApp.test.ts \
     src/scaffolderMicroserviceGitops.test.ts \
     src/scaffolderSharedGitops.test.ts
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

   Runtime variables: when External Secrets Operator is installed
   (`k3s/bootstrap-external-secrets.sh`, once per cluster), bootstrap also
   creates ServiceAccount `runtime-secrets-reader` and SecretStore
   `vault-runtime` in `demo-<app>`, and whitelists only `ExternalSecret` in the
   AppProject. Before Argo syncs, seed every service so its ExternalSecret is
   Ready: `vault/scripts/configure-runtime-secrets.sh seed-micro <app> <service>...`.
   Values live in Vault at `kv/apps/micro/demo-<app>/<service>`; see
   `vault/runbooks/runtime-secrets.md` for changing them and restarting pods.

   Apps generated before runtime variables existed have no
   `runtime-secret.yaml`. To enable them, add per service in the shared GitOps
   repository (by reviewed PR) the `runtime-secret.yaml` ExternalSecret and
   `envFrom.secretRef {name: <app>-<service>-runtime, optional: true}` exactly
   as `scaffolderMicroserviceGitops.ts` renders them, list the file in the
   service `kustomization.yaml`, then rerun bootstrap and seed.

   Before telemetry acceptance, compare the application's `APP_ENVIRONMENT`
   with its authorized project registry environment. Use the selected
   scaffolder value; do not assume `production` for migrated applications.
   Verify Prometheus series with app/service/environment selectors, because
   target `up` alone does not prove Analyze can find those measurements.

   For an installation that already configured the Prometheus metrics reader,
   set `PROVISION_MICROSERVICE_METRICS=true` in the protected operator
   environment. After Argo is Healthy and Deployments are Available, bootstrap
   invokes the existing global provisioner. It revalidates namespace/Service
   labels, annotations and port, creates only exact `services/proxy` grants and
   revokes stale managed grants. Failure is reported as a warning because
   monitoring is optional and must not invalidate healthy delivery. Do not put
   this kubeconfig/global discovery responsibility in Backstage. Later service
   set changes still require a trusted operator rerun of the provisioner; there
   is no privileged event controller in this architecture.

   **Procedure only:** both scripts make external changes and were not rerun for
   this audit. Their shell syntax passed `sh -n`; `shellcheck` is not installed.

7. Verify the result:

   **Verified 2026-10-19 (read-only)** for `k05-rbac-1019a`. Replace the quoted
   sentinel, then keep the validation guard.

   ```sh
   APP='replace-with-app-name'
   printf '%s' "$APP" | grep -Eq '^[a-z][a-z0-9]*(-[a-z0-9]+)*$'
   docker compose exec -T k3s kubectl -n argocd get application "$APP" \
     -o custom-columns='NAME:.metadata.name,SYNC:.status.sync.status,HEALTH:.status.health.status,REVISION:.status.sync.revision'
   docker compose exec -T k3s kubectl -n "demo-$APP" get deploy,svc,pods -o wide
   docker compose exec -T k3s kubectl -n "demo-$APP" wait deployment --all \
     --for=condition=Available --timeout=5m
   ```

`Synced Healthy` and Available deployments are required. For the sample, test
`/health` through its configured ingress or from a temporary in-cluster client.

## Retry and recovery

### Template file after operator restore

A private backup may be mode `0600`. When restoring the non-secret template
YAML into the bind-mounted examples directory, preserve its runtime-readable
mode `0644`; copying the backup's mode can leave Backstage unable to read it.
Check as the actual service user:

```sh
stat -c '%a %n' backstage/examples/templates/microservice/template.yaml
docker compose exec -T backstage node -e "require('fs').readFileSync('/app/examples/templates/microservice/template.yaml'); console.log('template readable')"
```

If the file content is correct but Catalog retains an old definition, inspect
the owning file Location's processing errors for EACCES before requesting more
permissions. Restoring the source file's correct readability lets the normal
provider refresh it; user refresh ACL need not be relaxed. Private backups and
credential files retain their private modes.

The Microservice template currently sets zero required approvals for the
owner-approved single-account workflow, while default-branch protection and
administrator enforcement remain enabled. This is trusted template input, not
a developer-supplied wizard parameter. Existing repos keep their own rules.


Retry the failed step from the same Backstage task checkpoint. Starting a new
task with the same name can turn an owned partial result into a collision.
Before relying on this behavior, verify the deployed backend has
`scaffolder.taskRecovery.enabled: true` in its effective configuration. The
base Compose service mounts `backstage/app-config.yaml` read-only; always keep
the Kubernetes observer overlay when recreating it. If task recovery is off,
Backstage retries every step and can repeat publication and path reservation.
Do not retry a partially completed publish task in that state.

For a failed Secrets step, use the existing task ID after restoring permission.
The task event stream must report that completed render, publish and reserve
steps were skipped, then rerun `provision-actions-secrets`. Confirm the same
repository URL and GitOps path before and after retry, and confirm secret names
and update times without reading their values. A separate action-level test is
useful diagnostics, but does not prove persisted full-task resume semantics.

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

Useful narrow, read-only diagnostics are below. They avoid full resource YAML,
Deployment descriptions, environment dumps, and application logs because those
may contain literal configuration or credentials. **Verified 2026-10-19** for
the current app after replacing the sentinel:

```sh
APP='replace-with-app-name'
printf '%s' "$APP" | grep -Eq '^[a-z][a-z0-9]*(-[a-z0-9]+)*$'
NS="demo-$APP"
docker compose exec -T k3s kubectl -n argocd get application "$APP" \
  -o custom-columns='NAME:.metadata.name,PATH:.spec.source.path,SYNC:.status.sync.status,HEALTH:.status.health.status,REVISION:.status.sync.revision'
docker compose exec -T k3s kubectl -n "$NS" get events --sort-by=.lastTimestamp
docker compose exec -T k3s kubectl -n "$NS" get deployment \
  -o custom-columns='NAME:.metadata.name,READY:.status.readyReplicas,AVAILABLE:.status.availableReplicas,IMAGE:.spec.template.spec.containers[0].image'
docker compose exec -T k3s kubectl -n "$NS" get pods \
  -o custom-columns='NAME:.metadata.name,READY:.status.containerStatuses[0].ready,IMAGE:.status.containerStatuses[0].image,IMAGE_ID:.status.containerStatuses[0].imageID,RESTARTS:.status.containerStatuses[0].restartCount'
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
   when available. Private app and shared-repository history requires an
   authenticated read-only GitHub session or API credential. If that access is
   unavailable, record the repository part of the trace as unverified rather
   than inferring it from the image tag or earlier evidence.
2. In the shared repository, find the updater commit whose message identifies
   app/service/SHA. Its diff must change only
   `apps/<app>/services/<service>/deployment.yaml` and only the `image:` field.
   Record the commit merged to the protected `main`; do not bypass its policy.
3. Compare Git and cluster state:

   ```sh
   APP='replace-with-app-name'
   SERVICE='replace-with-service-name'
   printf '%s' "$APP" | grep -Eq '^[a-z][a-z0-9]*(-[a-z0-9]+)*$'
   printf '%s' "$SERVICE" | grep -Eq '^[a-z][a-z0-9]*(-[a-z0-9]+)*$'
   NS="demo-$APP"
   docker compose exec -T k3s kubectl -n argocd get application "$APP" \
     -o jsonpath='{.status.sync.status}{" "}{.status.health.status}{" "}{.status.sync.revision}{"\n"}'
   docker compose exec -T k3s kubectl -n "$NS" get deployment "$APP-$SERVICE" \
     -o jsonpath='{.spec.template.spec.containers[0].image}{"\n"}'
   docker compose exec -T k3s kubectl -n "$NS" get pods \
     -l "app.kubernetes.io/name=$APP-$SERVICE" \
     -o custom-columns='NAME:.metadata.name,READY:.status.containerStatuses[0].ready,IMAGE:.status.containerStatuses[0].image,IMAGE_ID:.status.containerStatuses[0].imageID,RESTARTS:.status.containerStatuses[0].restartCount'
   docker buildx imagetools inspect \
     "docker.io/<fixed-account>/$APP-$SERVICE:<40-hex-source-SHA>"
   ```

Replace both remaining angle-bracket sentinels before running the registry
query. Its top-level digest must equal the digest in the runtime `imageID`.
The Deployment tag must equal the independently verified source SHA; matching
40-hex strings alone do not prove source provenance. All Applications share
GitOps `main`, so an unrelated app's reported Argo revision may advance. Prove
isolation with the path diff, Deployment image, UID/generation, availability,
and health.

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
server-volume mechanics have an isolated fixture drill, described below; this
does not make the production backup usable or prove PVC, Argo repository access
or credential recovery. **Procedure only for production:** stopping live K3s,
copying/restoring its named volumes, reprovisioning credentials, deleting
Applications/namespaces, and full uninstall were deliberately not run during
this audit. Exact backup transport, encryption, retention location, and
restore-host paths are site-specific and must be supplied in the maintenance
change; do not improvise a live volume copy.

The reproducible isolated check is
`sh k3s/tests/k3s-volume-restore-drill.sh`. It refuses pre-existing fixture
container/volume names, starts the pinned K3s image without host ports, seeds
only a non-secret namespace and ConfigMap, stops the server, archives the full
server volume read-only, restores it into a new volume, and verifies the same
object UIDs/data after the restored node becomes Ready. It uses a fresh config
volume, demonstrating that `/var/lib/rancher/k3s` is the datastore/token
recovery point while `/etc/rancher/k3s` kubeconfig is regenerated. The cleanup
trap removes only its exact disposable containers, volumes and temporary
archive. Do not substitute this fixture for a production maintenance approval.

Local-path data has a separate reproducible check:
`sh k3s/tests/k3s-local-path-pvc-restore-drill.sh`. In this Compose topology,
K3s provisions `.spec.local.path` below
`/var/lib/rancher/k3s/storage/pvc-<uid>_<namespace>_<claim>`, so the bytes are
physically inside the server Docker volume, not the config volume. The drill
stops the fixture server, archives server metadata excluding `storage/`, and
archives the validated exact PVC directory separately. It restores both into a
new server volume, uses a fresh config volume, requires a newly reconciled
Ready Pod before checking the sentinel checksum, then recreates that Pod and
checks again. This makes PVC coverage explicit even though a complete server
volume archive also contains local-path data on this host. A production
recovery point must still pair server metadata with inventoried PVC data; do
not assume another K3s host or storage class uses this layout.

Repository credential reprovisioning has an isolated check at
`sh k3s/tests/k3s-argocd-repository-recovery-drill.sh`. It installs the pinned
Argo CD version into disposable K3s, serves a fixture Git repository with
runtime-generated HTTP Basic credentials on a private fixture network, and
syncs Deployment/Service workloads through source/destination/resource-
restricted AppProjects.
It writes the synthetic repository Secret backup only to a `0700`
temporary directory with file mode `0600`, deletes the Secret, restores it,
compares only checksums of its data, and requires a hard-refreshed Application
to remain `Synced Healthy`. The cleanup trap removes the generated credential,
repository, containers, volumes and network. This validates Argo's repository
Secret lifecycle and controller path without GitHub or a production key. It
does not validate an external SSH deploy key, GitHub availability, secret-store
recovery, production Argo state, or recovery on another host.

The same drill also builds two OCI images from one pinned base with `v1`/`v2`
baked into their image configuration. It imports the archives into only the
fixture containerd and uses immutable `name@sha256` references. A local commit
changes only `service-a` from the v1 digest to the distinct v2 digest; Argo
automated sync rolls out a new Ready Pod whose runtime imageID and HTTP
`/version` match v2. A Git revert creates another Pod and restores the v1
digest/imageID and HTTP version; `/health` stays healthy through the in-cluster
Service. The sibling and second Application retain Deployment UID/generation/
image/availability and Pod UID. Their Application revisions may advance because
both track shared `main`; that is not a workload change. This proves local
build-to-containerd image-digest rollback and path isolation. It does not prove
a registry push/pull, GitHub Actions, Docker Hub or protected review and is not
the live O04.5 demo.

To remove one app, first preserve its Git history/evidence, then remove the
Argo Application through the approved ownership policy, its AppProject and
`demo-<app>` namespace. Remove `apps/<app>` only through a reviewed shared-repo
change if retention policy permits. Removing one app never requires deleting
K3s, Argo CD, the shared repository credential, or Docker volumes. Never use
`docker compose down -v` for app removal.

For Argo-only uninstall, first decide whether managed resources stay, disable
automation, remove or orphan Applications explicitly, and then remove only
Argo resources in namespace `argocd`; retain K3s and app namespaces according
to that decision. For K3s uninstall, schedule downtime and retain verified
backups first, stop the Compose `k3s` service, and treat deletion of
`doan-idp_k3s-server` and `doan-idp_k3s-config` as a separate irreversible
change. K3s/Argo volumes belong to the platform; PostgreSQL, Vault, monitoring,
proxy, and their volumes are separate and must remain unless their owners have
explicitly approved removal. Never use `docker compose down -v` for either
operation.

## Known limits and evidence

- O03's complete failure matrix and post-fix reruns are still prerequisites for
  O04 acceptance.
- K05's ordinary creator/user-B/admin Argo authorization matrix passed live on
  2026-10-19; retain its default-deny and per-project reader-group assumptions
  when adding or recovering an app.
- K06's catalog Argo links await independent PR review/merge and live refresh.
- Newly scaffolded apps render public routes inside their GitOps paths. The
  older sample apps and their one-off Ingress resources have been removed from
  the live cluster; their historical evidence remains below.
- The K3s server-volume, local-path PVC and synthetic Argo repository-Secret
  procedures have isolated drills. Production downtime, encrypted retention,
  restore-host portability, external Git access and real credential recovery
  are still untested.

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
