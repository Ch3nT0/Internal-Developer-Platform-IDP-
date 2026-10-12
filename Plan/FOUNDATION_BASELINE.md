# Foundation baseline validation

Validation date: 2026-10-12. Workspace: `END/Platform/backstage`.

## Package manager migration (F01)

- Node: `v22.23.3`; Corepack: `0.36.0`; selected package manager: Yarn Classic `1.22.22`.
- Original `package.json`, Berry `yarn.lock`, `.yarnrc.yml`, and `.yarn/` were backed up before changes to `/root/DoAn/.foundation-backups/backstage-pre-classic-20261012/`. This backup is local and outside Git. To restore, copy these files/directories back, remove the Classic lockfile first, and reinstall dependencies; the previous `node_modules` was removed for a real fresh install and is not backed up.
- Active Berry configuration and committed Yarn 4 release were removed. Root `packageManager` is `yarn@1.22.22`.
- Published npm metadata for `@yarnpkg/core@4.9.2` declares `got` as `patch:got@npm%3A11.8.2#~/.yarn/patches/got-npm-11.8.2-c1eb105458.patch`. The patch file is unavailable to consumers and Classic cannot resolve the patch protocol.
- The Classic selective resolution `**/@yarnpkg/core/got: 11.8.6` selects the supported CommonJS Got 11 patch release only under that dependency, including nested consumers. It leaves other Got majors unchanged. The original selector without `**/` did not cover nested paths and failed a fresh install; pinning older Core 4.9.1 would violate consumers requiring `^4.9.2`, so it was not retained.
- Metadata commands: `npm view @yarnpkg/core@4.9.2 dependencies.got`, `npm view @yarnpkg/core@4.9.1 dependencies.got`, `npm view got@11.8.6 version engines --json`.

- Fresh install was performed after deleting the previous `node_modules` and Berry lockfile: `yarn install --network-timeout 300000` completed successfully in 558.30 seconds. The generated lockfile has the Classic v1 header. No missing-patch error occurred with the retained resolution.
- Installed `@yarnpkg/core` remains `4.9.2`; resolving Got from Core loads `got@11.8.6`. The lockfile preserves the upstream patch-shaped selector as metadata and maps it to the valid Got 11.8.6 npm tarball; it does not require that missing patch file.
- Independent follow-up by the main agent: `yarn install --frozen-lockfile` passed in 1.69 seconds with unchanged lockfile SHA-256; `@yarnpkg/lockfile` parsed it successfully.

## Application validation (F02)

| Check                                                     | Result                                       | Local evidence                                                              |
| --------------------------------------------------------- | -------------------------------------------- | --------------------------------------------------------------------------- |
| `yarn --version`                                          | `1.22.22`                                    | direct CLI output                                                           |
| Fresh `yarn install --network-timeout 300000`             | PASS, 558.30 s                               | `/tmp/doan-foundation-install.log`                                          |
| `yarn install --frozen-lockfile`                          | PASS, 1.69 s; lockfile unchanged             | `/tmp/doan-foundation-root-install.log`                                     |
| `yarn tsc`                                                | PASS, 11.17 s                                | `/tmp/doan-foundation-tsc.log`                                              |
| `yarn build:all`                                          | PASS, 29.55 s; frontend and backend built    | `/tmp/doan-foundation-build.log`                                            |
| `yarn workspace app test --watch=false --runInBand`       | PASS, 1 suite / 1 test                       | `/tmp/doan-foundation-test.log`                                             |
| `yarn lint:all`                                           | PASS, 4.51 s (main agent)                    | `/tmp/doan-foundation-root-lint.log`                                        |
| Frontend `http://localhost:3000/`                         | Opens in Chromium                            | screenshots below                                                           |
| Backend `/.backstage/health/v1/readiness` and `/.backstage/health/v1/liveness` | HTTP 200; JSON `{ "status": "ok" }` for both | `/tmp/doan-foundation-readiness.json`, `/tmp/doan-foundation-liveness.json` |
| Browser E2E command below                                 | PASS, 1 test; 19.8 s                         | `/tmp/doan-foundation-e2e.log`                                              |

