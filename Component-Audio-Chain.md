<!--meta
type: component
status: current
updated: 2026-11-07
verified: 2026-10-31
sources:
  - packages/frontend/src/audio/audioChain.ts
  - packages/frontend/src/audio/eqProcessor.ts
  - packages/frontend/src/audio/pitchProcessor.ts
  - packages/frontend/src/audio/staticProcessor.ts
  - packages/frontend/src/audio/stutterProcessor.ts
  - packages/frontend/src/audio/worklet.d.ts
  - packages/frontend/src/hooks/useAudio.ts
  - packages/frontend/src/hooks/useGreeting.ts
  - docs/audio-plan.md
  - packages/frontend/src/services/pollyTts.ts
  - packages/frontend/src/services/browserTts.ts
  - packages/infra/lib/frontend-stack.ts
related: [Component-Frontend-App, Component-Volume-Knob, Component-State-Stores, Component-CRT-Presentation, Source-Nova-Sonic]
-->

# Component Audio Chain

The audio chain is the browser-side Web Audio path for generated speech and TV static. It registers four `AudioWorkletProcessor`s, routes decoded speech through them, exposes volume control through a `GainNode`, and feeds mouth animation by sampling low-frequency analyser energy. It is created by [[Component-Frontend-App]] and updates [[Component-State-Stores]] through `voiceStore`.

## Files

- `packages/frontend/src/audio/audioChain.ts` owns `AudioContext`, worklet registration, node graph, static playback, volume, mouth-open detection, and disposal.
- `packages/frontend/src/audio/stutterProcessor.ts` replays a short ring buffer while stuttering.
- `packages/frontend/src/audio/pitchProcessor.ts` pitch-shifts speech upward using a granular delay-line ring buffer.
- `packages/frontend/src/audio/eqProcessor.ts` adds a fixed bandpass-filtered signal back into the dry signal; its coefficients, not the comments, determine the response.
- `packages/frontend/src/audio/staticProcessor.ts` injects short white-noise bursts.
- `packages/frontend/src/audio/worklet.d.ts` declares worklet globals for TypeScript.
- `packages/frontend/src/hooks/useAudio.ts` subscribes to conversation completion, synthesizes TTS, plays audio, and polls mouth state.

## Exported functions and types

- `interface AudioChain`
  - `init(): Promise<void>`
  - `play(audioBuffer: AudioBuffer): void`
  - `stop(): void`
  - `setVolume(level: number): void`
  - `getIsMouthOpen(): boolean`
  - `triggerStutter(): void`
  - `triggerStaticBurst(): void`
  - `playStatic(durationMs?: number): void`
  - `stopStatic(): void`
  - `dispose(): void`
- `createAudioChain(): AudioChain`
- `interface UseAudioHandle { dispose: () => void; }`
- `createUseAudio(audioChain: AudioChain, budget?: ReturnType<typeof createBudgetDegradation>): UseAudioHandle`

The processor modules register names rather than exporting functions:

- `registerProcessor('stutter-processor', StutterProcessor)`
- `registerProcessor('pitch-processor', PitchProcessor)`
- `registerProcessor('eq-processor', EqProcessor)`
- `registerProcessor('static-processor', StaticProcessor)`

## Graph order

`audioChain.init()` creates and connects:

```text
AudioBufferSourceNode
  -> stutter-processor
  -> pitch-processor
  -> eq-processor
  -> static-processor
  -> AnalyserNode
  -> GainNode
  -> AudioContext.destination
```

`playStatic()` is separate: it creates a looping mono white-noise `AudioBufferSourceNode`, scales each sample by `STATIC_GAIN = 0.11`, and connects it directly to the `GainNode`. The static-only trim is applied before the shared volume gain, so the volume knob still controls both static and speech. Static does not pass through stutter, pitch, EQ, static burst, or analyser.

The `0.11` trim is an RMS-derived starting point from decoding the committed greetings in a browser. It is not a LUFS or post-worklet loudness match; speech EQ and pitch processing change the greeting output level, so the value may need subjective listening calibration.

## Parameters and control surfaces

There are no exported `AudioParam` maps from the worklets. Runtime controls are methods and `MessagePort` messages:

| Node | Control exposed today | Fixed parameters in code |
| --- | --- | --- |
| `stutter-processor` | Port messages `{ type: 'stutter-start' }` and `{ type: 'stutter-stop' }` | 2,205-sample ring buffer, about 50 ms at 44.1 kHz |
| `pitch-processor` | None | `pitchFactor = 1.05`, `RING_SIZE = 8192`, `GRAIN_SIZE = 1024` |
| `eq-processor` | None | hard-coded biquad-like coefficients and `boostGain = 2.0` |
| `static-processor` | Port message `{ type: 'burst' }` | 441-sample burst, `burstGain = 0.15` |
| `playStatic()` source | `playStatic()` / `stopStatic()` | 1-second mono white-noise buffer, sample multiplier `STATIC_GAIN = 0.11` |
| `AnalyserNode` | `getIsMouthOpen()` reads it | `fftSize = 256`, first 8 bins averaged, threshold `100` |
| `GainNode` | `setVolume(level)` | level clamped to `[0, 1]`, 20 ms linear ramp |

### Greeting playback and measurements — checked 2026-11-07

`createUseGreeting()` calls `audioChain.play(greeting.audioBuffer)`, so greetings
already use pitch/EQ. The pitch factor is **+5%**, not an increase in playback
or speaking speed. `triggerStutter()` and `triggerStaticBurst()` have **no
application call sites**: replay and noise bursts stay inactive during normal
greetings. SSML supplies their current onset repetitions.

