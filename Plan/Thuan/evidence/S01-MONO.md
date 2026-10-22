# S01-MONO — template and live catalog discovery

**Date:** 2026-10-21. **Status:** Done for template and wizard acceptance.

The separate template lives in
`Platform/backstage/examples/templates/monolithic`. Its only publish source is
the rendered `app` root, which combines common catalog/CI/deploy files with
exactly one selected Node.js, Python or Java runtime;
there is no Microservice `services/` tree or GitOps root. The descriptor's
first step uses the existing `portal:github:repo-target` action; the wizard
has no GitHub-owner parameter. `publish:github` takes that action's repo URL
and `sourcePath: ./app`. This is the A03/A04 owner boundary in the planned
flow. The live wizard has application name, description, Catalog owner, system
and runtime fields; GitHub owner and SSH target are not developer inputs.

The focused Backstage render test parsed the v1beta3 descriptor, rendered a
sample `orders-mono` app through the installed `fetch:template` action and
passed **1/1**. The generated `catalog-info.yaml` had name `orders-mono`,
description with a colon parsed intact, owner `group:default/platform`, system
`system:default/commerce` and project slug
`central-platform/orders-mono`. The workspace had exactly one `app` root,
with `.template-root` equal to `app`; no `services` or `gitops` directory was
generated. No secret value or private environment file was used by the test.

The descriptor is registered in both source and Compose catalog configs. It
was discovered at `/create/templates/default/monolithic-docker` in the live
portal, and a Keycloak-backed `backstage-admin` completed task
`3eee42c8-07cf-4a4d-9bfd-65c0cd4b9989` using app `mono-live-1021a`, owner
`group:default/backstage-users`, and system `system:default/examples`. The
first attempt failed at render because the permission policy omitted
`fetch:template`; after adding that action and passing policy test 8/8, the
**same task ID** retried from its checkpoint and succeeded. A separate new
task was correctly rejected because the original task owned the reservation.

The generated private repository is
`https://github.com/Ch3nT0/mono-live-1021a`; its catalog descriptor has the
fixed central project slug, selected owner/system, and valid repository and
workflow links. The component appeared at
`/catalog/default/component/mono-live-1021a` with the expected owner and
system. Secret **names** were confirmed through the GitHub API; no values
were read. CI/deploy acceptance continues under M02–M04.
