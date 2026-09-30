<!--meta
type: source
status: current
updated: 2026-09-30
verified: 2026-09-30
sources:
  - https://strandsagents.com/docs/user-guide/sdk/
  - https://strandsagents.com/docs/user-guide/sdk/agents/hooks/
  - https://strandsagents.com/docs/user-guide/sdk/agents/lifecycle-controls/
  - https://strandsagents.com/docs/user-guide/sdk/agents/agent-loop/
  - https://strandsagents.com/docs/user-guide/sdk/agents/state/
  - https://strandsagents.com/docs/user-guide/sdk/agents/session-management/
  - https://strandsagents.com/docs/user-guide/sdk/tools/
  - https://strandsagents.com/docs/user-guide/sdk/tools/executors/
  - https://strandsagents.com/docs/user-guide/sdk/model-providers/
  - https://strandsagents.com/docs/user-guide/sdk/model-providers/amazon-bedrock/
  - packages/agent/src/index.ts
related: [Decision-Strands-SDK, Component-Agent-Runtime, Concept-Budget-Ceiling, Gotchas, Index]
-->

# Source: Strands Harness SDK docs

The current documentation for `@strands-agents/sdk`, the package
[[Component-Agent-Runtime]] is built on. Read on 2026-09-29 against our pinned
**1.19.0**.

This page records what the docs say **now**, with emphasis on the places they
contradict what [[Decision-Strands-SDK]] was written against. That decision was
researched at 1.4.0 and refreshed at 1.15.0; several of its load-bearing claims
have since expired.

## The product split, and a three-way name collision

The docs now describe two separate products:

| Name                   | Package                     | What it is                                                     |
| ---------------------- | --------------------------- | -------------------------------------------------------------- |
| **Strands Harness SDK** | `@strands-agents/sdk`       | Build-it-yourself primitives. **This is what we use.**          |
| **Strands harness**     | `@strands-agents/harness`   | Pre-assembled agent with benchmarked defaults.                  |

The GitHub repository is now `strands-agents/harness-sdk`.

Beware: **"harness" now names three different things** — the two above plus
**AgentCore Harness**, an unrelated managed agent-loop service from AWS (see
[[Source-AgentCore-Platform-2026]]). Recorded in [[Gotchas]].

## Hooks are interceptive, not observational

This is the correction that matters most.

