# Vault Initialize and Unseal Runbook

This repository does not contain real Vault initialization material.

Check state first:

```sh
docker compose exec vault vault status
```

Run initialization exactly once for a fresh data volume. Never initialize an
existing Vault again:

```sh
docker compose exec vault vault operator init -key-shares=3 -key-threshold=2
```

After initialization and after every restart, provide the required number of
unseal shares interactively. Do not place shares on the command line:

```sh
docker compose exec vault vault operator unseal
docker compose exec vault vault operator unseal
docker compose exec vault vault login -no-print
docker compose exec vault vault audit list
```

If the file audit device is absent, enable it on the persistent log volume:

```sh
docker compose exec vault vault audit enable file file_path=/vault/logs/audit.log
```

The current host is initialized with three shares and a threshold of two. Its
recovery material is stored only in the ignored, mode-restricted operator area;
copy it to the approved encrypted off-host location. Verify a restart and manual
unseal before enabling templates that depend on Vault.

The local recovery file is `.secrets/vault-init.json`. Supply two different
shares interactively, then use its initial token for the operator login. A
restart/unseal check has passed on the current host, including persistent audit
configuration.
