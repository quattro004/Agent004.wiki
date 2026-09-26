<!--meta
type: decision
status: current
updated: 2026-09-26
verified: 2026-09-26
sources:
  - specs/001-max-height-ai-character/research.md
  - specs/001-max-height-ai-character/plan.md
related: [Decision-Strands-SDK, Decision-Polly-Voice, Concept-Budget-Ceiling, Component-Agent-Runtime]
-->

# Decision: LLM Model Selection

## Context

Max Height needs a cloud-hosted conversational model that can maintain the
character voice, use tools for factual news and weather, stream promptly, and
stay inside the [[Concept-Budget-Ceiling]].

The original baseline model was Claude 3.5 Haiku, but `research.md` records that
AWS scheduled it as legacy by June 19, 2026. That made it unsuitable for a new
project whose backend is expected to live beyond the first implementation phase.

The model also anchors the rest of the runtime architecture: the agent runs via
Strands on Bedrock AgentCore Runtime, described on [[Decision-Strands-SDK]] and
[[Decision-AgentCore-Runtime-V2]].

## Decision

Use **Claude Haiku 4.5 on Amazon Bedrock** as Max Height's primary LLM.

Concrete selection from `research.md` R0 and `plan.md`:

| Field | Value |
| --- | --- |
| Bedrock model ID | `global.anthropic.claude-haiku-4-5-20251001-v1:0` |
| Input context | 200K tokens |
| Max output | 64K tokens |
| Global endpoint pricing | $1.00 / 1M input tokens, $5.00 / 1M output tokens |
| Prompt cache reads | $0.10 / 1M tokens |
| Prompt cache writes | $1.25 / 1M tokens |
| Per-reply output cap used in cost model | `BedrockModel.maxTokens: 250` |

The cost model in R0 estimates the LLM portion at about **$0.003 per turn**.
Combined with Polly Neural TTS, the total is about **$0.011 per turn**,
**$0.56 per full 50-turn session**, and **$0.17 per average 15-turn session**.
Monthly infrastructure is estimated at **$1.00**, leaving about **$9.00** for
conversation traffic under the $10 ceiling.

## Consequences

The project can keep the MVP cloud-only, streaming, and type-safe without moving
to a more expensive model tier. Haiku 4.5 is the lowest-cost successor that still
meets the personality and tool-use requirements for [[Feature-Max-Height-Core]].

The decision makes budget controls load-bearing: the design assumes about **16
full sessions/month** or **53 average sessions/month** before the conversation
budget is consumed. Polly can dominate spend, so [[Decision-Polly-Voice]] remains
part of the same cost decision, not a separate cosmetic choice.

The source explicitly says a constitution amendment was required to move the
technology table from Claude 3.5 Haiku to Claude Haiku 4.5. This page records
the implemented decision; it does not amend the constitution.

## Alternatives considered

| Alternative | Rejected because |
| --- | --- |
| Claude 3.5 Haiku | Scheduled legacy status made it a bad foundation for new work. |
| Claude 3.5 Sonnet | Better quality but about 3x more expensive, budget-incompatible. |
| Claude Sonnet 4 / 4.5 | Premium tier, outside the project cost envelope. |

## Status/verification

Verified against `research.md` R0 and `plan.md` on 2026-09-26. If the Bedrock
model catalog changes, re-check this page before changing [[Component-Agent-Runtime]]
or the cost assumptions on [[Concept-Budget-Ceiling]].
