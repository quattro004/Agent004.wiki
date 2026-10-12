<!--meta
type: decision
status: current
updated: 2026-10-11
verified: 2026-09-30
sources:
  - specs/001-max-height-ai-character/research.md
  - specs/001-max-height-ai-character/plan.md
  - specs/003-architecture-review/research.md@b3b2c23
  - https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-anthropic-claude-haiku-4-5.html
  - https://docs.aws.amazon.com/accounts/latest/reference/supported-services-sign-up-new.html
  - https://aws.amazon.com/bedrock/pricing/
related: [Decision-Strands-SDK, Decision-Polly-Voice, Concept-Budget-Ceiling, Component-Agent-Runtime, Source-Bedrock-Model-Lifecycle, Source-Amazon-Nova-Lite, Source-Spec-003]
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
| Prompt cache reads | **$0.20 / 1M tokens in `us-west-2`** ($0.10 in `us-east-1`) |
| Prompt cache writes | $1.25 / 1M (5-minute TTL), **$2.00 / 1M (1-hour TTL)** |
| Batch pricing | $0.50 / 1M input, $2.50 / 1M output |
| Per-reply output cap used in cost model | `BedrockModel.maxTokens: 250` |

Rates re-verified against the AWS Bedrock pricing page on 2026-09-29 for both
Regions. The headline input and output prices were correct as recorded. Three
corrections and additions came out of that check — see below.

R0 estimates the LLM portion at about **$0.003 per turn**. Its original
**$0.011/turn**, **$0.56/50-turn session**, **$0.17/15-turn session** and
**16 full or 53 average sessions/month** included only *one* Polly charge per
reply. [[Decision-Polly-Voice]] documents two billed calls. Holding R0's
assumed 500-character average reply and LLM estimate constant, the **illustrative
pre-free-tier** average is $0.003 + 2 × $0.008 = **$0.019/turn**, or **$0.285
for 15 turns**. For 50 *maximum-length* 1,000-character replies, two Polly
calls cost **$1.60 per session**; adding 50 × ~$0.003 LLM gives **~$1.75**
under the same simplified LLM assumption. These are *per-session scenarios*,
not measured traffic, a monthly worst case, or a revised monthly budget.
R0's **$1/month infrastructure** and **$9/month conversation allowance** are
also estimates, not deployed-account measurements. Neural's first-12-months
free tier could lower actual Polly charges if the account is eligible and has
remaining allowance; its status was not checked. #47 and #49 own the
cost-model follow-up, not an invented monthly traffic forecast here.

## The Free plan cannot invoke this model ID

Spec 003's plan found this on 2026-10-11 (discrepancy D1). AWS's list of
services for Free-plan accounts says the plan supports no multi-Region or
cross-Region features for any service. The ID above is a **global cross-Region
inference profile**, so this account cannot invoke the model this page
selects. The code still names it (`packages/agent/src/index.ts:96`). Nothing
has been deployed, so nothing has failed yet.

No in-Region route keeps the rest of the decision intact. Haiku 4.5's model
card offers in-Region access only through the `bedrock-mantle` endpoint, which
supports no Guardrails, and the builder requires the adopted model to support
them. The selection describes the code as written, but **it cannot ship**.
Spec 003's Q2 picks the replacement from in-Region candidates, currently Nova
Lite v1 and Claude Haiku 5.5, once spike S0 has probed what the account can
call. See [[Source-Spec-003]] and [[Source-Amazon-Nova-Lite]].

## Three corrections from the 2026-09-29 re-check

**1. Prompt cache reads cost double in our Region.** The page previously said
$0.10 / 1M. That is the `us-east-1` rate; `us-west-2` charges **$0.20**.
Comparing the two published tables line by line, this is the **only cell that
differs between the two Regions for any Anthropic model** — input, output,
batch and both cache-write rates are identical throughout. It looks enough like
an anomaly to be worth re-checking, but it is what AWS publishes.

**2. A provider's own pricing page is not a proxy for Bedrock's.** Anthropic's
documentation lists Haiku 4.5 cache hits at $0.10 / MTok, which matches
`us-east-1` and is wrong for Oregon. Every other figure agrees. The lesson is
narrow but sharp: the provider page is fine for orientation and unsafe for a
budget number. The same caution applies to lifecycle dates — see
[[Source-Bedrock-Model-Lifecycle]].

