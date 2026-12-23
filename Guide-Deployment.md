<!--meta
type: guide
status: current
updated: 2026-12-23
verified: 2026-09-30
sources:
  - specs/001-max-height-ai-character/quickstart.md
  - docs/infra-plan.md
  - .specify/memory/constitution.md
  - https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-bedrockagentcore-runtime.html
related: [Guide-Local-Setup, Guide-Validation-Gate, Decision-AgentCore-Runtime-V2, Component-Infra-Stacks]
-->

# Guide: Deployment

## Branch review qualification (2026-11-15)

Do not run the historical commands below against the architecture-review
branch as a current runbook. Its constitution now permits CDK-only deployment,
but composition/enforcement remain unfinished.
[[Component-Agent-Runtime]] records the approved safety profile and remaining work:
bootstrap must not require frontend assets, and actual JWT, spend protection,
tracing and privacy behavior must be proved before invitation. Reconcile
spec 003's quickstart and deploy only with approval; no deployment was
performed for this review.

**This is a target-state runbook, not a report of a successful deploy.** No
deployed-account state was inspected for issue #57, and the runtime and Memory
resources are absent from the checked CDK code.

**Do not deploy the current guest path as the first friends-and-family
experience.** Constitution v1.5.0 requires verified, allowlisted sign-in
before any spend-bearing action; the existing `CognitoStack` still grants
unauthenticated identities. Spec 003 must implement the replacement first.

The intended ownership is:

- **CDK owns the stacks**: Cognito, WebSocket/Lambda integration, frontend
  hosting, budget controls, and the rest of the infrastructure modeled in
  `packages/infra`.
- **The AgentCore Runtime would move into CDK (decision 2026-09-27)**: the AgentCore
  constructs graduated into stable `aws-cdk-lib/aws-bedrockagentcore` and
  CloudFormation gained a `PlatformVersion` property, so the CLI-owns-the-runtime
  split is no longer technically required. T152 is unbuilt, and the constitution
  still mandates CLI agent deployment; an amendment decision is required
  before this can become the operational runbook. The CLI keeps local development.

Read [[Decision-AgentCore-Runtime-V2]] before changing this split and
[[Component-Infra-Stacks]] before editing stack code.

## Prerequisites

Install and validate the repo first:

```sh
pnpm install
pnpm run validate
```

Deployment additionally requires the AWS CLI, AWS CDK CLI, AgentCore CLI,
Docker for container-based agent work, and temporary AWS credentials supplied as
environment variables. Per [[Concept-Credential-Hygiene]], do not store
long-lived access keys on disk and do not paste credentials into docs, chats,
issues or pull requests.

## Deploy guardrails first

The project has a hard budget ceiling. The infra plan calls out that spend
guardrails should exist before runtime resources that can spend money. In
practice, deploy or verify the budget controls before bringing up the agent
runtime.

## CDK-managed infrastructure

From the infra package, **once the missing runtime/Memory work and constitution
decision have been addressed**:

```sh
cd packages/infra
npx cdk synth -c budgetAlertEmail=<owner email>
npx cdk diff -c budgetAlertEmail=<owner email>
npx cdk deploy --all -c budgetAlertEmail=<owner email>
```

`BudgetStack` refuses to synthesize without the owner's alert email, and the
error names the key. Pass it on the command line every time. Never commit it to
`cdk.json` or a context file, because the repo is public.

The quickstart describes these stacks:

| Stack | Role |
| --- | --- |
| CognitoStack | Current guest identity pool and IAM roles; must be replaced for the v1.5.0 sign-in requirement before first deployment |
| AgentStack | WebSocket API, Lambda integration, SSM parameter imports, and memory-related infrastructure as implemented |
| FrontendStack | S3 bucket and CloudFront distribution |
| BudgetStack | Owner email at $5/$8/$10; hard stop at $10 via SNS → Lambda |

Keep deployment output and generated identifiers out of public wiki pages if
they include account-specific values. This page intentionally uses only generic
names and commands.

## AgentCore Runtime V2

