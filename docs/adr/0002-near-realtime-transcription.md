# ADR 0002 — Near Real-Time Transcription with Sequential Queue

**Status:** Accepted

## Context

True word-by-word real-time transcription (like Google Meet) requires cloud GPU infrastructure — whisper.cpp on Apple Silicon cannot process 2-3s chunks faster than real-time. Post-meeting batch transcription gives best quality but no live feedback.

## Decision

Near real-time: 15-second audio chunks with 3-second overlap, processed sequentially via a Rust queue (one whisper.cpp call at a time). Transcript grows live in the UI as chunks complete. No parallel processing — eliminates overlap reconciliation complexity.

## Alternatives Considered

- **True real-time (2-3s chunks)** — whisper falls behind on CPU/CoreML, 20-40% accuracy drop especially on non-English
- **Post-meeting batch (5min chunks)** — best accuracy but no live transcript during meeting
- **Parallel chunk processing** — faster but requires deduplication/reconciliation of overlap regions

## Consequences

- Text appears with ~15-30s latency during recording (acceptable for meeting notes use case)
- Accuracy close to post-meeting quality
- Simpler queue architecture vs reconciliation logic
- `chunks` table rows are appended sequentially; no `is_final` flag needed
