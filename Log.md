<!--meta
type: guide
status: current
updated: 2026-09-27
verified: 2026-09-27
sources:
  - docs/llm-wiki-plan.md@3de6dca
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
| 10 | 2026-09-26 | **Spec Kit upgraded**, closing decision D2. [[Decision-Spec-Kit-Upgrade]] flipped `deferred` → `current`. **Four claims on that page were disproved by testing and are corrected there**: the baseline was `0.7.3` not `0.7.4.dev0` (build `c118c1c`, 2026-04-17); the upgrade command is `specify integration upgrade`, not `specify init --here --force`, which upstream now calls an escape hatch; the catalog/extension format did *not* change; and the 16 `.github/prompts/*` files were *not* regenerated, because they are three-line pointers to `.github/agents/*.agent.md`. Sourced from `docs/llm-wiki-plan.md`, which is frozen and keeps the original values. |
| 11 | 2026-09-26 | The abandoned third-party `iterate` extension removed — it sat in the unprotected extension tier where our local PowerShell patch would have vanished silently. Three toolchain traps added to [[Gotchas]], including the `.gitattributes` CRLF-versus-LF trap that made Spec Kit's own integrity check report six false positives. |
| 12 | 2026-09-26 | [[Concept-Testing-And-TDD]] gained "Methodology is raised, not waited for": the spec question and the failing-test question are now answered up front rather than remembered mid-way, and declining either requires a stated reason. |
| 13 | 2026-09-26 | New convention in [[Wiki-Conventions]] — **"Publish what you remember."** An agent's private memory reaches one agent and one user, so storing one is now a trigger to ask whether the fact belongs on the wiki too. Personal preferences stay private; conventions, corrected facts and traps get published. Audited today's memories against the rule: the Spec Kit LF-hashing trap and the `integration upgrade` command were already on the wiki, and the remaining one is a personal preference. |
| 14 | 2026-09-26 | `docs/llm-wiki-plan.md` **removed from the tree** and re-cited by pinned permalink `@3de6dca` across nine pages; [[Source-LLM-Wiki-Plan]] marked `superseded`, the same treatment [[Source-Spec-002]] received. All 31 of the plan's tasks were complete but none were ever ticked, so it read as entirely unstarted, and it still carried the four Spec Kit values [[Decision-Spec-Kit-Upgrade]] disproved. Audited the rest of `docs/`: `audio-plan` (phases 4–5) and `infra-plan` (phases 1–6) have open work and stay; `initial-plan`, the personality bible and the image prompts remain useful as reference. |
| 15 | 2026-09-26 | **First genuinely external source ingested** — [[Source-LLM-Wiki-Pattern]], the Karpathy idea file this wiki implements. The attribution had lived only in `docs/llm-wiki-plan.md`, so retiring that plan would have left the wiki unable to explain where its own design came from. The page records what was kept, changed and dropped, and is honest about the divergence: every page here arrived by *ingest*, none was ever filed back from a *query*, and the LLM health pass still has no trigger. It also names the operating difference — external sources arrive as **task-driven research**, not as a curated reading list. |
| 16 | 2026-09-26 | Wiki pinned to **LF** via a `.gitattributes` in the wiki repo, and [[Log]] renormalised. Editing from Windows had been rewriting whole pages to CRLF, so a one-line append to this very file diffed as 37 added and 35 deleted lines — an append-only history nobody could read. Trap recorded on [[Guide-Wiki-Contributing]] and linked from [[Gotchas]]. Same class of bug as the Spec Kit one in [[Decision-Spec-Kit-Upgrade]], in a second place. |
| 17 | 2026-09-27 | **`docs/iterating-with-speckit-guidance.md` retired** and re-cited by pinned permalink `@3de6dca`, the same treatment `docs/llm-wiki-plan.md` received. Its durable content — the per-command scope table and the change-type decision matrix — moved to the new [[Guide-Spec-Kit-Iteration]]; the rest already lived on [[Decision-Spec-Kit-Upgrade]], [[Gotchas]] and `AGENTS.md`. **Two claims were disproved while re-verifying against v1.0.12 and are corrected on the new page**: `speckit.checklist` is *not* read-only (it creates or appends `checklists/<name>.md`), and `speckit.clarify` touches `checklists/requirements.md` as well as `spec.md`. Also recorded `speckit.converge`'s append-only contract, including that it writes nothing at all when already converged. |
| 18 | 2026-09-27 | The three wiki workflows exposed as an agent skill at `.github/skills/wiki/`, with a `/wiki` prompt — the same shape as the existing `tdd` skill. Ingest is seven ordered steps whose two easiest omissions are updating [[Index]] and appending to [[Log]], which is exactly what a skill checklist prevents. The skill is deliberately **thin**: it points at [[Wiki-Conventions]] rather than restating it, so the two cannot drift, and it keeps the approval gate before `wiki:push` because pushes are live and public. Placed in `.github/skills/`, never `.specify/extensions/` — the unprotected tier described on [[Decision-Spec-Kit-Upgrade]]. |

See also: [[Index]], [[Home]].