The agent runtime targets platform version V2 **via CDK**, but is **not yet
constructed in the CDK stack**. Neither a CDK runtime deploy nor a V2 platform
version was verified in AWS. The commands below are verification steps for
T152 once the resource is implemented, not proof it already exists.

> **Changed 2026-09-27.** This section previously said CDK/CloudFormation could
> not set the platform version, so the runtime had to be deployed with
> `agentcore deploy`. `AWS::BedrockAgentCore::Runtime` now exposes a
> `PlatformVersion` property and the constructs are stable. See
> [[Decision-AgentCore-Runtime-V2]].

Because CDK codegen still lags the CloudFormation spec, the planned platform
version needs an L1 escape hatch pinned by a CDK assertion — an untyped
override that fails silently deploys V1 and looks like success:

```ts
const cfnRuntime = runtime.node.defaultChild as CfnRuntime;
cfnRuntime.addPropertyOverride('PlatformVersion', 'V2');
```

T152 must set `lifecycleConfiguration.idleRuntimeSessionTimeout` to 1800 s so the platform
timer matches the 30-minute session cap the spec defines; the service default of
900 s would end a quiet visitor's session early.

Always confirm the deployed value rather than trusting the synth:

```sh
aws bedrock-agentcore-control get-agent-runtime \
  --agent-runtime-id <id> --query platformVersion
```

If it does not return `V2` after a future deployment, the task records a CLI
or AWS CLI fallback and requires recording the CloudFormation failure. That
contingency does not resolve the constitutional ownership question. Do not
document account IDs, ARNs containing account IDs, credentials or secret
endpoints in the wiki.

After create/update, poll runtime status until it reaches a terminal or ready
state. The infra plan notes that V2 operations can return while creation is
still in progress; updating or deleting too early can conflict.

### A runtime update reaches only new sessions

Updating the runtime — a console edit to an environment variable such as
`MODEL_ID`, or a `cdk deploy` — creates a new version and moves `DEFAULT` to
it, but **sessions already running keep their old configuration until they
end** ([AWS: how AgentCore Runtime works](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/runtime-how-it-works.html)).
The browser pins its session: `useAgentStream.ts` keeps the
`X-Amzn-Bedrock-AgentCore-Runtime-Session-Id` value in `sessionStorage`
(`maxHeight.runtimeSessionId`), so an open tab keeps routing to the old
session until it idles out (`idleRuntimeSessionTimeout`, 1800 s) or the tab
closes.

On 2026-12-13, after `MODEL_ID` was switched from Haiku 5.5 back to 4.5, a
turn from the open tab still failed with
`anthropic.claude-haiku-5-5 is not available for this account` even though
`DEFAULT` pointed at the 4.5 version. Reopening the app in a **new tab**
fixed it.

**After any runtime update, test from a new tab.** A pass on an old tab
proves nothing about the new version, and a failure there may be the old
version's.

## Frontend publish

After the stacks and runtime are deployed, copy the relevant stack outputs into
the frontend environment file locally, then build and publish the static app:

```sh
cd packages/frontend
pnpm run build
aws s3 sync dist/ s3://<frontend-bucket>
```

Use placeholders in docs and handoffs. Real bucket names, distribution domains,
credentials and account-specific ARNs do not belong in this public wiki.

## Rollback posture

The quickstart documents a Lambda `live` alias for the WebSocket handler so a
bad handler deploy can be rolled back by repointing the alias to a known-good
version. Treat rollback commands as operational runbooks and keep any concrete
resource identifiers out of wiki pages.

## Automated releases

Spec 004 replaces the manual deploy of `MaxHeight-Agent` and
`MaxHeight-Frontend` with an approval-gated workflow. It is a draft on PR #125
and disabled until the supervised pilot; until then the manual path above is
the only one. See [[Component-Release-Workflow]].

## Before and after deployment

Run [[Guide-Validation-Gate]] before deployment. After deployment, verify the
user-visible path rather than assuming stack success proves product success:
frontend loads, the connection path works, and graceful failure states still
show Max Height rather than a blank page.
