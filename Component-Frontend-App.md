<!--meta
type: component
status: current
updated: 2026-11-14
verified: 2026-11-14
sources:
  - packages/frontend/src/App.tsx
  - packages/frontend/src/main.tsx
  - packages/frontend/src/config/constants.ts
  - packages/frontend/src/config/wsUrl.ts
  - packages/frontend/src/components/ErrorBoundary.tsx
  - packages/frontend/src/App.css
related: [Component-Audio-Chain, Component-CRT-Presentation, Component-State-Stores, Component-WebSocket-Transport]
-->

# Component Frontend App

The frontend app is a React + Vite single-page shell that renders the TV cabinet experience, owns local TV power/theme/volume state, and wires audio, greeting playback, state stores, and WebSocket send paths together. See also [[Component-CRT-Presentation]], [[Component-Audio-Chain]], [[Component-WebSocket-Transport]], and [[Component-State-Stores]].

## Files

- `packages/frontend/src/main.tsx` mounts React into `#root`, wraps `App` in `StrictMode`, and catches render failures with `ErrorBoundary`.
- `packages/frontend/src/App.tsx` composes the TV scene, power sequence, greeting lifecycle, channel/theme switching, text submission, audio chain, and WebSocket hook.
- `packages/frontend/src/config/constants.ts` defines avatar themes, greeting duration, background timing, tuning duration bounds, and tune-in glitch pattern.
- `packages/frontend/src/config/wsUrl.ts` resolves `VITE_WS_URL` and blocks unsafe production fallbacks.
- `packages/frontend/src/components/ErrorBoundary.tsx` shows an in-character fallback instead of a blank React crash.
- `packages/frontend/src/App.css` positions the TV frame, controls, screen, chat bar, overlays, and LED styles.

## Exported functions and types

- `resolveWsUrl(rawUrl: string | undefined, isProd: boolean): WsUrlResolution` returns `{ url, connect, reason }`; production refuses missing URLs and localhost URLs.
- `interface WsUrlResolution { url: string; connect: boolean; reason: 'ok' | 'missing-prod-url' | 'localhost-in-prod'; }`
- `GREETING_DISPLAY_MS`, `AVATAR_THEMES`, `DEFAULT_AVATAR_THEME`, `BACKGROUND_CYCLE_MS`, `BACKGROUND_FRAME_COUNT`, `BACKGROUND_ASSET_BASE`, `TUNING_MIN_MS`, `TUNING_MAX_MS`, `SETTLING_DURATION_MS`, and `TUNE_IN_GLITCH_PATTERN` are exported constants.
- `type AvatarTheme = 'retro' | 'pop-art' | 'cartoon'`
- `nextTheme(theme: AvatarTheme): AvatarTheme`
- `getRandomTalkFrameIntervalMs(): number`
- `getRandomTalkFrameIndex(): 0 | 1`
- `type TvPowerState = 'off' | 'tuning' | 'settling' | 'on'`
- `App(): JSX.Element`
- `class ErrorBoundary extends Component<ErrorBoundaryProps, ErrorBoundaryState>`

## Composition and data flow

`main.tsx` requires a `root` element and throws if it is missing. It renders:

```tsx
<StrictMode>
  <ErrorBoundary>
    <App />
  </ErrorBoundary>
</StrictMode>
```

`App` creates one `AudioChain` with `createAudioChain()`, passes it to `createUseAudio()` and `createUseGreeting()`, and disposes both on unmount. The visible TV has four power phases:

- `off`: screen and chat input disabled.
- `tuning`: `TuningOverlay` and looping white noise run while greeting audio preloads.
- `settling`: avatar/background appear and `TUNE_IN_GLITCH_PATTERN` can force `glitch`/`idle` frames.
- `on`: greeting playback starts, WebSocket connects, text input can send messages.

The scene inside `CrtFrame` is ordered as background, avatar, broadcast text, session overlay, settling glitch overlay, and tuning overlay. The right-side panel contains `TvKnob`, `ChannelKnob`, and `VolumeKnob`. The `TextInput` lives below the TV in `.chat-bar`, not in the `CrtFrame` footer.

## Store and service connections

- `useConnectionStore` supplies `sessionId` and `sessionState`.
- `useConversationStore` supplies streaming `currentResponseText`, completed `fullText`, and `currentTurnIndex`.
- `useVoiceStore` supplies `isMouthOpen` and `isGreeting` for avatar animation.
- `useWebSocket({ url: WS_URL, sessionId, enabled: isTvOn && wsResolution.connect })` opens the socket only when the TV reaches `on`.
- `handleSend(text)` sends `{ type: 'user_message', payload: { text, turnIndex: currentTurnIndex, inputMethod: 'text' } }` only when the trimmed message is non-empty and the session state is `ACTIVE` or `GREETING`.

`toOverlayState(state, isGreetingDone)` hides terminal overlays until greeting finishes, then maps `ENDED`, `BUDGET_CAPPED`, `RATE_LIMITED`, `SIGNAL_LOST`, and `ERROR` to `SessionStateOverlay`.

## Gotchas

- The visible volume is local `App` state (`useState(6 / 11)`), not `voiceStore` state; TV power cycles preserve the selection. [[Component-Volume-Knob]] covers the current implementation.
- `WS_URL` becomes `ws://invalid` when production URL resolution fails, but the hook is disabled with `enabled: false`; the invalid URL is a placeholder, not an attempted connection.
- Channel change stops greeting audio and cycles avatar theme, but it does not reset conversation or connection stores.
- Session terminal states power the TV off for `ENDED`, `BUDGET_CAPPED`, `RATE_LIMITED`, and `ERROR`, but not for `SIGNAL_LOST`; the signal-lost overlay is displayed while powered on.
