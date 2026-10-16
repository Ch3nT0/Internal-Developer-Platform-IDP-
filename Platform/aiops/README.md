# Local AI Ops runtime

Ollama and Loki support the AI Ops backend and Operations panel. Both services
are private to the platform network, with no published host ports. The selected
model is `qwen2.5:1.5b`; operational data is not sent to a hosted AI provider.

## Run

From `END/Platform`:

```sh
docker compose -f docker-compose.yml -f aiops/compose.aiops.yml up -d loki ollama
docker compose -f docker-compose.yml -f aiops/compose.aiops.yml exec -T ollama ollama pull qwen2.5:1.5b
bash scripts/deploy-thuc.sh
```

Backstage reads the internal Prometheus/Loki/Ollama URLs and model from
`backstage/app-config.compose.yaml`. Prometheus uses the standard platform
configuration in `monitoring/prometheus/prometheus.yml`.

The deployment helper backs up Backstage/Keycloak, records the previous
Backstage image privately, builds/deploys Backstage and waits for readiness.
For an existing realm, `python3 scripts/configure-portal-identity.py` updates
the groups mapper and verified bootstrap administrator membership; importing
realm JSON alone does not update an initialized realm.

## Access and reports

Operations is available at `/operations` and in the catalog Component tab.
Backend registry checks enforce project creator/admin access. Old applications
are not automatically attributed. New projects remain `access-pending` until
external tool ACLs are provisioned and verified.

| API | Permission |
| --- | --- |
| `GET /api/ai-ops/projects` | Creator's projects; admins see all |
| `POST /api/ai-ops/projects/:app/analyze` | Authorized app/service/environment |
| `GET /api/ai-ops/reports/:id` | Initiator/admin with current project access |
| `DELETE /api/ai-ops/reports/:id` | Same report ACL |
| `GET /api/ai-ops/audit` | Admin only |

Requests use authenticated Backstage credentials. Reports expire after 24 hours;
cleanup runs hourly. Audit retention is 30 days; Loki log retention is 7 days.
The model receives only fixed numeric/category summaries. Raw logs and free
text are excluded from prompts. No model route runs shell/deploy/restart tools.

## Results and remaining work

The incident sample, demo scrape configuration, added tests and evaluation/
verification scripts were removed after validation at the user's request.
Results are recorded per task in [Thuc evidence](../../Plan/Thuc/evidence/README.md),
including [model evaluation](../../Plan/Thuc/evidence/AI06.md).

Application templates still need real telemetry integration. Missing sources
produce an explicit no-data/partial report. CPU/memory/deploy/event coverage,
native tool ACL, M04/K06 and AI07 remain incomplete; this runtime does not
replace those acceptance gates.

## Backup and rollback

`python3 scripts/backup-databases.py` creates private mode-600 dumps in
`.backups/<UTC>/`, which is Git ignored. Preserve PostgreSQL volumes and the
registry when rolling back. The previous image is recorded in
`.secrets/thuc-previous-backstage-image`; restoring it requires compatible auth
configuration because the baseline image lacks `portalCatalogIdentity`.
See [HANDOVER](../../Plan/Thuc/HANDOVER.md) for rotation and recovery guidance.
