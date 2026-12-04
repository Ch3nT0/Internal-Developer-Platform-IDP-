# Runtime Secrets Runbook

Application runtime variables live in Vault KV v2 (see `../README.md` for the
path layout). Run commands from `END/Platform` on the platform host. Log in
interactively; never put tokens on the command line:

```sh
read -rs VAULT_TOKEN && export VAULT_TOKEN   # operator token, not the root token
v() { docker compose exec -T -e VAULT_TOKEN vault vault "$@"; }
```

## One-time setup

1. Make sure Vault is unsealed (`vault/runbooks/initialize-and-unseal.md`).
2. `k3s/provision-vault-token-reviewer.sh` — creates the TokenReview service
   account and writes `.secrets/vault-token-reviewer-token`.
3. Confirm `.secrets/microservice-k3s-server-ca.crt` exists (written by the
   microservice metrics/log reader provisioning scripts).
4. As root: `vault/scripts/configure-runtime-secrets.sh setup`. It enables
   `kv/` (v2), AppRole and Kubernetes auth, writes both policies and roles, and
   places the mono credentials in `/opt/idp/vault` (root:mono-deploy, 0640).

Re-running `setup` is safe. It keeps the existing mono secret ID.

## Developers: Runtime config tab

Project owners (and portal admins) manage variables in Backstage on the
component's **Runtime config** tab:

- Names are listed; values stay hidden. **Reveal** shows one value for 30
  seconds. Edit/Delete use Vault check-and-set, so a concurrent change is
  reported instead of overwritten.
- **Apply** puts the change into the running app. Monolithic: re-runs the
  repository's CI workflow on `main`; the deploy helper recreates the
  container because the variables changed. Microservice: forces the service's
  ExternalSecret to sync, waits for it, then restarts the Deployment.
- Every set, delete, reveal and apply is written to the portal audit log
  (`runtime.*` events) with app, service and key only, never the value.

Backstage authorization is the portal registry (project creator or admin);
the app kind comes from the catalog entity. Vault limits Backstage's AppRole
`backstage-runtime` (policy `runtime-backstage`) to `kv/apps/*` without delete,
bound to Backstage's fixed address `BACKSTAGE_PLATFORM_IP` (default
`172.31.0.210`).

### Enable the tab (operator, once)

```sh
sudo -E vault/scripts/configure-runtime-secrets.sh setup-backstage  # AppRole + .secrets/backstage-vault-*
k3s/provision-backstage-runtime-restarter.sh                        # restart access in demo-* only
# append :vault/compose-backstage-runtime.yml to COMPOSE_FILE in .env, then
docker compose up -d backstage
```

Without these files the tab shows "Runtime config is not configured" and the
API answers without touching Vault. New microservice apps get the restarter
binding from `k3s/bootstrap-microservice-app.sh`; rerun the provision script
for apps created before it.

## Set, change or delete variables (CLI)

```sh
# Monolithic service <service>
v kv patch kv/apps/mono/<service> LOG_LEVEL=info DB_PASSWORD=-   # '-' reads stdin
v kv put   kv/apps/mono/<service> LOG_LEVEL=info                   # replaces all keys
v kv metadata delete kv/apps/mono/<service>                        # remove everything

# Microservice <app>/<service>
v kv patch kv/apps/micro/demo-<app>/<service> LOG_LEVEL=info
```

Use `kv patch` for changes so other keys stay intact. Prefer `KEY=-` with stdin
or `KEY=@file` (path inside the container) for secret values so they do not
land in shell history.

Apply the change:

- Monolithic: redeploy (re-run the app's CI workflow on `main`). The helper
  reads Vault on every deploy.
- Microservice: External Secrets refreshes the Kubernetes Secret within one
  minute; pods do not restart by themselves. Run
  `docker compose exec -T k3s kubectl -n demo-<app> rollout restart deploy/<app>-<service>`.

## Enable a monolithic app

Add `MONO_RUNTIME_SECRETS=vault` to `/opt/idp/apps/<service>/deploy.conf`
(root-owned) and make sure the installed helper
(`/opt/idp/bin/mono-deploy-helper`) is the current `deploy/monolithic/host-helper.sh`.
The next deploy picks up `kv/apps/mono/<service>`.

## New microservice app

After `k3s/bootstrap-microservice-app.sh`, seed each service so its
ExternalSecret becomes Ready even before real variables exist:

```sh
vault/scripts/configure-runtime-secrets.sh seed-micro <app> <service>...
```

This writes `PLATFORM_RUNTIME_CONFIG=v1` only where no secret exists.

## Rotate the mono AppRole secret ID

As root: `vault/scripts/configure-runtime-secrets.sh rotate-mono-secret-id`.
The previous secret ID is destroyed after the new one is in place.

## Vault sealed

Alert `VaultSealed` fires after two minutes. Running containers and pods keep
their current variables. Mono deployments with runtime secrets enabled fail
before touching the existing container, and External Secrets stop refreshing.
Unseal with the initialize-and-unseal runbook; no other action is needed.
