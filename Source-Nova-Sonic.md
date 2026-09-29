<!--meta
type: source
status: current
updated: 2026-09-29
verified: 2026-09-29
sources:
  - https://aws.amazon.com/blogs/aws/introducing-amazon-nova-sonic-human-like-voice-conversations-for-generative-ai-applications/
  - https://docs.aws.amazon.com/nova/latest/nova2-userguide/using-conversational-speech.html
  - https://docs.aws.amazon.com/bedrock/latest/userguide/model-catalog-nova-2-sonic.html
  - https://docs.aws.amazon.com/nova/latest/nova2-userguide/speech-prompt-engineering.html
related: [Source-Amazon-Polly, Source-AgentCore-Bidirectional-Streaming, Decision-Polly-Voice, Component-Speech-Input, Contract-Polly-TTS]
-->

# Source: Amazon Nova Sonic

AWS documentation and launch material for Amazon Nova Sonic, read 2026-09-29.
Researched to answer a direct question: **is Nova Sonic a replacement for
Amazon Polly?** The short answer is no — it is a replacement for something
larger. The analysis section below is flagged as analysis, not fact, and no
decision has been taken.

## What it is

A **speech-to-speech** foundation model. Audio goes in, audio comes out, and
the model does the understanding and the generating itself. It replaces the
conventional three-part pipeline — speech recognition, then a text LLM, then
text-to-speech — with a single model.

The pitch is that unifying them preserves what the segmented pipeline throws
away: tone, pause, inflection, and the prosody of the speaker. It adapts its
delivery to the input's own prosody, and handles turn-taking, interruption and
barge-in natively.

## Two generations

| | Nova Sonic | Nova 2 Sonic |
| --- | --- | --- |
| Model ID | `amazon.nova-sonic-v1:0` | `amazon.nova-2-sonic-v1:0` |
| Announced | April 2025 | GA 2 December 2025 |
| Context | 300K tokens | 1M tokens |
| Max output | — | 64K tokens |
| Regions at launch | `us-east-1` | 4 regions (below) |

Nova 2 Sonic is available in `us-east-1`, `us-west-2`, `eu-north-1`
(Stockholm) and `ap-northeast-1` (Tokyo), **in-region only** — there is no
global or geo cross-region inference for it. Its end-of-life is no sooner than
2 December 2026, with a legacy period of at least six months after that.

Two in-place updates have shipped since GA, with no API change:

- **March 2026** — added **Polly-compatible voices**, for "consistent voice
  experiences across Amazon Nova 2 Sonic and Polly TTS."
- **May 2026** — 88% fewer speech hallucinations, 52% less speaker drift, 28%
  fewer critical errors.

## How you call it

`InvokeModelWithBidirectionalStream` on `bedrock-runtime`, over HTTP/2. It is a
persistent, event-driven, full-duplex stream, not a request/response call — the
same class of API as the one surveyed in
[[Source-AgentCore-Bidirectional-Streaming]].

**A connection lasts at most 8 minutes.** Longer conversations require a
documented session-continuation pattern that opens a fresh connection and
replays context.

### Output event sequence

For each turn, in order:

1. `completionStart`
2. **ASR transcription** of the user's speech (`role: USER`,
   `generationStage: FINAL`)
3. Optional **tool use** events
4. **`SPECULATIVE` text** — a preview of the speech the model plans to produce
   (`role: ASSISTANT`)
5. **Audio output** as base64 chunks
6. **`FINAL` text** — a sentence-level transcript of what was actually spoken

Audio is generated faster than real time, so the client buffers it. On
interruption the model emits a notification and the client must flush its
queue.

Note what the stream contains and what it does not: transcripts and audio, but
**no speech marks and no visemes**.

## Capabilities

Automatic language detection and mid-conversation switching, polyglot voices,
asynchronous tool handling (it keeps speaking while a tool runs), cross-modal
text-and-audio input, and intelligent turn-taking that distinguishes a pause
from a finished thought.

