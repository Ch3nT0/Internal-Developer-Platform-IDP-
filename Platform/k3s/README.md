# K3s Baseline

K3s is not installed by this repository. The target server must install and
validate K3s separately from Docker Engine.

Baseline requirements:

- reserve pod/service CIDRs that do not overlap Docker networks
- keep Kubernetes API private
- configure ingress so it does not bind public 80/443 directly
- bootstrap Argo CD from version-controlled manifests
- restrict AppProjects by repository, namespace, and resource kind
- validate restart persistence and resource pressure behavior
