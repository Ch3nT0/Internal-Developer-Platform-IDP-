# O03-MICRO evidence — E2E and failure paths

**Run dates:** 2026-10-17 through 2026-10-21 UTC. **Status:** Doing. The bounded
Argo CD failure and recovery case passed live on 17 October. On 19 October the
current isolated app was healthy, eight focused backend suites passed, and
value-free scans covered generated-repository histories, selected CI logs,
scaffolder records, and runtime logs. The 20 October exact-value scan expanded
that coverage to every available CI run and found no exposure. A private-image
recovery, controlled credential denial and user A/B direct API check followed
on 20 October. A controlled direct scaffolder task also rejected a wrong owner
before any repository write. On 21 October the Backstage/Argo auth handoff and
current healthy app baseline closed O03.1. O02 native-tool authorization and
the K06 descriptor review remain open, so O03 is not complete.

## Baseline and test boundary

At `2026-10-17T02:02:29Z`, both live Applications were `Synced Healthy` at
GitOps revision `36d064e6237f24e98c9c8dc7aa2124942a5e9ef4`:

| Application | Path | Workloads |
| --- | --- | --- |
| `k03live-1014b` | `apps/k03live-1014b` | API and worker 1/1 Ready and Available |
| `thuc-live-1015` | `apps/thuc-live-1015` | API 1/1 Ready and Available |

The immutable images matched the K06 rollback baseline. The earlier K06 trace
remains the happy-path evidence: source push, service-selective CI, Docker Hub
digest, shared-GitOps commit, Argo reconciliation, `/health`, and isolated
rollback all passed. This run did not modify repositories, credentials, branch
protection, images, or namespaces.

The two Applications above were removed later on 17 October and remain only as
historical failure/recovery evidence. The current read-only baseline on 19
October was Application `k05-rbac-1019a`, path `apps/k05-rbac-1019a`, GitOps
revision `ad90bce34867a44d1c64e4e6eb2ead350bbfb056`, `Synced Healthy`, with its
API Deployment 1/1 Ready and Available on immutable source SHA
`2712df40d188c03f0588f610498e5344fcd5ddbe`. An unauthenticated direct catalog
lookup returned HTTP 401 and Backstage readiness returned HTTP 200. No live
resource was changed for this rerun.

Thực's [O02 evidence](../../Thuc/evidence/O02.md) still reports `Doing`; A02
documents live user A/B and revoke tests. The [production auth/config handoff](../../Thuc/HANDOVER.md)
now covers Backstage and Argo CD, while native-tool ACL remains open. The
bounded A/B read and direct-task mutation checks below cover portal identity;
the expired-central-credential and full secret-API task/recovery cases still
need their separate fixtures.

On 21 October, unrelated user B also submitted a direct Scaffolder task for
the app already bound to creator A. The backend denied the mutation at its
first stateful boundary, and live before/after checks found no app-repository,
shared-GitOps-path or portal-registry change. This closes the O03 unauthorized
Scaffolder-mutation boundary, but does not replace O02's remaining native-tool
ACL.

## O03.1 auth handoff and current healthy baseline — 2026-10-21

Thực's O02 handoff documents the verified Keycloak issuer/sub binding,
default-deny Backstage policy, creator A/user B direct API boundary, and Argo
AppProject reader rule. This is the auth/config baseline needed for O03's
portal and delivery checks; it does not assert that Grafana, Vault or shared
monitoring are project-scoped.

At `2026-10-21T02:07Z`, read-only checks of the current
`k05-rbac-1019a` application found Argo `Synced Healthy` at GitOps revision
`ad90bce34867a44d1c64e4e6eb2ead350bbfb056`, API Deployment **1/1** on
`docker.io/ledoanmanh/k05-rbac-1019a-api:2712df40d188c03f0588f610498e5344fcd5ddbe`,
Backstage `/healthcheck` HTTP 200 and public app `/api/health` HTTP 200.
Backstage and Keycloak containers were running; Backstage reported healthy.
No runtime resource or credential was changed. This closes the O03.1
handoff/baseline preparation item; O03 overall remains `Doing`.

## Repeatable focused verification

On 19 October the matrix was expanded to the central-publish and GitOps-render
boundaries. This bounded command passed with exit 0:

```text
CI=true yarn workspace backend test --runInBand --forceExit \
  src/scaffolderCentralGithub.test.ts \
  src/scaffolderMicroserviceApp.test.ts \
  src/scaffolderMicroserviceGitops.test.ts \
  src/scaffolderSharedGitops.test.ts \
  src/scaffolderGithubSecrets.test.ts \
  src/scaffolderCatalogRegister.test.ts \
  src/gitopsImageUpdater.test.ts \
  src/permissionPolicy.test.ts
```

