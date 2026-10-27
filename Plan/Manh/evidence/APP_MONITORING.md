# App monitoring in Backstage

**Date:** 2026-10-20. **Status:** Partial; live workload view, Kubernetes state
dashboard and new Pod log collection deployed; app HTTP/resource metrics remain open.

The Operations page and each authorized Component's Operations tab show a
separate **Live workload** card. It reads the selected service's Deployment
desired/ready/available replicas and Pods' phase, readiness and restart count
from the current K3s API. The user can refresh and request the selected Pod's
recent log tail. This card is separate from the **Analyze** button: AI Ops still
reports `missing` when Prometheus/Loki have no app telemetry.

The backend authenticates a Backstage user and resolves the app through the
protected project registry before issuing a Kubernetes request. It derives the
namespace from the registry, accepts only registered service names, and
checks the requested Pod against a namespaced list and service label before
reading logs. The observer has `get` on `pods/log` only in labelled app
namespaces; it cannot read Secrets or Pods/logs in `argocd`. Log responses are
bounded to 100 lines/64 KiB and passed through the existing secret redactor.
They are fetched on demand, not written to the report database.

Validation on the current `k05-rbac-1019a` app:

| Check | Result |
| --- | --- |
| Backend authorization/path/redaction tests | 4/4 passed |
| Repository TypeScript and Backstage image build | passed |
| Backstage with Kubernetes Compose overlay | healthy |
| K3s observer `pods/log` in app namespace / `argocd` | yes / no |
| Admin Keycloak browser session | Deployment 1/1, Pod Running, recent logs opened |
| Unrelated user B with authenticated Backstage token | status and logs both HTTP 403 |

The temporary live browser harness was removed after validation and did not
save credentials, browser state, screenshots or log bodies. The test's first
raw `fetch` returned 401 because it omitted the Backstage token; rerunning
with the authenticated request token verified the intended 403 boundary.

The **Microservices / K3s** Grafana dashboard is provisioned from
`Platform/monitoring/grafana/provisioning/dashboards/json/microservices.json`.
The Prometheus K3s exporter target was UP. For `demo-k05-rbac-1019a`, live
Prometheus queries returned one available/desired replica, one Running/Ready
Pod and zero container restarts over one hour. Grafana's dashboard API listed
the provisioned dashboard. Alloy forwarded one harmless probe line from the
current app Pod; a Loki query for its namespace returned one stream and one
line with app/service/environment/pod labels. The log body and credentials
were not saved to evidence. The log reader can get Pod logs in the demo app
namespace but not `argocd`, and cannot read Secrets. See
`Platform/monitoring/grafana/README.md` for the dashboard path and checks.

The app's `/metrics` currently returns 404. Prometheus still has no app HTTP
request/latency or CPU/memory usage series. The AI Ops `errors-log` query also
remains missing when the app emits no JSON log with `severity="error"`; new
plain text Pod log lines are visible in Grafana. It must not infer that a
missing series means the app is healthy. Older logs remain available on demand
through Backstage's Live workload panel.

## New Microservice template instrumentation — 2026-10-21

The Node.js, Python and Java skeletons now expose `http_requests_total` and
`http_request_duration_seconds` on a separate `:9090/metrics` listener.
Application traffic on `:8080` is counted by HTTP status; `/health` probes are
excluded. Metrics use only the bounded `app`, `service`, `environment`,
`version` (build source SHA) and `status` labels; a zero-valued 500 series lets
the error query distinguish a scraped healthy service from a missing target.
The generated Deployment supplies app/service/environment, while CI passes the
source SHA as a Docker build argument. The ClusterIP Service exposes port 9090
with Prometheus scrape annotations. Public Ingress still routes only to its
port 80 → application port 8080, so `/metrics` is not served on the public
HTTP route.

