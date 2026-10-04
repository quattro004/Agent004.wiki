<!--meta
type: source
status: current
updated: 2026-10-04
verified: 2026-10-04
sources:
  - https://docs.aws.amazon.com/prescriptive-guidance/latest/agentic-ai-frameworks/strands-agents.html
  - https://strandsagents.com/docs/user-guide/sdk/quickstart/typescript/index.md
  - https://strandsagents.com/docs/user-guide/sdk/agents/agent-loop/index.md
  - https://strandsagents.com/docs/user-guide/sdk/multi-agent/multi-agent-patterns/index.md
  - https://strandsagents.com/docs/user-guide/sdk/model-providers/index.md
  - https://strandsagents.com/docs/user-guide/sdk/tools/index.md
  - https://strandsagents.com/docs/user-guide/sdk/tools/vended-tools/index.md
related: [Decision-Strands-SDK, Source-Strands-Harness-SDK-Docs, Source-Strands-Harness-Docs, Source-AWS-Open-Protocols-Strands-Agents-SDK, Component-Agent-Runtime, Concept-Credential-Hygiene, Guide-MCP-Servers, Index]
-->

# Source: AWS Prescriptive Guidance - Strands Agents

Read 2026-10-04. This AWS article is a high-level framework overview, not a
versioned API reference or evidence that Max Height uses every capability it
describes. Its linked TypeScript quickstart and SDK concept pages were checked
for the distinctions below.

## What the AWS article says

AWS presents Strands Agents as an open-source, model-first SDK for building
autonomous agents. Its overview emphasizes a flexible framework that works
with AWS services and third-party components.

The article describes:

- **Agent loop:** the foundation model reasons, selects tools, and repeats the
  model/tool cycle until it can produce a final response.
- **Multi-agent patterns:** Swarm, Graph, and Workflow coordination.
- **Integrations:** Amazon Bedrock, AWS Lambda, AWS Step Functions, MCP, and
  third-party model APIs.
- **Model choice:** Anthropic Claude, Amazon Nova families on Bedrock, and
  other providers.
- **Modalities and tools:** text, speech, images, AWS interactions, and custom
  tools.

The suggested use cases include AWS-based workflows, systems needing
enterprise security or compliance, applications that need provider choice, and
automation that connects to existing AWS resources. These are positioning
claims, not a security or compliance assessment.

The article cites AWS Transform for .NET as a production example, describing
specialized agents that analyze legacy applications, plan modernization, and
make code transformations. This is the example as AWS reports it; this ingest
did not independently assess that service.

## TypeScript references checked

The article's TypeScript quickstart link points to
`https://strandsagents.com/docs/user-guide/quickstart/typescript/`, which
returned 404 when checked on 2026-10-04. The current SDK quickstart is
[published at the `/sdk/quickstart/` path](https://strandsagents.com/docs/user-guide/sdk/quickstart/typescript/index.md).

That quickstart specifies Node.js 22+, installs `@strands-agents/sdk` with
Zod, and demonstrates the Bedrock default (Claude Sonnet 4.6), other provider
examples, `Agent.invoke()`, a custom `tool()` with a Zod input schema, and the
vended `fileEditor` tool. It is a local SDK onboarding guide, not a deployment
guide. Its install heading says "Strands Harness SDK," but the package it
installs is `@strands-agents/sdk`; do not confuse it with the separate
`@strands-agents/harness` product described in
[[Source-Strands-Harness-Docs]].

The linked SDK docs add three useful qualifications:

- The SDK describes Graph and Swarm as built-in orchestrators, while Workflow
  is a pattern implemented by composing agents in code. The AWS overview groups
  these together, but they are not all built-in orchestrators.
- The TypeScript provider table marks Amazon Bedrock as supported and the
  separate Amazon Nova provider as unsupported in TypeScript. That is distinct
  from using a Nova model through the Bedrock provider.
- The tools overview says tools execute with the host process's permissions.
  Audit each tool's filesystem, network, and shell behavior for its deployment
  environment and threat model.

The quickstart's MCP section is for optional **coding-assistant** documentation
access. Its `uvx`/stdio server is not required to run a Strands agent. The
HTTP-only rule in [[Guide-MCP-Servers]] applies to the repo-shared config files;
it does not prohibit a contributor from using a personal or session-scoped
server outside those files.

## Relevance to Max Height

The verified runtime uses one Strands agent with Amazon Bedrock and custom
news, weather, and web-search tools. It does not use the quickstart's file
editor or shell tools, nor does the overview establish that Max Height uses
multi-agent orchestration, Strands MCP tools, or multimodal model input. See
[[Decision-Strands-SDK]], [[Component-Agent-Runtime]], and
[[Concept-Credential-Hygiene]] for the project-specific choice, implementation,
and tool-permission boundary.

See also: [[Source-Strands-Harness-SDK-Docs]], [[Source-Strands-Harness-Docs]],
[[Guide-MCP-Servers]], [[Index]].
