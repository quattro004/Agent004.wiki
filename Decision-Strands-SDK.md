<!--meta
type: decision
status: current
updated: 2026-09-26
verified: 2026-09-26
sources:
  - specs/001-max-height-ai-character/research.md
  - specs/001-max-height-ai-character/plan.md
  - docs/infra-plan.md
related: [Decision-LLM-Model-Selection, Decision-AgentCore-Runtime-V2, Component-Agent-Runtime, Concept-Supply-Chain-Discipline]
-->

# Decision: Strands SDK

## Context

Max Height is a TypeScript monorepo: React/Vite frontend, TypeScript agent, and
CDK infrastructure. The agent needs Bedrock access, tool calling, streaming
tokens, and testable post-processing for the persona described by
[[Feature-Max-Height-Core]].

`research.md` R1 records a TypeScript-first choice: use the Strands Agents
TypeScript SDK instead of switching the agent to Python or manually assembling a
Bedrock orchestration layer. That keeps shared types and tooling aligned across
the repo.

## Decision

Use **`@strands-agents/sdk`** for the Max Height agent.

Concrete source values:

| Item | Source value |
| --- | --- |
| Package | `@strands-agents/sdk` |
| Planned version in `plan.md` | `1.4.0` |
| Refreshed version in `research.md` R15 | `1.15.0` |
| Runtime language | TypeScript on Node.js 24 LTS |
| Streaming API shape | `agent.stream()` async generator |
| Tool definition pattern | `tool()` factory with Zod schemas |
| Zod policy | Force a single Zod 4 line via `pnpm-workspace.yaml` overrides |

Use the SDK for agent core behavior and tool binding. Do not rely on Strands
hooks to modify text mid-stream: R1 says hooks are observational, not
interceptive. Stutter injection and personality cleanup therefore run as
post-processing on complete response text.

Agent deployment is separate from SDK selection. Runtime deployment follows
[[Decision-AgentCore-Runtime-V2]]: the AgentCore CLI owns the runtime, while CDK
owns surrounding infrastructure.

## Consequences

The agent stays in the same language and package-management ecosystem as the
frontend. This supports shared contracts such as [[Contract-Message-Protocol]]
and makes the testing strategy on [[Decision-Testing-Strategy]] simpler.

The decision also creates a supply-chain obligation: Zod peer conflicts must be
resolved explicitly and centrally. R1 warns that pnpm reads overrides only from
`pnpm-workspace.yaml`; putting overrides in root `package.json` is a no-op under
pnpm 11. That trap belongs with [[Concept-Supply-Chain-Discipline]].

The SDK is not a substitute for runtime readiness. Snapshot safety, platform V2,
and deployment polling remain separate operational concerns.

## Alternatives considered

| Alternative | Rejected because |
| --- | --- |
| LangChain.js | Heavier, less type-safe, leaky abstractions for this use case. |
| Direct Anthropic or Bedrock SDK | More control, but manual orchestration and no agent framework. |
| Python Strands SDK | More mature ecosystem, but breaks the TypeScript monorepo architecture. |

## Status/verification

Verified against `research.md`, `plan.md`, and `docs/infra-plan.md` on
2026-09-26. The source set contains stale AgentCore CLI package naming in some
places; follow [[Decision-AgentCore-Runtime-V2]] before installing deployment
tooling.
