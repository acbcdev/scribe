# ADR 0003 — whisper.cpp Model Downloaded on First Launch

**Status:** Accepted

## Context

`ggml-base` (multilingual) is 141MB. Bundling it in the installer bloats the download and prevents users from upgrading models later.

## Decision

Model file is not bundled. On first launch, a setup screen downloads `ggml-base` (default). Users can later download larger models (e.g. `ggml-small` at 461MB) from Settings for better accuracy.

## Alternatives Considered

- **Bundle in installer** — simple but 141MB+ installer, can't swap models
- **User-supplied model path** — too much friction for non-technical users

## Consequences

- First-run onboarding screen required (not in original MVP plan — added to scope)
- Requires internet connection on first launch
- whisper.cpp binary sourced from GitHub Releases at build time via Tauri `externalBin`
