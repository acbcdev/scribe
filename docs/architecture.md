# Architecture

## Recording Flow

```
mic + system audio
       ↓
  Swift sidecar (ScreenCaptureKit)
       ↓
  15s audio chunks → Rust queue (sequential, one at a time)
       ↓
  whisper.cpp sidecar
       ↓
  chunk row → SQLite → UI updates live
       ↓ (on status=done)
  user edits transcript (optional) → auto-save on blur
       ↓
  pick format → Vercel AI SDK → summary row (never overwrite)
```

## Data Model

```sql
sessions (
  id, title, created_at, duration,
  status TEXT,      -- recording | processing | done | error
  error_msg TEXT    -- nullable
)

chunks (
  id, session_id, index,
  text TEXT,        -- mutable, user-editable
  start_ms, end_ms
)

summaries (
  id, session_id, content,
  format_name, model, provider, created_at
)

summary_formats (
  id, name,
  prompt_template TEXT,
  is_default BOOLEAN
)
```

## Key Constraints

- Chunks processed sequentially — no parallel whisper calls
- Sessions are immutable once stopped — no resume
- Summaries never overwritten — always append new row
- Audio deleted immediately after chunk transcribed