Result: 8 suites, 89 tests, 0 failures in 12.404 seconds. The suites exercise
authenticated actor/group authorization, unknown/guest/unowned denial, direct
owner/repository injection, existing-target refusal, ownership collision,
idempotent and non-fast-forward retry, secret confirmation/timeout/partial
success, catalog retry/exhaustion, build/render isolation, stale/foreign image
rejection, and lost GitOps write permission. These local contract tests do not
replace the pending controlled live credential cases.

## Live Argo CD failure and recovery

**Fixture:** only the `k03live-1014b` Application source path was temporarily
changed from `apps/k03live-1014b` to `apps/o03-missing-path-fixture`. A shell
trap restored the captured original path on interruption or failure. Deployment
UID, generation, available replicas, and image were captured for both apps
before injection and compared after recovery.

| Field | Result |
| --- | --- |
| Injected | `2026-10-17T02:02:11Z` |
| Expected failure | Argo reports a comparison error tied to the missing path; existing workloads remain available |
| Actual failure | `2026-10-17T02:02:14Z`: `ComparisonError`; manifest generation reported that `apps/o03-missing-path-fixture` does not exist |
| Remediation | Restore the exact captured source path and wait for reconciliation |
| Expected recovery | Original path returns `Synced Healthy`; neither app's workloads change |
| Actual recovery | `2026-10-17T02:02:18Z`: `Synced Healthy` at `apps/k03live-1014b`; target and other-app Deployment snapshots were byte-identical |
| Result | Pass |

The final baseline check at `2026-10-17T02:02:29Z` showed both Applications
`Synced Healthy` at the original paths and revision. No production resource was
left in the injected state.

## Live private-image pull failure and recovery — 2026-10-20 UTC

The existing Docker Hub repository `ledoanmanh/private-nginx` was confirmed
private with tag `v1`. At `08:34:48Z`, a disposable namespace
`o03-private-pull-1020` was created. A Pod using that image with
`imagePullPolicy: Always` and no pull secret reached `ErrImagePull`; a Kubernetes
event explicitly indicated an authentication denial. This distinguished the
fixture from a missing tag or unrelated networking error.

A Docker registry pull secret was then created only in the disposable
namespace, using the configured Docker Hub account/token in memory without
printing either value. The default ServiceAccount was linked to that secret;
after deleting and recreating the failed Pod, its HTTP `/` readiness probe
became `Ready`. The existing `demo-k05-rbac-1019a` API Deployment retained the
same immutable image and remained 1/1 Ready; its public `/health` returned
HTTP 200. The disposable namespace and secret were deleted in a `finally`
cleanup, and a follow-up `kubectl get namespace` returned `NotFound`.

**O03-11 result:** Pass, with failure, diagnostic, correction and healthy
recovery verified live. No app repository, GitOps path, Argo Application or
production credential was modified.

## Controlled GitHub credential denial — 2026-10-20 UTC

At `08:41:23Z`, GitHub's `GET /user` returned HTTP 401 to a deliberately
invalid, newly generated fixture credential. At `08:42:17Z`, the same kind of
fixture received HTTP 401 from the read-only Actions secret public-key API for
the existing app repository. No production credential was changed or printed;
neither request wrote to GitHub.

The backend regression tests now assert that HTTP 401/403 credential checks
return a redacted error **before** project identity lookup/reservation, action
output or repository publication. They also assert that a denied secret
public-key request reports `phase=get-public-key` and HTTP 401 without writing
secrets, enabling image CI or dispatching a workflow. Both focused suites
passed: 44 tests, 0 failures.

This is partial O03-04/O03-07 evidence. An invalid fixture credential is not
an expired central credential; the real protected credential was never
revoked, and a full scaffolder task with a controlled expired/scope-limited
credential and recovery has not been run. Those acceptance cases remain open.

### Fine-grained test token supplied 2026-10-21

The separately supplied test token is stored in the ignored private file
`Platform/.secrets/github-o03-limited-token` (mode `0600`), not in the
production `.env`. Read-only GitHub requests returned HTTP 200 for `GET /user`
with login `Ch3nT0`, but HTTP 404 for both `GET /repos/Ch3nT0/k05-rbac-1019a`
and that repository's Actions secret public-key endpoint. GitHub indicated
`metadata=read` as the accepted repository permission. This verifies the
credential is active but **does not** isolate missing Actions Secrets permission:
the private test repository itself is outside the token's accessible scope.
The owner must select `k05-rbac-1019a` under this fine-grained token's
Repository access, leaving only Metadata read, before the O03-07 secret API
denial can be attributed to the missing Secrets permission. No repository or
secret write was attempted; O03-04/O03-07 stay partial.

