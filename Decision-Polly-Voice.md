<!--meta
type: decision
status: current
updated: 2026-09-30
verified: 2026-09-30
sources:
  - specs/001-max-height-ai-character/research.md
  - specs/001-max-height-ai-character/plan.md
  - https://aws.amazon.com/polly/pricing/
related: [Decision-Browser-TTS-Fallback, Decision-LLM-Model-Selection, Contract-Polly-TTS, Component-Audio-Chain, Source-Amazon-Polly, Source-Nova-Sonic]
-->

# Decision: Polly Voice

## Context

Max Height's voice must be cloud-provided, budget-aware, and legally safer than
voice cloning. `plan.md` sets Amazon Polly Neural as the primary TTS service,
and `research.md` R4 selects the concrete voice and audio-processing split.

Voice is part of the user experience and part of the budget. The related
fallback behavior is recorded separately on [[Decision-Browser-TTS-Fallback]],
and the audio processing chain is summarized on [[Component-Audio-Chain]].

## Decision

Use **Amazon Polly Neural, US English voice `Matthew`**, as the primary Max
Height TTS voice.

Concrete source values:

| Item | Source value |
| --- | --- |
| Primary voice | `Matthew` |
| Engine | Amazon Polly Neural |
| Language | US English |
| SSML rate | `<prosody rate="105%">` |
| Pitch treatment | Client-side DSP, not Polly SSML pitch |
| EQ treatment | 4-6 kHz boost in AudioWorklet |
| Alternate voice for A/B testing | `Gregory` |
| Polly Neural price | $16.00 / 1,000,000 characters |
| Standard Polly comparison | $4.00 / 1,000,000 characters |
| Generative Polly comparison | $30.00 / 1,000,000 characters |
| Viseme support | 13-14 US English visemes |
| Viseme timing accuracy | +/- 50-100 ms |

The implementation uses a dual-call architecture: audio MP3 plus viseme JSON,
run with `Promise.all()`. Both calls are billed by character count.

## Consequences

Polly gives Max a consistent primary voice without cloning a performer or
shipping local voice models. That supports [[Concept-Cloud-Only-Inference]] and
the project's IP posture.

Polly Neural has partial SSML support. R4 says `<break>`, `<say-as>`, and
`<phoneme>` are available, but `<prosody>` accepts only `volume` and `rate`; it
does **not** accept `pitch`, and `<emphasis>` is unavailable. Unsupported SSML
in a Neural request is rejected, so pitch is applied during playback instead.

R0's **per-reply** assumption is up to ~1,000 characters: **$0.016** for
*one* Polly request. Its old 50-turn **$0.80** calculation counted audio only.
R4's **$0.20-$0.80/month** projection *does* count two calls at ~200
characters per response, but does not specify monthly turn count and is not
consistent with R0's 500-character average. Neither is a verified monthly
forecast.
The 50-turn session caps are not bound to an authenticated caller (#55), so
they cannot themselves guarantee the $10/month ceiling. See
[[Concept-Budget-Ceiling]] and #47.

### Two corrections to that estimate

Checked against AWS's own pricing page on 2026-09-29 (see
[[Source-Amazon-Polly]]), the spec's figure is wrong in both directions:

- **Two requests per reply.** Speech Marks requests are billed per character
  at the same rate as speech. One 50-turn session of max-length replies is
  **100,000 billed characters and $1.60** before any free-tier allowance,
  not $0.80. This is a *per-session* scenario, not "worst case per month".
- **Free-tier eligibility is account-specific.** Neural covers up to **1M
  characters/month for the account's first 12 months**. An eligible account
  with remaining allowance would pay $0 for that example session. Neither
  account age nor consumption was verified here.

Standard's 5M/month free tier has no such time limit; Neural's does. Actual
**monthly** cost depends on the number and length of sessions, total usage
across the account, and tier eligibility; $1.60 is **not** a monthly upper
bound. #47 owns the voice-path cost and unused-viseme follow-up, while #48
evaluates a different speech architecture rather than changing this path.

## Alternatives considered

| Alternative | Rejected because |
| --- | --- |
| `Stephen` | Sharper articulation, but less warmth for the intended broadcaster tone. |
| ElevenLabs | Much more expensive and raises voice-cloning/IP concerns. |
| Google Cloud TTS | More expensive than Polly Neural in the cited comparison. |
| Amazon Nova Sonic | Not a like-for-like alternative — it is speech-to-speech, so it would replace speech input and the text model too. Researched 2026-09-29, not evaluated as a decision; see [[Source-Nova-Sonic]]. |

## Status/verification

Verified against `research.md` R4 and `plan.md` on 2026-09-26; rates and free
tier re-verified against AWS's pricing page on 2026-09-29. The exact browser
fallback parameters are intentionally different from Polly DSP values; see
[[Decision-Browser-TTS-Fallback]] before comparing pitch numbers.
