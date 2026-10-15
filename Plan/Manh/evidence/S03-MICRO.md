# S03-MICRO — retry and partial failure (2026-10-15)

**Status:** Doing. Recovery is verified for the implemented app repository,
GitOps reservation, secret provisioning and initial image dispatch phases.
Catalog registration has not been failure-injected independently, and Argo CD
Application creation does not exist until K05, so S03 is not marked Done.

## State model and operator contract

| State before retry | Safe retry behavior | Collision / operator action |
| --- | --- | --- |
| No app repository and no `apps/<app>` path | Publish the app repository, then continue in template order. The publisher writes `.portal-provisioning-task` before its first push. | A repository API/read failure stops before publication and reports a stable, redacted error. |
| App repository exists; GitOps path is absent | Reuse only when `.template-root`, catalog owner membership and the exact Backstage task ID marker match. Continue with secrets/build and GitOps reservation. | A missing/different task marker or owner is a collision. The action fails closed and does not publish over the repository. |
| App repository and secrets exist; initial image dispatch failed | Re-running secret provisioning replaces the same two fixed secret names, reconfirms metadata, keeps `IMAGE_CI_ENABLED=true`, and dispatches the immutable-SHA build again. | Fix GitHub Actions permission/indexing using the reported task ID, repository URL and phase; do not republish. No credential value is emitted. |
| App repository exists; `apps/<app>` is absent | Reserve only the derived path. A non-fast-forward update rereads HEAD and retries without force push. | Read/create/ref failures report task ID, repository URL, path, phase and recovery action. Candidate commits do not move the branch. |
| `apps/<app>` already exists | Identical content plus the repository-ID ownership marker returns `already-reserved` without a new commit. | Different/missing ownership or content is a collision; do not overwrite or delete it automatically. |
| Catalog registration failed | The preceding repository, secrets/build dispatch and GitOps path remain visible in the task log/output; retry registration against the same `catalog-info.yaml` location. | Independent catalog failure injection remains open; do not claim this row verified yet. |
| Argo Application creation failed | Future K05 flow must inspect the deterministic app/path/namespace and reuse only an exactly owned Application. | Blocked on K05 implementation. No Application was created or simulated for this evidence. |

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

## Redacted verification

Run from `Platform/backstage`:

```text
yarn node scripts/validate-microservice-template.mjs
descriptor and wizard schema: passed
multi-service app skeleton isolation: passed
shared GitOps render is present without per-app GitOps publication

yarn test packages/backend/src/scaffolderCentralGithub.test.ts \
  packages/backend/src/scaffolderGithubSecrets.test.ts \
  packages/backend/src/scaffolderSharedGitops.test.ts --runInBand --forceExit
Test Suites: 9 passed, 9 total
Tests:       144 passed, 144 total
```

The tests use synthetic tokens/secret values and assert that observables do not
contain them. This file records secret names only. No credential or remote
response body is included.
