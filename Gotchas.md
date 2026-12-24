<!--meta
type: guide
status: current
updated: 2026-12-16
verified: 2026-12-16
sources:
  - AGENTS.md
related: [Wiki-Conventions, Guide-Wiki-Contributing, Index, Home]
-->

# Gotchas

A curated index of **live** traps — things that cost someone an hour and would
cost the next person the same hour. Each row is one concise line pointing to the
owning page, where the full story lives in context.

**Standing rule:** when you hit a non-obvious trap, write it on the owning page
**and** add a pointer line here in the same change. Remove a row once the trap
is fixed or no longer applies. See [[Wiki-Conventions]].

## Wiki and documentation

| Trap | Full story on |
| --- | --- |
| Wiki edits are live on `master` (no PR/CI); always `git -C wiki ...` and chain with `;`, never `&&` | [[Guide-Wiki-Contributing]] |
| An empty wiki cannot be cloned; create the first page in the browser | [[Guide-Wiki-Contributing]] |
| Flat namespace — filenames must be globally unique and browser edits bypass `wiki:lint` | [[Wiki-Conventions]], [[Guide-Wiki-Contributing]] |
| YAML frontmatter renders as visible junk; use `<!--meta ... -->` | [[Wiki-Conventions]] |
| Blank lines, missing closing `|`, or bare `CR` characters silently break Markdown tables on GitHub | [[Wiki-Conventions]] |
| `.gitattributes` pins the wiki to LF so Windows checkouts do not churn whole files | [[Guide-Wiki-Contributing]] |

## Toolchain and validation

| Trap | Full story on |
| --- | --- |
| A local `wiki/` clone breaks `prettier --check .` unless ignored | [[Guide-Validation-Gate]] |
| ESLint ignores `scripts/` and `*.mjs`; put scripts with logic in `packages/repo-tools` | [[Guide-Validation-Gate]] |
| `no-deprecated` only checks files covered by each package's `tsconfig.eslint.json` | [[Guide-Validation-Gate]] |
| `main` requires `CI` and `Audit` by exact job name; renaming either blocks merges | [[Guide-Validation-Gate]] |
| Vitest hid test console output in a piped shell (audit with `--silent=false`); `vi.waitFor` is not act-aware — use RTL `waitFor` | [[Guide-Validation-Gate]] |
| Agent tests that skip mocking an AWS client call real AWS with live credentials; `tests/setup.ts` now fails them | [[Guide-Validation-Gate]] |
| pnpm 11 reads overrides **only** from `pnpm-workspace.yaml` and will not re-resolve already-satisfied transitives (`pnpm update <pkg> -r` no-ops) | [[Concept-Supply-Chain-Discipline]] |
| Advisory overrides are one-time nudges (remove once patched); convergence overrides (`"pkg@": x.y.z`) cannot span two major lines | [[Concept-Supply-Chain-Discipline]] |
| A lockfile can retain an unreachable optional peer; prune it and verify with `pnpm install --frozen-lockfile` in a clean worktree | [[Concept-Supply-Chain-Discipline]] |
| `pnpm audit` queries the live advisory DB (at `--audit-level=moderate`), while Dependabot alerts report all severities — read both and verify reach with `pnpm why` | [[Concept-Supply-Chain-Discipline]] |
| Dependabot version PRs (`dependabot.yml`) do not prove security updates (a repo setting) are enabled | [[Concept-Supply-Chain-Discipline]] |
| `minimumReleaseAge` is checked before resolution — restore `pnpm-lock.yaml` with git, never hand-patch versions | [[Concept-Supply-Chain-Discipline]] |
| Keep `@opentelemetry/api` at ADOT's exact pin (`pnpm peers check` clean) or spans silently no-op | [[Concept-Observability]] |
| GitHub Actions `uses:` must be pinned to 40-char SHAs (enforced by test); never add Corepack steps | [[Concept-Supply-Chain-Discipline]], [[Guide-Local-Setup]] |
| Spec Kit: upgrade with `uv tool install --force` + `specify integration upgrade` (never `init --here --force` or Windows `self upgrade`), keep `.ps1` LF, never hand-edit `.specify/extensions.yml` or patch `.specify/extensions/` | [[Decision-Spec-Kit-Upgrade]] |
| `speckit.plan`/`speckit.tasks` regenerate destructively; `speckit.checklist` writes; Copilot CLI `/agent speckit.clarify` takes the question on the *next* line | [[Guide-Spec-Kit-Iteration]] |
| MCP config must stay in parity across `.mcp.json` (`mcpServers`) and `.vscode/mcp.json` (`servers`), HTTP-only | [[Guide-MCP-Servers]] |
| Workflow bash: `errexit` is off inside `$(...)`, `if` and `&&`/`||`, so a failed read that feeds a decision fails open — write it to a file at the step's top level | [[Component-Release-Workflow]] |
| A concurrency group keeps one running and one pending run, and a newer run replaces the pending one — runs that only skip need their own group | [[Component-Release-Workflow]] |
| The runner silently drops a job output that contains a masked value (an ARN holding the account ID) — pass the change set UUID instead | [[Component-Release-Workflow]] |

