# ADR 0003: Microservice runtime skeletons and GitOps image field

- Date: 2026-10-13 (Asia/Bangkok)
- Status: Accepted for K01
- Scope: Mạnh K01; K03–K05 delivery remains future work

## Context

The S01 template produced separate application and GitOps repositories but no
runnable service or Kubernetes manifest. Developers need a runtime choice while
the deployment contract remains the same across services. The Docker Hub account
and delivery credentials are not yet configured.

## Decision

Offer exactly three runtime values: `nodejs`, `python`, `java`. Use separate,
fixed source directories and conditional `fetch:template` steps so only the
selected runtime appears in the app repository. The corresponding samples use
Node.js 22, Python 3.12 and Java 21. Every runtime listens on `0.0.0.0:8080`,
exposes `GET /health`, has a test and builds a container image that runs without
root privileges. The app root contains only a structure-check workflow until
S02/K03 make image CI safe to activate.

Use one GitOps root with a Deployment, ClusterIP Service and Kustomize entry
point. Set matching namespace/selectors/ports, health probes and resources. K04
will update only `deployment.yaml` at
`spec.template.spec.containers[0].image`. The initial `:bootstrap` tag is a
placeholder; K03/K04 must replace it with a pushed source-SHA image and record
its digest before K05 enables the Argo CD Application. No secret or runtime
source belongs in GitOps.

The current wizard image repository parameter remains part of the S01 contract.
K03 must replace it with a backend-fixed Docker Hub namespace and per-app
repository derived from the app name. K01 does not claim the CI/CD path works.

## Evidence

See [K01 validation](../../Plan/Manh/evidence/K01.md). The actual Backstage
render action checked all three roots; all Docker images built and returned
HTTP 200 at `/health`; kubectl accepted the rendered manifests in dry-run; and
the public wizard selected Python successfully.
