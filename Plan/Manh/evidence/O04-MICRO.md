# O04-MICRO evidence — operator runbook and demo preparation

**Date:** 2026-10-17. **Status:** Doing; O03 and independent rerun are open.

The operator procedure is
[microservice-gitops-operations.md](../../../Platform/k3s/runbooks/microservice-gitops-operations.md).
It now covers setup and wizard outputs, credential names and boundaries,
checkpoint recovery, CI/registry/updater/Kubernetes/Argo diagnostics, the
SHA-to-digest-to-GitOps-to-pod trace, isolated service rollback, backup/restore,
app removal, platform uninstall boundaries, and known limitations.

## Evidence classification

Historical evidence in K02–K06 demonstrates earlier live publication, image
pushes, updater isolation, Argo recovery, forward delivery, and an API-only
rollback. Those records are linked by the runbook and are not relabeled as a
new O04 run.

New read-only checks on 2026-10-17 confirmed the K3s node Ready, both existing
Applications `Synced Healthy` at shared revision
`36d064e6237f24e98c9c8dc7aa2124942a5e9ef4`, and all three managed Deployments
1/1 Available with immutable SHA image tags. No credential value, Secret body,
kubeconfig, or `Platform/.env` content was read or printed. No external state,
branch protection, or repository content was changed.

## Acceptance still required

- O03-MICRO must complete its failure matrix, secret scan, fixes and reruns.
- A new harmless code change must be traced through CI, registry digest,
  protected shared-GitOps update, Argo sync, pod imageID and health, followed by
  a reviewed GitOps rollback and isolation checks.
- A different operator must execute the runbook, record friction and outcome,
  and the document must be corrected from that feedback.
- Backup/restore remains a documented procedure until an isolated restore drill
  is recorded.

O04 is therefore not Done and none of its plan checkboxes are closed by this
preparation alone.