After the owner corrected Repository access, the same read-only requests were
rerun: `GET /user` returned HTTP 200 with login `Ch3nT0`, `GET
/repos/Ch3nT0/k05-rbac-1019a` returned HTTP 200, and `GET
/repos/Ch3nT0/k05-rbac-1019a/actions/secrets/public-key` returned HTTP 403.
GitHub's accepted-permissions header for the denied endpoint was
`secrets=read`. This now isolates a **valid, repository-scoped token lacking
Actions Secrets read permission** and supplies live API evidence for O03-07's
denial phase. The file remained mode `0600`; no token value, response body,
repository mutation or secret write was output. A full isolated Scaffolder
task and recovery are still required to close O03-07; O03-04 still requires an
actually expired credential rather than this valid, scope-limited token.

An opt-in action-level live check was added at
`packages/backend/src/scaffolderGithubSecrets.live.test.ts`; its request
wrapper rejects every non-GET call. The first attempt after the owner reported
enabling `Contents: Read` still received HTTP 403 on each of the three
repository contents checks, including after a short retry. The action failed
at `phase=validate-target` with a redacted `HTTP 403` diagnostic; it did not
reach `get-public-key` or any mutation. This is a valid fail-closed result,
and showed why the fixture's effective Contents permission had to be corrected
before the single-token O03-07 action-level check. Ordinary secret-provisioning
regression tests passed 18/18; TypeScript passed.

To continue safely without changing the production backend token, a second
run used a **split read-only fixture**: the existing backend credential read
the three ownership/CI-gate files, and the limited token made only the
Actions secret public-key request. Both API clients shared a GET-only request
wrapper; every mutator was replaced with a function that throws before an
HTTP request. The real action handler validated the target, then failed at
`phase=get-public-key`, `Failure category: HTTP 403`; it produced no action
output. The focused live test passed **1/1** and TypeScript passed. This
demonstrates the action's redacted, fail-closed behavior against GitHub's
actual Secrets permission denial, but is **not** a full Scaffolder task or
successful production recovery. The live test remains explicit opt-in and is
skipped by the ordinary test suite.

After the owner enabled the correct `Contents: Read` permission, the same
fine-grained token returned HTTP 200 for all three validation files and HTTP
403 for the Actions secret public-key endpoint (`secrets=read` required). The
opt-in test was simplified to use **that one limited token for all four GETs**;
the production credential is no longer read by this test. The real action
handler reached `phase=get-public-key`, returned a redacted `HTTP 403` failure,
produced no output, and made no write request. Focused live test **1/1 pass**;
TypeScript, ESLint and Prettier checks passed. This closes the single-token
action-level denial check, while the full Scaffolder task plus recovery remains
open. The earlier split-fixture result is retained above as test history.

On 21 October, a rerun from the Backstage workspace showed the opt-in test was
being skipped because its credential path depended on the current working
directory. The test now resolves the private fixture relative to its source
file. The same one-token, GET-only action check passed **1/1** alongside
**18/18** ordinary secret-action tests. No production credential or resource
was changed. This fixes test execution, not the remaining full-task recovery
acceptance.

## Live direct wrong-owner task — 2026-10-20 UTC

Authenticated user `user:default/k05-user-a` submitted the live
`template:default/microservice-gitops` task directly through
`POST /api/scaffolder/v2/tasks`, bypassing the wizard, with owner
`group:default/guests`. That group is outside the actor's catalog memberships.
The disposable app name was `o03-owner-mvgh9ltb` and task ID was
`330fed2f-1164-4695-ab4f-1e3ac8807c11`.

The task reached `failed` at its first `app-target` step with the diagnostic
`The publishing actor is not a member of the owner group`. All six subsequent
steps, including `publish-app`, GitOps reservation, secret provisioning and
catalog registration, were recorded as `skipped`. An authenticated GitHub
repository lookup returned 404 both before and after the task, and the portal
registry contained zero project rows for the disposable app name. No
repository, GitOps path, secret, workflow or catalog entity was created.

The repeatable Playwright case is in
`packages/app/e2e-tests/o03-micro-access.test.ts`. Its focused live run passed
1/1 with retries disabled. This closes O03-03 for the wrong-owner/direct-task
boundary; it does not close the broader O02 native-tool authorization matrix.

## Live user A/B direct API boundary — 2026-10-20 UTC

The current `k05-rbac-1019a` app and two ordinary Keycloak users supplied by
Thực's A02 test were used in separate fresh OIDC browser contexts. The test
captured each portal bearer token only in process memory, then made direct
Catalog and Kubernetes workload-query API calls for the same Component. It
printed only HTTP statuses; screenshots, traces and video were disabled.

| Caller | Catalog Component lookup | Kubernetes workload query |
| --- | ---: | ---: |
| Creator A | 200 | 200 |
| Unrelated user B | 404 | 400 |

