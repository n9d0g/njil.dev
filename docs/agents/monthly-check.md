# Monthly check: njil.dev

The repo-specific part of the monthly check. Read it alongside the shared checklist. Dependency PRs from Renovate target `dev` (staging, dev.njil.dev); `main` (njil.dev) only gets them through the usual dev → main promotion PR, merged with a merge commit.

## Extra checks

- **Sentry errors since last month.** Unresolved issues in `n9d0g/njil-dev`, production and dev, last 30 days: https://n9d0g.sentry.io/issues/?query=is%3Aunresolved&statsPeriod=30d. Open an issue (`needs-triage`) for anything new or recurring; don't fix it in the run.
- **vite-plus pins move as one.** `pnpm-workspace.yaml` pins `vite-plus` and the `vite` alias (`npm:@voidzero-dev/vite-plus-core@…`) in its `catalog`, and the workflows use `voidzero-dev/setup-vp`. Renovate groups them; check the PR bumps both catalog entries to the same version.
- **Stale `minimumReleaseAgeExclude`.** `pnpm-workspace.yaml` exempts specific `vite-plus@x.y.z` builds from pnpm's release-age wait. Once the catalog moves past them, or they're older than the wait, the entries are dead.
- **Sanity Studio (`cms/`).** After a Sanity bump lands, regenerate the types and check nothing changed unexpectedly: `vp run typegen` then `git diff --stat src/types/sanity.types.ts cms/schema.json`. The Studio only deploys on a push to `main` touching `cms/**`: check the last "Deploy Sanity Studio" run with `gh run list --workflow deploy-cms.yml -L 3`.
- **Dead code.** `pnpm dlx knip` reads `knip.json` and lists nothing when all is well.
- **Security overrides.** The version overrides in `pnpm-workspace.yaml` are dead once `pnpm audit` stays the same without them.
- **`GITHUB_TOKEN`.** The homepage drops the contribution graph when it expires: `curl -s https://njil.dev | grep -c "contributions on"` prints 0.
- **Astro and adapter majors.** `astro` and `@astrojs/*` (cloudflare, react) must share a major. Read the upgrade guide before merging an Astro major; check `vp run build` and the dev.njil.dev deploy after it lands.
- **Sentry SDK pair.** `@sentry/astro` and `@sentry/cloudflare` stay on the same version.
- **Deploys.** `gh run list --workflow deploy.yml -L 10`: every dev and main deploy since last month succeeded, and each release tag has a matching `package.json` version on `main`.

## Fixes the run may make itself

- Regenerated Sanity types (`vp run typegen`) after a Sanity bump, as a `chore` PR to `dev`.
- Removing dead `minimumReleaseAgeExclude` entries in `pnpm-workspace.yaml`.
- Re-running a failed deploy that failed for a transient reason (`gh run rerun <id> --failed`).
- Formatting or lint fixes a dependency bump forces (`vp check --fix`), pushed to the Renovate PR's branch.

## Leave alone

- The dev → main promotion PR: Nathan merges it (with a merge commit), and it's what releases.
- Worker secrets (`wrangler secret put`), GitHub Actions secrets and variables, and the 1Password Environment: report expiry, don't rotate.
- `wrangler.jsonc` routes, Worker names and Sentry DSN.
- The Sanity dataset and schema content (`cms/schemaTypes`) beyond what a dependency bump requires.