[[Decision-Strands-SDK]] **previously** stated that hooks were "observational,
not interceptive" and used that as a rationale for post-processing. The SDK
docs contradict that claim, and the live invocation handler does not perform
personality cleanup or stutter injection at all (#42):

- `BeforeToolCallEvent` — the handler may **substitute the tool** by assigning
  `event.selectedTool`, and may rewrite `event.toolUse.name`.
- `AfterToolCallEvent` — the handler may **replace the result** by assigning
  `event.result`.
- `BeforeToolCallEvent.cancelTool` / `BeforeToolsEvent.cancel` — a handler may
  cancel a single tool or an entire batch before anything executes, producing
  error results instead.

Hooks also gained ordering and packaging:

- `HookOrder` — `SDK_FIRST` (-100), `DEFAULT` (0), `SDK_LAST` (100).
- `agent.addHook()` registers after construction.
- **Plugins** bundle hooks, tools and state into one installable unit.

Whether hooks should be used for personality processing is a **separate
decision**, not a foregone conclusion — see [[Decision-Strands-SDK]] and #42.

## Native invocation limits

`agent.invoke(prompt, { maxTurns, maxTotalTokens, maxOutputTokens })`, with
matching stop reasons `limitTurns`, `limitTotalTokens`, `limitOutputTokens`.

Two properties decide how much of our hand-rolled capping they can replace:

- Limits are checked **at the top of each loop iteration**, not mid-call, so
  they bound the loop rather than a single model response.
- Counters are **per-invocation and reset on every call**.

That second property is the constraint. Our [[Concept-Budget-Ceiling]] caps are
**per-session, across invocations**, so these limits are a useful inner guard
but **not** a replacement for the outer accounting.

Full stop-reason set: `endTurn`, `stopSequence`, `toolUse`, `maxTokens`,
`contentFiltered`, `guardrailIntervened`, `interrupt`, plus the three limit
reasons.

## Cancellation

- `agent.cancel()` — idempotent and thread-safe.
- `cancelSignal: AbortSignal` — passed per invocation.
- Tools receive `context?.cancelSignal` and are expected to forward it to
  `fetch` so in-flight work stops.

Documented checkpoints: during model streaming, before tool execution, during
MCP tool execution, and after tool execution.

Cancellation semantics differ by executor. In **sequential** mode a mid-flight
cancel short-circuits tools that have not started; in **concurrent** mode
everything has already launched, so each tool must observe `cancelSignal`
itself.

**Implementation update (2026-09-29, #43 / PR #46):** the runtime uses the
per-invocation `cancelSignal` path, not `agent.cancel()`. An `AbortController`
observes premature `res.close`; `agent.invoke` receives its signal and the
tool callbacks pass it through to `fetch`. This closes the previously
documented disconnect leak for the HTTP invocation path. See
[[Component-Agent-Runtime]]. No live streaming is implied (#45).

## Three kinds of state

The docs separate state by lifetime, and the distinction is sharper than our
current code treats it:

| Kind                 | TypeScript accessor    | Sent to the model? | Lifetime            |
| -------------------- | ---------------------- | ------------------ | ------------------- |
| Conversation history | `agent.messages`       | **Yes**            | Managed, auto-trimmed |
| Agent / app state    | `agent.appState`       | **No**             | Across requests     |
| Invocation state     | `result.invocationState` | **No**           | One invocation      |

Notes that matter for us:

- The TypeScript accessor is **`appState`**, not `state` as in Python. The docs
  show both on the same page, which is an easy mis-transcription.
- `appState` enforces **JSON-serializability** and throws otherwise.
- Invocation state is **shared by reference** across every hook and tool in an
  invocation, so mutations propagate — a natural carrier for a request ID or a
  per-turn token budget.
- Conversation history is trimmed by a **conversation manager**; the default
  `SlidingWindowConversationManager` keeps the most recent N message pairs and
  handles context-overflow by reducing context.

## Session persistence

`SessionManager` composes a pluggable `Storage` backend — `InMemoryStorage`,
`LocalFileStorage`, `S3Storage`, or a custom one — and persists conversation
history plus agent state so an agent resumes across restarts.

- `saveLatestOn: 'message' | 'invocation'` — default `'invocation'`. The
  `'message'` strategy writes far more often.
- `snapshotTrigger` — a callback creating an immutable checkpoint on demand.
- `agent.sessionId` — the manager's ID when one is attached, otherwise a random
  8-character hex handle that is **not persisted**.
- In TypeScript, initialization **fails** if no storage is provided (Python
  falls back to `./.strands/`).

This overlaps with AgentCore Memory, which we have declared but not built. The
two are alternatives for the same job and the overlap is unresolved — see
[[Decision-AgentCore-Runtime-V2]].

## Bedrock provider

- `BedrockModel` is the **default** provider in the TypeScript SDK; the default
  model is Claude Sonnet 4.6. We override both.
- **Prompt caching is supported on Bedrock** via
  `cacheConfig: { strategy: 'auto' }`, or `{ messagesTTL: false }` to cache only
  the system prompt and tool definitions. Of the listed providers only Bedrock,
  Anthropic, LiteLLM, llama.cpp and Vercel support it at all. This is an
  *unproven* [[Concept-Budget-Ceiling]] lever: no cache is configured, the
  system prompt alone is below Bedrock's 4,096-token checkpoint minimum, and
  the combined prompt/tool size has not been verified. See #49.
- The TypeScript SDK applies a default **`requestTimeout` of 120 000 ms**
  because the underlying AWS SDK defaults to `0` (disabled), which lets a stuck
  connection hang forever. The timeout measures **stream inactivity**, so a
  long-thinking model can trip it.
- IAM: `bedrock:InvokeModelWithResponseStream` for streaming,
  `bedrock:InvokeModel` otherwise.

## Tools

- `tool({ name, description, inputSchema, callback })` with a Zod schema —
  matches what [[Component-Agent-Runtime]] already does.
- Tool calls from one assistant turn run **concurrently by default**
  (`toolExecutor: 'concurrent'`); `'sequential'` is available when a later tool
  depends on an earlier one's side effect. Concurrency only happens when the
  model returns several tool-use requests in a single response.
- Per-tool event order is preserved in both modes:
  `BeforeToolCallEvent` → `ToolStreamUpdateEvent*` → `AfterToolCallEvent` →
  `ToolResultEvent`.
- Vended tools ship at `@strands-agents/sdk/vended-tools/*`.
- Custom tool executors are **not yet supported**
  ([strands-agents/harness-sdk#762](https://github.com/strands-agents/harness-sdk/issues/762)).

## Setup guidance we must not follow

The TypeScript quickstart recommends installing the Strands documentation MCP
server via `uvx strands-agents-mcp-server` — a **stdio** server shelled out
through `uv`.

Our MCP policy forbids exactly this: every entry must be a plain HTTP endpoint,
so that no contributor needs a new package manager to onboard. See
[[Guide-MCP-Servers]] and constitution P11. Recorded in [[Gotchas]].

## Version drift found

[[Decision-Strands-SDK]] cites **1.4.0** (plan) and **1.15.0** (research R15).
`packages/agent/package.json` actually pins **1.19.0**. The SDK requires
**Node.js 22+**.

See also: [[Decision-Strands-SDK]], [[Component-Agent-Runtime]], [[Index]].
