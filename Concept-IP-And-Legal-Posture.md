<!--meta
type: concept
status: current
updated: 2026-10-11
verified: 2026-10-11
sources:
  - .specify/memory/constitution.md
  - AGENTS.md
  - packages/infra/lib/cognito-stack.ts
related: [Source-Constitution, Concept-Credential-Hygiene, Concept-Budget-Ceiling]
-->

# IP And Legal Posture

IP and legal posture combines constitution principles P4 and P7. The project is
named **Max Height** and is scoped as a friends-and-family, non-commercial fan
project.

The naming rule is strict: project-visible copy must call the character and
project **Max Height**, never "Max Headroom". The only acceptable exception is
an inspiration reference in README/About-style context. Product UI, wiki pages,
code-facing labels, and general project copy should use Max Height.

P4 also forbids:

- Matt Frewer voice cloning.
- Voice-model training on his likeness.
- An exact visual replica.

P4 requires fan-project framing in the UI, such as About or footer copy, and
requires the project to remain non-commercial.

P7 defines the audience as friends and family only, not a public product. The
v1.5.0 constitution requires:

- Invite-only federated sign-in with a provider-verified email allowlist.
- Only signed-in, allowlisted friends may reach spend-bearing actions; session
  caps and rate limits are bound to a server-verified identity.
- Minimal moderation because the audience is trusted.
- No self-service invitations or signed-out spend-bearing access.
  Invited-provider sign-in is **not** public registration.
- No marketing pages.
- No analytics beyond operational metrics.
- Privacy disclosures, retention and deletion because sign-in stores personal
  data.

This is the new **required posture**, not the as-built implementation.
`CognitoStack` still enables unauthenticated identities and has no user pool;
the architecture review must replace that path before the first deployment.
See [[Component-Infra-Stacks]].

For someone writing code, the practical rule is to avoid accidental product
expansion. A feature that makes the app look like a public service, grows the
audience, monetizes usage, or collects marketing-style analytics is not just a
feature; it conflicts with the constitution.

This page connects directly to [[Concept-Budget-Ceiling]] because the
friends-and-family scope is part of what makes the $10/month cap realistic. It
also connects to [[Concept-Credential-Hygiene]] because spend-bearing runtime
access must be tied to the verified, allowlisted sign-in identity.

## Review checklist

For copy, UI, media, prompt, and asset changes, check:

- The visible project name remains Max Height.
- The fan-project framing remains clear.
- No feature suggests public launch, commercial use, subscriptions, or
  marketing analytics.
- No asset, voice, or prompt attempts to duplicate a protected likeness exactly.
- Spend-bearing actions require signed-in, allowlisted friends, not guest
  credentials; privacy and identity-bound limits are accounted for.

This principle also affects docs. Public docs should not invite broad public
use, imply official affiliation, or turn a friends-and-family experiment into a
product pitch.

If a proposed feature needs public registration, abuse handling, monetization,
or growth analytics, it belongs in a new spec and constitution review before
code is written.

See also: `.specify/memory/constitution.md`, [[Concept-Graceful-Degradation]].