Local validation passed Node.js 4/4, Python 4/4, Java Docker test stage,
renderer 15/15, template validator, TypeScript and Prometheus
`promtool check metrics` on a real Node.js response. This is a **local
template/backend change** that applies to new apps only after the updated
Backstage backend is deployed. The existing `k05-rbac-1019a` image was not rebuilt,
and the Compose Prometheus configuration still has no dynamic app scrape job.
Therefore AI02's live request/error/latency collection and project-scoped
monitoring ACL remain open; no live series is claimed from this change.

## Workload version and deployment correlation — 2026-10-23

The namespace-scoped workload reader now returns the immutable Deployment
image, Deployment generation/observed generation, creation time and latest
condition update time. Pod results now include creation/start times and each
container's image and runtime image ID alongside readiness and restart count.
These fields let an authorized caller correlate a workload observation with a
deployed source tag/digest and rollout time without reading environment values,
Secrets or another project's namespace.

The focused reader suite passed **4/4** with watch mode disabled and a
90-second process bound. It covers the new correlation fields as well as
namespace/service denial and log redaction. This is a local backend change and
is not claimed live: rebuilding the current image would also include unrelated
dirty Monolithic/AI work. Argo CD revision is still absent from this endpoint
because the observer intentionally cannot read the `argocd` namespace. That
revision must come through a separately authorized source before the related
PLAN checkbox can close.

The Operations **Live workload** card now consumes these fields. It shows the
Deployment image, observed/current generation and latest condition update time,
plus each Pod's start time, container image and runtime image ID. Long image
values wrap inside the card, and existing loading, empty, authorization-error
and redacted-log behavior is unchanged. A focused UI test passed **1/1** and
asserted the rendered image tag, generation and digest-shaped runtime ID. The
test emitted the existing Material UI `findDOMNode` deprecation warning; it did
not fail. The UI change is also local and awaits an isolated backend/frontend
image build before live acceptance.

## Prometheus application source configuration — 2026-10-25

The missing app scrape job now has a source/config implementation. Prometheus
uses file discovery to reach template Services through the K3s API proxy; it
does not publish a Pod, Service or `/metrics` route. The provisioner accepts
only a `demo-<app>` namespace whose `app.kubernetes.io/part-of` label agrees,
and only a Service whose app label, three Prometheus annotations and named
9090 metrics port match the template contract. The generated target preserves
`namespace`, `app` and the template service name used by AI03.

The dedicated ServiceAccount receives `get services/proxy` only for the exact
accepted Service names through a Role in each accepted namespace. It has no
Kubernetes discovery, Secret or `argocd` access. Its token, cluster CA and
target file live under ignored `.secrets`; Compose mounts them read-only.
Prometheus remains on the private Compose network with its host port bound to
loopback by default. Operators rerun the idempotent provisioner after a service
set changes.

Only the two HTTP metric families from the contract are retained at ingest;
unrelated application metrics are dropped. Local source checks passed: shell
syntax, manifest YAML parsing, Compose config rendering, and focused
microservice GitOps renderer tests. A fixture-driven provisioner test also
passed without contacting Docker or Kubernetes: it selected only the valid
namespace/Service, produced the named-port API proxy URL and `api` service
label, rejected mismatched namespace/annotation/name inputs, rebuilt stale
managed RBAC and asserted the exact proxy resource name.

The first real Prometheus 3.5 `promtool check config --syntax-only` found that
an attempted app/namespace relabel guard used an unsupported RE2 backreference.
The config now keeps a fixed `portal_scope=validated-demo-service` marker that
only the provisioner writes after performing the equality checks. Both the
syntax-only check and the full config/rule check then passed in a temporary
read-only container using an empty target fixture and no real credential. This
is not runtime acceptance: no Role/token was applied, Prometheus was not
recreated/reloaded, and no live target or series is claimed.

CPU/memory remains deliberately open. AI03 queries require
`container_cpu_usage_seconds_total{namespace,container}` and
`container_memory_working_set_bytes{namespace,container}`. The existing
Compose cAdvisor observes Docker, while kube-state-metrics does not export
usage. Direct kubelet scraping would require node-wide `nodes/proxy` access and
would cross project boundaries before ingest filtering. This change does not
grant that permission. Runtime/schema/policy work must select and approve a
namespace-filtering resource collector, verify actual labels/freshness, and
complete project-scoped monitoring access before CPU/memory acceptance.

