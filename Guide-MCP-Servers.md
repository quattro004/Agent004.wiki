<!--meta
type: guide
status: current
updated: 2026-09-26
verified: 2026-09-26
sources:
  - AGENTS.md
  - specs/001-max-height-ai-character/quickstart.md
  - .mcp.json
  - .vscode/mcp.json
  - packages/infra/test/mcp-config.test.ts
  - .specify/memory/constitution.md
related: [Guide-Local-Setup, Guide-Validation-Gate, Concept-Credential-Hygiene, Concept-Supply-Chain-Discipline]
-->

# Guide: MCP Servers

MCP configuration is for AI coding assistants only. It is not part of the build,
test, deployment or runtime path for Max Height.

Read [[Concept-Credential-Hygiene]] before adding any server that handles access
tokens, and [[Concept-Supply-Chain-Discipline]] before adding a new onboarding
dependency.

## Two files must stay in parity

There are two MCP config files with different dialects:

| File | Top-level key |
| --- | --- |
| `.mcp.json` | `mcpServers` |
| `.vscode/mcp.json` | `servers` |

Edit both files together. `packages/infra/test/mcp-config.test.ts` enforces that
both files define the same server names and point each server at the same
endpoint.

## HTTP only

Every MCP entry must be a plain HTTP endpoint. Do not add `stdio` servers that
shell out to `uvx`, `npx` or similar. That would make a package manager a new
onboarding prerequisite for every contributor.

Prefer AWS-hosted servers with OAuth over local proxies that hold credentials,
consistent with P11. [[Gotchas]] links here for both the two-file parity trap
and the no-stdio trap.

## Currently configured servers

Names only; endpoint URLs are intentionally not repeated here.

| Server | Purpose |
| --- | --- |
| `context7` | Current library and framework documentation for AI coding assistants |
| `aws-knowledge-mcp-server` | AWS documentation, API references, What's New, and Well-Architected guidance |
| `aws-mcp` | AWS API access, AWS documentation, and Agent SOP guidance through the official AWS MCP path |

The quickstart notes that these are optional for contributors. A normal
developer setup in [[Guide-Local-Setup]] does not require any MCP server.

## Safe edit checklist

1. Add or change the server in both config files.
2. Keep the transport type HTTP.
3. Avoid local package-manager launchers.
4. Avoid documenting secret-bearing URLs or tokens.
5. Run the MCP config test through the normal validation path in
   [[Guide-Validation-Gate]].
