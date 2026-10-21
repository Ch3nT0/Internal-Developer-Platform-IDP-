# Microservice software template

K01B renders one application repository with `services/<service>` for each
selected Node.js 22, Python 3.12 or Java 21 service. The wizard accepts an app
name, catalog owner/system, environment and a nonempty service
list. The backend validates unique DNS-compatible names and derives the
namespace, central GitHub owner, shared GitOps repository and Docker Hub image
names from server-side configuration.

The service named `api` is public by default; other services stay internal.
Each service also has an HTTP exposure selector to override that default. Public
routes are generated in the app's GitOps path and become available after K05
bootstraps Argo CD, at `https://<portal-host>/apps/<app>/<service>/health`.
The public proxy forwards `/apps/*` to Traefik, which strips the app/service
prefix before forwarding to the ClusterIP Service. No per-app Caddy edit is
needed. The ingress and middleware are owned by Argo CD, so they survive a
cluster rebuild after the app is bootstrapped again.

The template renders `gitops/apps/<app>/services/<service>` in its task
workspace, publishes exactly one app repository, then asks the guarded backend
action to provision the fixed Docker Hub secrets, enable the gated image CI and
dispatch its first build. Only after provisioning does it reserve `apps/<app>`
in the configured shared GitOps repository. No
per-app GitOps repository is created. The generated `:bootstrap` images are
placeholders. K03/K04 must publish and record immutable images before K05
enables an Argo CD Application.

## Retry and partial failure

Run creation and recovery from the same Backstage task so action checkpoints
remain available. Do not start another scaffold to add a service or work around
a failed step.

| Last completed step         | Durable state                                                                  | Recovery                                                                                      |
| --------------------------- | ------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------- |
| None                        | No app repository or shared path was created                                   | Fix authorization/configuration, then retry the task.                                         |
| `publish-app`               | The app repository URL in that step's output exists; the shared path may not   | Fix the reported shared-repository failure, then retry from the failed step.                  |
| `provision-actions-secrets` | App repo has registry secrets and enabled CI; initial dispatch may need retry  | Retry this action without republishing; fixed-name writes and variable update are idempotent. |
| `reserve-gitops-path`       | App repository and owned `apps/<app>` path exist; catalog registration may not | Retry catalog registration using the published repository contents URL.                       |
| `register`                  | App repository, shared path and catalog entity exist                           | Creation completed; inspect task outputs for URLs, commit and entity ref.                     |

The reservation action verifies the app repository through GitHub and writes an
ownership marker tied to its immutable repository ID. It also requires the
catalog-resolved task actor to belong to the selected owner Group. A retry with
the same repository identity and identical generated files returns
`already-reserved`. A foreign marker, missing marker or
changed content is a collision and is rejected without overwriting or deleting
the existing path. Repository/ref failures report the failed phase and whether
the remote ref changed. The task outputs show app repository URL, shared GitOps
repository/path/commit/reservation state and catalog entity when their steps
complete.

All services listen on port 8080 and expose `GET /health`. They also expose
Prometheus request count and duration on a separate port 9090. The public
Ingress targets only the HTTP port; the generated ClusterIP Service marks its
metrics port for internal scraping. The metrics labels are limited to app,
service, environment, source-SHA version and HTTP status. Health probes are
excluded from request counts. The image workflow supplies the source SHA as a
build argument, so each service reports the version actually built. Their
Dockerfiles run tests during build.

Metrics exposure in a newly generated app does not itself configure Prometheus
discovery or project-scoped access to the shared datasource. Those collection
and authorization gates must be validated before treating AI Ops request/error
or latency results as live evidence.

For local schema checks, from `Platform/backstage` run:

```sh
node scripts/validate-microservice-template.mjs
```

The installed backend action tests exercise multi-service render contracts.
Set `GITHUB_CENTRAL_OWNER`, `GITHUB_SHARED_GITOPS_REPOSITORY` and
`DOCKERHUB_ACCOUNT` in the Platform environment before using the live wizard.
The shared-path action also requires its backend-only GitHub credential and
configured repository; these values are never wizard inputs or app-repository
secrets.
