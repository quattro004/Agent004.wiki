<!--meta
type: source
status: current
updated: 2026-10-11
verified: 2026-09-29
sources:
  - https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/gateway-web-search-tool.html
  - https://aws.amazon.com/bedrock/agentcore/pricing/
  - https://developers.google.com/custom-search/v1/overview
  - specs/003-architecture-review/research.md@b3b2c23
related: [Component-Agent-Runtime, Concept-Budget-Ceiling, Source-AgentCore-Pricing, Source-AgentCore-Platform-2026, Source-Spec-003, Index]
-->

# Source: AgentCore Web Search tool

A fully managed, MCP-compliant web search tool attached to an AgentCore Gateway.
Read on 2026-09-29. Recorded because it is a **direct alternative** to the
hand-rolled `packages/agent/src/tools/webSearchTool.ts`.

## How it works

Attached to a Gateway with `connectorId: "web-search"`. Agents then discover it
through MCP `tools/list` and call it through `tools/call` — no bespoke client
code, because the agent already speaks MCP.

Input schema:

| Field | Constraint |
| --- | --- |
| `query` | Required, ≤ 200 characters |
| `maxResults` | 1–25, default 10 |
| `filters.domainFilter` | Include or exclude, ≤ 100 domains each (connector 1.2.0+) |
| `filters.publishedDateFilter` | ISO-8601 `from` / `to` (connector 1.2.0+) |

Backed by an Amazon-operated index of tens of billions of documents plus a
knowledge graph, and it performs semantic snippet extraction rather than
returning raw result blobs.

## Why it is interesting to us

Our current tool calls **Google Custom Search** with `SEARCH_API_KEY` and
`SEARCH_ENGINE_ID`. Comparing the two:

| | Current (Google CSE) | AgentCore Web Search |
| --- | --- | --- |
| Egress | Third-party | **Queries never leave AWS** |
| Credentials | Two secrets we hold and rotate | IAM, via the Gateway |
| Integration | Hand-written tool | MCP discovery |
| Cost | Free tier, then Google's rates | **$7.00 / 1,000 queries** |
| Result quality | Raw CSE results | Semantic snippet extraction |

The first two rows are the constitution P11 argument: fewer third-party
dependencies, fewer long-lived secrets in our custody.

The cost row is the counter-argument, and it is a strong one. At
[[Concept-Budget-Ceiling]]'s $10/month, **1,000 searches would consume 70% of
the entire budget**. Google CSE's free tier currently costs us nothing.

## The Google API is closing (spec 003 finding N4)

Google's [Custom Search JSON API overview](https://developers.google.com/custom-search/v1/overview),
read 2026-10-11, says the API is discontinued on **January 1, 2027** and is
**not available for new customers**. That changes the comparison above:

- The free tier is not an option that lasts. `webSearchTool.ts:40` calls the
  API directly, so the tool stops working within months of a first deployment.
- A builder without an existing key cannot get one at all, so whether the
  first deployment has web search depends on whether a key already exists.

Spec 003 leaves the replacement out of scope and names this tool as the
candidate, not adopted. See [[Source-Spec-003]].

## Not a recommendation

This page records an option, not a decision. The trade is a real one — better
privacy posture and less credential handling, against a materially worse cost
profile for a friends-and-family project whose whole budget is $10.

Any switch needs a per-session search cap decided first, which makes it spec
work rather than a refactor. See [[Concept-Budget-Ceiling]].

See also: [[Component-Agent-Runtime]], [[Source-AgentCore-Pricing]], [[Index]].
