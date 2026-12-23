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
- [[Component-Release-Workflow]] — draft: the continuous-delivery workflow on PR #125 (disabled until the pilot) and the traps its review found.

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

## Sources — external reference material

External material (AWS/SDK docs, pricing, upstream behavior) still referenced by
an active Decision or Component. In-repo files are linked directly from the
owning page rather than summarized here.

- [[Source-LLM-Wiki-Pattern]] — the Karpathy idea file this wiki implements
- [[Source-Strands-Harness-SDK-Docs]] — current `@strands-agents/sdk` docs, checked against the 1.19.0 typings; corrects the stale "hooks are observational" claim and the `limits` option names
- [[Source-AgentCore-Pricing]] — published rate card, for checking designs against [[Concept-Budget-Ceiling]]
- [[Source-AWS-Infrastructure-Pricing]] — Oregon infrastructure rates and ongoing allowances for T138; public price lists avoid client-rendered table gaps, without waiving human confirmation
- [[Source-AgentCore-Long-Term-Memory]] — how extraction and consolidation work. The docs it links show **built-in strategies run inference cross-Region**, which conflicts with spec 003's in-Region rule. The INVALID-record claim is unconfirmed
- [[Source-AgentCore-Web-Search-Tool]] — managed web search; adopted for `web_search` (see [[Decision-Web-Search-Provider]])
- [[Source-Amazon-Polly]] — engines, rates, **free-tier expiry**, speech marks; voice/engine IAM condition keys are unsupported
- [[Source-Amazon-Nova-Lite]] — Amazon's own cheap text model; 3.3x cheaper than Haiku with built-in web grounding; Nova 2 Lite smoke-tested 2026-12-06, not yet reviewed (T152)
- [[Source-Bedrock-Model-Lifecycle]] — Active/Legacy/EOL, why "EOL no sooner than" is a floor, and how a Legacy model **gets more expensive**