**3. Both cache rates are currently unreachable, so neither is load-bearing.**
Explicit prompt caching requires a **minimum of 4,096 tokens per cache
checkpoint**. `systemPrompt.ts` is 11,062 characters — roughly **2,990
tokens**, and that counts the TypeScript around the string, so the real prompt
is smaller still. It does not clear the floor on its own.

A checkpoint may also cover `messages` and `tools` (max 4 checkpoints, TTL 5
minutes or 1 hour), so system prompt **plus tool definitions** might clear
4,096 together — that is **unverified**. What is verified is that the agent
asks for no caching at all: `BedrockModel` is constructed with only `modelId`
and `maxTokens`, and the agent source contains zero occurrences of
`cachePoint`, `cachePrompt` or `cacheControl`.

So the practical answer to "does Oregon cost us more?" is **no** — the only
Region-dependent rate is one we do not currently pay, on a feature we do not
enable, with a prompt that may be too small to use it.

All three corrections are tracked as issue **#49**, which also carries the
remaining job: `research.md` § R0 still holds the $0.10 figure, and the open
question of whether system prompt plus tool definitions clear 4,096 together.
If they do not, the caching line should be struck from the cost model rather
than carried forward as an optimisation nobody can take.

## The lifecycle was misread, in both directions

The model card's **EOL no sooner than 2026-10-16** reads like a fortnight's
notice. It is not a retirement date but a **floor**, and Claude Haiku 4.5 is
`Active` and absent from Bedrock's Legacy table. Legacy is a notice period of
at least six months that runs *before* EOL, so the earliest real EOL is around
**March 2027**, and only if an announcement landed today.

The opposite error is just as easy. This page's own framing — that Claude 3.5
Haiku's scheduled legacy status "made it a bad foundation for new work" — is
sound, but the risk it names is not really removal. It is **price**: under the
policy governing every model we use, a Legacy model enters *public extended
access* after roughly three months, where the provider may **raise the rate on
a workload nobody changed**. The clock that matters is therefore 3 months, not
6. Full story on [[Source-Bedrock-Model-Lifecycle]].

One billing note that belongs with the numbers: Claude is a third-party model
billed **through AWS Marketplace**, so charges appear in Cost Explorer under
the provider rather than under Amazon Bedrock. Our budget is account-wide and
catches it either way, but a spend investigation that filters on "Bedrock"
will not see this model.

## Consequences

The project can keep the MVP cloud-only, streaming, and type-safe without moving
to a more expensive model tier. Haiku 4.5 is the lowest-cost successor that still
meets the personality and tool-use requirements for [[Feature-Max-Height-Core]].

The decision makes budget controls load-bearing. The old **16 full / 53
average sessions per month** estimates should not guide capacity or spend:
they use single-call Polly pricing and unverified workload/free-tier
assumptions. Polly can dominate spend, so [[Decision-Polly-Voice]] remains
part of the same cost decision, not a separate cosmetic choice.

The source explicitly says a constitution amendment was required to move the
technology table from Claude 3.5 Haiku to Claude Haiku 4.5. This page records
the implemented decision; it does not amend the constitution.

## Alternatives considered

| Alternative | Rejected because |
| --- | --- |
| Claude 3.5 Haiku | Scheduled legacy status made it a bad foundation for new work. |
| Claude 3.5 Sonnet | Better quality but about 3x more expensive, budget-incompatible. |
| Claude Sonnet 4 / 4.5 | Premium tier, outside the project cost envelope. Sonnet 4 has since entered Legacy itself (EOL 2026-10-14). |
| **Amazon Nova 2 Lite** | **Ineligible on the Free plan.** Its model card (read 2026-10-11) offers it only through cross-Region inference, so spec 003 moved the cheaper-model evaluation for **#50** to Nova Lite v1. It is cheaper per token (3.3x input, 2x output) and ships built-in web grounding and a code interpreter. See [[Source-Amazon-Nova-Lite]]. |

## Status/verification

Rates and lifecycle re-verified against the AWS model card and the Bedrock
pricing page on **2026-09-29**, in both `us-east-1` and `us-west-2`. The
selection itself is unchanged; three cost-model details were corrected above.
On **2026-10-11** spec 003's plan found that the Free plan cannot invoke the
selected ID at all; the replacement is a spec 003 decision, not yet made.

Re-check this page before changing [[Component-Agent-Runtime]] or the cost
assumptions on [[Concept-Budget-Ceiling]]. The specific triggers to watch for
are a **Legacy announcement** for Haiku 4.5 — which starts a three-month clock
to a possible price rise, not a six-month one to removal — and any decision to
actually enable prompt caching, which would make the Region-dependent cache
rate real for the first time.