## Runtime inventory and isolated scrape acceptance — 2026-10-25

Read-only inventory found one live demo workload, `k05-rbac-1019a`. It is the
older image/manifests: the namespace has no `app.kubernetes.io/part-of` label,
its Service has only HTTP port 80 and no Prometheus annotations, its Deployment
has only container port 8080, and its endpoint is only port 8080. It therefore
does not satisfy the new metrics contract and the guarded provisioner would
correctly create no target. No RBAC/token was provisioned and the live
Prometheus container was not replaced or reloaded.

The active Prometheus 3.5 container still uses the base configuration and all
six existing jobs plus the alert rules validate successfully. Rendering
base + AI Ops + the metrics override changes only the Prometheus config mount
and adds three read-only metrics-reader mounts; it preserves the image,
command, TSDB volume, alert rules, network, loopback port and dependencies.
This was checked before deciding not to mutate runtime. A live rollout/backup/
rollback is deferred until an app Service actually exposes the contract.

An isolated integration fixture then built the real Node.js microservice
skeleton and ran it with Prometheus 3.5 on a dedicated Docker network and two
loopback-only test ports. After establishing two scrape epochs for lazily
created status series, the exact AI03-style queries returned:

- request increase: `2.7641950567802267` (positive; Prometheus extrapolation);
- 5xx increase: `0` from the template's explicit zero-valued 500 series;
- p95 latency: `0.00475` seconds;
- a missing service selector: an empty vector (`0` result series), distinct
  from the healthy zero-error value.

The test removed its two containers, network and local image; a subsequent
inventory returned no fixture artifacts. This is real Prometheus/template
integration evidence, but remains an isolated fixture rather than acceptance
of the existing K3s app or project-scoped Grafana access.

## Seeded HTTP incidents in an isolated fixture — 2026-10-25

The production template deliberately has no route that emits 500 responses or
adds artificial delay. No such route was added. A separate test-only Node.js
harness uses the same bounded labels, counter and histogram shape and adds only
`/fixture/error` and `/fixture/slow`. Its metrics are therefore synthetic
fixture telemetry, not metrics emitted by an unchanged template application.
Prometheus 3.5 scraped it every second on a dedicated Docker network; the
accelerated query window was six seconds rather than the product's 5/15/30/60
minute windows.

| Phase | Injection and expected signal | Actual PromQL result |
| --- | --- | --- |
| Baseline | two fast 200 transitions; 5xx zero; low p95 | requests `2.2550550550550548`, errors `0`, p95 `0.00475s` |
| Error | one bounded 500; error increase positive | requests `2.2514330895433883`, errors `1.0715556434077882`, p95 `0.00475s` |
| Latency | after error leaves window, one 1s response; p95 high and errors zero | requests `1.2`, errors `0`, p95 `2.425s` |
| Recovery | after slow call leaves window, two fast 200 transitions | requests `2.388535031847134`, errors `0`, p95 `0.00475s` |

Prometheus extrapolates `increase`, hence fractional request/error values; the
assertions use sign/zero rather than equating them to raw HTTP counts. The same
run verified that a missing service selector returns an empty vector, not the
healthy zero-error series. A future evaluation timestamp produced a source
sample age of `120.556s`, exercising the adapter's `>120s` comparison without
waiting two minutes. That last check is only a simulated timestamp comparison,
not acceptance of a genuinely stale runtime target; real stale/source-failure
behavior remains open.

The test called Prometheus directly and did not invoke the AI Ops endpoint or
model. Its containers and network were removed, and post-run inventory was
empty. This evidence does not close seeded incidents on an app template in K3s,
AI06 model evaluation, or recovery of a deployed workload.

## Adapter source-state acceptance — 2026-10-25

