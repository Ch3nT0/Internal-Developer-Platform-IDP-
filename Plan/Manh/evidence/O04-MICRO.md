# O04-MICRO evidence — operator runbook and demo preparation

**Dates:** 2026-10-17 through 2026-10-27. **Status:** Doing. O04.5 live demo
is now complete; O03 and independent full handover O04.6 remain open. Earlier
entries retain their historical scope.

The operator procedure is
[microservice-gitops-operations.md](../../../Platform/k3s/runbooks/microservice-gitops-operations.md).
It now covers setup and wizard outputs, credential names and boundaries,
checkpoint recovery, CI/registry/updater/Kubernetes/Argo diagnostics, the
SHA-to-digest-to-GitOps-to-pod trace, isolated service rollback, backup/restore,
app removal, platform uninstall boundaries, and known limitations.

## Evidence classification

Historical evidence in K02–K06 demonstrates earlier live publication, image
pushes, updater isolation, Argo recovery, forward delivery, and an API-only
rollback. Those records are linked by the runbook and are not relabeled as a
new O04 run.

New read-only checks on 2026-10-17 confirmed the K3s node Ready, both existing
Applications `Synced Healthy` at shared revision
`36d064e6237f24e98c9c8dc7aa2124942a5e9ef4`, and all three managed Deployments
1/1 Available with immutable SHA image tags. No credential value, Secret body,
kubeconfig, or `Platform/.env` content was read or printed. No external state,
branch protection, or repository content was changed.

## Independent runbook audit on 2026-10-19

The setup, collision/partial recovery, delivery diagnostics, trace, rollback,
backup/restore/uninstall boundaries, and known limits were checked against the
current scripts and evidence. Invalid copy/paste placeholders such as
`APP=<app>` were replaced with quoted sentinels plus DNS-name validation. Broad
`get ... -o yaml`, `describe`, and log commands were replaced with narrow field
queries so the standard evidence path does not print literal environment data.
Credential names and scopes now distinguish backend publication, central
GitOps update, operator API preflight, app Actions, and Argo read access.

The following commands passed without reading or printing credential values,
Secret bodies, kubeconfig, or `Platform/.env`:

- template validator;
- Backstage TypeScript check;
- three focused scaffolder suites, 23 tests total;
- Compose service status, K3s node Ready, seven Argo pods Running;
- Application `k05-rbac-1019a` `Synced Healthy` at revision
  `ad90bce34867a44d1c64e4e6eb2ead350bbfb056`;
- API Deployment and pod 1/1 on immutable tag
  `2712df40d188c03f0588f610498e5344fcd5ddbe`.

`shellcheck` is unavailable on the host. Both provisioning scripts passed
`sh -n` syntax validation instead. Provisioning, Git changes, backup/restore,
rollback, app removal and platform uninstall commands were not executed and
are labelled **procedure only** in the runbook. O04.1–O04.4 are documentation
criteria and are now proven; this does not prove O04.5/O04.6 or overall Done.

That audit was performed by the runbook author and therefore did not itself
satisfy O04.6. The separate operator rerun below covers only its read-only
portion.

The stale limitation claiming that K05's live A/B/admin matrix was open was
removed: current K05 evidence records that matrix as passed on 19 October.

## Prepared O04.5 execution card

The isolated candidate is the current private app `k05-rbac-1019a`, service
`api`, namespace `demo-k05-rbac-1019a`. Its read-only pre-demo baseline is:

- source/image tag `2712df40d188c03f0588f610498e5344fcd5ddbe`;
- runtime imageID
  `sha256:d085786ecb9a26ef06b9f2040aef6dadec43562b8305fdb65a99ee3c03ac8de0`;
- GitOps/Argo revision `ad90bce34867a44d1c64e4e6eb2ead350bbfb056`;
- Application `Synced Healthy`, Deployment and pod 1/1, zero pod restarts.

After O03 is complete, make one harmless response/README-visible source change
in `services/api` on a separate app-repository branch and submit a normal PR.
Do not alter or combine it with the still-open catalog-link PR 1. An independent
reviewer must merge it under the existing branch policy. Record the new source
SHA, CI run and Docker Hub digest, verify the updater's one-field GitOps diff,
then use the runbook trace commands to record Argo revision, pod image/imageID
and public health. Submit a second reviewed shared-GitOps change restoring the
baseline immutable tag, wait for `Synced Healthy`, and confirm the baseline
imageID and health return. Capture namespace resource snapshots before and
after so any unrelated change aborts the demo.

This is preparation only. No branch, PR, repository, image, GitOps path, or
cluster resource was changed for O04.5 because O03 is still incomplete and the
required independent review is unavailable in this run.