The EQ comments and research R4 describe a roughly 5 kHz/+6 dB or 4-6 kHz
treatment. Calculating the actual coefficients and `dry + 2 * filtered` mix
gives a response peak near **3340 Hz / +9.54 dB at 44.1 kHz**. Frequency scales
with sample rate; this is not a measured speech loudness boost.

`docs/audio-plan.md` records raw and reconstructed DSP peak/RMS for the first
T158 auditions and shipped greeting-015. The schwa clip is **16560 ms**; its
raw peak is **-7.70 dBFS**, reconstructed DSP peak at 50% volume **-13.29 dBFS**.
No tested clip exceeded full scale before volume or at 50%. The reconstruction
used local Edge decoding at 44.1 kHz and current worklet code in 128-frame
blocks, without looping TV noise or triggered bursts. It is **not LUFS, true
peak, hardware-output capture or human listening**.

A temporary local Vite/Edge check served the private schwa MP3 and started
playback through the app's native worklet chain, then stopped both helpers.
The builder defers adding greeting replay/static triggers until base pacing
is accepted. No DSP settings or trigger wiring changed in this audition.

### Greetings get the DSP; replies do not — checked 2026-11-07

A headless Edge probe of the Vite dev app instrumented `AudioNode.connect`
and recorded `AudioBufferSourceNode -> stutter-processor` for the greeting:
a 9.58 s mono buffer through all four worklets in a 48 kHz context. The
tuning static went straight to `GainNode`, as designed.

Replies take a different path. `synthesizeTurn()` returned `textOnly: true`
because `new PollyClient({})` in `pollyTts.ts` has no region and throws
**`Region is missing`** before any request. `useAudio` then falls back to
`browserTts.speak()`, which uses `speechSynthesis` with **`pitch = 1.2`** and
a browser-chosen voice. That path is outside Web Audio, so no stutter,
pitch, EQ or analyser processing applies. Every current reply uses this
fallback, locally and when deployed.

The greeting's +5% pitch measured about **+0.9 semitone** in a sine test of
the worklet code at 44.1 and 48 kHz. It is a subtle timbre shift, not an
audible "pitch-shifted" voice. Next to fallback replies, which use a
different voice and native pitch, greetings can sound unprocessed even
though they are processed.

Spec 003 retires this path: server-side Polly `audio` events (T029/T036),
played by `useAudio` (T033/T041); T081 deletes browser TTS. Spec 003 never
names the audio chain, so T033 should assert routing through
`audioChain`. `play()` stops the current source on every call, so
sequential segments need queuing rather than playback on arrival.

## Hook behavior

`createUseAudio()` subscribes to `useConversationStore`. When it observes `isStreaming` transition from true to false with non-empty `currentResponseText`, it processes that turn once by `currentTurnIndex`.

Normal path:

1. Set `useVoiceStore.getState().setSpeaking(true)`.
2. Call `synthesizeTurn(text)`.
3. Decode `audioData` in a temporary `AudioContext`.
4. Call `audioChain.play(audioBuffer)`.
5. Poll `audioChain.getIsMouthOpen()` every 50 ms and write `setMouthOpen(isOpen)`.

**Deployment dependency:** `synthesizeTurn` uses a browser-side Polly client,
but the CloudFront CSP in `frontend-stack.ts` does not allow Polly in
`connect-src`. Once this path has credentials and is deployed, the browser
would block the Polly request; no deployment has tested it yet. The exact
voice endpoint and CSP must be reconciled in spec 003's plan. See
[[Component-Infra-Stacks]]. A browser-TTS fallback is not an approved
workaround for the P1 cloud-only requirement.

Fallback path uses browser speech synthesis when budget degradation is in `browser_tts` mode, when Polly returns text-only, or when Polly throws and browser TTS is available.

**Constitutional status:** this describes existing fallback code, not an
approved P1 exception. P1 requires all TTS on AWS; browser speech remains an
unresolved conflict for the next spec. See [[Decision-Browser-TTS-Fallback]]
and [[Concept-Cloud-Only-Inference]].

## The chain is provider-agnostic; the mouth is not viseme-driven

Two properties worth knowing before any TTS provider is reconsidered, both
visible in the graph above:

- **The chain's input is a decoded `AudioBuffer`.** Nothing in stutter, pitch,
  EQ or static knows where the audio came from. Max's voice character is
  therefore portable to any source of PCM, not tied to Polly.
- **Mouth animation reads the `AnalyserNode`, not viseme marks.** The MVP mouth
  is an energy threshold over the first 8 FFT bins. The viseme marks
  [[Contract-Polly-TTS]] fetches and stores are unused here, and are held for
  V1 3D lip-sync.

Together these split the migration question in two: swapping TTS keeps the
character effects and the MVP mouth, and costs the V1 lip-sync path. See
[[Source-Nova-Sonic]].

## Gotchas

- `createUseAudio()` starts mouth polling after `audioChain.play()`, but no callback from `AudioBufferSourceNode.onended` stops polling or resets `isSpeaking` when speech finishes. `dispose()` stops polling, and error/browser fallback paths reset speaking, but the successful audio-buffer path does not.
- `audioChain.play()` is a no-op before `init()` has completed; callers must initialize first.
- `triggerStutter()` always schedules `stutter-stop` after 80 ms and also triggers a static burst.
- `setVolume()` before initialization is buffered in `pendingVolume` and applied after nodes exist.
