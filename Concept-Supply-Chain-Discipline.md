<!--meta
type: concept
status: current
updated: 2026-09-26
verified: 2026-09-26
sources:
  - .specify/memory/constitution.md
  - pnpm-workspace.yaml
  - .github/workflows/ci.yml
  - packages/infra/test/workflow-pins.test.ts
  - .github/dependabot.yml
  - specs/001-max-height-ai-character/research.md
  - AGENTS.md
related: [Source-Constitution, Gotchas, Guide-Validation-Gate]
-->

# Supply Chain Discipline

Supply-chain discipline is constitution principle P6. The project has no
security team, so dependency hygiene is the substitute.

The constitutional hard rules are:

- Pin exact SDK versions.
- Do not use `^` or `~` on pre-1.0 dependencies.
- Commit `pnpm-lock.yaml`.
- Never delete `pnpm-lock.yaml`.
- `pnpm audit` must be clean before merging dependency changes.
- New dependencies must be reviewed before adding, including maintainer,
  publish date, and downloads.

The repo has several known traps that belong to this principle.

## pnpm overrides live in one place

pnpm 11 reads dependency overrides only from `overrides:` in
`pnpm-workspace.yaml`. A top-level `overrides` key in `package.json` is
npm-only, and `pnpm.overrides` in `package.json` is silently ignored by pnpm 11.

If an override is needed, put it in `pnpm-workspace.yaml` and explain why. The
current workspace file documents transitive overrides for packages such as
`zod`, `fast-uri`, `qs`, `hono`, and `js-yaml`.

## minimumReleaseAge fails before resolution

The repo records that pnpm 11.24 verifies `minimumReleaseAge` against the
lockfile before resolution. When that trips, do not hand-edit the lockfile to
force a version through. Restore the committed lockfile with:

```sh
git checkout -- pnpm-lock.yaml
```

Then reinstall under the pinned pnpm version. The point is to re-resolve from a
known committed state, not patch around the policy.

## GitHub Actions are pinned by immutable SHAs

`.github/workflows/ci.yml` pins every `uses:` action to a full 40-character
commit SHA and keeps the human-readable version as a trailing comment such as
`# v7.0.1`.

`packages/infra/test/workflow-pins.test.ts` enforces this by reading workflow
files and rejecting any `uses:` reference that is not pinned to a
40-character commit SHA. Tags are mutable; full commit SHAs are not.

## External facts go stale

Package names, versions, and service limits recorded in `specs/` were true when
written, but they are not permanent facts. Before acting on an external package,
install command, deploy mechanism, or service limit from a spec, verify current
reality and update the source artifact in the same change when it has drifted.

For day-to-day work, treat dependency changes as security-sensitive changes:
review the package, keep the lockfile committed, run the audit path, and use
[[Guide-Validation-Gate]] before calling the work done.

See also: [[Gotchas]], [[Source-Constitution]].
