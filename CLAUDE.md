# Gem Merchants (kaminolabs-splendor)

A personal learning-project clone of a classic gem-trading board game: real-time multiplayer, built with Next.js (App Router, TypeScript) and Supabase (Postgres + Realtime, game state as JSONB), deployed on Vercel. Personal use only. All art is original and procedurally generated; card data is placeholder. See README.md for details.

Framework mode: hobby

## Working Mode — Default to Full Automation

**Default behavior for any Claude session touching this repo: commit, push, open a PR, and merge it — end to end, without pausing for approval.** This applies to workflow-file edits, code changes, docs, everything. Do not stop to ask "should I push this?" or "should I merge this?" — just do it.

The only exception is when the user says, *in that session*, that they want to review before merge or don't want the automation for that particular change. That opt-out is per-session/per-request, not a standing change to this default.

Database migrations are a second exception: see the Supabase section below.

**Workflow-file status after coding:** when a `workflows/*.md` step's code just got implemented and merged in the same session, do NOT mark that step's `Status:` as `done`. Nothing in a coding session runs the live app, so "done" means verified working, not just "code merged." Use `in_progress` with a criteria line noting the code is implemented (and typechecked/linted) but pending manual/live testing. Only flip to `done` once testing has actually happened, reported by the user or done live in a session with a running app.

## Working Process

The loop for any feature: **Design → Code → Test**, with `workflows/*.md` as the single source of truth throughout.

- **Design**: brainstorm/decide, then write the settled decisions into the relevant `workflows/*.md` step (`Status: not_started`, detailed enough for a different session to build from without re-deriving decisions). Not-yet-decided things go in `workflows/backlog.md` or `workflows/ideas.md` first and get promoted to a real step once decided. `workflows/notes.md` holds cross-cutting observations that don't belong to one feature.
- **Code**: picks up from the workflow step, implements it, sets `Status: in_progress` with a "pending testing" criteria note. Never `done` from a coding session alone.
- **Test**: the user tests manually.
  - Works → `Status: done`.
  - Bug → back to Code, append a "BUG FOUND + FIXED" (or still investigating) criteria note, stays `in_progress`, loop again.

### Which model for which stage

- **Design → Opus.** Brainstorming, clarifying requirements, writing settled decisions into `workflows/*.md`.
- **Code and Test fixes → Sonnet.** Implementing from a workflow step that already holds the decisions, plus bug fixes found in testing.
- **Mid-build design decision → Opus.** If coding hits something the workflow step didn't settle and that is structural (schema change, new integration, change to how features fit together), stop, take that one decision to Opus, write it into the workflow file, then return to Sonnet. Small local choices stay in the Sonnet session.

A session whose stage doesn't match its model says so at the start and asks the user before continuing.

Design → Code → Test-prep back-to-back in one session is fine; the workflow-file boundary is what matters. Every settled decision goes into a workflow file or this CLAUDE.md, never only into chat.

## Database schema

- **Superset**: `supabase/superset.sql` is one destructive full-schema file that drops and recreates the entire schema. It always reflects the complete current schema.
- **Subsets**: numbered migration files (`supabase/subset_01.sql`, `subset_02.sql`, ...), each holding only the changes for that step, applied in order to an existing database without losing data. The original schema is the baseline already applied; the first new change is `subset_01.sql`.
- **Every schema change goes in both**: a new subset with just the change, and the same change folded into the superset. Never edit a subset after it has been applied; add a new one.
- Fresh database = run the superset. Existing database = run the subsets it hasn't had yet. Both paths must end at the same schema.
- Table prefix: `splendor_`. Every new table must start with it.

## Supabase

- Connector: Supabase General Projects
- Project: https://ucgrznkpmdayvdsibbsi.supabase.co (shared project; it already holds `splendor_games`)

Use only this connector. If it is unavailable, or its project URL does not match the one above, stop and tell the user. Never use another one.

**Migrations need the user's sign-off. This overrides full automation.**
1. Write the subset file and fold the change into the superset.
2. Check which migrations the database already has.
3. Show the user the project, the file name and the full SQL, and point out anything that drops or overwrites data. Wait for a clear yes.
4. Apply exactly that SQL with the connector's apply_migration tool, then confirm it succeeded. If the SQL changes, ask again.
5. Only then merge code that depends on it. Without a yes, leave the pull request open and the migration unapplied.

Schema changes go through this process only. Never run the superset against a database that holds data.
