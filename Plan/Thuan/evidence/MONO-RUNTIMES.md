# Monolithic runtime selection — 2026-10-22

The `monolithic-docker` wizard now offers Node.js 22, Python 3.12 and Java 21.
`portal:monolithic:render-app` validates the selected runtime and the reserved
project/task, renders common catalog/CI/deploy files, and copies only the chosen
runtime into the single app repository root. The GitHub owner still comes from
backend configuration. The generated workflow runs `docker build --target test`
on pull requests and gates image push/deploy to `main`.

Verification:

- Rendered all three choices with Backstage's actual `fetch:template` renderer;
  each output had one `app` root and the expected language files only.
- Focused backend tests: 13/13 passed; TypeScript compilation passed.
- Docker test-stage builds: Node.js, Python and Java passed.
- Final Docker images: all three started non-root and returned HTTP 200 at
  `/health` and `{"version":"runtime-test-sha"}` at `/version`.
- Rebuilt and restarted Backstage; readiness returned HTTP 200. Startup log
  lists `portal:monolithic:render-app` among enabled Scaffolder actions.
- The live Catalog `template:default/monolithic-docker` entity now contains
  `runtime.enum = ["nodejs", "python", "java"]` in `catalog.final_entities`.
- A controlled failure while rendering Python left no partial `app`; retry in
  the same workspace produced one complete root. The corrected backend was
  rebuilt and returned HTTP 200 readiness.

The existing Node.js repository `Ch3nT0/mono-live-1021a` is unchanged and
still waits for PR #1 review before its first successful image/deploy.
Python subsequently completed a live scaffold, GitHub Actions image publish
and first SSH deploy in `Ch3nT0/mono-python-1022a`; see [M04](M04.md).
Java still has local render/container evidence only.
