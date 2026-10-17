# O03-MICRO evidence — E2E and failure paths

**Run date:** 2026-10-17 UTC. **Status:** Doing. The bounded Argo CD failure
and recovery case passed live, and six focused backend suites passed locally.
O02 production authorization remains open, so the identity/credential cases
and the complete leakage scan are not claimed.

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

Thực's [O02 evidence](../../Thuc/evidence/O02.md) still reports `Doing` because
the runtime user A/B/revoke matrix and native-tool ACL work are incomplete.
O03 therefore cannot honestly accept production auth/config or execute the
live unauthorized, wrong-owner, expired-central-credential, or secret-API
identity matrix yet.

## Repeatable focused verification

From `Platform/backstage`, the following bounded command passed with exit 0:

```text
CI=true yarn workspace backend test --runInBand --forceExit \
  src/scaffolderMicroserviceApp.test.ts \
  src/scaffolderSharedGitops.test.ts \
  src/scaffolderGithubSecrets.test.ts \
  src/scaffolderCatalogRegister.test.ts \
  src/gitopsImageUpdater.test.ts \
  src/permissionPolicy.test.ts
```

Result: 6 suites, 57 tests, 0 failures in 6.627 seconds. The suites exercise
existing-target refusal, ownership collision, idempotent retry, non-fast-forward
retry, secret confirmation/timeout/partial success, catalog retry/exhaustion,
stale and foreign image rejection, lost GitOps write permission, and anonymous,
guest, or unowned task denial. These are repeatable local contract tests; they
do not replace the pending production identity and credential cases.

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

## Failure matrix

`Pass (local)` means the implementation contract was rerun but the live
production boundary is still unverified. `Blocked` cases are not counted as
passes.

| ID | Case / fixture | Expected | Actual and evidence | Result | Remediation / owner |
| --- | --- | --- | --- | --- | --- |
| O03-01 | Authorized user / K06 app | One app repo, shared path, multi-service build and healthy deploy | K06 live trace passed; live health reconfirmed at `02:02:29Z` | Pass (live happy path) | Mạnh; no open remediation |
| O03-02 | Unauthorized user | Backend denies and creates nothing | Unit policy denial passed; O02 has no complete runtime user A/B matrix | Blocked for live | Thực completes O02 identities, then Mạnh reruns |
| O03-03 | Wrong owner/direct request | Reject before publish outside central owner | Owner/actor guards passed locally; production direct-API case remains open in A04/O02 | Pass (local), live open | Thực owns production auth boundary |
| O03-04 | Expired central credential | Redacted step error plus partial-resource report | Timeout/redaction contracts passed; real credential was not revoked or altered | Blocked for live | Thực supplies controlled credential fixture |
| O03-05 | Existing app repo/path | Idempotent exact retry; reject foreign ownership without overwrite | Render-target and shared-path collision tests passed | Pass (local) | Mạnh; repeat live only with dedicated fixture names |
| O03-06 | Shared-path reserve conflict/retry | Retry from fresh HEAD, no duplicate/loss | Non-fast-forward and unchanged-ref contracts passed | Pass (local) | Mạnh; no force push permitted |
| O03-07 | Secret API failure | Stop CI, report phase/recovery, no false completion | Missing confirmation, timeout, dispatch exhaustion, and safe rerun passed | Pass (local), live open | Thực owns controlled live credential/API fixture |
| O03-08 | Catalog registration failure | Preserve created resources and allow idempotent registration retry | Temporary failure, response-loss recovery, exhaustion, and exact-location reuse passed | Pass (local) | Mạnh; live rerun awaits catalog/descriptor PR flow |
| O03-09 | Build failure | Do not publish/deploy failed image; healthy version remains | K03 recorded controlled live build failure and recovery; live workloads remain healthy | Pass (historical live + baseline rerun) | Mạnh; no open remediation |
| O03-10 | GitOps conflict/concurrent update | Bounded fresh-HEAD retry, scoped image diff, never force-push | Updater and shared-path conflict/isolation tests passed | Pass (local) | Mạnh |
| O03-11 | Private-image pull failure | Diagnostic event, corrected access, healthy rollout | Images in this baseline are public; no private pull fixture was injected | Blocked | Mạnh/Thực must provide a disposable private-image fixture |
| O03-12 | Argo sync failure | Revision/resource diagnostic and verified recovery | Live missing-path injection produced `ComparisonError`; recovered in 7 seconds with both app snapshots unchanged | Pass (live) | Mạnh; recovery is restore path and reconcile |
| O03-13 | Credential leakage | No credential in logs or generated repositories | Bounded scans below found no high-confidence runtime hit; remote generated-repo/CI/task-log coverage is incomplete | Partial, open | Each source owner; finish after O02 supplies read access |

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

## Open acceptance work

- Receive O02's completed production auth/config baseline and two ordinary
  identities, then run authorized/unauthorized/wrong-owner direct API cases.
- Use a controlled expired or scope-limited central credential and secret API
  fixture without changing the production credential.
- Exercise private-image pull denial only on a disposable workload, restore
  access, and verify rollout health.
- Scan the two generated app repositories, relevant GitHub Actions/task logs,
  and their histories using read-only access; report only type and location.
- Rerun every case whose implementation changes and record the fixing revision.

O03-MICRO stays `Doing`; O04-MICRO is not unlocked by this partial matrix.
