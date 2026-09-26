<!--meta
type: source
status: current
updated: 2026-09-26
verified: 2026-09-26
sources:
  - docs/audio-plan.md
related: [Component-Audio-Chain, Contract-Greeting-Manifest, Source-Personality-Bible, Guide-Deployment]
-->

# Source: Audio Plan

Source path: `docs/audio-plan.md`.

This plan covers generating and integrating static greeting MP3s for Max Height.
It is the main source for greeting audio provenance and for the current audio
asset posture in [[Component-Audio-Chain]] and [[Contract-Greeting-Manifest]].

## Core approach

The playback pipeline already existed; the missing piece was the static MP3
asset set. The chosen approach:

- Generate greetings once with Amazon Polly Neural using hand-tuned SSML.
- Commit the generated MP3 files as static frontend assets.
- Measure and write actual durations into the greeting manifest.
- Keep runtime greeting cost at zero because playback uses committed assets.
- Defer expensive video generation; avatar images cover the current visual.

## Current state recorded by the plan

- Greeting selector, playback hook, audio chain and volume wiring were already
  built.
- Polly TTS was already implemented for conversation audio.
- The manifest existed with greeting metadata.
- Sixteen greeting MP3s were generated and committed.
- The generation script and SSML module were built.
- File-existence validation for the greeting manifest was still a gap.

## Decisions

- Amazon Polly is the sole generation provider for these assets.
- SSML is hand-tuned per greeting, but constrained by Polly Neural support.
- Pitch character comes from playback DSP, not Polly SSML pitch.
- Duration calibration must measure MP3s and preserve manifest contract bounds.
- Video is optional/deferred rather than required for MVP greetings.

## Credential and budget posture

Generation used temporary AWS session credentials exported into a local shell,
not long-lived keys and not local credential files. The plan explicitly ties
this to [[Concept-Credential-Hygiene]].

The cost was effectively a one-time static-asset generation cost, not ongoing
runtime spend.

## Corrections discovered

The plan records a useful testing lesson: silently clamping out-of-range audio
durations hid a contract violation. The fix was to throw an aggregated,
actionable error instead of coercing data that would clip playback. One greeting
was retuned to fit the existing ceiling rather than weakening the contract for
all future greetings.

## Remaining follow-up

The next audio work listed by the plan:

- Tune mouth threshold against real Polly audio.
- Add/refine post-audio timing buffer so final words are not clipped.
- Verify greeting volume behavior.
- Run [[Guide-Validation-Gate]] after code changes.

## Agent takeaway

For audio behavior, treat this as source history plus rationale. For the actual
implementation, verify current code and assets before assuming plan status is
still true.