## Independent read-only operator rerun on 2026-10-19

A different operator, who did not author the runbook, followed its read-only
path against the existing `k05-rbac-1019a` environment. The operator did not
run provisioning, wizard submission, deployment changes, demo, rollback,
backup, restore, app removal or uninstall commands, and did not render Compose
configuration or read credential values, Secret bodies or kubeconfig.

The setup and template checks passed: Compose showed K3s running; the node was
Ready on `v1.37.1+k3s1`; all seven Argo pods were Running; the template
validator and TypeScript check passed; and all 23 focused scaffolder tests
passed. The app was independently observed `Synced Healthy` at GitOps revision
`ad90bce34867a44d1c64e4e6eb2ead350bbfb056`. Its API Deployment was 1/1
Available, its pod was Ready with zero restarts, and the public health route
returned HTTP 200.

The cluster trace reported image tag
`2712df40d188c03f0588f610498e5344fcd5ddbe` and runtime imageID
`sha256:d085786ecb9a26ef06b9f2040aef6dadec43562b8305fdb65a99ee3c03ac8de0`.
An independent Docker registry inspection returned the same top-level digest.
The synced Argo revision also matched the previously recorded one-field GitOps
commit. Read-only GitHub credentials were not present in the operator shell,
so the private app commit, Actions run and shared-repository diff could not be
independently fetched; those source-provenance fields remain supported by the
earlier authenticated K06 audit rather than this rerun.

This exposed one runbook ambiguity: it allowed an operator to infer source
provenance from a SHA-shaped image tag and gave no concrete registry digest
command. The trace now requires authenticated read-only repository access,
marks that segment unverified when access is absent, adds a registry inspection
command, and requires the registry digest to equal the pod imageID. The rerun
proves the independent read-only portion of O04.6 and records friction and a
runbook correction. O04.6 remains open because this operator did not repeat
wizard submission, recovery or the demo on a suitable test environment. It
does not satisfy O04.5 or remove any O03 blocker.

## Acceptance still required

- O03-MICRO must complete its failure matrix, secret scan, fixes and reruns.
- A new harmless code change must be traced through CI, registry digest,
  protected shared-GitOps update, Argo sync, pod imageID and health, followed by
  a reviewed GitOps rollback and isolation checks.
- Production backup/restore still needs maintenance-window acceptance; the
  isolated server-volume mechanics drill below does not close that gate.

## Isolated K3s server-volume restore drill — 2026-10-26

The runbook's actual datastore scope is K3s SQLite in the complete
`/var/lib/rancher/k3s` server volume, not the Backstage PostgreSQL database.
A disposable drill used the pinned `rancher/k3s:v1.37.1-k3s1` image, four
uniquely named fixture volumes and no host ports. It seeded a non-secret
`restore-proof` namespace and ConfigMap, recording their UIDs and two checkpoint
strings. The source K3s server was stopped and confirmed not running before a
read-only volume archive was created.

The archive SHA-256 was
`36fb31ca07fc801449be9511592be501c3fe8937acb439c7cf6230f64563b617`.
It was extracted into a new server volume and started with the same K3s version
and node identity plus a fresh config volume. The restored node became Ready;
the namespace UID `18ae8798-6f16-4740-becc-66ab3763b2c3`, ConfigMap UID
`fc42bc2a-16cc-4888-a9c4-658d273a9b5f`, and both data values matched exactly.
The script returned PASS. Follow-up inventory found no fixture containers or
volumes, and the temporary archive was removed by its cleanup trap.

This is a real offline K3s SQLite/server-volume restore in an isolated Docker
environment, not a copied SQLite file or a PostgreSQL claim. It does not test
the live `doan-idp_k3s-server` volume, maintenance downtime, encryption/
retention, local-path PVC data, Argo bootstrap/repository credentials, Secret
reprovisioning, application health, or a different restore host. Therefore it
closes the previously missing isolated server-volume mechanics drill only;
O04.5/O04.6 and the production disaster-restore gate remain open.

## Isolated K3s local-path PVC restore drill — 2026-10-26

The companion executable check
`Platform/k3s/tests/k3s-local-path-pvc-restore-drill.sh` observed the real
provisioner result rather than assuming a host-path layout. K3s created a PV
using `.spec.local.path` below
`/var/lib/rancher/k3s/storage/pvc-<pvc-uid>_local-path-restore-proof_sentinel-data`.
That directory is covered by the fixture server Docker volume mounted at
`/var/lib/rancher/k3s`; the distinct config volume does not cover it.

