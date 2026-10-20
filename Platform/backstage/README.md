# Backstage local development

This portal uses the New Frontend System and Yarn Classic 1.22.x. The foundation
starts the portal locally; publishing and deployment blueprints are later tasks.
See [local setup and deployment inputs](../../Plan/LOCAL_SETUP.md) for the complete
prerequisite inventory and the chosen sample stack.

Use Node.js 22 (24 is also allowed by `package.json`) and Yarn Classic 1.22.22.
On a fresh machine with Corepack available, enable its Yarn shim and prepare the
pinned version:

```sh
corepack enable
corepack prepare yarn@1.22.22 --activate
```

If Corepack is unavailable, install Yarn Classic using npm instead:

```sh
npm install --global yarn@1.22.22
```

Use a Node installation whose executable directory is writable by your account.
From this directory, verify `yarn --version` reports exactly `1.22.22` before installing:

```sh
node --version
yarn --version
cp .env.example .env
```

`.env.example` contains placeholders only. Set `GITHUB_TOKEN` in the private `.env`
to the backend's central GitHub integration token before exercising GitHub actions.
Set `AUTH_OIDC_CLIENT_ID`, `AUTH_OIDC_CLIENT_SECRET`, and a stable `AUTH_SESSION_SECRET` for Keycloak login. Planned deployment entries remain an inventory.
Backstage does not automatically load `.env`; export the trusted local file explicitly:

```sh
set -a
. ./.env
set +a
yarn install --frozen-lockfile
yarn start
```

Open <http://localhost:3000> and choose **Keycloak** to sign in. The backend
uses <http://localhost:7007>. Catalog is the root route `/`; templates are at `/create`.
For local browsing without GitHub credentials, run this instead of `yarn start`:

```sh
env -u GITHUB_TOKEN yarn start
```

GitHub credentials are optional for viewing the portal; Keycloak credentials are required. Do not set
`GITHUB_TOKEN` to an empty string: configuration validation rejects it. A placeholder
token does not authorize GitHub operations. A real backend-managed central integration
token is needed when implementing and verifying GitHub access/publishing later.

In a second terminal, from this directory:

```sh
yarn tsc
yarn build:all
```

For browser verification, install the Playwright Chromium browser once:

```sh
yarn playwright install chromium
```

On Linux, install missing browser system libraries if required (this may need
administrator privileges):

```sh
yarn playwright install-deps chromium
```

The E2E project signs in through Keycloak using private credentials from
`Platform/.env` and its private negative-test fixture. Prefer running it against
the Compose stack as described in [Keycloak login](../KEYCLOAK_LOGIN.md).
For local frontend/backend development, export the auth variables before running:

```sh
env -u GITHUB_TOKEN yarn test:e2e --project=app
```

When the frontend and backend are already running, skip server startup explicitly:

```sh
CI=true PLAYWRIGHT_URL=http://localhost:3000 yarn test:e2e --project=app
```

Local SQLite is in memory, so backend state is lost on restart. Docker Engine is
needed for the configured Docker-based TechDocs generator and later container builds;
it is not a prerequisite for simply viewing the portal. Production PostgreSQL inputs
are in `.env.example`, but `yarn start` uses the local configuration by default.

Guest sign-in is disabled. The focused permission policy rejects anonymous and
legacy guest task creation. The example template owner input still needs the central
ownership boundary in A04; full production permissions and persistence validation
remain part of O02. See [Keycloak login](../KEYCLOAK_LOGIN.md) for identity enrollment.
Do not exercise the example publish action against a real account until those boundaries
are implemented. Frontend changes belong in declarative features/modules in
`packages/app/src/App.tsx`.

`.env` and `*.local.yaml` are ignored by Git. Never paste actual credentials into the
example file, generated application source, frontend configuration, or task output.

# Viewing GitHub Actions

Open a microservice Component in the Backstage Catalog and select **CI/CD**.
The tab lists the latest 20 workflow runs from that app's linked repository;
select a run to see its jobs and steps. Use **Next/Previous** for older runs or
open a run/job link in GitHub for full logs. The Component's **Build workflow**
link also opens the GitHub Actions page directly.

Backstage uses its server-side GitHub integration token to read Actions and
resolves the repository from the immutable app repository ID in the protected
project registry. Only the project creator and portal admins can fetch that
project's runs/jobs; the token is never sent to the browser. The token needs
GitHub Actions read permission on the app repository. Projects created before
the repository ID was recorded need that registry link repaired before this
tab can show runs. This view does not rerun workflows or display raw job logs.

## Viewing Grafana for a microservice

Open the app Component in the Catalog and select **Grafana**. The tab checks
project access through the portal registry and embeds the provisioned
**Microservices / K3s** dashboard with the app's namespace selected. Grafana
sign-in is separate from Backstage. If the browser blocks embedded sign-in,
use **Open Grafana dashboard** to open it in a new tab.
The selector in Grafana itself is not project-scoped, so project-level Grafana
access controls remain a separate RBAC task.