The healthy template fixture now also invokes the real
`TelemetryAdapters.collect` implementation against its real Prometheus 3.5
API. The focused integration test passed **1/1**: request, explicit zero-error
and p95 evidence were `available`, while restart/CPU/memory series absent from
the isolated source remained `missing`. In the same run, direct query checks
returned request increase `2.568350168350168`, errors `0`, p95 `0.0235s`, and
an empty vector for a nonexistent service. The fixture cleanup completed.

A separate controlled-transport suite passed **4/4** through the same adapter:

- a finite zero value plus current source timestamp is `available`, whereas an
  empty result vector is `missing`;
- a finite zero value whose freshness query returns a sample timestamp 121
  seconds before the analysis end is `stale`, preserving that source timestamp;
- an invalid 503/plain-text source response becomes `unavailable` without
  exposing its body;
- a source that never resolves is aborted by the adapter's real eight-second
  `AbortSignal` budget and becomes `unavailable` (measured `8006ms`).

The controlled transport is injected through the adapter's existing test seam;
it is not a live HTTP socket or Prometheus server. An attempted local HTTP
server fixture was discarded because the Jest sandbox denied loopback bind.
No adapter production code changed and no bug was found. Together the two
suites exercise real Prometheus parsing for healthy/missing resource data and
deterministic old-sample/error/timeout transitions in the real adapter code,
but do not constitute AI endpoint/model, ACL, K3s or live source-failure
acceptance.

## Telemetry-to-report pipeline and local model — 2026-10-26

The isolated Prometheus fixtures now pass their real `TelemetryAdapters`
evidence into the production `LocalOperationsModel` report builder. A schema-
valid model transport fixture made the report-contract cases deterministic:
healthy, missing, error, latency and recovery each passed. Missing evidence
returned `model: null` without invoking the transport. Error and latency
reports cited only the available `errors` or `latency-p95` evidence IDs,
included uncertainty that root cause was not confirmed, retained source query/
timestamp in operator observations, and kept app identity and PromQL out of the
model input.

Two additional report guard tests passed. An instruction-like log remained in
operator observations but only incremented the backend-generated
`excludedInstructionLike` count sent to the model; its free text, project name
and source queries were absent. A response citing unavailable `cpu-usage`
evidence was rejected as `Unsupported model evidence or invalid report`.
These are report-contract tests with a stubbed model response, not model
quality evaluation.

The configured local `qwen2.5:1.5b` was then evaluated through the same
production model class and real Prometheus evidence using a temporary
loopback-only nginx proxy. Results:

| Case | Expected | Actual | Result |
| --- | --- | --- | --- |
| Healthy | hypotheses empty; no unsupported cause | hypotheses empty; schema/evidence guards passed in `70057ms` | Pass |
| Missing | no model inference | `model: null`, hypotheses empty in `206ms` test time | Pass |
| Error | hypothesis cites available error evidence; root cause unconfirmed | valid hypothesis cited `errors`; uncertainty guard applied in `16965ms` | Pass |
| Latency | hypothesis cites available latency evidence | Ollama returned an incomplete report after `82230ms`; production validator rejected it | **Fail** |

The latency failure was not retried into a pass. The first error run completed
inference but its test assertion expected different punctuation in the safe
uncertainty fallback; that test-only assertion was corrected and the final
error run above passed. All fixture containers/networks, including the proxy,
were removed; post-run inventory was empty. No report body, log body,
credential or model prompt was saved.

Run the deterministic pipeline tests normally. Set `AI_OPS_RUN_OLLAMA=1` on
either fixture script only when the existing `doan-idp_platform` Ollama service
and model are intentionally available. This evidence does not close AI06/AI07:
the latency case failed, fixtures are synthetic/isolated, and no authenticated
Analyze API, report persistence/ACL or K3s workload was exercised.

## Metrics target lifecycle and atomic refresh — 2026-10-27

