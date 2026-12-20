# Monolithic Docker host helper

Install `host-helper.sh` from this platform repository at a root-owned path
such as `/opt/idp/bin/mono-deploy-helper` (mode 0755). Bind the dedicated
deployment public key in `authorized_keys` to a forced command, for example:

```text
restrict,command="/opt/idp/bin/mono-deploy-helper --ssh" ssh-ed25519 <public-key> mono-deploy
```

`restrict` disables forwarding, pty and agent forwarding. The key must not
open an interactive shell. The client sends exactly
`deploy <service> <sha256-digest> <40-character-source-sha>` or the read-only
`status <service>` request used by Backstage's CI/CD tab. The helper parses
`SSH_ORIGINAL_COMMAND` without shell evaluation. Status returns only the
approved container's state, health/version result, source SHA, image ID, image digest,
image repository and observation timestamps. Install the helper and
allocate the target before enabling the generated repository's CI gate.

## Automatic allocation

`install-host.sh` (run once as root) installs this helper and `allocate.sh`
as `/opt/idp/bin/mono-allocate`, writes `/opt/idp/allocator.conf` (image
account, port range, network, allocation limit), adds a sudoers rule that lets
the deploy user run only the allocator, and authorizes a second Backstage-only
key with `command="/opt/idp/bin/mono-deploy-helper --ssh-control"`. That key
accepts only `status <service>` and `allocate <service>`; the deploy key in
app repositories cannot allocate and the control key cannot deploy. The
Monolithic template calls `portal:monolithic:allocate-host` before rendering
or publishing, so a host failure stops the task before a repository exists.
Allocation is serialized with `flock` and idempotent.

## Manual allocation

For each approved service, create a root-owned directory
`/opt/idp/apps/<service>` (mode 0755 or tighter) and root-owned
`deploy.conf` (mode 0644 or tighter). Example values:

```sh
MONO_IMAGE_REPO=docker.io/approved-account/orders-mono
MONO_HOST_PORT=18080
MONO_DOCKER_NETWORK=approved-app-network
MONO_VOLUME_NAME=orders-mono-data
```

The directory and config must not be writable by the deploy identity. The
helper derives container name `mono-<service>` and refuses to replace any
container lacking its `mono.managed` label. Image repository, port, network
and volume are selected by this platform-owned config, never by the app repo.
The container publishes its port only on loopback, drops capabilities, uses
a read-only root filesystem, and has fixed CPU, memory and PID limits.

## Public URL

Every app is public at `https://<PUBLIC_HOST>/mono/<app>/`. The Caddy proxy
joins the `mono-apps` Docker network (declared in `docker-compose.yml`) and
forwards `/mono/<app>/...` to `mono-<app>:8080` with the prefix stripped and
`X-Forwarded-Prefix: /mono/<app>` set, so a new app needs no Caddy change.
Allocations therefore use `MONO_DOCKER_NETWORK=mono-apps` (the installer
default). `install-host.sh` moves older allocations from `bridge` to
`mono-apps` and connects their running containers. `mono-apps` is separate
from the `platform` network, so apps cannot reach Keycloak, Vault or Postgres.
The Backstage template writes this URL into the component's `Open application`
link (catalog overview).

## Runtime variables from Vault

Add to an allocation's `deploy.conf` to give the container runtime variables:

```sh
MONO_RUNTIME_SECRETS=vault
MONO_VAULT_ADDR=http://127.0.0.1:8200   # optional, this is the default
```

On every `deploy` the helper logs in with the AppRole credentials in
`/opt/idp/vault/mono-runtime.{role-id,secret-id}` (root-owned, group
`mono-deploy`, mode 0640, written by `vault/scripts/configure-runtime-secrets.sh`),
reads only `kv/apps/mono/<service>`, revokes its token and passes the values
with `docker run --env-file` from a private temporary file that is deleted when
the helper exits. Credentials, tokens and values never appear in process
arguments or output. Rules:

- Names `^[A-Z][A-Z0-9_]{0,63}$`, single-line string values, at most 64.
  `PORT`, `METRICS_PORT`, `APP_VERSION`, `APP_NAME`, `SERVICE_NAME` and
  `APP_ENVIRONMENT` are reserved. Violations fail with exit 2 before Docker runs.
- No secret at the path (HTTP 404) deploys without variables.
- Any other Vault failure (sealed, unreachable, denied) exits 1 and keeps the
  existing container.
- The container carries label `mono.runtime-env-sha`. Re-running a deploy for
  the same release recreates the container when the variables changed, so
  "change in Vault, re-run CI" applies new values.
- Rollback to the previous image uses the current variables.
- `status` never contacts Vault. Allocations without `MONO_RUNTIME_SECRETS`
  behave exactly as before.

The host requires Docker, bash, curl, jq, a free allocated loopback port and the
approved network. For private images, configure a read-only Docker Hub login
for the deploy identity on the host. Keep the previous local image ID available
for rollback. The helper records no secret values and reports only release
SHA/container status. It considers an existing container unchanged only when
both source SHA and the approved repository digest match the requested release.
If deployment fails, inspect the CI job and host Docker
events using the platform's privileged operational access; do not enable an
interactive shell for the deployment key.

This helper passed local container rollout/rollback tests. On the current VPS,
the dedicated `mono-deploy` identity, forced command and pinned host key were
verified for an approved test allocation and for rejected arbitrary commands.
The Python app has completed a real CI image deployment. A separate temporary
host allocation verified bad-digest retention and failed-health rollback to a
healthy old image; the fixture was removed afterward. A second production app
release remains pending a protected PR review. The current test image
repository is public, so the host can pull without a
credential. For a private image, supply a separate read-only Docker Hub pull
credential to the host. Keep the build/push token in GitHub Actions only.
