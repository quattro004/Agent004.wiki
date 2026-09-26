<!--meta
type: guide
status: current
updated: 2026-09-26
verified: 2026-09-26
sources:
  - docs/llm-wiki-plan.md@3de6dca
  - README.md
related: [Index, Wiki-Conventions, Gotchas, Guide-Wiki-Contributing, Log]
-->

# Max Height — Project Wiki

**Max Height** is a non-commercial fan project: an interactive AI character you
talk to in your browser. Open the page, click "Turn on the TV," and a stylized
talking head greets you from inside a glitchy CRT monitor.

This wiki is the **current-state truth** for the project. The `specs/` directory
remains the point-in-time contract for the work that produced it; the
constitution remains supreme over both.

## Start here

- **[[Index]]** — every page, grouped. Read this first.
- **[[Gotchas]]** — the traps. Read this before you lose an hour to one.
- **[[Wiki-Conventions]]** — the rules for writing here. Read before editing.
- **[[Guide-Wiki-Contributing]]** — how to edit, and why edits are live.
- **[[Log]]** — what changed on this wiki, and when.

## Editing this wiki

Wiki edits are **live** — there is no branch, no pull request and no CI. If you
are editing in the browser, you are bypassing `wiki:lint`. Please read
[[Guide-Wiki-Contributing]] first. It takes two minutes.

This wiki is **public**. Never write a credential or an AWS account ID here, and
never write "Max Headroom" in project copy — the project is called
**Max Height**. See [[Concept-IP-And-Legal-Posture]] and
[[Concept-Credential-Hygiene]].

## The shape of the project

```mermaid
graph TD
  Browser[Browser · React + Vite] -->|WebSocket| API[API Gateway]
  API --> Agent[Strands agent on AgentCore Runtime]
  Agent --> Bedrock[Amazon Bedrock]
  Agent --> Memory[AgentCore Memory]
  Browser --> Polly[Amazon Polly · TTS]
  Browser --> AudioChain[Audio chain · stutter, EQ, pitch, static]
```

- [[Feature-Max-Height-Core]] — the experience as built.
- [[Component-Frontend-App]] — the browser app.
- [[Component-Agent-Runtime]] — the agent.
- [[Component-Infra-Stacks]] — the AWS CDK stacks.
- [[Guide-Local-Setup]] — get it running.

## The governing rules

The constitution (`.specify/memory/constitution.md`) is supreme and is never
amended by this wiki. Each principle has a `Concept-` page that summarizes it
and links back:

[[Concept-Cloud-Only-Inference]] ·
[[Concept-Budget-Ceiling]] ·
[[Concept-Personality-Gate]] ·
[[Concept-IP-And-Legal-Posture]] ·
[[Concept-Supply-Chain-Discipline]] ·
[[Concept-Graceful-Degradation]] ·
[[Concept-Observability]] ·
[[Concept-Testing-And-TDD]] ·
[[Concept-Credential-Hygiene]]

## Changing something

Small change to existing behavior, a bug fix, tooling or docs? Work from the
relevant `Feature-*` page plus a GitHub issue — no spec, no feature branch.

New capability, new AWS resource, or a constitution check needed? Use Spec Kit.

The full rule is in [[Wiki-Conventions]].
