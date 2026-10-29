<!--meta
type: source
status: current
updated: 2026-10-29
verified: 2026-09-29
sources:
  - https://aws.amazon.com/blogs/aws/introducing-amazon-nova-sonic-human-like-voice-conversations-for-generative-ai-applications/
  - https://docs.aws.amazon.com/nova/latest/nova2-userguide/using-conversational-speech.html
  - https://docs.aws.amazon.com/bedrock/latest/userguide/model-catalog-nova-2-sonic.html
  - https://docs.aws.amazon.com/nova/latest/nova2-userguide/speech-prompt-engineering.html
  - https://aws.amazon.com/nova/pricing/
  - https://aws.amazon.com/blogs/machine-learning/how-loka-built-a-natural-low-latency-voice-agent-with-amazon-nova-2-sonic/
  - https://docs.aws.amazon.com/bedrock/latest/userguide/model-lifecycle-legacy.html
  - https://aws.amazon.com/about-aws/whats-new/2026/10/amazon-nova-2.5-Sonic/
  - https://docs.aws.amazon.com/ai/responsible-ai/nova-2-5-sonic/overview.html
  - https://docs.aws.amazon.com/bedrock/latest/userguide/model-lifecycle.html
  - https://strandsagents.com/blog/bidi-agents-now-ga/
related: [Source-Amazon-Polly, Source-AgentCore-Bidirectional-Streaming, Source-Strands-Bidi-Agents, Decision-Polly-Voice, Component-Speech-Input, Contract-Polly-TTS, Concept-Budget-Ceiling, Source-Bedrock-Model-Lifecycle]
-->

# Source: Amazon Nova Sonic

AWS documentation and launch material for Amazon Nova Sonic, read 2026-09-29
and refreshed 2026-10-09 for Nova 2.5 Sonic. Researched to answer a direct question: **is Nova Sonic a replacement for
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

## Generations

| | Nova Sonic | Nova 2 Sonic | Nova 2.5 Sonic |
| --- | --- | --- | --- |
| Model ID | `amazon.nova-sonic-v1:0` | `amazon.nova-2-sonic-v1:0` | *unverified* (below) |
| Announced | April 2025 | GA 2 December 2025 | GA October 2026 |
| Context | 300K tokens | 1M tokens | 256K *(announcement only)* |
| Max output | — | 64K tokens | — |
| Regions at launch | `us-east-1` | 4 regions (below) | The same 4 |
| Lifecycle | **EOL 2026-09-14 — gone** | Active | Active, **current** policy |

**v1 is gone; two generations remain.** Nova Sonic v1 entered Legacy on
2026-03-13 and reached **end-of-life on 2026-09-14**. This page originally
presented it as a live alternative; it is not, and the v1 figures below are
kept only as history. See [[Source-Bedrock-Model-Lifecycle]]. When this page
was first written, Nova 2 Sonic was the only live generation. Nova 2.5 Sonic
joined it in October 2026 (see below).

Nova 2 Sonic is available in `us-east-1`, `us-west-2`, `eu-north-1`
(Stockholm) and `ap-northeast-1` (Tokyo), **in-region only** — there is no
global or geo cross-region inference for it. That matters for region choice:
our Claude model runs on a **global** cross-region profile, so a hybrid would
pin the voice half to a specific Region. `us-west-2` supports both.

Its EOL is no sooner than 2 December 2026. That is a **floor, not a
schedule** — the model is Active, and Legacy is a notice period of at least six
months that runs *before* EOL, not after it.

Two in-place updates have shipped since GA, with no API change:

- **March 2026** — added **Polly-compatible voices**, for "consistent voice
  experiences across Amazon Nova 2 Sonic and Polly TTS."
- **May 2026** — 88% fewer speech hallucinations, 52% less speaker drift, 28%
  fewer critical errors.

## Nova 2.5 Sonic — October 2026

Announced GA by AWS in October 2026 and read on 2026-10-09. It claims improved
reasoning, instruction following and tool-calling accuracy, plus lower
latency. AWS's service card calls it a successor offering "the same API
surface, voices, and language support". That means the event sequence and the
missing visemes described below still apply. The card also tells customers to
retest their own use cases rather than assume equivalent results.

- **Same Regions, but not the same price.** The announcement says it is priced
  the same as Nova 2 Sonic. The builder read the `us-west-2` pricing table on
  2026-10-29, and it disagrees: **speech is about 6% dearer**, while text is
  unchanged (see Pricing below). The derived 25 tokens/second has not been
  checked for 2.5.
- **No model card yet.** The Strands examples use `amazon.nova-2-5-sonic`.
  On 2026-10-09 neither that ID nor a Bedrock model card for 2.5 could be
  found. The 256K context comes only from the announcement, and it is a
  quarter of Nova 2 Sonic's 1M. Its cross-Region inference support and the
  Bedrock features it supports (Guardrails, CountTokens) are also unknown.
  Treat all three as unverified until the card appears.
- **A different lifecycle policy.** It launched after 2026-09-07, so the
  *current* Bedrock policy governs it, not the legacy one that covers
  everything else here. That policy allows a **45-day** Legacy period as well
  as six months, and has no 12-month minimum. Read the card's *Legacy period*
  before relying on it. See [[Source-Bedrock-Model-Lifecycle]].
