# Monolithic template

This isolated blueprint belongs to Thuận. The source root is `skeleton/app`;
only that root is published as one application repository. The descriptor
uses the existing backend `portal:github:repo-target` action to derive the
central GitHub owner and check the actor's catalog Group membership. A caller
cannot choose the GitHub owner through the wizard or a direct task parameter.

The descriptor is registered in the source and Compose catalog configs. A
separate backend action provisions Docker Hub and SSH credentials after
publishing and before catalog registration. The workflow builds an immutable
image and deploys via pinned SSH to a platform-owned forced-command helper.
The backend SSH values and approved host allocation must be installed before
anyone uses the wizard; a local test host is configured, but live scaffold and
CI/deployment evidence are still needed for M04 acceptance.

The Node.js application in `skeleton/app` can be tested and run locally without
GitHub or SSH. See its README. Do not add Microservice source, GitOps manifests,
K3s or Argo CD files to this root.
