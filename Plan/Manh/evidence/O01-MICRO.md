# O01-MICRO evidence — portal links and deployment status

**Date:** 2026-10-17. **Status:** Doing. Frontend and read-only K3s backend
connectivity are deployed; authenticated UI-state and cross-project verification
remain open. Catalog refresh also awaits the protected descriptor pull requests.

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
caller's catalog credentials. A live user A/B direct-API denial test is still
required before treating that as proven tenant isolation.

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

## Remaining live acceptance work

After an independent reviewer approves and merges both descriptor PRs:

1. refresh both catalog locations and verify all four links from each live
   Component page;
2. verify the owner, repository annotation and Kubernetes annotation against
   the live K06 resources;
3. exercise healthy, no-resource, backend-error and permission-denied states
   through the portal with authorized and unauthorized identities;
4. confirm links, tooltips and errors contain no credentials, and record how a
   developer follows the CI and Argo links to diagnose a failed deployment.

Until those checks run against the live portal, O01.1–O01.4 and the overall
O01-MICRO acceptance criterion remain open.
