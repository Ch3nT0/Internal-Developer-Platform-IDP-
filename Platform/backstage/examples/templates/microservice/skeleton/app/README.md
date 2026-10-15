# ${{ values.appName }}

${{ values.description }}

This repository contains all services for the application. Each service is
independently buildable under `services/<service>` and exposes `GET /health` on
port 8080.

| Service | Runtime |
| ------- | ------- |

{%- for service in values.services %}
| `${{ service.name }}` | `${{ service.runtime }}` |
{%- endfor %}

Deployment state is owned by `${{ values.githubOwner }}/${{ values.sharedGitopsRepo }}`
under `apps/${{ values.appName }}`. The Argo CD Application must remain disabled
until an immutable initial image exists for every service.

Pushes to `main` run `.github/workflows/ci.yaml`. The first push and manual
`workflow_dispatch` build every service; later pushes build services changed
under `services/<service>`. Each Dockerfile runs its runtime test stage before
the workflow pushes `${{ values.dockerHubAccount }}/<app>-<service>:<commit SHA>`. The repository
then obtains a GitHub Actions OIDC token and asks the central GitOps updater to
change only that service's Deployment image. The app repository receives no
shared GitOps write token. The repository must have `DOCKERHUB_USERNAME` and
`DOCKERHUB_TOKEN` Actions secrets before the
workflow is enabled. The provisioning action sets the repository variable
`IMAGE_CI_ENABLED=true` only after both secrets exist, then starts the initial
manual run. Until then, push events create a skipped run and cannot log in or
push. The workflow records the registry digest in its job summary and never
publishes a mutable `latest` tag.
