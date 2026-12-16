<!--meta
type: concept
status: current
updated: 2026-12-16
verified: 2026-11-01
sources:
  - .specify/memory/constitution.md
  - pnpm-workspace.yaml
  - .github/workflows/ci.yml
  - packages/infra/test/workflow-pins.test.ts
  - .github/dependabot.yml
  - AGENTS.md
related: [Gotchas, Guide-Validation-Gate, Decision-Dependency-Refresh]
-->

# Supply Chain Discipline

Constitution principle P6 treats dependency hygiene as our substitute for a
security team:

- Pin exact SDK versions; never use `^` or `~` on pre-1.0 dependencies.
- Commit and never delete `pnpm-lock.yaml`.
- Keep `pnpm audit` clean before merging dependency changes.
- Review new dependencies (maintainer, publish date, downloads) before adding.
- Pin every GitHub Action `uses:` to a full 40-character commit SHA (enforced by
  `packages/infra/test/workflow-pins.test.ts`).

Operational commands and rules live in `AGENTS.md` § *Dependencies and
advisories*. The durable project lessons behind those rules:

## pnpm 11 overrides and lockfile behavior

- **Overrides live only in `pnpm-workspace.yaml`.** Top-level `overrides` or
  `pnpm.overrides` in `package.json` are silently ignored by pnpm 11.
- **Advisory overrides are one-time nudges.** pnpm will not re-resolve a
  transitive dependency the lockfile already satisfies (`pnpm update <pkg> -r`
  no-ops on transitives). Nudge with a selector override (or convergence
  override `"pkg@": <exact>` for single-major lines), then remove the override
  once the lockfile carries the patch and verify `pnpm audit` stays clean. Keep
  a parent-scoped override only while a parent still requires an unpatched line
  (e.g. PR #69's `'@istanbuljs/load-nyc-config>js-yaml': 4.3.2` to drop
  unpatched `sprintf-js`).
- **Stale optional peers:** a lockfile can retain an optional peer that a fresh
  install never adds (e.g. `@tobilu/qmd` → `braces`). Probe in an empty dir,
  prune unreachable entries, and prove with `pnpm install --frozen-lockfile` in
  a clean `git worktree`.
- **`minimumReleaseAge` checks before resolution:** restore the committed
  lockfile (`git checkout -- pnpm-lock.yaml`) rather than hand-patching versions.

## Audits vs. Dependabot alerts

- **Live database:** a red `pnpm audit` on an unchanged commit is news, not a
  regression — check the patched version's npm publish date.
- **Two independent checks:** GitHub indexes our pnpm 11 `pnpm-lock.yaml` (verify
  via `/dependency-graph/sbom`; GraphQL `dependencyGraphManifests` still
  misreports `0`). Alerts report every severity, while CI `Audit` runs
  `pnpm audit --audit-level=moderate` and exits 0 on `low`. Read both.
- **Verify reach and settings:** Dependabot version PRs (`dependabot.yml`) do
  not prove security updates (a repo setting) are on. Establish reach with
  `pnpm why <pkg> -r` rather than trusting an alert's `scope` label (e.g. alert
  #1 `deepmerge` is `low`, dev-only via `jest`, unpatchable — accepted).

## External facts and pre-1.0 packages

- Verify package names, versions, and service limits before relying on old specs
  ([[Decision-Dependency-Refresh]]).
- A version pin does not freeze capability if a pre-1.0 package adds default-on
  features in patch releases — review bumps for capability changes, not just
  changelogs.

See also: [[Gotchas]], [[Guide-Validation-Gate]],
`.specify/memory/constitution.md`.
