# ADR 0001 — Swift Sidecar for Audio Capture

**Status:** Accepted

## Context

The app requires both mic input and system audio (to capture remote meeting participants). On macOS, system audio capture requires ScreenCaptureKit, a Swift/ObjC API. Rust has no native system audio capture support on macOS (`cpal` covers mic only).

## Decision

A Swift sidecar process owns all audio capture — both mic and system audio via ScreenCaptureKit. It is bundled as a Tauri external binary and communicates with the Rust backend via IPC.

## Alternatives Considered

- **Rust + ObjC FFI via `objc2`** — possible but low-level, hard to maintain, high risk
- **BlackHole virtual audio driver** — requires user to install a third-party driver; fragile, bad UX

## Consequences

- Requires macOS 13 Ventura minimum (ScreenCaptureKit audio capture stable)
- App must declare `com.apple.security.screen-recording` entitlement
- Two sidecars to maintain: Swift (audio) + whisper.cpp (transcription)
