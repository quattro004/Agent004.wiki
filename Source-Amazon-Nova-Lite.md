<!--meta
type: source
status: current
updated: 2026-12-13
verified: 2026-10-29
sources:
  - https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-amazon-nova-2-lite.html
  - https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-amazon-nova-lite.html
  - https://aws.amazon.com/blogs/machine-learning/migrate-from-amazon-nova-1-to-amazon-nova-2-on-amazon-bedrock/
  - https://aws.amazon.com/bedrock/pricing/
  - specs/003-architecture-review/research.md@88812d1
related: [Decision-LLM-Model-Selection, Concept-Budget-Ceiling, Source-Bedrock-Model-Lifecycle, Source-Nova-Sonic, Component-Agent-Runtime, Source-Spec-003]
-->

# Source: Amazon Nova Lite

Amazon's own low-cost multimodal text model family, read 2026-09-29. Researched
as a possible alternative to Claude Haiku 4.5 in
[[Decision-LLM-Model-Selection]]. **Nothing has been adopted** — the analysis
section is flagged as analysis.

## Two generations

| | Nova Lite | Nova 2 Lite |
| --- | --- | --- |
| Model launch | 2024-12-05 | 2025-12-02 |
| Context window | 300K tokens | **1M tokens** |
| Max output | 5K tokens | **64K tokens** |
| Knowledge cutoff | Oct 2024 | Oct 2025 |
| Extended thinking | No | **Yes** |
| Built-in tools | No | **Yes** |
| Lifecycle | Active | Active |

Both are **Active**. Nova Lite v1's card says *EOL no sooner than 2025-12-05*,
a floor it passed nearly ten months ago without being retired — the clearest
available demonstration of the point made on [[Source-Bedrock-Model-Lifecycle]]
that these dates are floors, not schedules.

One discrepancy worth knowing: the model card gives Nova Lite v1 a **5K** max
output, while AWS's own Nova 1 → Nova 2 migration post tabulates it as **10K**.
Nova 2 Lite is likewise **64K** on the card and **65K** in the post. Neither
affects us — our reply cap is `maxTokens: 250` — but do not quote either number
without re-checking.

## Which one a Free-plan account can call

Spec 003's plan read both model cards on 2026-10-11 (discrepancy D2). They
differ in a way the pricing tables hide:

| | Nova Lite (v1) | Nova 2 Lite |
| --- | --- | --- |
| In-Region on `bedrock-runtime` | **Yes**, `amazon.nova-lite-v1:0` | **No**, cross-Region inference only |
| Guardrails on that path | Listed on the card | — |
| Usable on the AWS Free plan | **Yes**: spike S0-6 succeeded on 2026-10-29 | **No**: S0-5 returned `ValidationException` on 2026-10-29 |

The Free plan supports no cross-Region inference (see
[[Decision-LLM-Model-Selection]]), so Nova 2 Lite is not an option for this
account. Spike S0 confirmed it: called by its bare ID, Nova 2 Lite fails with
"on-demand throughput isn't supported. Retry your request with the ID or ARN
of an inference profile". The pricing below prices it under Global
Cross-region Inference, a path we cannot use. Spec 003's D2 had claimed an
in-Region ID, `amazon.nova-2-lite-v1:0`; the model card and S0 refute it.

Nova Lite v1 is therefore the Amazon candidate in spec 003's model choice, and
the evaluation for #50 moved to it. After S0 it is the **only** eligible
candidate: both Claude in-Region paths returned "not available for this
account". It still has to clear the personality gate,
and adopting it needs a constitution amendment, because it is not Haiku-class.
Its prices were not read here. See `specs/003-architecture-review/`.

**This eligibility is temporary.** The Free plan expires in December 2026,
and the builder ruled on 2026-10-30 that it rejects nothing
([[Decision-AWS-Account-Plan]]). After the upgrade, Nova 2 Lite is callable
through an inference profile. It then competes with Nova Lite v1 on price and
on the golden set, not on eligibility.

## What Nova 2 Lite adds

From AWS's migration guidance, the Nova 2 generation is explicitly aimed at
agentic workloads:

- **Extended thinking** with a `reasoningConfig` parameter taking `low`,
  `medium` or `high` effort.
- **Native tool use**, including **MCP server support** and parallel tool
  chaining.
- **Built-in web grounding** for real-time information **with citations**.
- **Built-in code interpreter** executing Python directly.

Input modalities are text, image and video. Unlike Nova 2 Omni, Nova 2 Lite
does **not** take audio — it is a text model, not a speech one. For the
speech-to-speech option see [[Source-Nova-Sonic]].

