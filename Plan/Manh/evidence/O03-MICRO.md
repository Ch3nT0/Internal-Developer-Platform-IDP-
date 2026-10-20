# O03-MICRO evidence — E2E and failure paths

**Run dates:** 2026-10-17 through 2026-10-20 UTC. **Status:** Doing. The bounded
Argo CD failure and recovery case passed live on 17 October. On 19 October the
current isolated app was healthy, eight focused backend suites passed, and
value-free scans covered generated-repository histories, selected CI logs,
scaffolder records, and runtime logs. The 20 October exact-value scan expanded
that coverage to every available CI run and found no exposure. A private-image
recovery, controlled credential denial and user A/B direct API check followed
on 20 October. A controlled direct scaffolder task also rejected a wrong owner
before any repository write. O02 production authorization and the K06
descriptor review remain open, so O03 is not complete.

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
now documents live user A/B and revoke tests, while native-tool ACL and the
production auth/config handoff remain incomplete.
O03 therefore cannot honestly accept production auth/config or execute the
full live scaffolder mutation, wrong-owner, expired-central-credential and
secret-API identity matrix yet. The bounded A/B read checks and invalid
credential checks below cover only their stated boundaries.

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
Catalog/Kubernetes read boundary. The separate wrong-owner direct task above
covers one scaffolder mutation denial; unauthorized-user mutation, revocation
and native-tool ACL remain outside this A/B check, so O02 and O03 stay open.

## Failure matrix

`Pass (local)` means the implementation contract was rerun but the live
production boundary is still unverified. `Blocked` cases are not counted as
passes.

| ID | Case / fixture | Expected | Actual and evidence | Result | Remediation / owner |
| --- | --- | --- | --- | --- | --- |
| O03-01 | Authorized user / K06 app | One app repo, shared path, build and healthy deploy | K06 trace passed historically; current `k05-rbac-1019a` baseline is `Synced Healthy`, API 1/1 | Pass (live happy path) | Mạnh; K06 descriptor PR 1 still needs independent review |
| O03-02 | Unauthorized user | Backend denies and creates nothing | Live separate user A/B sessions: B received Catalog 404 and Kubernetes workload-query 400 while A received 200/200; anonymous lookup returned 401; task policy denials reran locally | Pass for direct read boundaries; scaffold mutation and O02 gate open | Thực completes broader O02 revoke/native-tool matrix; Mạnh retains scaffold mutation check |
| O03-03 | Wrong owner/direct request | Reject before publish outside central owner | Live direct task `330fed2f-1164-4695-ab4f-1e3ac8807c11` failed at `app-target`; later steps skipped, authenticated repository lookup stayed 404 and registry row count stayed zero | Pass (live controlled task) | Thực retains broader production/native-tool auth boundary |
| O03-04 | Expired central credential | Redacted step error plus partial-resource report | Live GitHub `GET /user` with a disposable invalid credential returned 401; regression tests confirm redacted 401/403 and no project reservation/publish; real credential was not altered | Partial; expired-credential task still open | Thực supplies controlled credential fixture |
| O03-05 | Existing app repo/path | Idempotent exact retry; reject foreign ownership without overwrite | Exact-owner repo reuse, foreign-owner refusal, render-target refusal, identical path retry and foreign path collision passed with zero unauthorized writes | Pass (isolated) | Mạnh; retain isolated fixture unless a disposable live repository is required |
| O03-06 | Shared-path reserve conflict/retry | Retry from fresh HEAD, no duplicate/loss | Non-fast-forward retry used the new head; unchanged-ref failure remained explicit | Pass (isolated) | Mạnh; no force push permitted |
| O03-07 | Secret API failure | Stop CI, report phase/recovery, no false completion | Live read-only public-key request with invalid credential returned 401; regression tests confirm `get-public-key` phase, no secret writes/CI dispatch; missing confirmation, timeout and retry contracts passed | Partial live denial; full task/recovery open | Thực owns controlled live credential/API fixture |
| O03-08 | Catalog registration failure | Preserve created resources and allow idempotent registration retry | Temporary failure, response-loss recovery, exhaustion, exact-location reuse, arbitrary-target denial and owner mismatch passed | Pass (isolated) | Mạnh; descriptor PR 1 remains independently review-gated |
| O03-09 | Build failure | Do not publish/deploy failed image; healthy version remains | K03 recorded controlled live build failure and recovery; live workloads remain healthy | Pass (historical live + baseline rerun) | Mạnh; no open remediation |
| O03-10 | GitOps conflict/concurrent update | Bounded fresh-HEAD retry, scoped image diff, never force-push | Updater and shared-path conflict/isolation tests passed | Pass (local) | Mạnh |
| O03-11 | Private-image pull failure | Diagnostic event, corrected access, healthy rollout | Existing private Docker Hub image failed with `ErrImagePull` and an authentication-denial event in an isolated namespace; a namespace-scoped pull secret restored a Pod with HTTP readiness; fixture deleted | Pass (live) | Mạnh; no app workload was changed |
| O03-12 | Argo sync failure | Revision/resource diagnostic and verified recovery | Live missing-path injection produced `ComparisonError`; recovered in 7 seconds with both app snapshots unchanged | Pass (live) | Mạnh; recovery is restore path and reconcile |
| O03-13 | Credential leakage | No credential in logs or generated repositories | Exact-value comparison on 20 October found zero matches across the current credential set, all available CI runs, generated-repository histories, task records/events, runtime logs and workspace source; see coverage below | Pass for current known credentials and available sources | Re-scan after credential/source inventory changes |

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

## Open acceptance work

- Receive O02's completed production auth/config baseline; the two ordinary
  identities already passed direct Catalog/Kubernetes reads and the controlled
  wrong-owner task passed; the unauthorized-user scaffolder mutation and
  native-tool ACL cases remain.
- Use a controlled expired or scope-limited central credential and secret API
  fixture without changing the production credential.
- Re-run the exact-value scanner if credential values or the generated repo/CI
  inventory changes; the current known set and all available runs passed.
- Rerun every case whose implementation changes and record the fixing revision.

O03-MICRO stays `Doing`; O04-MICRO is not unlocked by this partial matrix.
