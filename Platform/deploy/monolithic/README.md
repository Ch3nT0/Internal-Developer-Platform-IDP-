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
The container binds only to loopback, drops capabilities, uses a read-only
root filesystem, and has fixed CPU, memory and PID limits. Route external
traffic through a separately managed proxy after checking the app allocation.

The host requires Docker, bash, curl, a free allocated loopback port and the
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
