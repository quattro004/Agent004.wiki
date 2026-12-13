<!--meta
type: guide
status: current
updated: 2026-11-15
verified: 2026-10-01
sources:
  - docs/llm-wiki-plan.md@3de6dca
related: [Home, Wiki-Conventions, Gotchas, Log]
-->

# Index

Every page on this wiki. Read this first; drill in from here.

## Spine

- [[Home]] — entry point.
- `_Sidebar` — navigation, shown on every page.
- **Index** — this page.
- [[Log]] — append-only record of wiki changes.
- [[Wiki-Conventions]] — the schema: naming, metadata, workflows, content rules.
- [[Gotchas]] — curated index of traps.

## Concepts — cross-cutting principles

- [[Concept-Cloud-Only-Inference]] — P1. No on-device AI.
- [[Concept-Budget-Ceiling]] — P2. The $10/month hard cap.
- [[Concept-Personality-Gate]] — P3 and P5. Personality-first, no real-time judge.
- [[Concept-IP-And-Legal-Posture]] — P4 and P7. Naming, likeness, audience.
- [[Concept-Supply-Chain-Discipline]] — P6. Dependencies, pinning, lockfiles.
- [[Concept-Graceful-Degradation]] — P8. Every path has a fallback.
- [[Concept-Observability]] — P9. Instrument before you ship.
- [[Concept-Testing-And-TDD]] — P10. Red, green, refactor.
- [[Concept-Credential-Hygiene]] — P11. No secrets, anywhere.

## Components — what the code actually is

- [[Component-Frontend-App]] — React + Vite app shell and routing of state.
- [[Component-Audio-Chain]] — main-thread glitch episodes (pitch jumps, replays, wobble) plus EQ; stutter worklet broken; production builds fail to load worklets.
- [[Component-Volume-Knob]] — the volume control component as it exists today.
- [[Component-CRT-Presentation]] — CRT frame, shader, static, avatar cyclers.
- [[Component-Speech-Input]] — microphone capture and speech recognition.
- [[Component-WebSocket-Transport]] — connection manager, reconnect, rate limit.
- [[Component-State-Stores]] — Zustand stores and their ownership boundaries.
- [[Component-Agent-Runtime]] — Strands agent, tools, memory, personality.
- [[Component-Infra-Stacks]] — the CDK stacks.

## Contracts — interfaces that must not drift

- [[Contract-WebSocket-API]]
- [[Contract-Message-Protocol]]
- [[Contract-Polly-TTS]]
- [[Contract-Greeting-Manifest]]
- [[Contract-Re-Engagement-Manifest]]

## Decisions — why it is the way it is

- [[Decision-LLM-Model-Selection]]
- [[Decision-AWS-Account-Plan]] — Free plan is temporary (expires December 2026); rejects nothing
- [[Decision-Strands-SDK]]
- [[Decision-AgentCore-Runtime-V2]] — V2 CDK **target**, not yet constructed or constitutionally reconciled
- [[Decision-Polly-Voice]] — schwa onsets with `rapid` pacing chosen and shipped; in-app listening still open
- [[Decision-Testing-Strategy]]
- [[Decision-Browser-TTS-Fallback]] — proposed browser speech; P1 conflict unresolved
- [[Decision-Dependency-Refresh]]
- [[Decision-Spec-Kit-Upgrade]] — upgraded to `v1.0.12`; `iterate` removed
- [[Decision-Wiki-As-Knowledge-Base]]
- [[Decision-Web-Search-Provider]] — `web_search` now calls AgentCore `InvokeWebSearch`; Google Custom Search dropped

## Features — current state of a capability

- [[Feature-Max-Height-Core]] — the core experience.
- [[Feature-Volume-Knob]] — volume control; specified, not yet built.

## Guides — how to do a thing

- [[Guide-Local-Setup]]
- [[Guide-Validation-Gate]]
- [[Guide-Deployment]]
- [[Guide-MCP-Servers]]
- [[Guide-Wiki-Contributing]]
- [[Guide-Spec-Kit-Iteration]] — changing spec artifacts without destroying them

## Sources — distilled raw material

Each page summarizes one immutable source so an agent can absorb it without
reading the original, while keeping a citable link back.

