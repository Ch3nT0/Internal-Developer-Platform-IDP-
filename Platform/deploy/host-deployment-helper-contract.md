# Host Deployment Helper Security Contract

Generated repositories must not provide unrestricted Compose files, shell
scripts, Docker flags, host paths, or proxy configuration to the server.

## Trusted Boundary

The host runs a platform-owned deployment helper from a platform-owned path. The
SSH deployment identity is restricted to that helper and cannot open an
interactive administrative shell. SSH forwarding is disabled.

The helper accepts only:

- validated service identifier
- authorized immutable image digest
- approved release idempotency key
- narrowly scoped non-secret configuration values
- approved secret references

## Server-Side Validation

The helper validates ownership and rejects:

- privileged containers
- host namespaces
- devices
- Docker socket mounts
- arbitrary host mounts
- added Linux capabilities
- unrestricted runtime flags
- shell expressions or command injection
- path traversal and symlink writes outside `/opt/idp/apps/<service>`
- writes to another service's release directory
- unallocated ports, domains, networks, resource limits, or proxy upstreams

Application images are treated as potentially hostile. Shared-host containers are
not a strong isolation boundary for mutually untrusted tenants. Stronger tenant
isolation requires a separate architecture decision.

## Minimal Elevated Operations

The helper may:

- pull the authorized image digest
- create a versioned release directory
- start a candidate container with platform-owned runtime definitions
- validate container and routed HTTP readiness
- switch platform-owned reverse proxy upstreams atomically
- update current/previous release state
- stop or retain old containers according to retention policy

It may not execute repository-provided scripts as root.

## Acceptance Evidence Required

- Attempts to mount `/`, mount Docker socket, enable privileged mode, inject
  commands, or modify another service are rejected without host state changes.
- Valid releases still support health checks, proxy switching, and rollback.
- Deployment credentials cannot open an interactive administrative session.