## AWS, runtime and infrastructure

| Trap | Full story on |
| --- | --- |
| Provider `maxTokens` and SDK turn limits do not enforce strict pre-spend admission; measure input bytes across prompt + tools + messages | [[Component-Agent-Runtime]] |
| Reused Strands Agents report lifetime `accumulatedUsage` — never sum successive readings | [[Component-Agent-Runtime]] |
| Control-table auth reads require `ConsistentRead: true`; session writes must be conditional and rate writes run only after admission succeeds | [[Component-Agent-Runtime]], [[Component-Infra-Stacks]] |
| A 60-second `turn_deadline` is retryable and keeps the session active; settlement retains the full reservation on missing usage or cancel | [[Component-Agent-Runtime]], [[Contract-Message-Protocol]] |
| Persist web-search claims before outbound execution so cancelled/failed turns are metered and not double-counted | [[Component-Agent-Runtime]], [[Source-AgentCore-Web-Search-Tool]] |
| Wire disconnect-cancellation to `res.on('close')` (never `req.on('close')`); Strands cancellation resolves with `stopReason: 'cancelled'` instead of throwing | [[Component-Agent-Runtime]], [[Source-Strands-Harness-SDK-Docs]] |
| Never call `res.writeHead(500)` after headers are sent — end the response instead or Node crashes and leaks leases | [[Component-Agent-Runtime]] |
| `printer: false` is required on Strands Agents or guest tokens stream into CloudWatch; `boundModelInput` must cut on a user message | [[Component-Agent-Runtime]] |
| Strands prompt caching requires `strategy: 'anthropic'` for inference profile ARNs and a 4,096-token checkpoint minimum | [[Source-Strands-Harness-SDK-Docs]], [[Decision-LLM-Model-Selection]] |
| AgentCore runtime env/deploy updates reach **new sessions only** (test from a new tab); console edits are not reverted by unchanged `cdk deploy` | [[Guide-Deployment]] |
| AgentCore session idle timeout defaults to 900 s (set to 1800 s for 30-min sessions); `requestHeaderAllowlist` rejects `x-amz-*` except custom runtime headers | [[Decision-AgentCore-Runtime-V2]] |
| Constructing a Bedrock client warms nothing; `CountTokens` is unsupported on cross-Region Claude profiles | [[Component-Agent-Runtime]], [[Decision-AgentCore-Runtime-V2]] |
| Never declare the `aws/spans` log group (X-Ray creates it; `aws/` is reserved) — use `PutRetentionPolicy` only; set 14-day retention on CDK-internal Lambdas too | [[Concept-Observability]] |
| A Bedrock `us.` profile needs the profile ARN plus foundation-model ARNs in every US destination Region conditioned on `bedrock:InferenceProfileArn` | [[Component-Infra-Stacks]] |
| A bare Bedrock model ID is not an in-Region path (check the model card's *In-Region endpoint URL*); cite Bedrock's Price List, never a provider's page | [[Decision-LLM-Model-Selection]] |
| Bedrock **Legacy** models enter higher-priced extended access after ~3 months; models launched ≥ 2026-09-07 use the 45-day current policy | [[Source-Bedrock-Model-Lifecycle]] |
| Claude bills through AWS Marketplace (under the provider, not Bedrock in Cost Explorer); `AWS_BEARER_TOKEN_BEDROCK` switches *all* Bedrock SDK calls to bearer auth | [[Concept-Budget-Ceiling]], [[Concept-Credential-Hygiene]] |
| AWS Budgets counts credits by default (`IncludeCredit: false` for gross), lags 8–12 h, and fires ACTUAL once per period; cost tags lag up to 48 h | [[Concept-Budget-Ceiling]] |
| In-console Pricing Calculator bill estimates cost $2 each after 5/month; public calculator share links expire after 1 year | [[Concept-Budget-Ceiling]] |
| Budgets SNS topics require a `budgets.amazonaws.com` `sns:Publish` policy; never share a topic across thresholds or publish non-budget alarms to `BudgetHardStopTopic` | [[Component-Infra-Stacks]] |
| Every billable IAM action on the runtime role must be in `hard-stop.ts` `DENIED_ACTIONS` | [[Component-Infra-Stacks]] |
| `polly:Engine` and `polly:VoiceId` are not IAM condition keys (use `aws:RequestedRegion`); Polly bills Speech Marks per character at the same rate as speech, and Neural's free tier lasts 12 months | [[Source-Amazon-Polly]], [[Decision-Polly-Voice]] |
| AWS Polly docs disagree on Standard voices (check `DescribeVoices`); Polly reads lone letters as their names (use schwa + rapid pacing for stutters) | [[Source-Amazon-Polly]], [[Decision-Polly-Voice]] |
| AgentCore Memory built-in strategies route cross-Region; `eventExpiryDuration` expires short-term events only, never long-term records | [[Source-AgentCore-Long-Term-Memory]], [[Component-Agent-Runtime]] |
| CloudFront `errorResponses` are distribution-wide (can turn API 403 into HTML 200); `cloudfront.Function` defaults to JS 1.0 (set `JS_2_0`); `Tags.of` skips `CfnBudget` | [[Component-Infra-Stacks]] |
| Some AWS pricing tables render client-side — use public regional Price List files and verify free-tier terms separately | [[Source-AWS-Infrastructure-Pricing]] |
| ECR `batch-delete-image` exits 0 with HTTP 200 and a `failures` list — read the list, treating `ImageNotFound` as success | [[Component-Release-Workflow]] |
| Cleanup must not trust a candidates/ record: the prepare role writes them, so delete only repository images tagged entirely md-release-* and use records only to keep | [[Component-Release-Workflow]] |
| Cleanup must also keep the digest production runs right now (a manual Agent deploy bypasses the release record and group), and its per-image tag recheck must require a non-empty all-md-release-* list, never `null` or `[]` | [[Component-Release-Workflow]] |
| Workflow bash: each step is a fresh shell (source the lib again), and a while read loop must take its list on its own fd or aws/gh eat it | [[Component-Release-Workflow]] |
| A pre-existing image tag is not proof of its content: cdk skips build and push when it exists, so the recorded digest must be vouched for by a release, the running image or this run's own build | [[Component-Release-Workflow]] |

## Product and frontend

| Trap | Full story on |
| --- | --- |
| Never write "Max Headroom" in project-visible copy — the name is **Max Height** | [[Concept-IP-And-Legal-Posture]] |
| The brass knob is baked pixels in `TV-frame.png`; `.volume-knob` geometry is asserted by E2E tests and volume resets on reload | [[Feature-Volume-Knob]], [[Component-Volume-Knob]] |
| Import AudioWorklets with `?worker&url` (bare `new URL` ships raw TypeScript as `data:video/mp2t`); never place tests in gitignored `tests/build/` | [[Component-Audio-Chain]] |
| Glitches alter played duration — time speech from `audioChain.play()` ms, not manifest duration; verify DSP coefficients rather than comments | [[Component-Audio-Chain]] |
| `useRef(createX())` re-runs every render — use lazy `useState`, and build `useAudio` in a mount effect (`dispose()` is permanent under `<StrictMode>`) | [[Component-Frontend-App]] |
| Do not gate the first SSE send on `sessionState === 'ACTIVE'`; `runtime.ready` handles startup readiness, and audio segments reset to `seq: 0` each turn | [[Component-Frontend-App]], [[Component-State-Stores]] |
| A prompt word rule is not a token limit (Haiku hits `MaxTokensError` at 250 tokens); read flagged personality-gate replies before trusting counts (#116, #117) | [[Concept-Personality-Gate]] |
| `TextInput` allows 2,000 chars while the backend rejects over 500; speech input is written but not wired into `App.tsx`; browser TTS fallback violates P1 without amendment | [[Component-WebSocket-Transport]], [[Component-Speech-Input]], [[Decision-Browser-TTS-Fallback]] |

See also: [[Index]], [[Wiki-Conventions]], [[Log]].
