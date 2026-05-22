# UI Spec

## Tray Icon

```
⚫ idle → 🔴 recording → ⚙️ processing
Actions: New Session, Start, Stop
```

## Main Window

```
┌──────────────┬──────────────────────────────┐
│ Sidebar      │ Main                          │
│ [sessions]   │ → default: New Session UI     │
│              │ → selected: Session Detail    │
│ ⚙ Settings  │   transcript + summaries      │
└──────────────┴──────────────────────────────┘
```

## Session Detail

```
[Transcript (editable, auto-save on blur)] | [Summary ← 2/2 →]
[Format: Standup ▼] [Generar]
```

## Settings

- API Keys (Anthropic / OpenAI / Google)
- Default model per provider
- Auto-summarize toggle (triggers on status=done using default format)
- Summary formats (name + prompt template, add custom)

## First-Run Onboarding

- Download `ggml-base` model on first launch
- Progress indicator
- Option to download larger models (ggml-small, ggml-medium) for better accuracy

## Default Summary Formats

| Name | Purpose |
|------|---------|
| Standup | What was discussed, decisions, blockers |
| Action Items | Bulleted tasks with owners |
| Executive Summary | 3-5 sentence overview |
| Raw Notes | Minimal cleanup, preserve everything |
