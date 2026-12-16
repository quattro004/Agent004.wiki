<!--meta
type: concept
status: current
updated: 2026-12-16
verified: 2026-11-16
sources:
  - .specify/memory/constitution.md
  - packages/infra/lib/agent-stack.ts
  - packages/infra/lib/ops-stack.ts
  - packages/agent/Dockerfile
  - pnpm-workspace.yaml
related: [Concept-Budget-Ceiling, Concept-Personality-Gate, Concept-Graceful-Degradation, Component-Agent-Runtime, Component-Infra-Stacks]
-->

# Observability

Constitution principle P9 requires trace-first development: if production
behavior cannot be seen in traces, metrics, or logs, it must not ship. Every
user-visible latency target needs a trace span, and personality or cost
regressions must be diagnosable from telemetry without reproducing a demo.

## Adopted tracing setup (ADOT + Transaction Search)

- `packages/agent` uses `@aws/aws-distro-opentelemetry-node-autoinstrumentation`
  started via `node --require …/register dist/index.js`. Manual ESM API spans
  reach ADOT's `NodeTracerProvider` (only `require()`-patching
  auto-instrumentation is lost under ESM).
- Keep `@opentelemetry/api` at ADOT's exact pin (`pnpm peers check` must stay
  clean); a newer minor's `getGlobal` rejects an older global and silently
  no-ops spans.
- `RUNTIME_CONFIG` in `agent-stack.ts` pins five variables (tested in
  `agent-stack.test.ts`):
  - `AGENT_OBSERVABILITY_ENABLED=true`
  - `OTEL_INSTRUMENTATION_GENAI_CAPTURE_MESSAGE_CONTENT=false` (friends'
    messages are personal data)
  - `OTEL_LOGS_EXPORTER=none` and `OTEL_METRICS_EXPORTER=none`
  - `UNIFIED_TRACES_DESTINATION_ENABLED=false`
- `OpsStack.enableTransactionSearch()` creates the X-Ray resource policy,
  `CfnTransactionSearchConfig`, and a retention-only `PutRetentionPolicy` call
  keeping `aws/spans` for 14 days. Live span delivery is unverified until T174.

## Operational invariants and traps

- **Never declare the `aws/spans` log group:** X-Ray creates it and `aws/` names
  are reserved; declaring an `AWS::Logs::LogGroup` or using `LogRetention`
  fails Transaction Search setup.
- **Set 14-day retention everywhere — including CDK-internal Lambdas:** Lambda
  creates never-expiring `/aws/lambda/<name>` groups by default, including for
  CDK's `crossRegionReferences` custom-resource providers. Model-invocation
  logging stays off.
- **HTTP 200 does not prove tool health:** tool corruption can return healthy
  transport metrics while degrading answers ([[Decision-Testing-Strategy]]).
  Observe tool outcomes and validation alongside latency.
- **No secrets or personal data in logs:** never log credentials, account IDs,
  or friends' message text.

See also: `.specify/memory/constitution.md`, [[Concept-Budget-Ceiling]],
[[Concept-Personality-Gate]], [[Concept-Graceful-Degradation]],
[[Source-AWS-Infrastructure-Pricing]].
