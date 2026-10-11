<!--meta
type: concept
status: current
updated: 2026-10-11
verified: 2026-10-11
sources:
  - .specify/memory/constitution.md
  - packages/infra/lib/agent-stack.ts
  - packages/infra/lib/budget-stack.ts
  - https://aws.amazon.com/blogs/compute/optimizing-your-aws-lambda-costs-part-2/
related: [Source-Constitution, Concept-Budget-Ceiling, Concept-Personality-Gate]
-->

# Observability

Observability is constitution principle P9. If production behavior cannot be
seen in traces, metrics, or logs, it must not ship.

The constitution requires trace-first development:

- AgentCore Observability must be wired before the second feature.
- Every user-visible latency target must have a corresponding trace span.
- Personality regressions must be diagnosable from traces and logs without
  requiring a reproduction.

The quality gate repeats the rule: trace spans must exist for every
user-visible latency path before the feature ships.

For code, this means new behavior needs instrumentation at the same time as the
behavior itself. Do not add an agent step, TTS operation, WebSocket path,
fallback state, or user-visible latency budget without a way to see it in
production.

Useful implementation questions:

- Can a developer tell where time was spent for this user-visible action?
- Can a failed cloud call be distinguished from a client capability failure?
- Can a personality regression be tied back to prompts, tools, or agent state?
- Can cost-relevant usage be correlated with the session path that caused it?

Observability is the debugging substitute for a larger QA and operations team.
It supports [[Concept-Budget-Ceiling]] by making expensive paths visible, and it
supports [[Concept-Personality-Gate]] by making behavior regressions traceable
instead of anecdotal.

## Retention and cost gap before the first deployment

Neither the WebSocket Lambda in `agent-stack.ts` nor the hard-stop Lambda in
`budget-stack.ts` declares a log group or sets log retention. The CDK stacks do
not set retention for any log destination. [AWS documents](https://aws.amazon.com/blogs/compute/optimizing-your-aws-lambda-costs-part-2/)
that CloudWatch Logs retains Lambda logs indefinitely by default and charges
for storage; ingestion can also cost money. This is a **latent deployment
gap**, not a claim that any logs already exist: nothing has been deployed.
Retention and logging levels need deliberate choices that preserve P9's
traceability and P2's budget. Spec 003 FR-022 requires explicit retention for
every log destination and a recorded decision on billed observability and
model-invocation logging; it does not yet specify a retention period. See
[[Component-Infra-Stacks]].

## Shipping checklist

A feature is not observable merely because it logs errors. Before shipping,
confirm:

- The start and end of the user-visible path are represented.
- Slow paths can be separated from failed paths.
- Cloud calls, fallback decisions, and user-visible state changes can be
  correlated.
- Cost-relevant operations have enough context to explain spend.
- Each log destination has an explicit retention period and its cost is included
  in the deployment's projection.
- Logs do not contain credentials, account identifiers, or secret-bearing URLs.

Prefer structured events and spans over prose-only logs. Prose helps humans,
but structured fields let a future agent or dashboard answer "what changed?"
without rereading every transcript.

If instrumentation would expose sensitive data, fix the data shape rather than
dropping the telemetry.

See also: [[Source-Constitution]], [[Concept-Graceful-Degradation]].
