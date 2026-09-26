<!--meta
type: guide
status: current
updated: 2026-09-26
verified: 2026-09-26
sources:
  - docs/llm-wiki-plan.md
related: [Home, Wiki-Conventions, Log]
-->

# Log

Append-only record of what changed on this wiki and why. Newest last.

Every ingest, migration, or correction gets a line. When the wiki and a
completed spec disagree, the disagreement is recorded here rather than silently
resolved — see [[Wiki-Conventions]].

| # | Date | Change |
| --- | --- | --- |
| 1 | 2026-09-26 | Wiki established. Spine created: [[Home]], `_Sidebar`, [[Index]], [[Log]], [[Wiki-Conventions]], [[Gotchas]], [[Guide-Wiki-Contributing]]. Metadata uses an HTML-comment block, not YAML frontmatter — verified that the wiki renders frontmatter as visible junk while Mermaid renders correctly. |
| 2 | 2026-09-26 | Ingested `.specify/memory/constitution.md` → nine `Concept-*` pages and [[Source-Constitution]]. |
| 3 | 2026-09-26 | Ingested `specs/001-max-height-ai-character/` → [[Feature-Max-Height-Core]], five `Contract-*` pages, [[Source-Spec-001]], [[Source-Tasks-001]], [[Source-Quickstart]]. |
| 4 | 2026-09-26 | Ingested `research.md`, `plan.md` and `docs/infra-plan.md` → nine `Decision-*` pages, including [[Decision-Spec-Kit-Upgrade]] (deferred) and [[Decision-Wiki-As-Knowledge-Base]]. |
| 5 | 2026-09-26 | Ingested `packages/**/src` → nine `Component-*` pages, each verified against a real read of the code. |
| 6 | 2026-09-26 | Ingested `README.md`, `AGENTS.md`, `quickstart.md` and `docs/` → four `Guide-*` pages and six `Source-*` pages. |
| 7 | 2026-09-26 | **Spec 002 migrated.** [[Feature-Volume-Knob]] written from the spec plus issues #10, #12, #13 and #14; `specs/002-volume-knob-up-down/` deleted from the tree and cited by pinned permalink `@d3cf582`. [[Source-Spec-002]] marked `superseded`. All four issues now point at the wiki page. |
| 8 | 2026-09-26 | `wiki:lint` implemented in `packages/repo-tools` (TDD, 37 tests) and run clean across the whole wiki. Two rules were relaxed against reality: `sources:` accepts absolute URLs, and `[[wikilink]]` inside inline code is notation rather than a reference. |
| 9 | 2026-09-26 | Retrospective: six code-drift traps found during ingest added to [[Gotchas]] under "Code that is not what it looks like". Steering files updated — the wiki is now level 2 in the source-of-truth order, above `specs/`. |

See also: [[Index]], [[Home]].
