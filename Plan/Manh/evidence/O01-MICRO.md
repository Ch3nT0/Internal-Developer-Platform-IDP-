# O01-MICRO evidence — portal links and deployment status

**Dates:** 2026-10-17 through 2026-10-20. **Status:** Doing. Frontend and read-only
K3s backend connectivity, authenticated UI/error states and cross-project
denial have been verified. O01.1/O01.2 still await independent review and merge
of the fresh Component's protected Argo-link descriptor PR, followed by catalog
refresh.

## Component metadata and links

The Microservice app renderer emits a Component with its requested catalog
owner, `github.com/project-slug`, and `backstage.io/kubernetes-id`. It emits
links for the application repository, the app path in the shared GitOps
repository, GitHub Actions, and the Argo CD Application. The Argo link uses the
configured public URL and the live-compatible hash route
`/#/applications/argocd/<app>`.

The two K06 Components still expose only the first three links in the live
catalog. Their Argo link updates are awaiting independent approval and merge:

- [`k03live-1014b` PR 8](https://github.com/Ch3nT0/k03live-1014b/pull/8)
- [`thuc-live-1015` PR 1](https://github.com/Ch3nT0/thuc-live-1015/pull/1)

The repositories are private, so their current PR state could not be confirmed
through the unauthenticated GitHub API from this checkout. The last
authenticated read-back recorded in [K06 evidence](K06.md) found both PRs open
with zero reviews and both branches still requiring one independent approval.
On 2026-10-17 both PR branches gained namespace and label-selector annotations
for Kubernetes status. An authenticated read-back found each PR still open,
touching only `catalog-info.yaml` (+5/-0), with zero reviews while `main`
requires one approval. No review rule was lowered or bypassed, and neither PR
was self-approved or merged during this work.

## Deployment status feature

The existing Backstage dependencies already included the Kubernetes frontend
and backend plugins. The backend module was registered, and generated
Microservice Components already carried `backstage.io/kubernetes-id`, but the
frontend plugin was absent from the New Frontend System feature list. The app
now registers `@backstage/plugin-kubernetes/alpha`, which contributes the
Kubernetes catalog entity content. The previous review found that registration
alone did not work because the backend had no cluster locator or credential.
This is now corrected through `app-config.kubernetes.yaml` and a dedicated
ServiceAccount. The generated catalog descriptor now has
`backstage.io/kubernetes-namespace` and a selector matching existing workload
labels. The cluster-admin kubeconfig is not mounted into Backstage.

On 2026-10-17, the observer was installed in K3s and bound only in the two
labelled demo namespaces. Its ClusterRole contains only `get/list/watch` on
Pods, Services, Deployments and ReplicaSets. A request from inside the running
Backstage container using that observer token returned HTTP 200 for Pods in
both demo namespaces, HTTP 403 for Argo CD Pods, and HTTP 403 for app Secrets.
The rebuilt Backstage container was healthy and readiness returned 200. An
anonymous request to `/api/kubernetes/clusters` returned 401. Workloads in the
first app matched the generated `app.kubernetes.io/part-of` selector.

The portal permission policy now allows Kubernetes cluster/resource reads only
for registry-bound identities, while the arbitrary Kubernetes proxy remains
denied. The Kubernetes backend looks up the requested entity through the
caller's catalog credentials. The subsequent live user A/B direct-API denial
test is recorded in [O03-MICRO](O03-MICRO.md): creator A received Catalog and
Kubernetes HTTP 200; unrelated user B received 404 and 400 respectively.

A focused app test asserts that the Kubernetes plugin is part of the feature
list. The existing renderer test asserts that the generated Argo URL is the
hash-route URL. Local validation passed on 2026-10-16:

| Check | Result |
| --- | --- |
| App test (`App.test.tsx`) | 2/2 passed, including Kubernetes feature registration |
| Microservice renderer test | 7/7 passed, including the Argo hash-route link |
| Backstage TypeScript | passed again after observer integration |
| Permission policy + renderer focused tests | 14/14 passed |
| `git diff --check` | passed |

## Historical 2026-10-17 acceptance checklist

After an independent reviewer approves and merges both descriptor PRs:

1. refresh both catalog locations and verify all four links from each live
   Component page;
2. verify the owner, repository annotation and Kubernetes annotation against
   the live K06 resources;
3. exercise healthy, no-resource, backend-error and permission-denied states
   through the portal with authorized and unauthorized identities;
4. confirm links, tooltips and errors contain no credentials, and record how a
   developer follows the CI and Argo links to diagnose a failed deployment.

The later 2026-10-19 fresh Component audit below completed the UI-state and
credential-display checks in items 3–4. The fresh app's descriptor PR 1 remains
the current blocker for accepting its corrected Argo link in items 1–2.

## 2026-10-19 fresh Component audit

The authenticated `k05-rbac-1019a` scaffold supplied a fresh live Component,
so O01 was rechecked without relying on the removed historical K06 workloads.
The catalog entity has the expected group owner, private app repository,
shared GitOps path, repository Actions link, Kubernetes namespace and workload
selector. Successful CI run
[`39185864518`](https://github.com/Ch3nT0/k05-rbac-1019a/actions/runs/39185864518)
is the run-specific build evidence; the Component's “Build workflow” link
correctly points to the repository Actions page and does not claim to represent
that single run. Argo reported the matching Application `Synced Healthy`, its
Deployment 1/1 Available, and the public health route returned HTTP 200.

The fresh audit exposed a configuration gap: the Component's fourth link used
`argocd.example.test`, although the deployment has a configured public Argo
URL. `docker-compose.yml` now passes `ARGOCD_PUBLIC_URL` into Backstage. The
recreated service became ready, and the configured public Argo base returned
HTTP 200. The existing live descriptor cannot change through a local catalog
mutation; protected
[`k05-rbac-1019a` PR 1](https://github.com/Ch3nT0/k05-rbac-1019a/pull/1)
changes only that URL (+1/-1). It remains open with zero reviews because
`main` requires an independent approval. No protection setting was changed.

O01.1 is therefore verified except for the corrected live Argo link. O01.2
has the runtime configuration fix but still needs the protected descriptor
merge and catalog refresh. The healthy, no-data, backend-error and authenticated
cross-user states are now evidenced below, together with the final rendered
error and credential-leakage review.

### Authenticated UI and state matrix

Fresh headless OIDC sessions on 2026-10-19 used creator A, unrelated user B
and the platform admin. The run stored no screenshot or browser state and did
not print passwords, tokens, authorization/callback URLs, or API bodies.

| Case | Live UI/API result | Result |
| --- | --- | --- |
| Creator A, normal Component | Component metadata rendered; after restoring the Kubernetes deployment overlay, cluster and entity-resource requests returned 200 and the tab reported no pod errors. | Pass, except the live Argo href is still the pre-PR fallback. |
| Admin, normal Component | The same catalog, cluster and entity-resource requests returned 200. | Pass, with the same Argo-link blocker. |
| Unrelated user B | Direct Component lookup returned 404; no project links or Kubernetes content rendered. This is the portal's non-disclosing denial. | Pass. |
| No resources | An authenticated controlled response with an empty Kubernetes item list rendered the explicit no-resources state. | Pass. |
| Backend unavailable | After deploying the local content override, an authenticated creator-A session intercepted the Kubernetes request with a controlled 503. The tab showed “Deployment status is temporarily unavailable” and “Reload this page to retry”, and did not render the injected secret marker. Exactly one Kubernetes request was intercepted. | Pass. |

The first normal-state run found that a base-file-only Backstage recreate had
removed `app-config.kubernetes.yaml` and both observer mounts. Authenticated
cluster-list requests consequently returned 404 even though the plugin was in
the image. Recreating Backstage with both `docker-compose.yml` and
`k3s/compose-backstage-kubernetes.yml` restored the mounts and changed the
creator/admin cluster and resource requests to 200. The required two-file
command and 404 recovery symptom are now explicit in the Kubernetes README and
operator runbook.

The app now overrides the Kubernetes plugin's existing
`entity-content:kubernetes/kubernetes` extension with a local loader. The local
content calls `useKubernetesObjects` once, preserves the plugin's resource and
pod-error rendering, and replaces raw request failures with separate safe
permission and temporary-unavailability messages. Focused tests cover empty,
401, 403 and 503-like errors, including suppression of secret-bearing upstream
text.

Rendered overview text, link labels, the empty state and controlled error
surface were scanned for bearer/token/password markers; none appeared. Link
destinations contained no query credentials. Repository, GitOps and Actions
destinations are correct. The Argo destination remains wrong until protected
PR 1 receives independent approval, merges, and the catalog is refreshed.
O01.3 and O01.4 are complete. O01 remains **Doing** because O01.1/O01.2 still
require the reviewed Argo link.

### Safe error UI validation (2026-10-19)

The Backstage service was rebuilt and recreated with both Compose files, then
reached healthy status. The validation did not print credentials, tokens,
authorization/callback URLs or API bodies, and screenshots, traces and video
were disabled.

| Check | Result |
| --- | --- |
| `yarn workspace app test --watch=false --runInBand SafeKubernetesContent.test.tsx` | 4/4 passed |
| `yarn workspace app tsc --noEmit` | passed |
| `yarn workspace app build` | passed |
| Compose image build (includes repository-wide `yarn tsc` and backend/app production build) | passed; service recreated with Kubernetes overlay and became healthy |
| Fresh creator-A OIDC browser session with one controlled Kubernetes 503 | passed in 7.2s; actionable retry text rendered, injected secret marker absent, exactly one Kubernetes request observed |
| `git diff --check` | passed |

The only remaining acceptance blocker is protected
[`k05-rbac-1019a` PR 1](https://github.com/Ch3nT0/k05-rbac-1019a/pull/1):
it still requires independent review, merge and catalog refresh before the live
Argo link can be accepted. This work did not approve, merge, or change branch
protection.

### Legacy Component without namespace metadata (2026-10-19)

Opening the Kubernetes tab of `k02micro-1013a` produced four 403 errors for
Pods, Services, Deployments and ReplicaSets. Backstage logs showed that this
older catalog entry caused cluster-scope list requests. The observer
ServiceAccount deliberately has read access only to approved app namespaces;
the old app also has no current `demo-k02micro-1013a` namespace or Argo
Application. The current template already emits both namespace and label
selector annotations for new apps.

The local Kubernetes content now checks for
`backstage.io/kubernetes-namespace` and
`backstage.io/kubernetes-label-selector` before using the resource hook. For a
legacy entry missing either annotation, it displays an actionable
"Kubernetes status is not configured" state and makes no cluster-wide request.
It does not expand the observer's RBAC. Focused tests passed 5/5, including a
no-request assertion for `k02micro-1013a`; app TypeScript and the rebuilt
Backstage image passed, and the service became healthy. A fresh Keycloak
browser session on the public portal showed that state with zero Kubernetes
resource requests (1/1 live check passed). The temporary browser harness was
removed after validation; no browser state or credentials were retained.

## Final catalog follow-through (2026-10-20)

Authenticated GitHub and live catalog read-backs found no merge to refresh.
`k03live-1014b` PR 8, `thuc-live-1015` PR 1 and `k05-rbac-1019a` PR 1 remain
open and blocked with zero reviews. Each protected `main` still requires one
approval, enforces protection for administrators and disallows force pushes;
each PR still changes only `catalog-info.yaml` with the intended metadata/link
update.

The live database confirms all three component names, generic group owners,
repository annotations, Kubernetes IDs and repository/GitOps/Actions links.
The two historical Components still expose three links and have no namespace
or selector. The fresh Component exposes four links and the correct namespace
and selector, while its Argo link remains the pre-PR fallback. The running
Backstage service does receive a valid configured public Argo URL, so the
remaining stale value is confined to the protected descriptor/catalog record.
O01.1 and O01.2 remain open pending independent approval, merge and catalog
refresh; O01.3 and O01.4 remain complete.

## Live catalog follow-through — 2026-10-27

Under the owner-authorized single-account policy, live app descriptor PR 1
merged at `ebe12f17cdbf08092a8a95a339aa87d566af8ecb`. Review of its final diff
confirmed exactly one Argo host replacement in `catalog-info.yaml`. Catalog
processing refreshed normally; PostgreSQL `catalog.final_entities` now contains
the real Argo URL, correct group owner/namespace/selector, app repository,
shared GitOps path and Actions links, with refresh errors `[]`.

An authenticated Chromium check as the creator opened the live component page:
the correct Argo anchor was present and `argocd.example.test` absent. The existing
read-only public-HTTPS O03 user A/B test passed 1/1: creator Catalog/Kubernetes
200/200, unrelated user Catalog 404 and workload access denied. No new task or
repository was submitted by these checks.

The descriptor merge triggered normal image CI run 40464058197, which succeeded.
Argo reconciled GitOps revision `d477026fdbbaa7778046287961922951fc8c97b6` and
reported Synced Healthy; rollout completed. Public application health/root are
200, and `up{job="microservice-app-metrics"}` remains 1.

This resolves O01.1/O01.2's stale-link blocker for the current live app
`k05-rbac-1019a`. The two historical K06 descriptor PRs were not merged or
re-created, and their removed workloads were not brought back. This check does
not repeat K06 multi-app rollback or close the overall O03/O04 failure/handover
matrices. Earlier independent-review requirements describe historical checks;
the explicit single-account policy change is recorded in APP_MONITORING.