## What Bedrock does *not* support for it

On `bedrock-runtime`, Nova 2 Sonic supports response streaming and nothing
else from the surrounding Bedrock toolkit. Explicitly unsupported:

- **Guardrails**
- **Count tokens** (the same shape as the gap recorded in
  [[Decision-AgentCore-Runtime-V2]] for our Haiku model)
- Knowledge bases, Agents, Flows, Prompt management
- Model evaluation, Abuse detection, Intelligent prompt routing

## Prompt engineering constraints

The speech prompt-engineering guide tells you to write prompts for the ear:
no markdown, no bullet lists, no visual formatting. It also says, directly, to
**avoid requesting voice characteristic modifications** — accent, age,
singing — **or sound effects**. The model's voice is the voice you get.

## Pricing

Billed per token in both directions, with **audio and text priced separately**.
Audio tokens are the dominant cost for a voice application.

⚠️ **We do not have AWS's published rates.** The Bedrock and Nova pricing pages
render their speech-to-speech tables client-side, so the numbers are not
retrievable from the page source, and the model card defers to those pages.
Third-party aggregators quote roughly $3.00 per 1M audio input tokens and
$12.00 per 1M audio output tokens, but that provenance is not good enough for
[[Concept-Budget-Ceiling]], which requires published rates. **Confirm from the
AWS console or pricing page before any cost decision rests on it**, and note
that the audio-tokens-per-second-of-speech ratio is also unknown — without it
no Polly comparison can be computed at all.

What *is* certain is the **shape** of the cost, and the shape is the part that
matters (below).

## Analysis

*Analysis, not fact. Nothing here has been decided.*

### It is not a Polly replacement

Polly converts our reply text into audio. Nova Sonic listens, thinks and
speaks. Adopting it does not swap out Polly; it dissolves
[[Component-Speech-Input]], the text model chosen in
[[Decision-LLM-Model-Selection]], and Polly into one component. That is an
architecture change, and it fires the Spec Kit trigger for a new AWS resource
and a cost-model change.

### Four things it would cost us

1. **Visemes.** The output stream has no speech marks. Our binary
   analyser-driven mouth in [[Component-Audio-Chain]] would survive, because it
   works off the audio signal — but the phoneme-accurate lip-sync path that
   [[Contract-Polly-TTS]] stores viseme marks for would have no data source.
2. **Free replay.** Polly audio can be cached and replayed for nothing, which
   is what makes [[Contract-Greeting-Manifest]] cheap *and* what hides the V2
   cold start. A live per-session model has nothing to pre-render.
3. **Guardrails.** Unsupported on this model. For a public character with an IP
   posture to defend ([[Concept-IP-And-Legal-Posture]]), that protection would
   have to move somewhere else.
4. **Cost predictability.** Polly bills characters of *our reply*. Nova Sonic
   bills audio tokens for the *whole conversation* — we would pay to listen,
   and pay for the silence inside an open connection. Our per-session caps are
   expressed in text tokens; they would all need re-deriving.

### What it would not cost us

The character effects. Max's stutter, pitch shift, EQ and static are an
AudioWorklet chain applied to decoded audio, so they work on any PCM source.
Nova Sonic audio could feed the same chain. And because the model forbids
prompting for voice effects, DSP is the *only* place the glitch could live —
which is exactly where it lives today.

### The interesting option is a hybrid

The March 2026 Polly-compatible voices are the strongest signal in the
material: AWS deliberately built a voice-identity bridge so the same character
can be rendered by both services. That makes a split plausible — pre-rendered
Polly greetings and cached lines for cold start and cheap repeats, live Nova
Sonic for conversation, one consistent voice across both.

That is a question for the architecture re-evaluation, not a proposal.

See also: [[Source-Amazon-Polly]], [[Source-AgentCore-Bidirectional-Streaming]],
[[Decision-Polly-Voice]], [[Concept-Budget-Ceiling]], [[Index]].
