<!--meta
type: concept
status: current
updated: 2026-12-16
verified: 2026-11-15
sources:
  - .specify/memory/constitution.md
  - packages/agent/src/index.ts
  - packages/infra/lib/budget-stack.ts
  - specs/003-architecture-review/research.md@b3b2c23
related: [Concept-Cloud-Only-Inference, Concept-Credential-Hygiene, Component-Infra-Stacks, Component-Agent-Runtime, Source-AgentCore-Pricing, Source-AWS-Infrastructure-Pricing, Source-Amazon-Polly, Source-Bedrock-Model-Lifecycle, Source-Amazon-Nova-Lite, Decision-LLM-Model-Selection, Decision-AWS-Account-Plan]
-->

# Budget Ceiling

Constitution principle P2 sets a hard monthly spend ceiling with automated
enforcement. No feature ships without a documented cost model; any feature
pushing projected monthly spend above the mitigation threshold requires a
mitigation plan first.

## Active ceiling vs. planned A5 ($20)

| Control | Current (constitution v1.5.0) | Planned after amendment A5 (T153) |
| --- | --- | --- |
| Hard cap | $10/month | $20/month (provisional until SC-019 measured month) |
| Owner emails | $5 and $8 | $10 and $16 (50% and 80%) |
| Soft-degrade | $8 − F | $16 − F |
| In-path breaker trip | $10 − F | $20 − F |
| Gate 1 mitigation threshold | $8 | $16 |

`F` is projected fixed monthly cost (spec 003 T005a/T138). Until A5 merges, $10
governs. AWS's new-account pausing spend limit is not adopted
([[Decision-AWS-Account-Plan]]).

## Why AWS Budgets alone is a lagging backstop

- **Credits included by default:** `CostTypes.IncludeCredit` defaults to `true`,
  so a credit-funded account sees ~$0 unless `IncludeCredit`, refunds, and
  discounts are explicitly set to `false`.
- **8–12 hour data lag:** Budgets updates at most three times a day.
- **One ACTUAL alert per period:** a mid-month recovery leaves no hard stop for
  the rest of the month.
- **Tag activation lag:** new cost-allocation tags take up to 48 hours (24 h to
  appear + 24 h to activate).
- **In-path defense:** `Component-Agent-Runtime` tracks estimated spend and
  enforces per-session caps, reservations, and disconnect cancellation;
  `Component-Infra-Stacks` owns `BudgetStack` and `hard-stop.ts` (every billable
  IAM action on the runtime role must be in `DENIED_ACTIONS`).

## Key cost drivers and pricing gotchas

- **Published rates:** see [[Source-AgentCore-Pricing]],
  [[Source-AWS-Infrastructure-Pricing]], [[Source-Amazon-Polly]], and
  [[Source-Amazon-Nova-Lite]].
- **AWS Pricing Calculator** (`https://calculator.aws/#/`): public estimates
  exclude Free Tier (pricing gross, which is right for credit-funded accounts)
  and share links expire after one year; in-console bill estimates cost **$2
  each after 5/month**.
- **Runtime V2 premium:** ~+42% CPU-hour and +79% GB-hour over V1
  ([[Decision-AgentCore-Runtime-V2]]).
- **Prompt caching is unproven:** Bedrock requires a 4,096-token checkpoint
  minimum; our system prompt alone is ~2,990 tokens (issue #49,
  [[Source-Strands-Harness-SDK-Docs]]).
- **Polly free tier expires:** Neural's 1M chars/month free tier lasts only the
  account's first 12 months, and Speech Marks bill at the same rate as speech
  ([[Decision-Polly-Voice]], [[Source-Amazon-Polly]]).
- **Silent price increases:** Bedrock models moved to **Legacy** enter public
  extended access after ~3 months at higher provider-set rates
  ([[Source-Bedrock-Model-Lifecycle]]).
- **Marketplace billing split:** Claude bills through AWS Marketplace under the
  provider rather than under Amazon Bedrock in Cost Explorer.

## Review rules

- Centralize all AI spend on AWS ([[Concept-Cloud-Only-Inference]],
  [[Concept-Credential-Hygiene]]) so one path can be metered and stopped.
- Watch for hidden recurring costs: retries, longer prompts, unbounded memory
  reads, unexpiring CloudWatch logs ([[Concept-Observability]]), and framework
  defaults that add model calls.

See also: `.specify/memory/constitution.md`, [[Concept-Observability]],
[[Component-Agent-Runtime]], [[Component-Infra-Stacks]].
