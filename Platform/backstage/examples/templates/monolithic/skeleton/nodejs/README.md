# ${{ values.appName }}

${{ values.description }}

Owner: `${{ values.owner }}`. Runtime: Node.js 22. The application listens on
port 8080 by default. `PORT` can override the local port. `APP_VERSION` is
embedded by CI from the source commit when an image is built.

```sh
npm ci
npm test
npm start
curl http://127.0.0.1:8080/health
curl http://127.0.0.1:8080/version
curl http://127.0.0.1:9090/metrics
```

`GET /health` returns `{"status":"ok"}` and `GET /version` returns the
running source version. Logs are JSON lines with timestamp, event, status,
duration and a generated request ID. Query strings and headers are omitted so
credentials accidentally sent by clients do not enter application logs.
The separate port 9090 (`METRICS_PORT`) serves Prometheus request and latency
metrics with `app`, `service=app`, `environment`, `version` and status labels.
Health probes are excluded; a zero 5xx series distinguishes a healthy scrape
from missing telemetry. The Docker host publishes only the application port;
metrics collection must be configured separately and kept inside the trusted
network. The template does not install a Prometheus scrape target.
SIGTERM/SIGINT stop accepting new connections and allow up to five seconds for
active requests to finish. The container runs as the non-root `node` user.

The generated `ci.yaml` runs its Docker test stage on pull requests. Image
publishing is gated by the repository variable
`IMAGE_CI_ENABLED=true`. Once the platform provisions `DOCKERHUB_USERNAME` and
`DOCKERHUB_TOKEN`, a push to `main` or a dispatch on `main` runs tests in the
Docker build before pushing `docker.io/<account>/${{ values.appName }}:<source SHA>`.
The Actions job summary records the returned digest. Tags are immutable;
retain each deployed digest and its last known healthy predecessor until the
next deployment has been verified and its rollback window has closed.

The scaffolder provisions four fixed repository secrets (`DOCKERHUB_USERNAME`,
`DOCKERHUB_TOKEN`, `MONO_SSH_PRIVATE_KEY`, `MONO_SSH_KNOWN_HOSTS`) and three
repository variables (`MONO_SSH_HOST`, `MONO_SSH_USER`, `MONO_SSH_PORT`) from
backend-only configuration. It activates `IMAGE_CI_ENABLED` only after GitHub
confirms all seven names. The deploy job sends only service, digest, and source
SHA over pinned SSH. The server must install the **platform-owned**
`Platform/deploy/monolithic/host-helper.sh` as a forced command for a restricted
SSH key; the generated repository never supplies a host-side script or Docker
flags. The platform operator must configure the backend SSH target, key and
trusted known-hosts entry and install the host helper before exposing the
template. Verify the host key out of band.

The host's root-owned service configuration approves the image repository,
Docker network, loopback port and optional volume. The helper pulls the build
digest, keeps the previous local image ID, replaces only a managed container,
and checks `/health` plus source SHA at `/version` for at most 12 attempts.
On failure it restores and verifies the previous image. The first deployment
has no prior version to restore. Any persistent data must live under
`/app/data` on the configured named volume. See the platform helper README
for installation and recovery details.
