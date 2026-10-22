# O01-MONO — Portal visibility

**Date:** 2026-10-22. **Status:** Doing; repository and CI visibility verified, Docker status pending a live release.

The live component `/catalog/default/component/mono-live-1021a` displays owner `backstage-users`, system `examples`, the central application repository link and its Actions link. The CI/CD tab at `/catalog/default/component/mono-live-1021a/github-actions` now shows `Ch3nT0/mono-live-1021a`, both failed initial runs, source SHA prefixes, and each run's jobs/steps. The failed build and skipped deploy are displayed as failures/skips, not as a healthy release. The tab initially returned HTTP 400 because the Monolithic scaffold did not link the immutable GitHub repository ID into the project registry. The provision action now links the verified ID for new apps; the already-created test project was backfilled after matching its task ID and GitHub repo ID. The backend was rebuilt and the live tab was checked again through Keycloak.

The generic Operations/Grafana tabs currently target Kubernetes telemetry. They are not Monolithic Docker deployment status. O01 remains open until the Monolithic Docker host has a healthy release and the portal exposes a truthful deployment/version/health view, with empty, error and unauthorized states tested. No credential value was placed in the displayed links.
