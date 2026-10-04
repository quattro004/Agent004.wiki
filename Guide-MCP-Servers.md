<!--meta
type: guide
status: current
updated: 2026-10-04
verified: 2026-10-04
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

## Repo-shared configuration: HTTP only

Every server entry in the checked-in `.mcp.json` and `.vscode/mcp.json` must be
a plain HTTP endpoint. Do not add `stdio` servers that shell out to `uvx`,
`npx` or similar; that would make a package manager a new onboarding
prerequisite for every contributor. The config test enforces this shared-file
rule.

Prefer AWS-hosted servers with OAuth over local proxies that hold credentials,
consistent with P11. [[Gotchas]] links here for both the two-file parity trap
and the no-stdio trap.

## Personal or session-scoped servers

The HTTP-only rule applies to the repo-shared files, not to a contributor's
personal or session-scoped MCP configuration. A local `stdio` server can be
useful for a specific task without becoming a setup requirement for everyone.
Keep its launch entry and credentials out of the checked-in files.

Before using one, review its source, version and dependencies; inspect its tools
and side effects; and understand what data is sent to the model provider and
whether the tools can incur costs. For AWS access, use temporary,
least-privilege credentials per [[Concept-Credential-Hygiene]]. If a server is
proposed for team-wide use, revisit onboarding and security first; the current
shared configs and their test remain HTTP-only.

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
2. Keep the transport type HTTP in both shared files.
3. Avoid local package-manager launchers in the shared files.
4. Avoid documenting secret-bearing URLs or tokens.
5. Run the MCP config test through the normal validation path in
   [[Guide-Validation-Gate]].
