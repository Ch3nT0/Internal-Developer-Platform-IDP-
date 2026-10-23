# Microservice E2E review — 2026-10-23

**Scope:** existing `k05-rbac-1019a` live application, read-only delivery
trace, browser authorization/failure-path tests and focused renderer/updater/
Kubernetes tests. This review did not create a new app, push a new source
commit, merge protected PRs or repeat the historical K06 rollback.

## Result and recovery

The first browser run against the public portal found a real runtime
regression: creator A's Catalog request returned 200, but the Kubernetes
workload request returned 404. The immediately preceding Backstage recreation
had used only `docker-compose.yml`, which omitted the observer config, token
and CA mounts. `/api/kubernetes/clusters` consequently returned 404. Recreated
Backstage with both `docker-compose.yml` and
`k3s/compose-backstage-kubernetes.yml`; its readiness returned 200, the
observer config and files were mounted, and the unauthenticated cluster route
returned 401 instead of 404. The ignored `Platform/.env` now sets
`COMPOSE_FILE` to those two files so a normal local Compose command keeps the
observer override. The runbook records the setting and verification.

After recovery, the public-HTTPS Playwright suite
`o03-micro-access.test.ts` passed **3/3**: creator A reads Catalog and
Kubernetes workload status; unrelated B cannot read the project; wrong-owner
and cross-project direct Scaffolder tasks fail before publishing or changing
the existing app. The first loopback-URL attempt was stopped because OIDC is
configured for the public portal origin; it is not an application failure.
Focused backend suites for app/GitOps rendering, shared path, image updater
and Kubernetes workload reader passed **38/38**. The safe Kubernetes UI suite
passed **5/5** (with a React/Material-UI `findDOMNode` deprecation warning).
`git diff --check` passed.

## Live delivery read-back

- GitHub `k05-rbac-1019a/main` remains at source SHA
  `2712df40d188c03f0588f610498e5344fcd5ddbe`. Actions run
  [39185864518](https://github.com/Ch3nT0/k05-rbac-1019a/actions/runs/39185864518)
  completed successfully at that SHA.
- Argo Application `k05-rbac-1019a` is `Synced Healthy`, tracking shared
  GitOps path `apps/k05-rbac-1019a` in namespace `demo-k05-rbac-1019a`, at
  revision `ad90bce34867a44d1c64e4e6eb2ead350bbfb056`.
- The API Deployment and Pod are 1/1 Ready, with zero Pod restarts and image
  `docker.io/ledoanmanh/k05-rbac-1019a-api:2712df40d188c03f0588f610498e5344fcd5ddbe`.
  The current shared GitOps Deployment file has the same image, and the Pod's
  `imageID` digest matches Docker Hub's SHA-tag digest
  `sha256:d085786ecb9a26ef06b9f2040aef6dadec43562b8305fdb65a99ee3c03ac8de0`.
  Public `/apps/k05-rbac-1019a/api/health` returned HTTP 200 and
  `{"status":"ok"}`.
- The live Catalog entity has the expected owner, app repository, shared
  GitOps path, Actions link and namespace. Its Argo link still points to
  `argocd.example.test`. The descriptor correction is in
  [PR #1](https://github.com/Ch3nT0/k05-rbac-1019a/pull/1), which remains
  open and blocked by review. The two older K06 descriptor PRs remain blocked
  too. No branch protection was changed.

## Limits

The green tests prove current authorization, rendering/updater contracts and
one deployed app's health. They do not re-prove a fresh code-change → image →
GitOps → Argo deployment or the isolated rollback on this date. K06's catalog
link criterion and O01.1/O01.2 remain open until descriptor review, merge and
Catalog refresh. O03's expired-credential and live checkpoint-retry cases also
remain open; do not mark O03 or O04 complete from these tests.