The bounded Playwright run passed 1/1 in 24.1 seconds with no retries. The
test is retained at `packages/app/e2e-tests/o03-micro-access.test.ts` and skips
when the local private A/B credential fixtures are absent. No app, repository,
cluster resource or identity was modified. This closes the live A/B direct
Catalog/Kubernetes read boundary. The separate direct-task cases cover
wrong-owner and unrelated-user Scaffolder mutation denial; revocation and
native-tool ACL remain outside this A/B check, so O02 and O03 stay open.

## Live unauthorized-user direct Scaffolder mutation — 2026-10-21 UTC

Authenticated unrelated user `user:default/k05-user-b` submitted the live
`template:default/microservice-gitops` task directly through
`POST /api/scaffolder/v2/tasks`, bypassing the wizard, for existing app
`k05-rbac-1019a`. The request used the valid shared owner
`group:default/backstage-users`, so owner-membership validation could not mask
the project-identity check. Creator A's registry binding, the app repository
HEAD and the shared GitOps `apps/k05-rbac-1019a` directory listing were
captured before the request.

Task `a566822f-dd0e-4b7e-85d3-46497ca4f878` reached `failed` at `app-target`
with the redacted ownership-collision diagnostic `belongs to another
application request`. Every later mutation step was `skipped`: app/GitOps
render, repository publication, GitOps reservation, Actions-secret
provisioning and catalog registration. The app repository HEAD and the sorted
GitOps path file/type/SHA listing were identical after the task. Creator A's
registry view was identical, user B still saw zero rows for the app, and the
global registry retained exactly one row for it. Public `/health` returned 200
and the API Deployment remained 1/1 Ready and Available.

The repeatable Playwright case is in
`packages/app/e2e-tests/o03-micro-access.test.ts`. The corrected focused live
run passed 1/1 in 19.3 seconds with retries, screenshots, traces and video
disabled and a 120-second outer bound. An earlier run created task
`2e96bd77-e02b-4536-94e2-342336000bc5`, which reached the same safe denial;
its initial assertion represented the GitOps directory incorrectly, so the
stronger file/type/SHA assertion was added and rerun. Neither task created a
repository, GitOps path, secret, workflow, catalog entity or new registry row;
there was no downstream fixture to delete. Scaffolder task records remain as
the intended audit evidence.

## Failure matrix

`Pass (local)` means the implementation contract was rerun but the live
production boundary is still unverified. `Blocked` cases are not counted as
passes.

| ID | Case / fixture | Expected | Actual and evidence | Result | Remediation / owner |
| --- | --- | --- | --- | --- | --- |
| O03-01 | Authorized user / K06 app | One app repo, shared path, build and healthy deploy | K06 trace passed historically; current `k05-rbac-1019a` baseline is `Synced Healthy`, API 1/1 | Pass (live happy path) | Mạnh; K06 descriptor PR 1 still needs independent review |
| O03-02 | Unauthorized user | Backend denies and creates nothing | Live user B received Catalog 404 and Kubernetes workload-query 400, then direct task `a566822f-dd0e-4b7e-85d3-46497ca4f878` failed at `app-target`; all mutation steps skipped and app repo HEAD, GitOps path listing and registry views stayed identical | Pass for portal read and direct Scaffolder mutation boundaries; O02 gate remains open | Thực completes broader O02 revoke/native-tool matrix |
| O03-03 | Wrong owner/direct request | Reject before publish outside central owner | Live direct task `330fed2f-1164-4695-ab4f-1e3ac8807c11` failed at `app-target`; later steps skipped, authenticated repository lookup stayed 404 and registry row count stayed zero | Pass (live controlled task) | Thực retains broader production/native-tool auth boundary |
| O03-04 | Expired central credential | Redacted step error plus partial-resource report | Live GitHub `GET /user` with a disposable invalid credential returned 401; regression tests confirm redacted 401/403 and no project reservation/publish; real credential was not altered | Partial; expired-credential task still open | Thực supplies controlled credential fixture; owner confirmed no expired PAT is available on 21 October |
| O03-05 | Existing app repo/path | Idempotent exact retry; reject foreign ownership without overwrite | Exact-owner repo reuse, foreign-owner refusal, render-target refusal, identical path retry and foreign path collision passed with zero unauthorized writes | Pass (isolated) | Mạnh; retain isolated fixture unless a disposable live repository is required |
| O03-06 | Shared-path reserve conflict/retry | Retry from fresh HEAD, no duplicate/loss | Non-fast-forward retry used the new head; unchanged-ref failure remained explicit | Pass (isolated) | Mạnh; no force push permitted |
| O03-07 | Secret API failure | Stop CI, report phase/recovery, no false completion | One valid fine-grained token read the three repo validation files (HTTP 200) but Actions secret public-key returned 403 (`secrets=read` required); the real action handler reported `phase=get-public-key`, HTTP 403, with no output/write; 1/1 focused live and 18/18 regression tests passed | Single-token live action-level denial verified; full isolated task/recovery open | Thực/Mạnh run a controlled Scaffolder task and verify recovery |
| O03-08 | Catalog registration failure | Preserve created resources and allow idempotent registration retry | Temporary failure, response-loss recovery, exhaustion, exact-location reuse, arbitrary-target denial and owner mismatch passed | Pass (isolated) | Mạnh; descriptor PR 1 remains independently review-gated |
| O03-09 | Build failure | Do not publish/deploy failed image; healthy version remains | K03 recorded controlled live build failure and recovery; live workloads remain healthy | Pass (historical live + baseline rerun) | Mạnh; no open remediation |
| O03-10 | GitOps conflict/concurrent update | Bounded fresh-HEAD retry, scoped image diff, never force-push | Updater and shared-path conflict/isolation tests passed | Pass (local) | Mạnh |
| O03-11 | Private-image pull failure | Diagnostic event, corrected access, healthy rollout | Existing private Docker Hub image failed with `ErrImagePull` and an authentication-denial event in an isolated namespace; a namespace-scoped pull secret restored a Pod with HTTP readiness; fixture deleted | Pass (live) | Mạnh; no app workload was changed |
| O03-12 | Argo sync failure | Revision/resource diagnostic and verified recovery | Live missing-path injection produced `ComparisonError`; recovered in 7 seconds with both app snapshots unchanged | Pass (live) | Mạnh; recovery is restore path and reconcile |
| O03-13 | Credential leakage | No credential in logs or generated repositories | Exact-value comparison on 20 October found zero matches across the current credential set, all available CI runs, generated-repository histories, task records/events, runtime logs and workspace source; 21 October incremental scan found zero matches for the newly added limited token in workspace, task safe fields/events and current container logs | Pass for current known credentials and available sources | Re-scan after credential/source inventory changes |

