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
