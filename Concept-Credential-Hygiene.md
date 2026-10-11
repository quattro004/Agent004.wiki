<!--meta
type: concept
status: current
updated: 2026-10-11
verified: 2026-10-11
sources:
  - .specify/memory/constitution.md
  - packages/infra/lib/cognito-stack.ts
  - https://strandsagents.com/docs/user-guide/sdk/tools/index.md
related: [Source-Constitution, Concept-Budget-Ceiling, Concept-IP-And-Legal-Posture, Component-Agent-Runtime, Source-AWS-Prescriptive-Guidance-Strands-Agents]
-->

# Credential Hygiene

Credential hygiene is constitution principle P11. The project must use
temporary, least-privilege credentials and must not write secrets into source,
disk config, chat, issues, or pull request transcripts.

The constitution's local AWS access rule is that developer credentials must be
temporary and supplied through environment variables only. Long-lived IAM user
access keys must not be written to disk or committed.

The mechanism is preference-ordered rather than fixed:

1. AWS CloudShell session export from a least-privilege console user with no
   access keys.
2. `sts:AssumeRole` into a task-scoped role, with any bootstrap key held only
   in environment variables and deleted immediately after use.
3. IAM Identity Center, preferred on accounts that already belong to an AWS
   Organization.

The constitution explicitly avoids mandating IAM Identity Center for every
account because using it for AWS-account access can require an organization
instance, and creating an AWS Organization on the free plan would conflict with
[[Concept-Budget-Ceiling]].

Spend-bearing runtime access must be tied to a verified, allowlisted sign-in
identity, consistent with [[Concept-IP-And-Legal-Posture]]. If a browser needs
AWS credentials, they must be temporary and scoped to that identity's permitted
actions; server-side callers use least-privilege IAM roles. Unauthenticated
guest credentials must not grant spend-bearing access. This is a v1.5.0
requirement, **not yet implemented**: `CognitoStack` still creates an
unauthenticated identity pool.

IAM permissions must be least-privilege, scoped by action and, where supported,
by `aws:RequestedRegion` and service conditions such as `polly:Engine` or
`polly:VoiceId`. This applies to runtime roles and to build-time or one-shot
asset-generation identities.

Application secrets, such as API keys, belong in SSM SecureString or
environment variables, never in source.

For code and docs:

- Do not paste credentials, account IDs, secret-bearing endpoints, or ARNs with
  account IDs into the wiki.
- Do not add examples that normalize storing AWS credentials on disk.
- Do not broaden IAM permissions for convenience without documenting why.
- Do not hide credential failures behind silent fallbacks.
- Treat each Strands tool as code running with the host process's permissions.
  Audit its filesystem, network, and shell behavior before attaching it to an
  agent. See [[Component-Agent-Runtime]] and
  [[Source-Strands-Harness-SDK-Docs]].

## Practical handling rules

Credential hygiene applies to examples, scripts, logs, and wiki pages:

- Use placeholders that cannot be mistaken for real values.
- Prefer role names and policy intent over full resource identifiers when an
  identifier would reveal account-specific data.
- Redact command output before pasting it into issues or docs.
- Keep temporary credentials out of shell history where possible.
- Treat build-time asset generation with the same care as runtime access.

If a task cannot be completed without exposing a credential or account-specific
secret, stop the task and change the workflow. Do not work around the rule.

This page pairs with [[Concept-Supply-Chain-Discipline]] because secret safety
and dependency safety are the two main substitutes for a dedicated security
team.

See also: [[Source-Constitution]], [[Concept-Supply-Chain-Discipline]].