## Leakage scan and limits

At `2026-10-17T02:02:29Z`, a value-free regex scan checked current tracked
files and local Git history while explicitly excluding `Platform/.env*`,
`Platform/.secrets/**`, `node_modules`, and evidence. It never printed matched
values. The only current hit path was
`scaffolderGithubSecrets.test.ts`, which contains deliberate fake secret test
fixtures. Historical candidate paths were that test file and the vendored Yarn
release. `Platform/.env.example` was the only protected-pattern path tracked.

At `2026-10-17T02:02:52Z`, high-confidence token/private-key pattern scans
reported zero matches in current Backstage runtime logs and all Argo CD
container logs from the prior 24 hours. This is a pattern scan, not an exact
value scan. Remote generated app repositories, GitHub Actions logs, historical
scaffolder task logs, and real credential-value comparison were not available
without consuming protected credentials, so O03.6 and O03-13 remain open.

On 19 October, read-only authenticated scans closed most of that coverage gap
without printing file contents or matched values:

- all commits returned for `k05-rbac-1019a`, `k03live-1014b`,
  `thuc-live-1015`, and `platform-gitops` were traversed: 23 commits and 76
  unique blobs, with zero high-confidence token/private-key/bearer/credential
  assignment matches;
- CI runs `39185864518`, `38926536344`, and `38586282447` contributed 14 log
  files, with zero high-confidence matches;
- the scaffolder database contributed 304 task events and eight task records;
  the scan excluded the intentional secret-storage column and found zero
  high-confidence matches in logs/spec/state/workspace;
- current Backstage and prior-24-hour Argo CD logs again had zero
  high-confidence matches.

Those earlier checks were regex based and covered only three selected CI runs.

### Exact-value and full run-inventory scan — 2026-10-20 UTC

A read-only, non-printing scanner loaded 13 current credential values (at least
eight bytes each) from the local protected environment. It compared the exact
bytes in memory against every available source below. Neither values nor
matched content were printed or stored in evidence; protected environment
files and the scaffolder `tasks.secrets` storage column were intentionally
excluded because those are credential stores, not exposed logs or source.

| Source | Coverage | Exact matches |
| --- | --- | --- |
| Generated repositories and shared GitOps history | All 23 commits and 76 unique blobs across `k05-rbac-1019a`, `k03live-1014b`, `thuc-live-1015`, `platform-gitops` | 0 |
| GitHub Actions | All 13 currently returned runs and their downloadable log archives in the three app repos; shared GitOps reports 0 runs | 0 |
| Scaffolder database | 304 event bodies and safe fields of 8 task records (`spec`, `state`, `workspace`) | 0 |
| Running platform containers | Complete currently available Docker logs from 15 `doan-idp-*` containers | 0 |
| Local workspace | 229 tracked/untracked source files, excluding protected environment/secret-store paths and large generated dependencies | 0 |