- **Strands `BidiAgent` went GA alongside it**, and it automates the 8-minute
  reconnect, in Python only. See [[Source-Strands-Bidi-Agents]].

## How you call it

`InvokeModelWithBidirectionalStream` on `bedrock-runtime`, over HTTP/2. It is a
persistent, event-driven, full-duplex stream, not a request/response call — the
same class of API as the one surveyed in
[[Source-AgentCore-Bidirectional-Streaming]].

**A connection lasts at most 8 minutes.** Longer conversations require a
documented session-continuation pattern that opens a fresh connection and
replays context. Strands' Python `BidiAgent` now does this automatically
([[Source-Strands-Bidi-Agents]]). A TypeScript caller still has to build it.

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
Rates read from the AWS pricing page on 2026-09-29 (the tables render
client-side, so they had to be read in a browser):

**US East (N. Virginia)** — price per 1M tokens:

| Model | Modality | Input | Output |
| --- | --- | --- | --- |
| Nova Sonic *(EOL, history only)* | Speech | $3.40 | $13.60 |
| Nova Sonic *(EOL, history only)* | Text | $0.06 | $0.24 |
| **Nova 2 Sonic** | **Speech** | **$3.00** | **$12.00** |
| **Nova 2 Sonic** | **Text** | **$0.33** | **$2.75** |

**US West (Oregon)** — read again by the builder on 2026-10-29, price per 1M
tokens:

| Model | Modality | Input | Output |
| --- | --- | --- | --- |
| **Nova 2 Sonic** | **Speech** | **$3.00** | **$12.00** |
| **Nova 2 Sonic** | **Text** | **$0.319** | **$2.651** |
| **Nova 2.5 Sonic** | **Speech** | **$3.1832** | **$12.7329** |
| **Nova 2.5 Sonic** | **Text** | **$0.319** | **$2.651** |

Nova 2 Sonic's speech matches `us-east-1`, and its text is fractionally
cheaper, so the region choice is a (small) cost decision as well as a latency
one. **Nova 2.5 Sonic speech costs about 6.1% more** than Nova 2 Sonic's,
despite AWS's launch announcement saying the price is the same. The worked
comparison below uses Nova 2 Sonic's rates.

The generational comparison is now historical rather than a decision — v1 is
EOL — but it explains the shape of what remains. Nova 2 Sonic **speech** is
~12% *cheaper* than v1, while its **text** tokens are dramatically dearer:
5.5x on input and 11.5x on output. That matters more than it looks, because
AWS's note says text tokens cover "speech-to-text transcription, tool calls for
task completion or knowledge grounding, **adding conversation history to the
session**". A tool-using agent with memory pays text rates on all of it, and
there is no cheaper generation to fall back to.

### Converting tokens to seconds

The pricing page gives no tokens-per-second rate, which is what a comparison
actually needs. AWS's own Loka case study supplies it indirectly: *"Nova 2 Sonic
costs approximately $0.27 per hour of the input audio."*

At $3.00 per 1M input tokens that is 90,000 tokens per hour, or **25 audio
tokens per second**. The arithmetic is exact, so the rate is almost certainly
25/s by construction rather than a coincidence — but it is **derived, not
published**, and should be re-checked against a real session's `usage` counts
before anything depends on it.

From there:

| | Rate |
| --- | --- |
| Audio **in** (user speaking) | **$0.27** per hour |
| Audio **out** (Max speaking) | **$1.08** per hour |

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
4. **Cost *shape*.** Polly bills characters of *our reply*. Nova Sonic bills
   audio tokens across the *whole conversation* — we would pay to listen, and
   pay for streamed silence unless the client gates it with voice-activity
   detection. Per-session caps currently expressed in text tokens would need
   re-deriving in seconds of audio. Note this is a statement about shape, not
   magnitude; see the worked comparison below.

### The cost comparison, worked

Against the R0 worst case of 50 maximum replies of ~1,000 characters each:

| Path | Worst-case cost |
| --- | --- |
| **Polly Neural**, dual-billed audio + visemes: 100,000 characters at $16.00/1M | **$1.60 before free tier** ($0 if the account is eligible and has unused allowance; not verified here) |
| **Nova 2 Sonic** speaking the same replies: ~1,000 characters is ~195 words, about 75 seconds of delivery, so ~1.04 hours at $1.08/hour | **~$1.13** |

So the speaking half of Nova Sonic is *cheaper* than Polly's double-billed
dual call. Nova Sonic then adds audio **input** ($0.27 per hour of open
microphone) and text tokens for transcription, tool calls and conversation
history — but it also **removes** the separate text-model spend, because it
replaces the model in [[Decision-LLM-Model-Selection]] rather than sitting
alongside it.

Two caveats on those numbers. The 25-tokens-per-second rate is derived rather
than published, and the 75-seconds-per-reply figure rests on an assumed
speaking rate. Both want checking against a real session before they decide
anything.

The conclusion that matters: **cost is not the argument against Nova Sonic.**
The arguments are visemes, free replay, Guardrails and the loss of a text seam.
Anyone who reaches for "it would be more expensive" should check this table
first — as this page's first draft failed to.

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
