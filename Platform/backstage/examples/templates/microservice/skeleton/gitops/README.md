# GitOps state for ${{ values.name }}

This repository owns Kubernetes desired state for `${{ values.name }}` in the
`${{ values.namespace }}` namespace and `${{ values.environment }}` environment.
Application source and build workflows belong in `${{ values.appRepo }}`.

Expected image repository: `${{ values.imageRepository }}`

`deployment.yaml` is the only image update target. It begins at
`docker.io/${{ values.imageRepository }}:bootstrap`, a placeholder that must be
replaced by the first successful Docker Hub push before the Argo CD Application
is enabled. K04 will change only `spec.template.spec.containers[0].image` to an
immutable source-SHA image reference and record the pushed digest. No runtime
source, CI workflow or credential belongs in this repository.

The manifests are rendered with `kubectl kustomize .`. K05 creates the
`${{ values.namespace }}` destination namespace and supplies read-only repo
access and any private-image pull secret outside Git.
