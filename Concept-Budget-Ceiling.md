<!--meta
type: concept
status: current
updated: 2026-09-29
verified: 2026-09-29
sources:
  - .specify/memory/constitution.md
related: [Source-Constitution, Concept-Cloud-Only-Inference, Concept-Credential-Hygiene, Source-AgentCore-Pricing, Component-Agent-Runtime]
-->

# Budget Ceiling

Budget ceiling is constitution principle P2. The budget is not guidance, a
target, or a monthly hope; it is a hard project rule.

The constitution sets the concrete limit at **$10/month** and requires automated
enforcement:

- AWS Budgets email alarms must fire at **$5** and **$8**.
- A hard-stop mechanism must activate at **$10**, such as disabling the Cognito
  guest role.
- A per-session token cap must be enforced.
- No feature ships without a documented cost model.

The quality gate adds another concrete threshold: every feature must include a
cost estimate before implementation begins, and any feature that pushes the
projected monthly total above **$8** must include a mitigation plan.

For someone writing code, this changes what "done" means. A new agent call,
TTS path, memory operation, hosted asset workflow, or AWS resource is not just a
technical change; it is a cost-model change. The implementation must preserve
the cap, expose enough telemetry to prove usage, and fail closed before runaway
spend.

This is why [[Concept-Cloud-Only-Inference]] centralizes AI work on AWS: one
path can be metered and stopped. It is also why [[Concept-Credential-Hygiene]]
avoids credential mechanisms that create unnecessary account-level cost or
blast radius.

Practical rules:

- Do not add a recurring cloud resource without an explicit cost model.
- Do not bypass per-session limits for convenience in tests or demos.
- Do not treat free-tier assumptions as permanent facts; verify them before
  acting.
- Prefer mechanisms that can be disabled automatically when the cap is reached.

The project is a personal, non-commercial fan project. Budget control is a
product requirement, not an afterthought.

## What to watch in reviews

Budget risk is not limited to obvious infrastructure. Reviewers should look for:

- New model calls, retries, background jobs, or scheduled prompts.
- Longer prompts, larger context windows, or unbounded memory reads.
- TTS generation that can be repeated without a session cap.
- Hosted assets or logs whose storage grows without a lifecycle policy.
- Any test, demo, or script that can accidentally call paid cloud services.

If a feature is useful but pushes the projected monthly total above **$8**, the
mitigation plan must be written before implementation proceeds. If the hard cap
would be exceeded, the feature is out of scope until the design changes.

Cost estimates do not need false precision, but they do need enough detail for
another contributor to verify the assumption later.

## Published rates to check against

Until 2026-09-29 this page carried no numbers, so a design could not actually be
checked against the ceiling — only argued about. The AgentCore rate card now
lives on [[Source-AgentCore-Pricing]]. Three figures from it change how the
ceiling should be applied:

- **Web search costs $7.00 per 1,000 queries.** One thousand searches is 70% of
  the entire monthly budget. Any design putting search on a hot path needs a
  per-session cap decided up front, not added later.
- **Memory is the component most likely to breach $10.** AWS's own worked
  example — 100,000 short-term events, 10,000 stored records, 20,000 retrievals
  — comes to **$42.50/month**. The Memory construct is still unbuilt (deviation
  **C4**), so its sizing is a decision we still get to make deliberately.
- **Runtime v2 is not free.** It costs about **42% more CPU-hour and 79% more
  GB-hour than v1**. [[Decision-AgentCore-Runtime-V2]] chose v2 for fast cold
  starts without recording a premium, because the premium was not known here.

The corresponding unexploited saving: **Bedrock prompt caching**
(`cacheConfig: { strategy: 'auto' }`) is supported by the SDK and unused, while
our system prompt and tool definitions are resent on every turn. See
[[Source-Strands-Harness-SDK-Docs]].

The standing leak worth fixing first costs nothing to fix: the runtime never
cancels an invocation when a guest disconnects, so an abandoned turn bills to
completion. See [[Component-Agent-Runtime]].

See also: [[Source-Constitution]], [[Concept-Observability]],
[[Source-AgentCore-Pricing]].
