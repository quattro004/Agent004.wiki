<!--meta
type: decision
status: deferred
updated: 2026-09-26
verified: 2026-09-26
sources:
  - docs/llm-wiki-plan.md
related: [Decision-Wiki-As-Knowledge-Base, Wiki-Conventions, Source-LLM-Wiki-Plan, Concept-Supply-Chain-Discipline]
-->

# Decision: Spec Kit Upgrade

## Context

`docs/llm-wiki-plan.md` records that the installed Spec Kit is behind the
current release line. The same plan introduces the wiki as a new knowledge base,
so upgrading Spec Kit at the same time would combine two sources of workflow
change.

This page is intentionally `deferred`. The project should finish adopting the
wiki workflow on [[Decision-Wiki-As-Knowledge-Base]] before changing Spec Kit's
own catalog and generated files.

## Decision

Defer the Spec Kit upgrade.

Concrete source values:

| Item | Value |
| --- | --- |
| Installed Spec Kit | `0.7.4.dev0` |
| Latest recorded release | `v1.0.12` |
| `v1.0.0` landed | 2026-08-21 |
| Command tested in source plan | `specify init --here --force` |
| Effect of that command on `specs/` | Does not touch `specs/` |

The upgrade is deferred because the catalog/extension format changed. The
installed `git` and `iterate` extensions plus the 16 `.github/prompts/*` files
would be regenerated.

## Consequences

Deferring avoids two moving parts at once: the wiki adoption and the Spec Kit
upgrade. Existing specs remain readable and unchanged, while the wiki becomes
the current-state synthesis layer described by [[Wiki-Conventions]].

The deferral is not a rejection. It preserves a clean follow-up: upgrade Spec
Kit later, review regenerated extensions and prompts separately, and keep any
changes attributable to the upgrade rather than mixed into knowledge-base work.

## Alternatives considered

| Alternative | Rejected because |
| --- | --- |
| Upgrade during wiki adoption | Mixes workflow/tool regeneration with knowledge-base migration. |
| Remove Spec Kit | Loses useful clarification, analysis, and constitution-check discipline for new capabilities. |
| Freeze Spec Kit forever | Avoids churn now but leaves future feature work on stale tooling. |

## Status/verification

Deferred as of 2026-09-26, verified against `docs/llm-wiki-plan.md`. When this
is revisited, use [[Concept-Supply-Chain-Discipline]] and record any regenerated
files in [[Log]].
