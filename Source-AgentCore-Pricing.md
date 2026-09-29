<!--meta
type: source
status: current
updated: 2026-09-29
verified: 2026-09-29
sources:
  - https://aws.amazon.com/bedrock/agentcore/pricing/
related: [Concept-Budget-Ceiling, Decision-AgentCore-Runtime-V2, Component-Agent-Runtime, Source-AgentCore-Platform-2026, Index]
-->

# Source: AgentCore pricing

Published rates for Amazon Bedrock AgentCore, read on 2026-09-29. Recorded here
because [[Concept-Budget-Ceiling]] commits us to a **$10/month** ceiling
(constitution P2) and, until now, the wiki held no numbers to check a design
against.

Rates are as published and vary by Region. **Re-verify before relying on any
figure for a decision** — this page is a snapshot, not a contract.

## Runtime

Billed per second with a one-second minimum, on a microVM.

| Component | v1 | v2 |
| --- | --- | --- |
| CPU | $0.0895 / vCPU-hour | $0.1276 / vCPU-hour |
| Memory | $0.00945 / GB-hour | $0.0169 / GB-hour |

A committed-baseline v2 rate of $0.0997 / vCPU-hour and $0.0132 / GB-hour is
announced as launching by October 2026.

**v2 costs roughly 42% more CPU and 79% more memory per hour than v1.** We
chose v2 in [[Decision-AgentCore-Runtime-V2]] for snapshot-backed fast cold
starts, and that decision never recorded a price premium because these figures
were not on the wiki. The choice may well still be correct — a scale-to-zero
service that starts often is exactly the workload snapshots pay off on — but it
should be held knowingly rather than by default.

v2 detail worth keeping:

- Idle memory is reclaimed after **120 seconds**.
- Memory billing has a **128 MB floor**.

## Web search

**$7.00 per 1,000 queries.**

At 1,000 searches this is **70% of the entire monthly ceiling**. Any design that
puts web search on a hot path needs an explicit cap. See
[[Source-AgentCore-Web-Search-Tool]].

## Gateway

| Item | Rate |
| --- | --- |
| API invocations | $0.005 / 1,000 |
| Search API | $0.025 / 1,000 |
| Tool indexing | $0.02 per 100 tools / month |
| VPC egress | $0.006 / GB |

## Identity

$0.010 per 1,000 token requests — but **free when used through Runtime or
Gateway**, which is how we would use it.

## Memory

| Item | Rate |
| --- | --- |
| Short-term events | $0.25 / 1,000 events |
| Long-term storage, built-in strategies | $0.75 / 1,000 records / month |
| Long-term storage, self-managed or override | $0.25 / 1,000 records / month |
| Retrieval | $0.50 / 1,000 retrievals |

**AWS's own worked example costs more than four times our entire budget:**
100,000 short-term events + 10,000 stored records + 20,000 retrievals =
**$42.50/month**. Memory sizing is therefore a first-class design constraint for
us, not a detail — and it bears directly on the unbuilt Memory construct tracked
as deviation **C4**.

## Evaluations

| Item | Rate |
| --- | --- |
| Built-in, input | $0.0024 / 1,000 tokens |
| Built-in, output | $0.012 / 1,000 tokens |
| Custom | $1.50 / 1,000 evaluations |
| Batch, input / output | $0.0018 / $0.009 per 1,000 tokens |

## Policy

| Item | Rate |
| --- | --- |
| Authorization request | $0.000025 each |
| Input tokens | $0.13 / 1,000 |
| Temporal policies | First 100 free |

## Registry

| Item | Rate |
| --- | --- |
| Records | First 5,000 free, then $0.40 / 1,000 |
| Search | First 1M free, then $0.020 / 1,000 |
| List + Get | First 2M free, then $0.004 / 1,000 |

## Observability and Optimization

- **Observability** is billed at standard CloudWatch rates.
- **Optimization**: Insights are free during preview; Recommendations are free;
  batch evaluations carry a 25% discount.

## What this changes

Three things the budget conversation did not previously have:

1. A **v1-versus-v2 premium** attached to a decision already taken.
2. A **hard number for web search** that makes a per-session cap unavoidable
   rather than prudent.
3. Evidence that **Memory is the most likely component to breach $10**, which
   argues for sizing it deliberately before building it.

See also: [[Concept-Budget-Ceiling]], [[Decision-AgentCore-Runtime-V2]],
[[Index]].
