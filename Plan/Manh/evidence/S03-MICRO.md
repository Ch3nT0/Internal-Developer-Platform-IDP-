# S03-MICRO — retry and partial failure (2026-10-15)

**Status:** Done. Recovery is verified for the app repository, GitOps
reservation, secret provisioning, initial image dispatch, catalog registration
and Argo CD Application phases.

## State model and operator contract

| State before retry | Safe retry behavior | Collision / operator action |
| --- | --- | --- |
| No app repository and no `apps/<app>` path | Publish the app repository, then continue in template order. The publisher writes `.portal-provisioning-task` before its first push. | A repository API/read failure stops before publication and reports a stable, redacted error. |
| App repository exists; GitOps path is absent | Reuse only when `.template-root`, catalog owner membership and the exact Backstage task ID marker match. Continue with secrets/build and GitOps reservation. | A missing/different task marker or owner is a collision. The action fails closed and does not publish over the repository. |
| App repository and secrets exist; initial image dispatch failed | Re-running secret provisioning replaces the same two fixed secret names, reconfirms metadata, keeps `IMAGE_CI_ENABLED=true`, and dispatches the immutable-SHA build again. | Fix GitHub Actions permission/indexing using the reported task ID, repository URL and phase; do not republish. No credential value is emitted. |
| App repository exists; `apps/<app>` is absent | Reserve only the derived path. A non-fast-forward update rereads HEAD and retries without force push. | Read/create/ref failures report task ID, repository URL, path, phase and recovery action. Candidate commits do not move the branch. |
| `apps/<app>` already exists | Identical content plus the repository-ID ownership marker returns `already-reserved` without a new commit. | Different/missing ownership or content is a collision; do not overwrite or delete it automatically. |
| Catalog registration failed | The preceding repository, secrets/build dispatch and GitOps path remain unchanged. The custom action retries bounded catalog writes and descriptor reads against the fixed central app repository. | An exact existing location is reused as `already-registered`; the returned Component name and owner must still match the task. Direct calls with a foreign repo, unauthorized actor or mismatched entity fail closed. |
| Argo Application creation failed | K05 bootstrap inspects the deterministic app/path/namespace and reapplies the exact owned Application. | Fix the reported source/path problem and rerun the idempotent bootstrap. |

## Controlled failure matrix

| Failure | Asserted result | Recovery result |
| --- | --- | --- |
| Existing app repository, same group but different task | Rejected as `repository collision`; stock publisher is not called. | Operator resolves the name/ownership collision; no automatic overwrite. |
| Initial image workflow temporarily returns 404 | Bounded retries occur after secrets are confirmed and CI is enabled. | A later attempt dispatches `ci.yaml` on `main`. |
| Initial image dispatch exhausts all attempts | Error contains `taskId`, phase and repository URL; secret values and remote response body are absent. | Re-running the action safely replaces fixed-name secrets and dispatches once when GitHub recovers. |
| Secret-name confirmation is incomplete | CI remains disabled and no workflow is dispatched. | Retry provisioning after restoring GitHub secret metadata access. |
| Shared GitOps ref moves concurrently | Candidate update receives 422, rereads HEAD and creates a new non-force commit. | Reservation succeeds from the fresh head. |
| Shared GitOps ref update is forbidden | Branch remains unmoved; error identifies phase/path and candidate commit. | Restore central updater permission, then retry reservation. |
| Existing GitOps path has foreign/different content | No commit is created and no content is changed. | Choose a different app name or resolve ownership manually. |
| Catalog add/read fails temporarily | Bounded retry keeps the same resolved `catalog-info.yaml`; no preceding resource is recreated. | A later attempt returns `registered` and the verified Component entity ref. |
| Catalog add succeeds but its response is lost | The action reinspects the exact URL location after retry exhaustion. | An exact location is reused as `already-registered`, then its descriptor identity and owner are verified. |
| Catalog remains unavailable | Error contains task ID, phase and catalog location plus a retry instruction; upstream error bodies are omitted. | Restore catalog access and retry the failed step against the same published repository. |
| Argo Application points at a missing path | Live Application reported `ComparisonError`; the tightened bootstrap rejected the differing existing spec with exit 4 and did not overwrite it. | After an operator verified the ownership hash and repaired the exact path, hard refresh returned `Synced Healthy`; the idempotent bootstrap then accepted the resource. |

## Redacted verification

Run from `Platform/backstage`:

```text
yarn node scripts/validate-microservice-template.mjs
descriptor and wizard schema: passed
multi-service app skeleton isolation: passed
shared GitOps render is present without per-app GitOps publication

yarn test packages/backend/src/scaffolderCentralGithub.test.ts \
  packages/backend/src/scaffolderGithubSecrets.test.ts \
  packages/backend/src/scaffolderSharedGitops.test.ts \
  packages/backend/src/scaffolderCatalogRegister.test.ts --runInBand --forceExit
Test Suites: 16 passed, 16 total
Tests:       224 passed, 224 total

yarn tsc --pretty false
Done
```

The catalog suite injects transient add/read failures, an ambiguous lost add
response, retry exhaustion, foreign repository input and a mismatched entity.
The registration action accepts the `/blob/main` URL emitted by `publish:github`
and resolves the descriptor to the catalog's `/tree/main/catalog-info.yaml` URL.
It uses an in-memory CatalogService substitute, so no live catalog or remote
repository was mutated. The broader existing suites use synthetic tokens/secret
values and assert that observables do not contain them. This file records secret
names only. No credential or remote response body is included.

## Live Argo recovery

On 2026-10-15, K05 deliberately changed the live Application source to the
nonexistent `apps/k03live-1014b-missing`. Argo CD reported `ComparisonError`.
The first recovery run restored the owned source path and waited until the
Application was `Synced Healthy`. The final fail-closed implementation requires
both the ownership hash and source/project/destination identity fields to
match, so a repeated failure was rejected without overwrite. An operator
verified ownership, repaired the path, and hard refresh returned
`Synced Healthy`.
No credential value was printed or recorded.