The source cluster created an 8 MiB PVC and a Deployment whose container wrote
a fixed non-secret sentinel, stored its SHA-256, flushed it, and became Ready
only after both files existed. Once the PVC was Bound and Deployment Available,
the drill recorded PVC/PV UIDs and the exact path, issued `sync`, and stopped
K3s. It created two artifacts: server metadata excluding `storage/`, and the
validated exact PVC directory. Both were extracted into a new server volume;
a fresh config volume and the same pinned K3s image were used.

The final run returned PASS with metadata archive SHA-256
`7e00900679a6101b22dc9b964f5238af1438aa457dfabee3b7064935ff13d2c3`,
PVC archive SHA-256
`d582ba3996e48aaa40825c425b9976999f3ab0984b7610be196cf7305649b2fe`,
PVC UID `3b7bf501-c6eb-4e7f-a7ed-97fbcde737a2`, PV UID
`3d270249-78fd-4548-b813-1459fc81768f`, and sentinel SHA-256
`be3bf2797565763987b0345768808afd14610259f13cc521d2878f55feab9a9e`.
The restored controller reconciled a genuinely new Ready Pod rather than
trusting persisted readiness. A second forced Pod recreation produced UID
`970ab448-4cd1-42f3-a17f-2cbe2ef1fe71`; sentinel content/checksum still
matched. Cleanup removed only exact fixture containers, network, volumes and
temporary archives; no host port was published.

Two failed development runs exposed and fixed false-positive risks: Namespace
creation can precede its default ServiceAccount, and restored SQLite can retain
stale Node/Deployment Ready status before the kubelet is reachable. The final
script waits for the ServiceAccount and requires a different Pod UID with a
fresh Ready condition before inspecting data.

This proves isolated local-path PVC recovery for this single-node Docker mount
layout and matching K3s/node identity. It does not exercise the live
`doan-idp_k3s-server` volume, production downtime, encryption/retention,
another host/storage class, Argo repository credentials, Secret reprovisioning,
or live application health. O04 overall, O04.5/O04.6, and the production
disaster-recovery gate remain open.

## Isolated Argo repository-Secret recovery drill — 2026-10-26

`Platform/k3s/tests/k3s-argocd-repository-recovery-drill.sh` exercised the
actual Argo CD `v3.5.4` application-controller and repo-server in disposable
K3s. A local Git smart-HTTP fixture used a runtime-generated Basic credential
on a private Docker network with no host ports. The repository contained only
non-secret Deployment/Service fixtures. No GitHub API, production repository,
PAT, deploy key,
Kubernetes Secret, K3s volume or live Application was read or changed.

The fixture repository Secret carried Argo's repository label. Its AppProject
allowed only the fixture repo, namespace `argocd-recovery-proof`, and namespaced
Deployment/Service kinds; cluster resources were denied. The Application
reached `Synced Healthy`, and its workloads became Available.
The drill backed up the synthetic Secret into a temporary `0700` directory with
file mode `0600`, recorded checksums without printing data, deleted the Secret,
confirmed absence, restored the backup, and verified the four data fields had
the same combined SHA-256. A hard refresh then returned `Synced Healthy` with
the managed baseline versions intact.

The final PASS recorded backup-file SHA-256
`a6d3c0996605196c667a1ca054e66657df8c230428b0feae7126886ad7121e10`
and Secret-data SHA-256
`fa2d5605f57722701b6dd62af21275645826b79aaad994d1444d3f086b51f641`.
The exact-name cleanup removed the credential backup, local repository,
containers, volumes and network. During development, a static dumb-HTTP server
and then Alpine's base `git` package both failed Argo smart-HTTP negotiation;
the accepted drill uses `git-http-backend` from Alpine's `git-daemon` package,
so PASS reflects a real authenticated Git transport rather than YAML-only
validation.

The accepted run built two OCI images from pinned base
`node@sha256:fe4f6d74e20370acb04ad889077d14d0f64a9c8ea6a42bc60cddf1e844699914`,
with version baked into image configuration and no Pod-supplied version env.
The resulting manifest digests were v1
`sha256:6a7c71756ba9405b93532e476c8f2667b3d3c4b271eaf6f0d6955f48cdf9ab3a`
and v2
`sha256:615e00017db7ff1a746dd4a7c2b97c0f4d13b0863a97cdc3c21c838c4c7a6d5e`.
The archives were imported into the disposable K3s containerd content store
and given local digest-qualified image records; nothing was pushed externally.

