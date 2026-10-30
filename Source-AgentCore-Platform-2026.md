<!--meta
type: source
status: current
updated: 2026-10-30
verified: 2026-10-01
sources:
  - https://aws.amazon.com/blogs/machine-learning/
  - https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/what-is-bedrock-agentcore.html
  - packages/infra/lib/agent-stack.ts
related: [Decision-AgentCore-Runtime-V2, Component-Agent-Runtime, Concept-Budget-Ceiling, Source-AgentCore-Pricing, Source-AgentCore-Web-Search-Tool, Source-AgentCore-Evaluations, Source-Strands-Harness-Docs, Index]
-->

# Source: AgentCore platform, 2026

What Amazon Bedrock AgentCore offers as of 2026-09-29. Recorded because the
service catalog has grown well beyond the three or four components the wiki
knew about when [[Decision-AgentCore-Runtime-V2]] was written, and an
architecture re-evaluation needs the current shape rather than the remembered
one.

## The catalog now

| Service | What it does | Our status |
| --- | --- | --- |
| **Runtime** | Serverless agent hosting on a microVM | V2 **accepted target**, not built in CDK or verified deployed (T152) |
| **Harness** | Managed agent loop, now GA | Not used |
| **Memory** | Short- and long-term agent memory | Declared, **not built** (C4) |
| **Gateway** | Turns APIs and tools into MCP endpoints | Not used |
| **Identity** | Agent identity and token exchange | Not used |
| **Code Interpreter** | Sandboxed code execution | Not used |
| **Browser** | Managed headless browser | Not used |
| **Observability** | Tracing and logging, at CloudWatch rates | Partial |
| **Policy** | Authorization for agent actions | Not used |
| **Evaluations** | Built-in and custom agent evaluation | Researched, not adopted: [[Source-AgentCore-Evaluations]] |
| **Optimization** | Insights, recommendations, A/B testing | Not used |
| **Payments** | Agent-initiated payments | Not applicable |
| **Registry** | Agent and tool discovery | Not used |

**AgentCore Harness is not the Strands harness and not the Strands Harness
SDK.** Three different things now share the word. See
[[Source-Strands-Harness-Docs]], [[Source-Strands-Harness-SDK-Docs]] and
[[Gotchas]].

## Things that did not exist in our design conversation

- **Managed web search** attached to a Gateway — see
  [[Source-AgentCore-Web-Search-Tool]].
- **Bedrock Managed Knowledge Base on AgentCore**, exposed as an agentic
  retriever rather than a query API.
- **Policy with Bedrock Guardrails integration at the gateway layer** (GA),
  using a Cedar-compatible policy language called Dogwood. Guardrails enforced
  at the gateway rather than inside the agent is a different enforcement point
  from the one we assumed.
- **The optimization loop**: failure, intent and trajectory Insights (preview),
  with Recommendations and A/B testing GA.
- **AgentCore Payments**, plus WAF-based AI traffic monetization. Not relevant
  to a non-commercial fan project, noted only so it is not mistaken for
  something we must consider.

## Why this matters to us

Most of these are not things we should adopt. A friends-and-family project on a
$10/month ceiling should be suspicious of a thirteen-service platform, and every
line item has a rate attached — see [[Source-AgentCore-Pricing]].

The catalog describes AWS capabilities; it is not an inventory of deployed
services. `packages/infra/lib/agent-stack.ts` constructs neither Runtime nor
Memory. The Node agent has a V2-ready warm-up path, but that does not prove a
V2 resource exists in AWS. No deployed-account audit was performed.

The genuinely relevant observations are narrower:

1. **Memory is still unbuilt (C4)**, and there are now two credible ways to do
   it — AgentCore Memory, or Strands' own `SessionManager` with an S3 storage
   backend. The overlap is unresolved and should be decided explicitly. A
   bridge also exists: Strands documents an `AgentCoreMemorySessionManager`
   for Python, and the TypeScript `bedrock-agentcore` 0.4.5 package exports a
   `memory/strands` integration whose API is unread. Whichever is chosen
   inherits Strands' **single-writer** session semantics — see
   [[Source-Strands-Harness-Docs]]. AgentCore Memory's built-in strategies
   also run inference cross-Region; see [[Source-AgentCore-Long-Term-Memory]].
2. **Harness going GA** means the managed agent loop is now a real alternative
   to running the Strands loop ourselves. We have reasons to keep control of the
   loop; they should be restated rather than assumed.
3. **Guardrails can be enforced at the gateway**, which is a different
   architectural position than enforcing them in the agent.

See also: [[Decision-AgentCore-Runtime-V2]], [[Source-AgentCore-Pricing]],
[[Index]].
