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
| Claude Haiku 5.5, Haiku 4.5 on mantle | "Not available for this account" (S0-3, S0-4) | **Unknown.** Whether the Free plan caused this is unverified. Re-probe after the upgrade |
| AgentCore Memory built-in strategies | Run inference cross-Region | AWS documents no extra charge for that. See [[Source-AgentCore-Long-Term-Memory]] |
| AgentCore Evaluations built-in evaluators | Run inference cross-Region | A cost and fit question only. See [[Source-AgentCore-Evaluations]] |
| Lambda@Edge | Unsupported on the Free plan | Available. The planned CloudFront Function is still cheaper and simpler. See [[Component-Infra-Stacks]] |

## Timing

Until the upgrade, the Free plan's rules still apply to the account. A feature
the Free plan forbids could fail if it were used before December, even though
S0 found CRIS works today. Whether to upgrade before spec 003's first deploy is
the builder's call. Upgrading early ends the Free plan's no-charge guarantee,
but the credits still apply.

## Consequence for spec 003

Q0's planned decision, "in-Region model IDs only", rests on the Free plan.
Spec 003 is the authority for its own plan while it is being implemented, so
this needs a spec clarification (`/speckit.clarify`), not a wiki edit. It
affects Q0, the Q2 candidate set, a possible S0 re-run, the Q8 Memory
strategies and the R-cost projection. Until that lands,
[[Source-Spec-003]] still records the plan as written.

See also: [[Gotchas]], [[Index]].
