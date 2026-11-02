<!--meta
type: decision
status: current
updated: 2026-11-02
verified: 2026-09-30
sources:
  - https://docs.aws.amazon.com/polly/latest/dg/supportedtags.html
  - https://docs.aws.amazon.com/polly/latest/dg/phoneme-tag.html
  - https://docs.aws.amazon.com/polly/latest/dg/ph-table-english-us.html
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

## Open problem: written stutters are spelled out

Recorded 2026-11-02, from the builder listening to the greeting MP3s. Nothing is
fixed and the probe below has **not** been run.

**Symptom.** Max says "b b ball" (letter names) instead of "buh-buh-ball".

**Cause (read from the code, not yet reproduced in isolation).** Stutters reach
Polly as literal hyphenated text, and Polly reads a lone letter as its name.
The hand-tuned greeting SSML (`packages/frontend/scripts/greetingSsml.ts`) has
`b-b-buffering`, `L-l-ladies`, `p-pixels`. `systemPrompt.ts` tells the model to
write `M-m-m-Max` and `W-w-welcome`, and `stutterInjection.ts` injects the same
forms. The planned server-side Polly path (spec 003 T029) would inherit the
problem on every reply.

**Speech marks are not the fix.** Marks are timing and mouth-shape output. They
never change how the audio sounds. They also bill like speech, roughly
doubling Polly's per-reply cost (see [[Concept-Budget-Ceiling]]).

**Proposed fix.** One tested function, for example `stutterToSsml`, rewrites
`X-x-word` into phonetic onsets, shared by the greeting generator and T029:

- `<phoneme alphabet="ipa" ph="bə">b</phoneme>`, or
- `<sub alias="buh">b</sub>`.

Alternatively or additionally, the browser's `stutterProcessor.ts` worklet
replays about 50 ms of audio and needs no extra Polly call.

**Docs check (2026-11-02, Polly Developer Guide).** Verified from AWS's pages, not
by listening:

- `<phoneme>` and `<sub>` are both **fully available on Neural voices**
  ([Supported SSML tags](https://docs.aws.amazon.com/polly/latest/dg/supportedtags.html),
  [phoneme](https://docs.aws.amazon.com/polly/latest/dg/phoneme-tag.html),
  [sub](https://docs.aws.amazon.com/polly/latest/dg/sub-tag.html)). Unsupported
  tags in Neural return an error, so a wrong tag fails loudly.
- `<phoneme>` takes `alphabet` (`ipa` or `x-sampa`) and `ph`. The en-US table
  ([phoneme table](https://docs.aws.amazon.com/polly/latest/dg/ph-table-english-us.html))
  lists IPA `b`, `d`, `f`, `ɡ`, `k`, `l`, `m`, `p`, `s`, `t`, `w`, the schwa `ə`
  ("arena") and the strut vowel `ʌ`, so `bə` and `bʌ` are valid. The table is
  written for `Matthew`'s language, en-US.
- **`<say-as interpret-as="characters">` is not an option.** Neural does not
  support it: the sentence is synthesized with the Standard voice but billed as
  Neural.
- `<sub alias="...">` substitutes a word for the text; the docs show only
  acronym examples, so using it for a non-word like "buh" is untested.

**Still unverified (needs the probe, by ear).** How natural each form sounds;
whether `bə` (unstressed schwa) or `bʌ` (stressed, "buh") reads as a stutter;
and that `<phoneme>` nests cleanly inside our `<prosody rate>` wrapper. My
expectation, not a documented fact: `<phoneme>` is more deterministic than
`<sub>`, because a made-up word like "buh" still goes through the voice's
spelling rules.

**Probe first (about a cent).** Synthesize one greeting with `bə`, `bʌ` and
`<sub alias="buh">` and listen.

**Process.** A bug fix to existing behavior: no new spec, no separate issue. It
is tracked as spec 003 task **T158** and fixed on the `003-architecture-review`
branch with the architecture refactor. TDD applies (a failing test for the
transform first), then regenerate the greetings and listen. T081 deletes
`pollyTts.ts`, which the greeting generator imports `wrapInSsml` from, so the
shared transform must live elsewhere.

## Status/verification

Verified against `research.md` R4 and `plan.md` on 2026-09-26; rates and free
tier re-verified against AWS's pricing page on 2026-09-29. The exact browser
fallback parameters are intentionally different from Polly DSP values; see
[[Decision-Browser-TTS-Fallback]] before comparing pitch numbers.