## Pricing

Read from the AWS Bedrock pricing page on 2026-09-29, Global Cross-region
Inference, Standard tier. The tables render client-side and had to be read in a
browser.

**Nova 2 Lite is priced identically in `us-east-1` and `us-west-2`** — unlike
the Anthropic table, where one cell differs. Per 1M tokens:

| Model | Input | Output |
| --- | --- | --- |
| **Nova 2 Lite** | **$0.30** | **$2.50** |
| Nova 2 Omni (Preview) | $0.30 text / $1.00 audio | $2.50 text / $40.00 image |
| Nova 2 Pro (Preview) | $1.25 | $10.00 |

A footnote states **cache read input tokens cost 75% less than the on-demand
input price**, putting Nova 2 Lite cache reads at about **$0.075 / 1M**.

### Against the incumbent

| Per 1M tokens | Nova 2 Lite | Claude Haiku 4.5 | Ratio |
| --- | --- | --- | --- |
| Input | $0.30 | $1.00 | **3.3x cheaper** |
| Output | $2.50 | $5.00 | **2x cheaper** |
| Cache read | ~$0.075 | $0.20 (Oregon) | ~2.7x cheaper |
| Context | 1M | 200K | 5x larger |

## Analysis

*Analysis, not fact. Nothing here has been decided.*

### The token saving is real but small in context

Cheaper per token is not the same as cheaper per month. R0 puts the LLM at
about **$0.003 per turn**, but its **$0.011 all-in** denominator counted
only one of the two billed Polly calls. Under R0's 500-character average
reply, the corrected illustrative pre-free-tier total is **~$0.019/turn**;
if the account qualifies for unused Neural free tier, the Polly line can
instead be zero. Applying the ratios above might reduce the LLM line to
around **$0.001**, but the percentage of real monthly spend is **unknown**
without traffic, input/output split, free-tier usage, and other AWS costs.
See [[Decision-LLM-Model-Selection]] and #47; #50 owns evaluation, not adoption.

The recomputation needs R0's input/output token split to be exact; the range
above brackets it rather than pretending to precision.

### The built-in tools are the more interesting part

Nova 2 Lite ships **web grounding with citations** and a **code interpreter**,
and speaks MCP natively. This project currently carries `newsTool`,
`weatherTool` and `webSearchTool` as hand-written tools against external APIs.
Built-in grounding overlaps at least the search path outright.

Removing an external API dependency is worth more than the token savings: it
deletes a credential, a failure mode, and a rate limit. It also interacts with
[[Source-AgentCore-Web-Search-Tool]], which is a *different* way to reach the
same outcome and costs $7.00 per 1,000 queries — a figure that already worries
[[Concept-Budget-Ceiling]].

### Billing attribution differs, and that is a small win

Claude is a third-party model billed **through AWS Marketplace**: charges
appear under the model provider, not under Amazon Bedrock, in Cost Explorer.
Nova is Amazon's own, so it bills under Bedrock directly. Our account-wide
budget catches either, but diagnosing a spend spike is simpler when everything
groups under one service.

### What would have to be proved first

Cost is the easy part. The risk is the **character**, which is the actual
product. The personality gate in `packages/agent/src/evaluations/` encodes what
"sounding like Max Height" means, and it was tuned against Claude. A model swap
has to clear that gate, not just the budget.

**First character evidence (2026-12-06).** A golden-set smoke run on the `us.`
Nova 2 Lite profile cost about 3.7x less than Haiku 4.5 for the same 55 cases
and, with the shorter v3 prompt, never hit the 250-token cap. It was weaker in
character: it copied the prompt's example wording, overused stutters, opened
most replies the same way, and gave thin technical answers. See
[[Source-Golden-Set-Smoke-Runs]]. That is input to the model review (T152),
not a verdict.

Two further unknowns before this could be taken seriously:

- **Guardrails support** on `bedrock-runtime` for Nova 2 Lite is unverified
  here. Claude Haiku 4.5 has it; Nova Sonic does not.
- **Prompt-cache mechanics** — the 75% figure is published, but the minimum
  checkpoint size that applies to Nova is not something we have read. The
  equivalent Claude question is issue **#49**.

### Where it belongs

Swapping the model changes the model, the cost model, and possibly deletes two
tools. That trips the Spec Kit triggers, so it is input to the architecture
re-evaluation rather than a change to make inline. Tracked as issue **#50**,
which scopes the evaluation and pairs it with **#42** — the personality gate's
architecture should not be settled against Claude and then have the model
changed underneath it.
