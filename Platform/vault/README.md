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
4. Enable GitHub Actions JWT/OIDC auth for release workflows.
5. Create policies from `policies/`.
6. Create tightly bound roles for platform bootstrap, monolithic deployment, and
   microservice GitOps delivery.
7. Test denied access from wrong repositories, pull requests, branches, and
   environments.
