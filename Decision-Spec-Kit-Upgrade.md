<!--meta
type: decision
status: current
updated: 2026-09-27
verified: 2026-09-26
sources:
  - AGENTS.md
  - .gitattributes
  - docs/iterating-with-speckit-guidance.md@3de6dca
  - https://github.com/quattro004/Agent004/pull/23
related: [Decision-Wiki-As-Knowledge-Base, Wiki-Conventions, Source-LLM-Wiki-Plan, Concept-Supply-Chain-Discipline, Guide-Validation-Gate, Guide-Spec-Kit-Iteration, Gotchas]
-->

# Decision: Spec Kit Upgrade

## Context

`docs/llm-wiki-plan.md` deferred this upgrade as decision **D2**, to avoid
changing Spec Kit's generated files while the wiki workflow was still being
adopted. [[Decision-Wiki-As-Knowledge-Base]] landed in
[PR #22](https://github.com/quattro004/Agent004/pull/22); this is the follow-up
that deferral reserved.

Per the hybrid rule in [[Wiki-Conventions]] this is tooling work, so it is
tracked on this page and in a pull request rather than as a new `specs/NNN-*`
feature.

## Decision

Upgrade to `v1.0.12` using the manifest-aware path, and remove the abandoned
`iterate` extension.

```sh
uv tool install specify-cli --force \
  --from git+https://github.com/github/spec-kit.git@v1.0.12
specify integration status
specify integration upgrade copilot --force
specify extension update
```

`specify self upgrade` does not exist on the old baseline — it was added in
`v0.7.5` — so the CLI itself had to be reinstalled by hand.

### Corrections to the deferred record

This page previously carried four values taken from the source plan. Testing
the upgrade disproved all four. The disagreement is recorded in [[Log]].

| Claim on the deferred page | What is actually true |
| --- | --- |
| Installed version `0.7.4.dev0` | The baseline was **0.7.3**. The build came from commit `c118c1c`, *"release 0.7.3, begin 0.7.4.dev0"*, dated 2026-04-17 — the dev line *after* 0.7.3 shipped. Roughly five months and twenty-plus releases behind. |
| Upgrade command is `specify init --here --force` | No longer the documented path. Upstream treats `init --force` as an escape hatch; `specify integration upgrade` is the supported route. |
| The catalog/extension format changed | It did not. `extensions.yml` and `.registry` were updated in place. |
| 16 `.github/prompts/*` files would be regenerated | The core prompt files are three-line pointers to `.github/agents/*.agent.md` and were unchanged. The agent files carry the content. |

### Two tiers of file protection

Only one tier is safe, and the difference is what decided the `iterate` removal.

| Tier | Covers | Protection |
| --- | --- | --- |
| Integration-managed | `.github/prompts/`, `.github/agents/`, `.specify/scripts/`, `.specify/templates/`, `.vscode/settings.json` | A per-file SHA-256 in `.specify/integrations/*.manifest.json`. An upgrade **aborts cleanly** rather than overwriting a modified file. |
| Extension-provided | `.specify/extensions/*/` | Only a whole-manifest hash in `.specify/extensions/.registry`. `specify extension update` has no per-file comparison and no `--force`; it removes the directory and reinstalls. |

Local edits in the second tier disappear silently on any version bump.

### Why `iterate` was removed

`imviancagrace/spec-kit-iterate` is third-party, has two commits in total, was
last pushed 2026-03-17, and this project's PowerShell-support issue against it
has been unanswered since 2026-04-22. The extension had been patched locally for
PowerShell — in the unprotected tier, so that patch was one upgrade away from
vanishing without a diff.

The new `/speckit.converge` command assesses drift between the codebase and its
spec, plan and tasks, which is the capability this project actually wanted from
`iterate`. See [[Source-Tasks-001]] for the drift this repo already carries, and
[[Guide-Spec-Kit-Iteration]] for its append-only contract and when to reach for
it.

### Foreign files are safe

Spec Kit's uninstall iterates manifest keys, never directory globs, so
hand-written files that merely share a directory with generated ones are not
touched. Verified in a throwaway clone before running the real upgrade:
`.github/prompts/tdd.prompt.md` and `.github/skills/tdd/` both survived, and the
upgrade deleted nothing it did not own.

### Layout was preserved

Copilot's default layout flipped to skills at `v0.16.0`, but this repo stays on
commands/prompts: the integration falls back to on-disk detection when the
manifest records no skills paths. No flag was needed.

## Consequences

`specify integration status` reports `OK` with zero modified files, and keeps
doing so across commit and checkout — which required the `.gitattributes` fix
listed in [[Gotchas]].

Two items are left open rather than hidden:

- The bundled `git` extension is **orphaned**. `specify extension update` skips
  it with *"Not found in catalog"*, because `.specify/extension-catalogs.yml`
  lists only the community catalog while `git` became a bundled extension at
  `v0.10.0`. It is frozen at `v1.0.0`. Tracked in
  [issue #24](https://github.com/quattro004/Agent004/issues/24).
- `.specify/extensions.yml` still wires two hooks to `taskstoissues`, which
  upstream has slated for deprecation. Tracked in
  [issue #25](https://github.com/quattro004/Agent004/issues/25).

Removed CLI flags — `--ai`, `--ai-commands-dir`, `--no-git` — no longer exist.
New surfaces worth knowing: `/speckit.converge`, presets, the workflow
subsystem, and `specify version --features --json`.

## Alternatives considered

| Alternative | Rejected because |
| --- | --- |
| `specify init --here --force` | Overwrites managed files with no comparison step. Upstream calls it an escape hatch, and it would have silently reverted the `.vscode/settings.json` customisation. |
| Keep `iterate` and re-patch after each upgrade | The patch lives in the unprotected tier, so its loss is silent. Re-patching depends on someone noticing. |
| Fork `iterate` | Real maintenance cost for a capability `/speckit.converge` now covers. |
| Stay on `0.7.3` | Leaves feature work on tooling five months stale, against [[Concept-Supply-Chain-Discipline]]. |

## Status/verification

Upgraded and merged 2026-09-26 in
[PR #23](https://github.com/quattro004/Agent004/pull/23). Verified by
`pnpm run validate` (green — 45 test files, 424 tests) and by
`specify integration status` (`OK`, 0 modified, re-checked after commit and
checkout). See [[Guide-Validation-Gate]].

See also: [[Gotchas]], [[Wiki-Conventions]], [[Guide-Spec-Kit-Iteration]], [[Log]].
