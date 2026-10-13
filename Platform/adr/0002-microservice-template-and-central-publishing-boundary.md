# ADR 0002: Separate Microservice sources and central publishing identity

- Date: 2026-10-13 (Asia/Bangkok)
- Status: Accepted; S01-MICRO publication verified
- Scope: Mạnh preparation/S01-MICRO and the blocking Thực A03/A04 contract

## Context

Microservices require an application repository and a distinct GitOps repository.
Developer identity comes from Keycloak/catalog; the publishing GitHub account is
centrally managed. A wizard cannot be the security boundary because users can
submit scaffolder requests directly. The existing single-host Docker and K3s
stack already has public proxy routes and persistent shared platform volumes.

## Decision

Keep a dedicated Microservice template under `examples/templates/microservice`,
with separate `skeleton/app` and `skeleton/gitops` roots and explicit fetch/publish
source paths. Repository names are `<name>` and `<name>-gitops`, using `main`
and private repositories as verified by live publication. The S01 structure establishes metadata and root separation;
application implementation, image CI, manifests and GitOps deployment remain K01
and subsequent tasks. Do not modify the Monolithic template or depend on its tasks.
The application root includes a minimal GitHub Actions structure check so the
central credential can be tested against workflow-file publishing. It is not the
future image build/push pipeline.

Use a server-side fixed GitHub owner and integration credential. Do not expose a
publishing owner/token form field. Resolve repository targets in a backend action,
validate authenticated catalog identity and catalog team ownership, and enforce
the same boundary on `publish:github` execution. Missing configuration fails
before publication. Record actor and owner in a token-free audit contract.

Register the descriptor in development and Compose catalog locations. Validate
parameters, render both roots with the installed Backstage renderer, check file
lists and catalog YAML, and exercise positive/negative wizard paths. Local sample
fixtures are not approved external account names and do not attest repo creation.

Retain public 80/443 for Caddy and private cluster administration through the K3s
container. Use stateless sample services in `demo-*` namespaces with ClusterIP;
configure application ingress only when a real deployment is available. Keep
Kubernetes admin config and credentials out of generated sources and evidence.
Document backup/rollback/removal boundaries before adding workloads, preserving
the shared Docker database, Vault and monitoring volumes.

## Consequences and acceptance boundary

The template and backend contract were verified locally and by a live wizard task.
Task `d101004b-1a4b-443e-961b-0deb0752e7e8` created private application and
GitOps repositories under `Ch3nT0`; the application repository contains a
workflow. Catalog registration completed with the selected group as owner.
A03 still requires credential-failure matrix evidence. S02 requires real Actions secret
provisioning evidence and is not implied by source-root rendering. CI GitOps write,
Argo CD repo read and registry pull credentials remain separate scoped inputs.

No placeholder deployment link proves an Argo Application exists. K05 is not
complete solely because the existing cluster is Ready. Unconfirmed external
registry namespace and image visibility decisions stay open in the plan.

## Evidence

See [server inventory](../../Plan/Manh/evidence/PREPARATION.md),
[recovery boundaries](../k3s/runbooks/microservice-preparation-recovery.md), and
the task-specific validation records linked from the Mạnh/Thực plans. Checkbox
completion must reflect executed checks; simulated tests cannot substitute for
live publication or deployment acceptance.
