# Vault Initialize and Unseal Runbook

This repository does not contain real Vault initialization material.

On the server:

```sh
docker compose exec vault vault operator init
docker compose exec vault vault operator unseal
docker compose exec vault vault audit enable file file_path=/vault/file/audit.log
```

Store all recovery material in the approved encrypted off-host location. Verify a
restart and unseal before enabling templates that depend on Vault.