The Scaffolder does not hold Kubernetes administrator credentials and does not
register Prometheus targets. The protected operator
`bootstrap-microservice-app.sh` already waits for Argo `Synced Healthy` and all
Deployments Available, which is the first point where rendered Services exist.
It now accepts explicit `PROVISION_MICROSERVICE_METRICS=true` and then invokes
the existing global provisioner. This does not grant Backstage any kubeconfig,
namespace discovery or RBAC mutation. The provisioner still independently
checks the namespace name/label and exact Service label, annotations and named
9090 port before writing a target or `services/proxy` resourceName.

Monitoring remains optional: provisioner failure is a visible warning after a
healthy app bootstrap, not an application delivery failure. A later service-set
change still needs a trusted operator rerun because the repository has no
privileged lifecycle controller and adding cluster-wide discovery to the
app-scoped backend would cross the established boundary. Each provisioner run
first deletes labelled managed grants, then rebuilds only accepted Services;
the lifecycle fixture now runs twice and proves that an empty later service set
writes `[]` and removes the prior namespace grant.

Investigation found a separate real reload bug. The Compose override mounted
the generated file_sd JSON as an individual file, while the provisioner uses a
temporary file plus atomic `mv`. An isolated Docker probe observed `host=new`
but `container=old`, proving that the running container retained the old bind
inode. The override now mounts the dedicated non-secret target directory
read-only at `/etc/prometheus/file_sd`; token and CA remain separate file mounts
and are not exposed through that directory. A real Docker regression replaced
the target atomically under Prometheus 3.5 running as UID 65534. Its targets API
changed from `old.invalid:9090` to `new.invalid:9090` without recreating the
container. Production file_sd can therefore see service additions/removals at
its 30-second refresh without recreation. Token or CA rotation still requires
recreating Prometheus because those credential files remain individual binds.

Validation passed shell syntax, the two-phase provisioner fixture, the real
Docker directory-mount regression, Compose override rendering, `git diff
--check`, and Prometheus 3.5 full config/rules validation with a generated
self-signed CA, dummy token and empty target list. No live K3s RBAC, token,
Prometheus process, app, credential or production Compose service was changed.
This closes the source lifecycle/inode defects only; live target/series and
post-bootstrap service-change operations remain runtime acceptance work.

## Runtime rollout — 2026-10-27

Owner-authorized deployment uses all four Compose files: base, AI Ops,
Backstage Kubernetes observer, and Prometheus microservice metrics. The private
`.env` persists this combination to avoid losing mounts on later Compose runs.
Backstage/Keycloak database backups and previous Backstage/Prometheus image tags
were saved privately before replacement.

The metrics-reader ServiceAccount/token and private targets directory were
provisioned on the live cluster. Promtool validated the full configuration and
two alert rules. Prometheus was recreated with the directory bind and readiness
returned HTTP 200; all six infrastructure targets are up. Application targets
remain zero: the existing live app has only port 8080/Service port 80 and no
metrics contract. No application image or protected repository was changed.
The existing Application remains Synced Healthy and its Pod is 1/1 Ready.

The observer ClusterRole now includes read-only Events via its existing
namespaced bindings; impersonation confirms event reads allowed in the app
namespace and Secret reads denied. This does not complete project ACL or
application metrics acceptance.

The new Backstage image was built successfully (TypeScript and bundled frontend/
backend passed), then `docker compose up -d` reconciled the full stack. Running
image digest is `sha256:6ac200eb1067c6d3616d1c713eab978ab4bdcf87fa9a88b27c43051d3cf3ec70`.
Backstage became Docker-healthy. Public HTTPS `/` and readiness returned 200;
unauthenticated `/api/kubernetes/clusters` returned 401. The deployed bundle
contains the bounded-model-report fix, CPU metric adapter and Events reader,
and observer config/token mounts remain present. Internal OIDC metadata and
Ollama API return 200; Loki readiness initially returned 503 and subsequently
returned 200. The existing application public health remains 200 and Argo
remains Synced Healthy. Authenticated browser/report/AI acceptance was not
rerun in this deployment check.

## Live application instrumentation prepared — 2026-10-27

