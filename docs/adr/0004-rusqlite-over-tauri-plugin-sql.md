# ADR 0004 — rusqlite Direct Over tauri-plugin-sql

**Status:** Accepted

## Context

Tauri offers `tauri-plugin-sql` which exposes raw SQL execution to the frontend. The alternative is wrapping `rusqlite` in typed Tauri commands that the frontend calls.

## Decision

Use `rusqlite` directly in Rust. All DB logic lives in Rust commands. Frontend calls typed commands (`create_session`, `append_chunk`, etc.) — never raw SQL strings.

## Alternatives Considered

- **`tauri-plugin-sql`** — puts SQL strings in React components, no type safety, DB logic scattered across frontend
- **`sqlx`** — compile-time checked queries, async, but overkill for MVP single-user SQLite

## Consequences

- All schema changes require Rust recompile (acceptable — schema is stable)
- Clean boundary: frontend knows nothing about DB structure
- More initial boilerplate for Tauri commands, but pays off immediately
