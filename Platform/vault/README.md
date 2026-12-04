# Vault Bootstrap Notes

Vault runs in server mode with the durable file storage configured in
`config/vault.hcl`; development mode is not used. The service binds to loopback
at the host boundary. TLS termination, unseal/recovery, policies, and audit
devices must be managed on the host before CI or Backstage can rely on Vault.
The current host volume is initialized, uses a 3-share/2-threshold seal, has a
file audit device, and has a KV v2 secrets engine. Auto-unseal is not configured,
so an operator must unseal Vault after every container restart.

Do not commit root tokens, unseal keys, recovery keys, wrapped tokens, or
generated credentials.

## Initial Operator Tasks

1. Start Vault on the server and check `vault status`.
2. Initialize only a fresh, uninitialized data volume and store recovery material
   in the approved off-host secret location.
3. Unseal the current host after each restart and verify audit logging remains enabled.
4. Enable GitHub Actions JWT/OIDC auth for release workflows (not yet done;
   `policies/platform-automation.hcl` is reserved for it).
5. Configure application runtime variables with
   `scripts/configure-runtime-secrets.sh setup` (see below).
6. Test denied access from wrong repositories, pull requests, branches, and
   environments.

## Application runtime variables

Vault is the single source for runtime environment variables of generated
Monolithic and Microservice apps. Each key in a KV v2 secret becomes one
environment variable; CI and Git repositories never contain the values.

| App kind | KV path | Reader | Auth |
|---|---|---|---|
| Monolithic | `kv/apps/mono/<service>` | host deploy helper | AppRole `mono-runtime`, policy `runtime-mono-read` |
| Microservice | `kv/apps/micro/demo-<app>/<service>` | External Secrets Operator in `demo-<app>` | Kubernetes auth role `micro-runtime`, policy `runtime-micro-read` (path templated by namespace) |

Names must match `^[A-Z][A-Z0-9_]{0,63}$`; values are single-line; at most 64
keys. `PORT`, `METRICS_PORT`, `APP_VERSION`, `APP_NAME`, `SERVICE_NAME` and
`APP_ENVIRONMENT` are reserved by the platform. Operations are in
[`runbooks/runtime-secrets.md`](runbooks/runtime-secrets.md).

Developers manage these variables themselves on the Backstage **Runtime
config** tab (AppRole `backstage-runtime`, policy `runtime-backstage`).

Vault has a fixed address `VAULT_PLATFORM_IP` (default `172.31.0.200`) on the
platform network so K3s pods can reach it without Docker DNS.
