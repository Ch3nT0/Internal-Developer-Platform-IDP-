# Vault Bootstrap Notes

Vault is added to Compose with durable file storage and no development mode.
The service binds to loopback in the current Compose file. Production TLS,
initialization, unseal/recovery, policies, and audit devices must be completed on
the host before CI or Backstage can rely on Vault.

Do not commit root tokens, unseal keys, recovery keys, wrapped tokens, or
generated credentials.

## Initial Operator Tasks

1. Start Vault on the server.
2. Initialize Vault and store recovery material in the approved off-host secret
   location.
3. Enable audit logging.
4. Enable GitHub Actions JWT/OIDC auth for release workflows.
5. Create policies from `policies/`.
6. Create tightly bound roles for platform bootstrap, monolithic deployment, and
   microservice GitOps delivery.
7. Test denied access from wrong repositories, pull requests, branches, and
   environments.
