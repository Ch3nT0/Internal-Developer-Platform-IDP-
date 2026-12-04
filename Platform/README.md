# Local IDP Platform Stack

This Compose stack runs the Backstage portal and its supporting platform services
on one host. Host ports bind to `127.0.0.1` by default. Keep that default and put
an authenticated TLS reverse proxy in front before allowing remote access.

## Start

Requirements: Docker Engine, the Docker Compose plugin, and Python 3 for the
credential helper. Backstage dependencies, TypeScript, and bundles are built
inside the image; host Node.js and Yarn are not required to start this stack.

Create a private environment file with unique random credentials. The helper
preserves an existing `.env`; edit public URLs there if using SSH forwarding or
a reverse proxy.

```sh
python3 scripts/prepare-local-env.py
docker compose pull --ignore-buildable
docker compose build backstage
docker compose up -d
docker compose ps
```

Vault does not use development mode or auto-unseal. A fresh data volume must be
initialized once; every later Vault restart requires an operator unseal. Follow
[`vault/runbooks/initialize-and-unseal.md`](vault/runbooks/initialize-and-unseal.md)
after the container starts. The one-shot `argocd-bootstrap` service waits for K3s,
installs the pinned Argo CD manifest, applies the restricted `demo` AppProject,
and waits for all Argo CD pods to become Ready. A successful bootstrap container
exits with code `0`; it is not a continuously running service.

The current local installation has initialized and unsealed Vault, enabled file
audit logging and a KV v2 mount, and verified admin login for Keycloak, Grafana,
and Argo CD. Local credentials are in the ignored `.env` (Keycloak/Grafana),
`.secrets/vault-init.json` (Vault recovery shares and initial token), and
`.secrets/argocd-admin-password` (Argo CD). These files are mode `600` and the
`.secrets` directory is mode `700`; keep recovery material privately backed up.

Backstage uses Keycloak OIDC sign-in with catalog identity resolution and guest
access disabled. See [login instructions](KEYCLOAK_LOGIN.md). Vault publishing
credential consumers remain a later task.
Argo CD is installed with a restricted project; a GitOps application/repository
must still be provided in the later blueprint tasks.

| Service | Local URL | Notes |
| --- | --- | --- |
| Backstage | `http://localhost:7007` | Portal and backend |
| Keycloak | `http://localhost:8081` | Imported `backstage` realm |
| Vault | `http://localhost:8200` | Durable storage; manual unseal after restart |
| Prometheus | `http://localhost:9090` | Platform scrape targets |
| Grafana | `http://localhost:3001` | Provisioned Prometheus source |
| Alertmanager | `http://localhost:9093` | Placeholder receiver only |
| Argo CD | `https://localhost:8082` | NodePort forwarded through K3s |
| Kubernetes API | `https://localhost:6443` | Loopback-only host binding |

From a different workstation, forward the needed ports over SSH. For example:

```sh
ssh -N -L 7007:127.0.0.1:7007 -L 8081:127.0.0.1:8081 -L 3001:127.0.0.1:3001 -L 8082:127.0.0.1:8082 user@server
```

Then open the corresponding localhost URLs on that workstation. Add forwards
for the other ports when needed. Argo CD currently uses its self-signed certificate.

Inspect the Argo CD initial admin secret metadata without printing its value:

```sh
docker compose exec k3s kubectl -n argocd get secret argocd-initial-admin-secret
```

Store the decoded password in an ignored, mode `600` file or an external secret
manager; do not put it in shell history or repository files.

Use `docker compose exec k3s kubectl ...` for cluster operations. K3s disables
Traefik and ServiceLB so this stack does not claim host ports 80 or 443. Before
creating an Argo CD Application, replace the repository placeholder in
`k3s/argocd-project.yaml` and rerun `docker compose run --rm argocd-bootstrap`.

Persistent named volumes hold database, Vault, monitoring, Grafana, and K3s
state. `docker compose down` preserves them; `docker compose down --volumes`
deletes all local platform data and should only be used for an intentional reset.

For optional source verification, `scripts/validate-local.sh` validates Compose,
YAML, shell, and Backstage TypeScript. That source check requires host Node.js,
Yarn, and installed dependencies from the foundation setup. Container startup
does not depend on running it.

See [VALIDATION.md](VALIDATION.md) for the verified image, service checks, and
portal browser test on the running Compose stack.

## Public portal

The portal is available at **https://161.97.177.77** through the Caddy HTTPS
proxy. Keycloak login is required. See [proxy deployment](proxy/README.md).
The localhost service table above remains valid for private operator access.

Public Keycloak Admin, Vault, Grafana, Argo CD, Prometheus and Alertmanager URLs
and login inputs are listed in [public tool endpoints](proxy/README.md#public-tool-endpoints).

## Self-service automation

Full guide (Vietnamese): [SELF_SERVICE_AUTOMATION.md](SELF_SERVICE_AUTOMATION.md).

One-time setup (root on the platform host), then no per-user or per-app
operator command is needed:

| Flow | Setup | What happens afterwards |
| --- | --- | --- |
| New developer | `python3 scripts/configure-user-onboarding.py`, recreate Backstage | Admin creates the Keycloak user (email verified); default group `backstage-users` is mirrored into a catalog User within ~1 min |
| Monolithic host port | `MONO_IMAGE_ACCOUNT=<account> deploy/monolithic/install-host.sh`, recreate Backstage | Template step `allocate-host` reserves the next free loopback port before anything is published |
| Microservice K3s bootstrap + creator Argo access | `k3s/install-auto-bootstrap.sh` | Timer `idp-auto-bootstrap` bootstraps apps created after install once every image is built, then grants the creator read-only Argo CD access |
| Remove an app | — | `scripts/remove-app.sh <app>` (plan) / `--yes`; admin then uses **Unregister entity** |

Live acceptance: `LIVE_FLOW_TEST=1 yarn test:e2e ... live-onboarding-flow`
creates real repositories; clean up with `scripts/remove-app.sh`.
