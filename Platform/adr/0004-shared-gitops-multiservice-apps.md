# ADR 0004: Shared GitOps repository for multi-service apps

- Date: 2026-10-13
- Status: Accepted; K01B/K02 implemented, delivery K03–K06 pending
- Scope: Microservice K01B–K06

## Context

S01/K01 currently scaffold one service into an app repository and create a
separate GitOps repository for that app. The required topology is one app code
repository per app, potentially many services in that app, and one GitOps
repository managing every app. The existing K3s and Argo CD installation will
be reused.

## Decision

Maintain one central GitOps repository, provisionally named `platform-gitops`.
Each app owns only `apps/<app>` in that repository. Create one code repository
per app with `services/<service>` directories. Each service chooses Node.js,
Python or Java independently and has its own Deployment, Service and Docker Hub
image. All services of an app run in namespace `demo-<app>`; different apps use
different namespaces. Create one Argo CD Application per app, with its source
path set to `apps/<app>` in the shared repository and its destination set to
that app's namespace. The existing Argo CD instance reads the shared repository
and synchronizes changes automatically.

The wizard does not accept arbitrary repository, namespace, image account or
GitOps path values. The backend derives and validates these values and rejects
collisions. Creation is idempotent: an existing app repository or path is never
overwritten by a different request. Adding a service to an existing app uses
an explicit update flow rather than rerunning the create flow.

On a push to `main`, app CI tests and builds the affected services, publishes
one immutable source-SHA image per service under the shared Docker Hub account,
and requests an image update. A central updater authenticates the GitHub Actions
run, maps its immutable repository identity to an app, and may change only the
image field of that app's service manifest. The credential that writes the
shared GitOps repository stays with the updater, not in every app repository.
The updater handles concurrent changes and branch protection without force
push. Argo CD gets read-only access. An Application is enabled only after all
initial images exist.

## Consequences

One GitOps repository gives a single audit and review point for deployment
state. Per-app paths and Applications keep ownership and sync status separate.
The shared write credential has a larger potential blast radius, so path and
field authorization, identity verification, and concurrent-update tests are
required before production use. A failure in one service's build must leave
its deployed image unchanged and must not prevent healthy services from keeping
their current state.

This decision supersedes the **per-app GitOps repository topology** in
[ADR 0002](0002-microservice-template-and-central-publishing-boundary.md) and
the **single-service app layout** in [ADR 0003](0003-microservice-runtime-skeleton-and-gitops-image-field.md)
for future K01B–K06 work. The runtime, health, container and image-field
contracts already validated in K01 remain useful. S01/K01 evidence records
the earlier implementation; it does not establish that this design is running.

## Acceptance

Render two apps, including one app with two services using different runtimes.
Verify one code repository per app, exactly one shared GitOps repository, one
namespace and Argo CD Application per app, and per-service image updates. Trace
`main` push through CI, Docker Hub, GitOps commit and Argo CD sync. Roll back
one service without changing the other service or another app. Test path
collisions, concurrent updates, old runs, credential failures and partial
creation/retry before marking K01B–K06 done.
