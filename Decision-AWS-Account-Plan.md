<!--meta
type: decision
status: current
updated: 2026-10-30
verified: 2026-10-30
sources:
  - https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/free-tier-plans.html
  - https://docs.aws.amazon.com/accounts/latest/reference/upgrade-account.html
  - https://docs.aws.amazon.com/accounts/latest/reference/supported-services-sign-up-new.html
  - specs/003-architecture-review/research.md
related: [Concept-Budget-Ceiling, Decision-LLM-Model-Selection, Source-Spec-003, Source-Amazon-Nova-Lite, Source-AgentCore-Long-Term-Memory, Source-AgentCore-Evaluations, Component-Infra-Stacks, Gotchas]
-->

# Decision: AWS account plan

## Decision

**The AWS Free plan is temporary. Nothing is rejected because the Free plan
forbids it.** The budget ([[Concept-Budget-Ceiling]]) is the constraint that
decides between options.

The builder decided this on 2026-10-30. The account's Free plan expires in
**December 2026**, so it has about a month left, and the account then moves to
the Paid plan. The builder also clarified that the earlier stance against
cross-Region inference (CRIS) was budget-driven, not absolute. The concern was
that routing out of `us-west-2` might cost more. The monthly ceiling might go
as high as $20, but the aim is to keep it as low as possible. The
constitution's P2 still says $10, and changing it needs an amendment.

## What AWS says happens at expiry

Read on 2026-10-30 from AWS's
[plan guide](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/free-tier-plans.html):

- The Free plan ends **after six months or when the credits run out**,
  whichever comes first.
- When it expires, **the account closes automatically** and loses access to
  its resources. AWS keeps the content for 90 days. Upgrading to the Paid
  plan within those 90 days restores access.
- **Remaining credits carry over** and apply to future bills after the
  upgrade.
- The Free plan cannot incur charges. The Paid plan can, so real spend starts
  when the credits run out. The budget and hard stop then matter for real.

## What this reopens

These were rejected or qualified **only** because of the Free plan. Each one
now goes back to cost, quality and the constitution. None is adopted here.

| Item | Free-plan finding | Now |
| --- | --- | --- |
| Claude Haiku 4.5 `global.` profile (spec 003 D1) | Documented as unsupported. S0 found it works; the builder chose record-only | Eligible after the upgrade. Cost: $1 / $5 per 1M tokens, against Nova Lite v1's $0.06 / $0.24. Its EOL floor has passed, so it could move to Legacy pricing. See [[Decision-LLM-Model-Selection]] |
| Nova 2 Lite (D2) | Cross-Region only, so ineligible | Eligible through an inference profile. See [[Source-Amazon-Nova-Lite]] |
| Claude Haiku 5.5, Haiku 4.5 on mantle | "Not available for this account" (S0-3, S0-4) | **Unknown.** S0-4 tried Haiku 5.5's bare ID, but its card lists **no in-Region `bedrock-runtime` endpoint** (read 2026-10-30), only `us.` and `global.` profiles. Spec 003 adds probe S0-9 for the `us.` profile. If that is also refused, suspect the Free plan and re-probe after the upgrade |
| AgentCore Memory built-in strategies | Run inference cross-Region | AWS documents no extra charge for that. See [[Source-AgentCore-Long-Term-Memory]] |
| AgentCore Evaluations built-in evaluators | Run inference cross-Region | A cost and fit question only. See [[Source-AgentCore-Evaluations]] |
| Lambda@Edge | Unsupported on the Free plan | Available. The planned CloudFront Function is still cheaper and simpler. See [[Component-Infra-Stacks]] |

## Timing

The builder plans to stay on the Free plan through November 2026, so the
first deployment's costs can be measured before deciding the monthly ceiling.
The account upgrades before the Free plan ends, and the month of measurement
may continue across the upgrade. Spend is measured gross of credits, so the
figures mean the same on either plan.

Until the upgrade, the Free plan's rules still apply to the account. A
cross-Region path that works today could start failing during November. Spec
003 accepts that risk: friends would see the signal-lost state until the
builder switches models.

## Consequence for spec 003

Spec 003 was clarified on 2026-10-30 (`spec.md` session 2026-10-30, commit
`afd0070` on branch `003-architecture-review`):

- **FR-028 and FR-025.** Any inference path S0 proves the account can invoke
  is eligible, in-Region or cross-Region. Cost and the S1 golden set decide.
- **FR-003 and FR-026.** S0 gains S0-8 (Nova 2 Lite's `us.` profile) and S0-9
  (Haiku 5.5's `us.` profile). Each costs well under $0.01.
- **SC-019.** The month of operation may straddle the Paid upgrade.

The plan artifacts (`research.md` Q0 and Q2, the S0 probe contract and its
runner) still describe the in-Region-only plan, and need updating to match.
The monthly ceiling is unchanged, at P2's $10, and the builder will decide on
it later. See [[Source-Spec-003]].

See also: [[Gotchas]], [[Index]].
