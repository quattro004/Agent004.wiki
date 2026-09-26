<!--meta
type: source
status: current
updated: 2026-09-26
verified: 2026-09-26
sources:
  - docs/max-height-image-prompts.md
related: [Component-CRT-Presentation, Feature-Max-Height-Core, Concept-IP-And-Legal-Posture, Source-Personality-Bible]
-->

# Source: Image Prompts

Source path: `docs/max-height-image-prompts.md`.

This document defines image-generation prompts for Max Height avatar frames. It
is asset-generation guidance, not current implementation proof. Cross-check
actual files under the frontend package before claiming a frame exists.

## Asset target

The prompts target seven PNG frames in `packages/frontend/public/avatar/`:

| File | Intended frame |
| --- | --- |
| `idle.png` | Neutral smirk |
| `talk-1.png` | Open-mouth speech |
| `talk-2.png` | Alternate mouth shape |
| `glitch.png` | Corrupted signal frame |
| `blink.png` | Eyes closed |
| `laugh.png` | Theatrical laugh |
| `side-eye.png` | Suspicious/conspiratorial glance |

## Hard constraints

- The character must be Max Height, not a real celebrity.
- Background must be solid black for CRT-frame integration.
- Use a consistent character across frames, preferably with seed locking or
  image-to-image variation.
- Use PNG output.
- Test frames inside the TV presentation before generating a full set.

See [[Concept-IP-And-Legal-Posture]] for why likeness boundaries matter.

## Style directions

The source offers three visual directions:

| Style | Summary |
| --- | --- |
| Retro-digital CG | Low-poly, neon, uncanny early-computer-render feel |
| Pop-art illustrated | Bold outlines, halftone, high-contrast graphic poster look |
| Retro CG cartoon | Cel-shaded, exaggerated, clean animation style |

Each style provides a base prompt plus additions for the seven frames.

## Implementation relevance

These prompts support [[Component-CRT-Presentation]] and
[[Feature-Max-Height-Core]] by giving the app a consistent 2D avatar set while
3D work remains separate. They also preserve the project rule that Max Height is
inspired-by and legally distinct, not a replica.

## Agent takeaway

Use this page to understand intended static avatar frame semantics. Do not paste
or publish generated prompts blindly; review them against current IP and public
wiki rules before using them in product-visible copy.
