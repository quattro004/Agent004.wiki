<!--meta
type: concept
status: current
updated: 2026-12-13
verified: 2026-10-18
sources:
  - .specify/memory/constitution.md
  - packages/agent/src/evaluations/personality-gate.ts
  - https://github.com/quattro004/Agent004/blob/4999045/specs/003-architecture-review/contracts/s1-golden-set.md
related: [Source-Constitution, Concept-Testing-And-TDD, Concept-Observability, Source-Strands-Decider, Source-AgentCore-Evaluations, Source-Personality-Bible]
-->

# Personality Gate

Personality gate combines constitution principles P3 and P5. The character is
the product, and its quality is evaluated offline rather than by a live judge in
the request path.

P3 says the personality gate is a **hard gate**, not a checkpoint. No 3D work,
visual polish, or stretch features may ship until the golden-set rubric passes.
The constitution names this as Phase 1.5 in `initial-plan.md`.

P5 says personality evaluation must use offline golden sets and rubrics. A live
LLM must **not** score live outputs in the hot path.

The concrete rubric requirement appears in the quality gates. The constitution
says the golden-set rubric has **50 cases**, but the golden set has **65**.
Commit `3c8a5cb` (2026-04-19) changed the personality bible's §9 from "Build 50"
to "Build 65", adding AI-rivalry, correction, vulnerability, multi-turn,
repeated-question and dead-air cases. Task T069 (`47cd3b3`) built all 65 in
`packages/agent/src/evaluations/personality-gate.ts`. No rationale was
recorded, and the constitution and several docs kept saying 50. Spec 003's
amendment A4 corrects the constitution. Either way, the rubric is evaluated
offline, consistent with P5.

## How the golden set gets scored

Nothing has scored it yet: spec 001's T070 never ran. Spec 003's S1 spike
(`specs/003-architecture-review/contracts/s1-golden-set.md`) sets an absolute
bar over all 65 cases. Deterministic checks run first, then an offline Bedrock
judge script, then builder spot-checks. [AgentCore Evaluations](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/evaluations.html) is the
managed alternative (custom evaluators could hold the six rubric dimensions and
a Lambda could run auto-fail checks), but it is a new AWS service and is **not
adopted** (built-in evaluators also run cross-Region).

**The first live evidence came from a smoke run, not S1.** On 2026-12-06 the
builder sent 55 golden-set cases straight to Bedrock from CloudShell (single-turn,
no tools/memory, `maxTokens` 250). It found the prompt's 200-word rule did not
bound length (40 of 55 Haiku replies hit the 250-token cap, where Strands throws
`MaxTokensError`), drove the v3 prompt in PR #118 (`docs/max-personality-bible.md`
§2.2a tightened to under 80 words; refusals 20–40; 150 for a requested story,
rant, or code; plus the four §7 examples — cutting truncations to 0), and showed
the deterministic checks are noisy: `countStutters` misses single-hyphen and
cut-off stutters (#116), and `checkPersonality` flags in-character lines (#117).
Because the four §7 examples are also golden-set prompts, runs against prompts
containing them must skip those cases. Read flagged replies before trusting a
count.

**Creator identity rule (PR #119, 2026-12-13).** Asked who made, built, or
programmed him, Max names his creator, Reese Hodge, in character and never
credits Anthropic, Amazon, OpenAI, or any AI model (`docs/max-personality-bible.md`
§1). Without the rule, Haiku 4.5 answered "Built by Anthropic"; the short name
is deliberate because this repo and wiki are public. Golden case `MI-004`
requires it, but nothing scores live replies against it until the S1 harness, so
check it by hand after each prompt deploy.

For implementation work, this means:

- Do not prioritize visual spectacle over the character response quality gate.
- Do not add a second live LLM call to grade every response.
- Do not hide personality regressions behind animation, audio effects, or UI
  polish.
- When behavior changes, add tests or golden-set coverage that proves the
  intended voice and constraints still hold.
- Make regressions diagnosable through traces and logs, not by guessing from a
  demo failure.

The ban on a real-time judge is both a cost and reliability rule. A second LLM
call per response would add latency, double part of the inference cost, and
create feedback-loop hazards where the judge influences what it judges.

**Small decision models do not answer the question, only reopen it.** A model
like [Strands Decider](https://strandsagents.com/blog/introducing-strands-decider/) (2B Python-only decision model, ~1.6 s on CPU, **not adopted**) scores options in one forward pass instead of
generating text. That weakens the cost and latency arguments, though only on a
GPU. It leaves the feedback-loop hazard intact: its `Guide` verdict is written
back into the model's turn. P5 does not say whether such a model is an "LLM",
or whether a tool-argument check counts as scoring "live outputs". Treat both
as constitution questions, settled by amendment or a spec, not in code.

Use [[Concept-Testing-And-TDD]] for the code-level discipline around behavior
changes. Use [[Concept-Observability]] when a personality failure must be traced
back through the production path.

## Practical review questions

When a change affects prompts, memory, tools, response shaping, or audio/visual
presentation, ask:

- Does it improve the character, or only the wrapper around the character?
- Is the expected behavior represented in an offline test or golden case?
- Could this make responses generic, overly helpful, or out of voice?
- Does it add live latency or cost for evaluation that belongs offline?
- Can a regression be diagnosed later without recreating the exact demo?

The personality gate is intentionally earlier than polish. A slicker screen
cannot compensate for weak behavior, and a polished regression is harder to
remove because it feels more finished.

When in doubt, protect the voice first and defer presentation work.

See also: `.specify/memory/constitution.md`, [[Concept-Budget-Ceiling]].