Three real local Git revisions were baseline
`6dd7ab937c24dc237024478e6f0b5336dd4ba228`, forward change
`87b65ab8b4a4a6583a6a69e02aee704e0fe3e85a`, and revert
`98ca0f323bfe26eeba8aa1b1c96c565bceec447e`. The forward diff changed only
`apps/recovery-proof/service-a.yaml` from the v1 digest reference to v2. Argo
automated sync reported `Synced Healthy`, created a new Ready Pod, and the
runtime imageID contained the v2 digest while HTTP returned `/version=v2` and
`/health=healthy`. The Git revert created a new revision and Ready Pod, restored
the v1 digest in both Deployment and runtime imageID, and returned HTTP v1.

Target Pod UIDs were `31118e62-8624-4f5b-8824-ba6c24612649`,
`e820ca0f-6aa9-4a13-a31f-deac6550fbc0`, and
`ce29bbd5-462b-4631-8a28-70d5d8a81878` for baseline, forward and rollback.
The Deployment UID stayed stable and its generation increased. Before the
change, after forward sync and after rollback, the sibling and second
Application retained exactly the same Deployment UID/generation/image/env/
availability, Ready Pod UID and HTTP health/version. Both Applications follow
the same `main`, so the unaffected Application may report the global repository
revision; isolation is proven by unchanged workload fields, consistent with
K06 semantics.

This proves the controller path and synthetic Kubernetes repository-Secret
backup/reprovision lifecycle. It does not prove recovery of a real GitHub SSH
deploy key, external Git availability/host verification, an approved secret
store, production Argo credentials/state, disaster restore on another host, or
live application workloads. This adds real isolated build and image-digest
rollback acceptance, but direct containerd import does not test registry push/
pull, GitHub Actions, Docker Hub or protected review and therefore does not
close live O04.5.
Those production gates and O04.5/O04.6 remain open.

O04 is therefore not Done. O04.1–O04.4 are closed; O04.5, O04.6 and the O03
dependency remain open.

## O04.5 live delivery and rollback — 2026-10-27

The forward live source delivery is recorded in APP_MONITORING: successful
Actions runs 40462494335/40464058197 published Docker Hub SHA images; the scoped
updater wrote GitOps and Argo deployed the app. The environment correction
remained development throughout this rollback demonstration.

- Rollback PR https://github.com/Ch3nT0/platform-gitops/pull/3 merged at
  `5a5b0d789901e94c25fc0c677ceb5e840de71b1b`, selecting source
  `a42178b665f3f5beafc2e50d7628cc9e73750725`. Fresh Ready Pod UID
  `24cf237a-9194-4f29-9aaf-65c928beb87b` ran imageID
  `sha256:6076e8ddc016934b98a54bda2658802386213e6773c5f77821b22986de51f27c`.
- Restore PR https://github.com/Ch3nT0/platform-gitops/pull/4 merged at
  `5bcad9c03c203781174b309717bfada827c76826`, restoring source
  `ebe12f17cdbf08092a8a95a339aa87d566af8ecb`. Fresh Ready Pod UID
  `51415128-c12e-480d-b87e-65ff2833b59a` ran imageID
  `sha256:8d12c41ca85be6e6000cc79aeb08c2b6c3dad48f821fbab5b22b0e17a19d6e6a`.

Both checkpoints verified Argo's exact revision plus Synced Healthy, completed
rollout, public health 200, metrics target up, source-version/environment inside
the running Pod and zero restarts. Each GitOps change touched only the API's
image field; restore reversed that field to its baseline. Eleven unrelated
Deployment UID/generation/spec hashes and one Monolithic container ID/image/
start/health fingerprint matched the pre-demo snapshot. There was no second
active microservice app during this run; the historical multi-service/multi-app
isolation evidence remains K06 rather than being re-labelled as new.

The app was left at its original source version, not the rollback image.
O04.5 is now complete. O04 overall remains Doing for O03 and independent full
runbook execution O04.6; isolated restore proofs are still not production
disaster-restore evidence.

## Deployment-helper consistency fix — 2026-10-27

Runbook review found a repeatable configuration loss in the shared
`scripts/deploy-thuc.sh`: build used the current COMPOSE_FILE/.env, but recreate
specified only docker-compose.yml + aiops/compose.aiops.yml. Real Docker Compose
rendering confirmed the old recreate command omitted app-config.kubernetes.yaml
and all three observer bind mounts; the current resolved config contained them.

The helper now validates with `config --quiet` and recreates through the same
`docker compose` resolution used by backup/build/health checks. It still replaces
only Backstage. Bash syntax and quiet Compose validation passed. Parsed config
comparison confirmed the resolved command and required observer mounts exactly
match the running container, without printing expanded environment values.
The runbook and commented env example now describe the installed four-file
configuration. This check did not execute the deploy helper or restart services;
the host-side script change applies on its next invocation. O04.6 still needs
the independent recipient's actual walkthrough.