- [[Source-Constitution]]
- [[Source-Spec-001]]
- [[Source-Tasks-001]]
- [[Source-Quickstart]]
- [[Source-Spec-002]]
- [[Source-Spec-003]]
- [[Source-Agent-Infra-Deployment-Review]] — branch review, approved safety profile and committed foundation fixes; not deployed
- [[Source-Initial-Plan]]
- [[Source-Personality-Bible]]
- [[Source-Infra-Plan]]
- [[Source-Audio-Plan]] — greeting audio provenance; `rapid` stutter pacing chosen and regenerated
- [[Source-Image-Prompts]]
- [[Source-LLM-Wiki-Plan]]
- [[Source-LLM-Wiki-Pattern]] — the Karpathy idea file this wiki implements
- [[Source-AGENTS-md]] — the open `AGENTS.md` format: build commands belong in it; Copilot CLI reads it only at the git root and cwd
- [[Source-AgentCore-Bidirectional-Streaming]] — AWS native WebSocket and WebRTC; researched, **not adopted**
- [[Source-Strands-Harness-SDK-Docs]] — current `@strands-agents/sdk` docs, checked against the 1.19.0 typings; corrects the stale "hooks are observational" claim and the `limits` option names
- [[Source-AWS-Prescriptive-Guidance-Strands-Agents]] — AWS's framework overview, current TypeScript quickstart, and qualifications on provider, multi-agent, and tool claims
- [[Source-AWS-Open-Protocols-Strands-Agents-SDK]] — AWS's protocol map for MCP, A2A, AG-UI, and x402, with Python-example and pinned TypeScript SDK qualifications; **no adoption**
- [[Source-Strands-Harness-Docs]] — the pre-assembled `@strands-agents/harness` (0.1.x): every default and its bearing on the constitution; **not used**, open for the architecture review
- [[Source-AgentCore-Platform-2026]] — the expanded AgentCore service catalog
- [[Source-AgentCore-Pricing]] — published rate card, for checking designs against [[Concept-Budget-Ceiling]]
- [[Source-AWS-New-Account-Experience]] — AWS's new account type: projects, per-project **spend limits that pause at the cap** (minimum $20/month), Region pinned to `us-east-2` for US, and the cap-versus-Region trade-off; **no adoption**
- [[Source-AWS-Infrastructure-Pricing]] — Oregon infrastructure rates and ongoing allowances for T138; public price lists avoid client-rendered table gaps, without waiving human confirmation
- [[Source-AgentCore-Evaluations]] — managed LLM-as-judge agent evaluation; an alternative scorer for the golden set, **not adopted**
- [[Source-AWS-Pricing-Calculator]] — whole-stack estimates; the public calculator excludes Free Tier, so it prices **gross**. In-console bill estimates cost $2 each after five a month, and share links expire after a year
- [[Source-AgentCore-Long-Term-Memory]] — how extraction and consolidation work. The docs it links show **built-in strategies run inference cross-Region**, which conflicts with spec 003's in-Region rule. The INVALID-record claim is unconfirmed
- [[Source-AgentCore-Web-Search-Tool]] — managed web search; adopted for `web_search` (see [[Decision-Web-Search-Provider]])
- [[Source-Amazon-Polly]] — engines, rates, **free-tier expiry**, speech marks; voice/engine IAM condition keys are unsupported
- [[Source-Nova-Sonic]] — speech-to-speech; researched 2026-09-29, **not a Polly replacement**, nothing adopted. Nova 2.5 Sonic (October 2026) is the same price, but has **no model card yet** and falls under the newer lifecycle policy
- [[Source-Strands-Bidi-Agents]] — Strands' speech-to-speech `BidiAgent`, GA 2026-10-05: automates the 8-minute reconnect, echo cancellation and voice telemetry, but is **Python only**. The TypeScript SDK has none of it; **not adopted**
- [[Source-Strands-Decider]] — a 2B **decision model** that scores options instead of generating text, from Strands Labs (October 2026). It reopens P5's live-judge question and is pitched for guardrails. The latency headline is GPU-only: about **1.6 s** on CPU. Python client only; **not adopted**
- [[Source-Amazon-Nova-Lite]] — Amazon's own cheap text model; 3.3x cheaper than Haiku with built-in web grounding; Nova 2 Lite smoke-tested 2026-12-06, not yet reviewed (T152)
- [[Source-Golden-Set-Smoke-Runs]] — first live golden-set runs (2026-12-06): reply length, Haiku vs Nova 2 Lite cost, noisy checks
- [[Source-Bedrock-Model-Lifecycle]] — Active/Legacy/EOL, why "EOL no sooner than" is a floor, and how a Legacy model **gets more expensive**
- [[Source-Lambda-Web-Functions]] — Lambda's new port-listening HTTP form factor (Node.js 24, Arm64, SSE, CloudFront OAC, **no session affinity**). A better Q4 fallback than a hand-built streaming proxy; as an AgentCore replacement it is simpler to deploy and priced like committed V2 (about 22% under on-demand), but memory bills for the whole life of a fixed 2 GB environment. **Not adopted**
- [[Source-AWS-Emulator]] — AWS's free local emulator of the AWS APIs, GA 2026-11-11. Its `v1.0.322` scores are a historical snapshot; separate FIS, SSM Automation/Parameter Store, and sample AgentCore-runtime tests make a local resilience spike plausible, but the complete workflow is unverified. **Not adopted**
- [[Source-AWS-AgentCore-Resilience-Testing]] — AWS FIS + SSM faults inside a deployed Strands/AgentCore runtime; shows why tool-result corruption needs behavior-level tests and observability. Python example, **not adopted**; emulator can test some individual APIs, but not the exact combined flow