An authenticated GitHub read confirmed that live app `k05-rbac-1019a/main`
contains the pre-instrumentation Node.js service. Adding only the Service port
would therefore leave a dead scrape target. Main requires one approving review,
including administrators. The change was prepared without bypassing this rule.

- App PR: https://github.com/Ch3nT0/k05-rbac-1019a/pull/2
  (`425cbb2abded530b66fc0a70a40b4180166cbce8`). It ports the tested template
  app/test/Dockerfile, passes SOURCE_SHA in image CI, and adds read-only
  PR verification without registry credentials.
- GitOps PR: https://github.com/Ch3nT0/platform-gitops/pull/1
  (`73bd9c19f0c6cd22cf9ab8489b6f3db3ff5c1bae`). It changes only this API's
  Deployment and Service: named 9090 metrics port, scrape annotations and
  APP_NAME/SERVICE_NAME/APP_ENVIRONMENT. The existing image field is preserved.

Validation: Node tests 4/4 pass, container build/test pass, manifest YAML and
port/annotation assertions pass. A local non-public container returned health
200 and private metrics with the app/version labels; `/metrics` on the public
application listener returned 404. The first immediate startup probe raced
process startup; a bounded readiness wait confirmed the subsequent pass.
The validation container was removed.

Live app metrics acceptance remains blocked on independent app PR review and
merge plus image CI/GitOps rollout. After both PRs deploy, trusted bootstrap must
add the matching `app.kubernetes.io/part-of=k05-rbac-1019a` label to the existing
namespace (it predates this contract), reprovision metrics targets and recreate
Prometheus if token/CA bind files rotate. Then verify target up, request/error/
latency series and public app health. No protected branch, live workload image,
public ingress, or other app was changed by PR preparation.

## Isolated bad rollout and workload evidence — 2026-10-27

A disposable single-node K3s fixture exercised the production
`KubernetesWorkloadReader` against the real TLS API with a namespaced read-only
ServiceAccount. Two OCI images were built from the same pinned Node base and
imported only into fixture containerd: good digest
`sha256:c8928d9a4f34b2d507e33db99209df1bc5ae2f62f59728376099fb23f76cb4ae`
served a health endpoint, while bounded bad digest
`sha256:1acb459995aeadeb18ac07090cdeeeb919875cfa29302b3132b5abd50c06f5f0`
exited immediately. Each Pod was limited to 100m CPU/64 MiB; no OOM or host
pressure was induced.

At the bad checkpoint, Deployment evidence contained the bad immutable image,
generation/observed generation and zero ready/available replicas. The selected
Pod had restartCount 1 and a Kubernetes `CrashLoopBackOff` or terminated
`Error` fact; filtered workload Events contained BackOff/failure evidence inside
the ten-minute request window. A sibling service in the same namespace was
excluded by service labels, and the reader token had no role in the unrelated
namespace. The recovery applied the good digest, waited for Available, and the
same reader returned one ready/available replica with a fresh Pod and zero
restarts. The sibling and unrelated Deployment UID/generation/availability
remained unchanged.

The first run exposed a reader bug: between BackOff waits Kubernetes may report
an empty Pod `status.reason` and place `Error` in
`containerStatuses[].state.terminated.reason`. The reader only used waiting
reason, and nullish fallback let an empty string mask both states. It now chooses
the first non-empty Pod, waiting or terminated reason. A focused regression and
both real bad/recovery checkpoints pass.

This evidence records restart, image, rollout state and Kubernetes Events; it
does not infer memory pressure or a root cause, does not call the model, and is
not deploy-history persistence, Argo revision, AI06 or live K06 acceptance.
The fixture container, volumes, token, CA and OCI archives were removed. No
production workload, observer token, pending app/GitOps PR or external registry
was read or changed.

## Single-account review policy and live metrics acceptance — 2026-10-27