Every requested API, log archive, database query and file read completed; the
scanner reported zero incomplete sources. This closes O03.6 for the current
known credential set and source inventory. It cannot establish whether an
unknown credential, a deleted/expired log, or a secret held only outside this
environment was ever exposed. Re-run after adding credentials, repositories,
or CI runs. O03 overall remains `Doing` because production O02 authorization
and controlled credential failures remain. The private-image case passed live
on 20 October, as documented above.

After the local test/evidence edits on 20 October, an incremental exact-value
scan compared 36 current token/password/secret values from the protected
environment and private credential files against all 10 changed workspace
files. It found zero matches. The earlier remote repository and CI inventory
was unchanged; the incremental scan does not claim to recheck future runs.

After the 21 October direct-task fixtures, the same 36 current values were
compared in memory against all 364 Scaffolder event bodies and the safe
`spec`/`state`/`workspace` fields of all 14 task records. The protected
`tasks.secrets` column was excluded. The scan returned zero exact matches;
it did not reread unchanged remote repositories or CI archives.

After adding the fine-grained O03 token fixture, an incremental read-only scan
compared its exact bytes in memory against 235 tracked/untracked source files,
Scaffolder event bodies and safe task fields, and Docker logs from 15 current
platform containers. Matches: **0** in each source. The fixture file itself
and protected `tasks.secrets` column were excluded as credential stores. This
scan did not re-download remote repository history or CI archives; their
20 October coverage remains the last full inventory.

## O03-07 safe action retry — 2026-10-23 UTC

The opt-in live Microservice test now exercises both sides of the same action
contract against `Ch3nT0/k05-rbac-1019a`. The first invocation used the
repository-scoped fixture credential and stopped at `phase=get-public-key`
with the expected redacted HTTP 403. The second invocation used the central
credential for read-only ownership, public-key and secret-name checks, while
replacing all four mutations (`DOCKERHUB_USERNAME`, `DOCKERHUB_TOKEN`, the
`IMAGE_CI_ENABLED` gate and workflow dispatch) with an in-memory recorder.
It completed with the expected repository URL and `imageCiEnabled=true` output;
neither credential appeared in the error or output assertions.

The live suite passed **1/1** at `2026-10-23T06:57:29Z`; the ordinary secret
action suite also passed **18/18**. No repository secret, Actions variable,
workflow run or production resource was changed. This closes the safe
action-level denial/retry proof. It does not replace the remaining full
Scaffolder checkpoint task and recovery acceptance case.

### Full-task recovery prerequisite found on 2026-10-23

Inspection of the installed `@backstage/plugin-scaffolder-backend` 4.2.0
implementation and schema found that task recovery is disabled by default.
Without `scaffolder.taskRecovery.enabled`, retrying a failed task runs every
step again. That contradicts this template's checkpoint-retry message and can
repeat repository publication and shared-path reservation before reaching the
failed Secrets step.

`app-config.yaml` now enables task recovery. The installed runner persists
completed step state and outputs when recovery is enabled, then skips those
steps on retry; the failed `provision-actions-secrets` step is rerun. Workspace
serialization remains disabled because no workspace provider module is
installed. This is sufficient for a failure at Secrets: both render steps,
publication and path reservation have already completed, while the following
catalog action consumes the published repository URL rather than workspace
files.

A contract test verifies recovery is enabled, the Secrets action follows the
shared-path reservation, and the template advertises checkpoint recovery.
Focused tests passed **26/26** with the opt-in live test skipped, Backstage
`config:check --lax` passed, and `git diff --check` passed.

At 2026-10-23T07:44Z, Backstage was recreated without rebuilding the image.
The base Compose file now mounts source `app-config.yaml` read-only, and the
Kubernetes observer override was retained. The running container reads
`taskRecovery.enabled: true`, readiness returned HTTP 200, Docker health was
`healthy`, and unauthenticated `/api/kubernetes/clusters` returned HTTP 401.
The change is therefore active in the running backend. A full live task
failure/retry remains open until a disposable Secrets-checkpoint fixture can be
coordinated without changing shared production credentials or resources.
The operator runbook now requires checking recovery before retry, identifies
the completed-step skip events needed as full-task evidence, and forbids retry
of a partial publish while recovery is disabled. After deployment, the focused
configuration/template suite passed **8/8** with watch mode disabled and a
90-second process bound; `config:check --lax` also passed.

## Open acceptance work

