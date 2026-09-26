<!--meta
type: decision
status: current
updated: 2026-09-26
verified: 2026-09-26
sources:
  - specs/001-max-height-ai-character/research.md
  - specs/001-max-height-ai-character/plan.md
  - specs/001-max-height-ai-character/tasks.md
  - docs/infra-plan.md
related: [Decision-Strands-SDK, Decision-LLM-Model-Selection, Component-Agent-Runtime, Component-Infra-Stacks]
-->

# Decision: AgentCore Runtime V2

## Context

Max Height has friends-and-family traffic and scales to zero. For that traffic
shape, most visits can be cold starts, so runtime startup latency is user-visible
unless hidden behind the greeting flow. `research.md` R2c and `docs/infra-plan.md`
therefore make the AgentCore runtime platform version a core architecture choice.

The top of `tasks.md` records deviation **C5**: AgentCore Runtime had never been
provisioned, and platform version was undecided. R2c resolved that gap by
targeting **platform version V2**.

## Decision

Target **Amazon Bedrock AgentCore Runtime platform version V2** for the Max
Height agent runtime.

Deploy the runtime through the **AgentCore CLI or AWS CLI**, while CDK handles
the rest of the infrastructure. This split is mandatory because the sources say
CloudFormation and CDK cannot set `platformVersion`; V2 is not reachable through
the current `@aws-cdk/aws-bedrock-agentcore-alpha` construct.

Concrete source values and constraints:

| Item | Source value |
| --- | --- |
| Platform version | `V2` |
| Supported project region | `us-west-2` |
| Other V2 regions listed | `us-east-1`, `us-east-2`, `eu-west-1`, `ap-northeast-1` |
| AWS-measured V2 P75 cold start | about 2 seconds, flat from 200 MB to 2 GB images |
| V1 comparison | about 5.4 seconds rising to about 30 seconds |
| Container platform | `LINUX_ARM64` |
| Agent container port | `8080` |
| Health endpoint | `/ping` |
| Invocation endpoint | `/invocations` POST |
| Container image target | less than 200 MB |
| V2 container environment variable cap | 2.5 KB |
| Startup deadline | healthy within 120 seconds |

Runtime deployment must poll `get-agent-runtime` until `READY` or a failed
terminal state. Create/update can return while still `CREATING`, and early
update/delete can raise a conflict.

## Consequences

V2 snapshots the initialized runtime and restores instances from that snapshot.
That makes cold starts small enough to hide behind the pre-generated greeting,
but it also creates correctness hazards. `/ping` must not report healthy until
initialization is complete, and the agent must not compute random values, UUIDs,
tokens, timestamps, or monotonic reference points at module scope.

The frontend flow becomes part of the runtime strategy: the session should open
when the TV powers on, not when the user sends the first message. The greeting
durations cited by `research.md` and `docs/infra-plan.md` are 8832-14688 ms,
comfortably longer than the expected V2 platform startup.

CDK still owns surrounding infrastructure: Cognito, WebSocket API, budgets,
Memory, Observability, S3, and CloudFront remain on [[Component-Infra-Stacks]].
The runtime itself is the exception.

## Alternatives considered

| Alternative | Rejected because |
| --- | --- |
| Stay on V1 | Cold starts scale with image size and match the project's all-cold-start traffic pattern poorly. |
| Wait for CDK support | Unbounded wait; the architecture already assigns runtime deployment to the CLI. |
| CDK-only runtime deployment | Cannot express `platformVersion: V2` in the cited CDK/CloudFormation support state. |

## Status/verification

Verified against `research.md` R2c, `docs/infra-plan.md`, and deviation **C5** in
`tasks.md` on 2026-09-26.

Trap: some specs still mention the old `@aws/agentcore-cli` install command.
`docs/infra-plan.md` records that package as renamed and unpublished; following
the stale install command 404s. Verify current package reality before following
any spec install instruction. See also [[Gotchas]] and [[Concept-Supply-Chain-Discipline]].
