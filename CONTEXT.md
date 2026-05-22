# Scribe — Domain Glossary

## Core Concepts

**Session** — A single meeting recording lifecycle. Has one transcript (composed of chunks) and zero or more summaries. Immutable once stopped; no resume. Status values: `recording | processing | done | error`.

**Chunk** — A 15-second segment of transcribed audio from a session. Chunks are produced sequentially via a processing queue (one at a time, never parallel). Text is mutable — user can edit to fix transcription errors. Edits persist immediately on blur.

**Transcript** — The ordered sequence of chunks belonging to a session. Grows live during recording as chunks complete. Editable by the user before or after recording ends.

**Summary** — An LLM-generated output derived from a session's transcript using a specific format. Multiple summaries per session are allowed and never overwritten. Generated manually (user clicks "Generar") or automatically when auto-summarize is enabled in Settings.

**Summary Format** — A named prompt template that defines how the LLM structures its output. Four defaults ship with the app: Standup, Action Items, Executive Summary, Raw Notes. Users can add custom formats. Each format is a row in `summary_formats` with a `prompt_template` injected with the transcript at generation time.

**Provider** — An LLM API provider. Three supported: Anthropic, OpenAI, Google. BYOK — user supplies their own API keys stored via `tauri-plugin-store`.

**Sidecar** — A Swift subprocess bundled with the app that owns all audio capture (mic + system audio via ScreenCaptureKit). Communicates with the Tauri backend via IPC. Separate from the whisper.cpp sidecar.

**Model** — A whisper.cpp GGML model file downloaded on first launch. Default: `ggml-base` (multilingual). Not bundled in the installer.
