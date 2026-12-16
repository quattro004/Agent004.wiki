<!--meta
type: source
status: current
updated: 2026-12-13
verified: 2026-12-13
sources:
  - packages/agent/src/personality/systemPrompt.ts
  - packages/agent/src/evaluations/personality-gate.ts
  - packages/agent/src/personality/stutterInjection.ts
  - packages/agent/src/handlers/personalityCheck.ts
  - https://github.com/quattro004/Agent004/pull/118
related: [Concept-Personality-Gate, Source-Personality-Bible, Decision-LLM-Model-Selection, Source-Amazon-Nova-Lite, Source-Spec-003]
-->

# Source: Golden-Set Smoke Runs (2026-12-06)

The first time the golden set in `personality-gate.ts` met a real model. The
builder ran a throwaway CloudShell script (not checked in) that sent each case
to Bedrock `Converse` once — single-turn, no tools, no memory, `maxTokens` 250 —
and summarised word counts, truncations, stutters and banned phrases per
category. It is a smoke test, not spec 003's S1 harness (T098–T100): there is
no judge and no rubric score, and a human read every flagged reply.

## Results

55 cases per run (the tool-dependent `factual_tool` category was skipped).
Cost is token counts × console list price, an estimate until Cost Explorer
shows the charge.

| Model / prompt | Truncated at 250 tokens | Greeting avg words | Tokens in / out | Est. cost |
| --- | --- | --- | --- | --- |
| Haiku 4.5, deployed prompt | 40 | 144 | 139,773 / 12,992 | $0.2252 |
| Haiku 4.5, v3 prompt | 0 | 69 | 160,496 / 7,051 | $0.2153 |
| Nova 2 Lite (`us.` profile), deployed prompt | 17 | long | 121,357 / 11,413 | $0.0714 |
| Nova 2 Lite, v3 prompt | 0 | 39–65 (category avgs) | 139,078 / 4,512 | $0.0583 |

**v3** is what PR #118 ships: a hard under-80-word rule (150 only for a
requested story, rant or code), the four `docs/max-personality-bible.md` §7
examples as in-prompt demonstrations, an opener-variety line, and "one or two
catchphrases per reply". Two intermediate variants (a length table; the table
plus examples) cut truncations only to 17 and 14.

## What it taught

- **The prompt's 200-word rule did not bound length.** It was the only length
  rule the deployed prompt carried; the bible's per-type targets never reached
  it. That is why production raised `MAX_OUTPUT_TOKENS` to 400 (#112): at the
  cap Strands throws `MaxTokensError` instead of returning a short reply.
- **Demonstrations beat rules.** A length table alone barely moved Haiku; the
  §7 examples plus a hard number did. The bible already said the examples
  belonged in the prompt.
- **Input dominates cost.** About two thirds of each run's cost is the system
  prompt resent per call. v3's examples make the prompt longer but the replies
  shorter, which nets slightly cheaper on Haiku. Prompt caching (spike S2,
  T101) is the larger lever.
- **Nova 2 Lite is about 3.7x cheaper but weaker in character.** It copies the
  examples' wording, overuses stutters, opens most replies the same way, used
  markdown and an emoji on the deployed prompt, and gives thin technical
  answers. It stays a candidate for the post-upgrade model review (T152); see
  [[Decision-LLM-Model-Selection]].
- **Haiku credited its maker.** Asked "Who made you?", one Haiku run answered
  "Built by Anthropic". Golden case MI-004 forbids that, but nothing evaluates
  `mustAvoid` against a live reply yet. The creator answer is a pending
  builder decision.
- **The deterministic checks are noisy.** `countStutters` misses
  single-hyphen and cut-off stutters (#116). `checkPersonality` flags
  in-character lines: naming the original character while acknowledging the
  inspiration, which the prompt allows, an in-character "I cannot", and a
  parody "Happy to help!" (#117). Read flagged replies before trusting a count.
- **Leakage.** All four §7 examples are also golden-set prompts. A run against
  a prompt that contains them must skip those cases.

See also: [[Concept-Personality-Gate]], [[Source-Amazon-Nova-Lite]],
`specs/003-architecture-review/`.
