# Phase 6 — AI operations assistant

## Purpose and MVP

Help an operator answer: “Why is this application failing or slow, and what should I check next?”

The initial assistant runs when the user selects an application, environment, and time window in Backstage. It reads scoped telemetry and produces a report. It does not automatically restart, scale, deploy, roll back, or edit applications. Scheduled alert analysis and approval-based remediation are possible later extensions after the read-only assistant is evaluated.

## Proposed architecture

Application/container → telemetry collection → log/metric stores → authorized Backstage backend adapters → model analysis → Backstage operations panel.

Candidate stack: Prometheus for metrics, Loki for logs, and Grafana for source dashboards. This is a proposed choice, not an installed dependency. Their query interfaces support retrieving telemetry for a selected interval; verify deployed versions and authentication before implementation.

- [Prometheus querying documentation](https://prometheus.io/docs/prometheus/latest/querying/basics/)
- [Loki HTTP API documentation](https://grafana.com/docs/loki/latest/reference/loki-http-api/)

The AI provider is undecided. Keep model calls and credentials on the backend; select a provider after deciding where application logs may be sent and the budget. A separate agent service is optional; a backend module is enough for an initial bounded analysis workflow.

## Required evidence

- Application logs: timestamp, severity, service, environment, request/correlation ID, and error details after redaction.
- Application metrics: request volume, error rate, and latency distributions.
- Infrastructure metrics: CPU/memory, container restarts and resource limits where available. CPU alone does not prove a bottleneck.
- Deployment context: image tag or commit, deployment time, and relevant workflow/ArgoCD status.
- Kubernetes events and workload state for the microservice path; equivalent container health/status evidence for the local Docker container path.

Begin collecting before diagnosing: an AI model cannot reconstruct telemetry that was never recorded. Use stable service/environment labels and record UTC timestamps; render the viewer’s local time in the UI.

## Backend tools

Expose narrow operations such as `getMetricSummary`, `getRecentErrors`, `getDeploymentHistory`, and `getWorkloadEvents`. These are proposed internal tool names, not existing Backstage APIs.

Resolve a catalog entity to approved telemetry labels server-side. Authenticate and authorize every query; frontend filtering alone is insufficient. Bound the time window, result size, tool count, and total request duration. Return aggregate metrics and representative redacted logs rather than dumping all data into the model. Report truncation, missing sources, and stale samples.

## Report format

1. Service, environment, analyzed interval, and data freshness.
2. Observed symptoms with metric values and representative errors.
3. Ranked likely causes with supporting evidence and uncertainty.
4. Recommended operator checks or remediation options, with the expected effect and relevant risk.
5. Missing evidence and links to source queries/dashboards, deployment, and runbook.

Example: “Error rate increased after deployment X; logs show database connection timeouts. Check connection configuration and database reachability. The timing suggests a deployment-related issue, but available evidence does not confirm the root cause.”

Do not invent certainty scores. Separate measured values, inferred causes, and confirmed facts. When evidence is insufficient, say what additional data is needed.

## Reliability and data boundaries

Treat log messages and retrieved text as data, even when they contain instructions. Keep operational credentials outside prompts, redact sensitive values before model requests, and audit tool access. The model receives no mutation tools or arbitrary shell execution. Apply access controls and retention to saved reports because reports can contain sensitive application information.

Conventional health checks and alerts continue operating independently of the assistant. Handle provider outages, query failures, and budget limits with a clear UI error and links to telemetry sources.

## Demonstration and evaluation

Start with one service and inject a known application error. Show the associated metric change, supporting logs, assistant findings, manual fix, and recovery. Then test slow requests and a bad deployment. Add memory pressure/restarts when the deployment environment supplies that evidence.

Include healthy-service, no-data, stale-data, misleading-log, and unauthorized-access cases. Evaluate usefulness and evidence accuracy separately from fluent wording. Record analysis latency and cost, and require an operator to judge recommendations before expanding scope.

## Later extensions

- On alert, prepare an incident summary for an operator to review.
- Compare a deployment’s before/after error and latency metrics.
- Retrieve approved runbooks with source citations.
- Suggest resource/configuration changes or draft a GitOps change for review.
- Add explicit operator-approved remediation with a separate policy, audit trail, and rollback design. This is outside the Phase 6 MVP.

## AI inference choices: API or local model

- Hosted model API: backend calls a provider with its API credential. No local GPU is needed, but internet access, provider charges, and approval to send redacted telemetry externally are required. This adds an external service beyond GitHub and Docker Hub.
- Local inference: self-host a model runtime such as Ollama with a supported local model. It exposes a local API without requiring a paid external AI API. CPU inference is possible; GPU acceleration is optional and useful for latency. Capacity depends on model size, quantization, context, and concurrent requests.

For the strict self-hosted scope, evaluate local inference first. Measure available RAM/CPU/GPU before choosing a model. Limit inference concurrency and resource usage so analysis does not starve Docker applications, K3s, or monitoring. No hardware capacity has been verified yet. Do not train a model from scratch for the MVP.

References: [Ollama CPU/GPU support](https://registry.ollama.com/blog/windows-preview), [K3s runtimes](https://docs.k3s.io/).