The owner explicitly authorized relaxing required approval for the single-account
workflow. On `Ch3nT0/k05-rbac-1019a/main`, the required approval count changed
from 1 to 0. PR submission, administrator enforcement, existing status-check
configuration, and prohibitions on force-push/deletion were preserved and
compared against a private backup. Other repository rules were not changed.

App PR 2 passed its `verify` check and merged at
`a42178b665f3f5beafc2e50d7628cc9e73750725`; GitOps PR 1 merged at
`fbb9e160871ee1fda0c74a18cc4e1d493db6d54d`. Actions run
https://github.com/Ch3nT0/k05-rbac-1019a/actions/runs/40462494335
completed successfully, publishing the per-source-SHA image and calling the
scoped updater. GitOps commit `04403916dfea86a4ec66f95fdbb4344cfce18689`
selected that image, and Argo automatically reconciled it as Synced Healthy.
The new ready Pod reports runtime image digest
`sha256:6076e8ddc016934b98a54bda2658802386213e6773c5f77821b22986de51f27c`.

The existing namespace carries its matching part-of label. Operator metrics
provisioning created the exact Service proxy Role/RoleBinding and generated
the live scrape target. Prometheus was recreated to refresh token/CA bind
mounts. `up{job="microservice-app-metrics"}` returned 1. Actual public HTTP
traffic produced `http_requests_total{app="k05-rbac-1019a",service="api",
status="200"}=1` and matching duration count 1, labelled version
`a42178b665f3f5beafc2e50d7628cc9e73750725`. The explicit 500 counter is 0.
Public health returned 200 and the other six infrastructure targets remain up.
This closes the previously blocked normal live HTTP scrape/data path; it does
not close CPU/memory collection, Grafana project ACL, seeded production
incidents, independent handover, or the entire O03/O04/AI06 acceptance matrix.

## Authenticated live telemetry-to-report handover — 2026-10-27

Creator A signed in through public Keycloak/Backstage and called the normal
Analyze API for `k05-rbac-1019a/api`, using the environment from the authorized
project registry. This exposed a migration mistake: registry `development`
versus Deployment `APP_ENVIRONMENT=production`. The initial report honestly
returned HTTP request/error/latency as missing (model 54,371 ms); target `up`
alone had not proved project/environment query correctness.

GitOps PR https://github.com/Ch3nT0/platform-gitops/pull/2 corrected only the
API environment to development and merged at
`70e6630835b5907b8d79bce3950db8b610e6841c`. Argo rolled out the change and
returned Synced Healthy, with a Ready Pod and zero restarts. The image and
other apps were unchanged. A short post-rollout attempt returned request/error
values but missing latency because insufficient scrape epochs covered active
requests; this was recorded rather than counted as full telemetry success.

After benign HTTP traffic spanning multiple 15-second scrapes and a final
scrape settling interval, authenticated Analyze returned 200. Report
`d10429fe-ca37-4cd1-a3ab-495d35e03137` used local `qwen2.5:1.5b` and completed
in 19,366 ms. Available evidence included requests `10.04011256230309`
(Prometheus increase/extrapolation), errors `0`, p95 `0.00475` seconds, restarts
`0`, Deployment generation `5`, and six scoped workload Events. The model
returned no hypotheses for this healthy observation. CPU/memory and error-log
data remained explicitly missing; absence of errors-log samples is not a
claim of complete log coverage. No fault, memory pressure or deployment failure
was injected into production.

Unrelated B's Analyze and A's unauthorized-service Analyze both returned 403.
Creator saved-report GET returned 200; unrelated B's GET for the exact report
returned 403. This used normal authenticated endpoints, with no ACL bypass.
Browser contexts were closed; no token/password/raw log body was recorded.
The live report is retained under normal report ACL/retention.

This closes the healthy K3s authenticated telemetry/report handover check for
Mạnh. It does not close incident diagnosis, CPU/memory collection, Grafana/Vault
ACL, repeated model reliability, Docker topology, or AI06/AI07 in full. The
runbook now requires registry/environment equality and enough active scrape
epochs before interpreting rate-based latency as missing.
