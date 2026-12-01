# njil.dev

Personal site for me, my work, and random stuff :)

An Astro site on Cloudflare Workers, with its content in a Sanity Studio (`cms/`) and errors in Sentry. Vite+ is the toolchain.

- Domain language is in [GLOSSARY.md](GLOSSARY.md), and decisions are in [docs/adr/](docs/adr/).
- The repo follows [n9d0g/baseline](https://github.com/n9d0g/baseline): the same scripts, CI, releases and docs as the other code repos.

## Setup

Requires [Vite+](https://viteplus.dev) (`vp`). It installs the Node version in `.node-version` and the pnpm version pinned in `package.json`.

```sh
vp install
vp run dev   # the site, with the variables below
vp run cms   # the Sanity Studio, from cms/
```

## Everyday commands

| Command             | What it does                                                       |
| ------------------- | ------------------------------------------------------------------ |
| `vp run dev`        | Starts the Astro dev server.                                       |
| `vp run check`      | Runs formatting, lint and type checks. Changes nothing.            |
| `vp run format`     | Fixes formatting.                                                  |
| `vp run test`       | Runs the unit tests once. `vp test` watches.                       |
| `vp run build`      | Makes a production build of the site.                              |
| `vp run cms`        | Starts the Sanity Studio locally.                                  |
| `vp run typegen`    | Regenerates the Sanity schema and types after a schema change.     |
| `vp run cms:deploy` | Deploys the Studio to njil.sanity.studio (CI does this on `main`). |

A pre-commit hook runs `vp check --fix` on the staged files.

## CI, deploys and releases

- **Pull requests** to `dev` and `main` run the `check` and `test` scripts through the shared workflow in n9d0g/baseline (`.github/workflows/ci.yml`). `dev`'s branch protection requires it (`check / check`).
- **Branches:** `dev` deploys to [dev.njil.dev](https://dev.njil.dev) (Worker `njil-qa`) and `main` to [njil.dev](https://njil.dev) (Worker `njil-prod`). Every change, Renovate's too, lands on `dev` and reaches `main` only through a dev → main promotion PR. No paired PRs to both branches.
- **Every push to `dev` or `main`** deploys (`.github/workflows/deploy.yml`):
  1. check and test, skipped when a passing PR CI run already tested exactly this code
  2. work out the version (`main` only, below)
  3. build
  4. `wrangler deploy`
  5. release the version (`main` only)
  6. a Discord notification naming the step that failed, if any

  Deploys of a branch run one at a time and are never cancelled.

- **Releases** happen in the `main` deploy (ADR-0004), through n9d0g/baseline's `version` and `release` actions:
  - **The version** is the last `v*` tag, bumped as the merged PR's title asks: `feat` → minor; `fix`, `perf`, `refactor`, `build` → patch; `!` → major. Other types (`chore`, `ci`, `docs`, `style`, `test`) deploy without a new version.
  - **The build** uses it, so the footer shows it.
  - **Once the deploy succeeds**, it creates the GitHub Release `vX.Y.Z` on the deployed commit, then pushes `chore: release X.Y.Z` to `main` to bump `package.json`. The GitHub Releases page is the changelog.
- **The Sanity Studio** deploys from `.github/workflows/deploy-cms.yml` on a push to `main` that touches `cms/**`, or by hand (`gh workflow run deploy-cms.yml`), and posts to Discord too.
- **Merging:** pull requests into `dev` are squash-merged, so **PR titles must be conventional commits with a gitmoji shortcode** (`feat: :sparkles: …`, `fix: :bug: …`). The title becomes the commit the deploy reads for the version.
- **Promotions** (dev → main) merge with a merge commit (`gh pr merge --merge`), never a squash: a squash never moves the branches' merge-base, so `dev` and `main` drift apart and later changes conflict. The `main` deploy reads every commit the promotion brings, and the biggest bump wins.

## Environment variables

Local secrets live in the 1Password Environment **njil.dev**, not in a committed or plaintext file.

1. In the 1Password desktop app, open **Developer → Environments → njil.dev**.
2. Under **Destinations**, add a **Local .env file** pointing at this repo's `.env`.
3. Run `pnpm dev` with 1Password unlocked. The `.env` is a named pipe that 1Password serves on read, so values are only available while the app is unlocked.

Don't create a `.dev.vars` file: if one exists, Wrangler and the Cloudflare adapter read it instead of `.env`.

[`.env.example`](.env.example) lists every variable name and notes where the CI and production copies live (GitHub Actions variables and secrets, and `wrangler secret put`).