Start locally without publishing credentials:

```sh
env -u GITHUB_TOKEN yarn start
```

An unset token allows local browsing and example catalog/template loading. An explicitly empty `GITHUB_TOKEN` causes backend configuration validation errors; the failed attempt was corrected by unsetting the variable. No placeholder or real token was supplied during the passing checks.

Browser prerequisites and the passing command:

```sh
yarn playwright install chromium
yarn playwright install-deps chromium
CI=true PLAYWRIGHT_URL=http://localhost:3000 yarn playwright test packages/app/e2e-tests/app.test.ts --project=app --reporter=list --retries=0
```

The generated project is named `app`. The checked-in Playwright configuration now uses the supported `generateProjects({ channel: 'chromium' })` option rather than requiring system-installed Google Chrome. The Linux browser dependency installer resolved missing `libatk-1.0.so.0` and completed successfully.

The browser test signs in as guest, verifies the catalog contains `example-website`, opens its entity detail and Overview, visits `/create`, finds `Example Node.js Template`, chooses it, enters `baseline-demo`, and advances to the Repository Location form. It stops before publishing or creating a scaffolder task. `packages/app/src/App.tsx` continues to use the New Frontend System via `createApp` from `@backstage/frontend-defaults`; `app.packages: all` discovers the Scaffolder plugin from the app package dependencies. The passing browser flow verifies that discovery in practice, so no extra plugin registration was needed.

Local screenshots (outside Git):

- `/tmp/doan-foundation-catalog.png`
- `/tmp/doan-foundation-entity.png`
- `/tmp/doan-foundation-scaffolder.png`
- `/tmp/doan-foundation-template-form.png`
- `/tmp/doan-foundation-repository-form.png`

## Changed baseline files and limits

- `Platform/backstage/package.json`: Yarn 1.22.22 and scoped Classic Got resolution.
- Removed `Platform/backstage/.yarnrc.yml` and `.yarn/releases/yarn-4.13.0.cjs`.
- Regenerated `Platform/backstage/yarn.lock` as Classic v1.
- `Platform/backstage/playwright.config.ts`: use Playwright Chromium.
- `Platform/backstage/packages/app/e2e-tests/app.test.ts`: exercise catalog data/detail and Scaffolder template wizard.
- `Plan/FOUNDATION_BASELINE.md`: this evidence record.

F01 and F02 acceptance criteria pass. Existing user planning changes and the other teammate's setup documentation were preserved. No commits, remote publication, repository creation, or deployment were performed.

Warnings remain in upstream dependencies (deprecations, peer constraints, and dependency manifests advertising workspaces while non-private); root remains `private: true`, and these did not prevent install or checks. Backend warns that Kubernetes configuration is missing and that no events backend is registered; local catalog/scaffolder behavior still passes. The entity detail screenshot at 1280px shows some legacy entity content partially under the custom sidebar; this existing layout limitation does not block the tested routes/forms and remains for a later UI adjustment. Guest authentication, allow-all permission policy and in-memory SQLite are development defaults. Publishing, production identity/security/persistence, TechDocs generation, Kubernetes connectivity and deployment blueprints are outside this baseline verification. The sample Repository Location form still exposes an owner input; the later A04 task must enforce central ownership before publication use.

Logs, screenshots and the pre-migration backup are local evidence, not committed artifacts. The primary agent stopped the temporary development server after its independent verification; restart with the documented local command.

Independent primary-agent rerun of `CI=true PLAYWRIGHT_URL=http://localhost:3000 yarn test:e2e --project=app --reporter=list --retries=0` passed: 1 test (14.0 s), with log `/tmp/doan-foundation-root-e2e.log`. Scoped formatting checks and local setup/env/link checks also passed.