- Receive O02's completed production auth/config baseline; the two ordinary
  identities passed direct Catalog/Kubernetes reads, and controlled wrong-owner
  and unauthorized-user direct Scaffolder tasks passed; native-tool ACL remains.
- O03-04 needs an actually expired GitHub PAT for a controlled full-task check.
  The owner confirmed on 21 October that none is available. The invalid-token
  401 check does not satisfy the expired-token fixture requirement.
- O03-07 has a valid limited token and a repeatable live action-level 403 plus
  a successful, mutation-free retry through the same action. A full Scaffolder
  task that fails at Secrets and a successful retry from that checkpoint remain
  open. Task recovery is active in the running backend, but the recorded failed
  task inventory has no Secrets-stage checkpoint to retry. Do not treat the
  action-level proof or active configuration as full-task recovery evidence.
- Re-run the exact-value scanner if credential values or the generated repo/CI
  inventory changes; the current known set and all available runs passed.
- Rerun every case whose implementation changes and record the fixing revision.

## O03-07 installed-runner integration — 2026-10-26

A local integration now exercises the installed Backstage 4.2.0 recovery
implementation rather than a hand-written runner simulation. It uses the real
`DatabaseTaskStore` migrations with an in-memory SQLite database, real
`TaskManager`, and real `NunjucksWorkflowRunner` with
`scaffolder.taskRecovery.enabled=true`. Only the four external action handlers
are fixtures, so no GitHub, GitOps, Secrets or Catalog API is contacted.

The first claimed task completed `publish-app` and `reserve-gitops-path`, saved
their outputs and synthetic side effects in the database-backed step state,
then failed at `provision-actions-secrets`. `register` did not run. After the
real store's `retryTask` transition and a second claim, the installed runner:

- emitted recovered/skip events for both completed steps;
- did not call publish or reserve again and kept each synthetic resource set at
  size one;
- restored the published repository URL and GitOps path outputs from persisted
  state;
- reran Secrets exactly once, then ran Catalog exactly once with the restored
  repository URL;
- completed with all four step states and final outputs persisted.

The focused test passed **1/1**. It uses a temporary workspace and in-memory
database, then destroys both. The fake secret has no external value and is not
written to evidence. This closes the missing local installed-runner checkpoint
proof, but it is not a live Scaffolder task: the external action side effects
are recorded fixtures, the real Secrets/Catalog clients are not invoked, and
no production task database or credential is used. O03-07 therefore remains
partial until an authorized disposable full task can fail and recover against
real isolated external resources.

O03-MICRO stays `Doing`; O04-MICRO is not unlocked by this partial matrix.

## Live rerun and credential scan — 2026-10-27

After the live rollback/restore, all three public-HTTPS browser cases passed:
creator/unrelated Catalog/Kubernetes isolation; wrong-owner direct task rejected
before publication; unrelated user's direct task against the creator project
rejected before mutation. The suite completed in 72.59s with retries disabled.

An exact-value in-memory scan used 20 configured secrets (including decoded
private-key inputs and relevant reader/test credentials). Sources: 310 tracked
files, 17 unique blobs reachable from generated app commit history, eight CI
log files from runs 40462494335/40464058197, four runtime service logs over two
hours, and 554 Scaffolder task-event rows. Results: zero matches and zero source
read failures. No secret value, raw log/event body or signed log URL was written
to evidence; the GitHub credential was not forwarded to redirected log storage.

This refreshes O03.6 and the affected auth/direct-task cases after live delivery.
It does not replace expired-PAT O03-04 or full external Secrets-checkpoint
O03-07. Both remain partial for the exact missing inputs described above.

## Reader deployment and final smoke — 2026-10-27

The committed terminated-reason reader fix was built into the production
Backstage image after saving database backups and a rollback image privately.
TypeScript and bundled app/backend build passed. Only Backstage was recreated
with the persisted Compose overrides; its running image is
`sha256:5683bec11084e89d329d9bbaf740d35ede293a23f957f9adc3453639c9d806a5`.
The deployed bundle contains the terminated-reason fallback and the service is
Docker-healthy. Public portal/readiness/application health return 200, app
metrics up is 1. The public-HTTPS creator/unrelated-user Catalog/Kubernetes
smoke test passed 1/1 after deployment (29.5s test run, retries disabled).
The complete three-case suite had passed before recreation; it is not counted
as three post-deployment tests.

## Controlled full-task attempt — 2026-10-27

A creator-authenticated task `b98ff232-679d-424b-af06-0bf6d827593b` published
private test repo `Ch3nT0/o03-recovery-1027a` (ID 1435531964) and reserved only
its new shared GitOps path. A temporary template wait conditional on that exact
fixture app was intended to allow archiving the disposable repo before Secrets,
without changing shared credentials. The normal action allowlist correctly
denied `debug:wait`, so the task failed at the wait, not Secrets; the following
Secrets/Catalog steps were skipped. No full Secrets-retry pass is claimed.

