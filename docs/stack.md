# Tech Stack

- **Desktop**: Tauri v2 + React + Vite
- **UI**: shadcn/ui + Tailwind CSS
- **Audio capture**: Swift sidecar (ScreenCaptureKit — mic + system audio). macOS 13+ minimum.
- **Transcription**: whisper.cpp via Tauri `externalBin` sidecar (sourced from GitHub Releases at build time)
- **Whisper model**: `ggml-base` (multilingual, 141MB) — downloaded on first launch, not bundled
- **Summary API**: BYOK — Anthropic, OpenAI, Google via Vercel AI SDK (runs in React frontend)
- **API key storage**: `tauri-plugin-store` (encrypted on disk, loaded into JS memory per call)
- **Database**: SQLite via `rusqlite` (Rust commands expose typed API — frontend never writes raw SQL)
- **Audio files**: Deleted after transcription (privacy + disk space)
