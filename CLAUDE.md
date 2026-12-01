## Conventions

- PR titles are conventional commits with a gitmoji shortcode (`feat: :sparkles: …`, `fix: :bug: …`, `chore: :wrench: …`). PRs into `dev` are squash-merged, so the title becomes the commit the `main` deploy reads to choose the next version (ADR-0004).
- Every change lands on `dev` (dev.njil.dev) and reaches `main` (njil.dev) only through a dev → main promotion PR, merged with a merge commit (`gh pr merge --merge`), never squashed. No paired PRs to both branches. Merging to either deploys it. See the README's "CI, deploys and releases" section.
- `pnpm-workspace.yaml` pins `vite-plus` and the `vite` alias together in its catalog; move them as one.
- Secrets come from the 1Password Environment mounted as `.env`. Never create `.dev.vars` or commit a value (see the README's "Environment variables").

## Agent skills

### Issue tracker

Issues are tracked in GitHub Issues on `n9d0g/njil.dev` via the `gh` CLI. See `docs/agents/issue-tracker.md`.

### Triage labels

Default vocabulary: `needs-triage`, `needs-info`, `ready-for-agent`, `ready-for-human`, `wontfix`. See `docs/agents/triage-labels.md`.

### Domain docs

Single-context: one `GLOSSARY.md` and `docs/adr/` at the repo root. See `docs/agents/domain.md`.

### Testing

Before adding or changing a test, read `docs/agents/testing.md` (test modules through their interface, with in-memory adapters).

### Monthly check

The repo's own items for the monthly check are in `docs/agents/monthly-check.md`. The repo follows [n9d0g/baseline](https://github.com/n9d0g/baseline)'s `baseline.md`.