The original template bytes were restored and the fixture repo unarchived.
No permission rule, shared token, live Deployment or Argo Application was
changed by this attempt. The partial test repo/path remain identifiable for
operator diagnosis; the app was not deployed and registry secrets were not
provisioned. This is an unexpected test-setup failure, not a functional defect
in the allowlist, and O03-07 remains open.

Read-only preflight also confirmed the limited token is currently valid
(GET /user 200), denied public-key access 403, with expiry header
2026-11-20 02:00:20 UTC. It cannot truthfully satisfy the expired-PAT case.

### Original-template retry attempt stopped before submission

A second attempt targeted fresh name `o03-recovery-1027b` and kept the source
template byte-identical to the captured original
(`sha256:e9c49b9b180447ffc54d9e0ef60bf4c211d8b231dce1d2b688fb698960004079`).
Authenticated GitHub preflight returned 404 for both the repository and shared
GitOps path. The live Catalog entity nevertheless continued to contain the
earlier experimental `debug:wait` step. Creator `k05-user-a` received HTTP 403
from the normal Catalog refresh endpoint, as required by the current ACL, and
the provider did not replace the stale entity during a bounded ten-minute
read-only poll.

The script therefore stopped **before task submission**. Final authenticated
GitHub reads still returned 404 for the repository and path; no task, repo,
GitOps reservation, secret, workflow, registry row or deployment was created.
No ACL, database, credential, template file or backend process was changed.
This is a precise catalog-refresh prerequisite, not Secrets checkpoint proof;
O03-07 remains open until an authorized operator refreshes the original entity
or its configured provider naturally processes it, after which the bounded
archive-at-checkpoint attempt can be rerun.

## Full live Secrets-step checkpoint recovery — 2026-10-27

A normal creator-authenticated Scaffolder task using the original template,
`0b351477-5ae1-455e-8392-6dfcfd854624`, published disposable private
`Ch3nT0/o03-recovery-1027d` (immutable ID 1435685865) and reserved its shared
GitOps path. No new template action, permission relaxation, shared credential
change or production workload mutation was used.

During reservation the fixture's main branch was temporarily renamed. The
Secrets action provisioned its two names and CI variable but the genuine GitHub
workflow dispatch returned 422 because main was unavailable. The task failed
at `provision-actions-secrets`, subphase `dispatch-initial-image-build`, with
an actionable redacted error. This is a real provider failure within the
Secrets step, not a claim that a secret PUT returned 403. Earlier limited-token
403 action-level evidence remains independently scoped.

After the same main branch and exact source commit
`37993eda33575e426d5ee8cdf2bf4d2797b229b9` were restored, the creator called
the normal retry endpoint for the same task. It completed with:

| Assertion | Actual |
| --- | --- |
| publish-app processing count | 1 |
| reserve-gitops-path processing count | 1 |
| provision-actions-secrets processing count | 2 |
| register processing count | 1 |
| Completed-step skip events | publish and reserve both explicitly skipped |
| Repository identity/task marker | unchanged ID and original task marker |
| GitOps ownership blob | unchanged; one owned app path |
| Actions metadata | DOCKERHUB_USERNAME and DOCKERHUB_TOKEN present; IMAGE_CI_ENABLED true |
| Credential matches in 61 task events | 0 |

Bootstrap workflow_dispatch run 40502748312 succeeded; fixture main run
40502391717 also succeeded. No Argo Application or Kubernetes workload was
created for the test. Fixture source protection still required one approval,
enforced admins and prohibited force-push/deletion after branch restoration.
The four labelled fixture repos a/b/c/d are archived, retained as diagnostic
audit artifacts rather than silently deleted; their GitOps paths remain.

Unsuccessful setup attempts were not re-labelled as passes: debug:wait was
correctly denied; a metadata-file restore copied mode 0600 and caused EACCES;
archive/disabled-Actions API attempts did not induce the intended HTTP failure.
The source template was restored to 0644, its file Location errors cleared and
normal provider processing removed the experimental step. One never-enqueued
preflight workflow record on fixture a has zero jobs; GitHub refuses cancel
(409) and deletion (403). No active execution was counted or hidden.

The expanded scan covered 20 configured credentials, 311 tracked files, 61
unique generated-history blobs, 102 log files from eight successful CI runs,
four runtime logs and 764 task events: zero matches, zero read errors. The
current live app remains the only Argo Application, Synced Healthy.

O03-07's full external checkpoint-recovery gap is now closed. O03 overall
remains Doing for O03-04's real expired-PAT fixture and the O02 baseline.
