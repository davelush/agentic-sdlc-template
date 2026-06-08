---
type: reference
last-verified: 2026-06-08
---

# Shaping with Claude — a how-to

The [playbook](../practices/playbook.md#1-shape) describes *why* shaping runs as a brief → discuss → prototype loop on a non-technical surface. This is the operational recipe: the tools, the one-time setup, the two refresh habits, and the reusable prompts.

Shaping deliberately lives on the claude.ai web surface (Google Drive, a shared Claude Project, Claude Design) rather than in the repo, so the whole squad — not just engineers — can drive it. Work re-enters the repo at the Plan handoff; see the playbook's [Plan](../practices/playbook.md#2-plan) section for that boundary.

## Set up a brief (once)

1. Make a Drive folder for the brief.
2. Create the brief as a Google Doc from [`prd-pitch.md`](../../delivery/_templates/prd-pitch.md) — Problem / Appetite / Solution / Must-have & Won't-do / How it lands / Rabbit holes / Open questions.
3. Create a shared Claude Project for the brief and share it with the squad.
4. Add the repo to the project's knowledge via the GitHub connector.
5. Paste the squad's shaping conventions into the project's custom instructions, so every chat starts shaped the same way.

## What lives where

| Thing | Home |
|-------|------|
| Brief | Google Doc, in the Drive folder — **source of truth** |
| Discussions | Meetings; transcripts in the Drive folder |
| Shared thinking | Chats in the shared Claude Project |
| Design | Claude Design canvas (linked from the Project) |
| Code | The GitHub repo (synced into the Project for review) |
| Committed brief snapshot | `delivery/YYYY-mm-dd-<name>/prd-pitch.md` — a point-in-time copy, not the master |

## Two refresh habits

Context is shared through two surfaces that don't auto-update inside a chat. Two refreshes — that's the whole discipline.

- **Pull the latest Doc into the chat when you need the current brief.** Drive syncs live at the chat level, so a freshly referenced Doc is always current. It can't be pinned as shared-project knowledge, so pull it in each time.
- **Sync the repo before a review chat.** The repo in the project is a manual snapshot — hit Sync first, or you're reviewing stale code.

## Snapshotting into the repo

The brief is mastered in Drive, but you can commit a snapshot into the increment folder at any point — not only at the Plan handoff — so a "how might we" conversation can run alongside the code in Claude Code. To take a snapshot:

1. Copy the current Drive doc into `delivery/YYYY-mm-dd-<name>/prd-pitch.md`.
2. Fill in `drive-link`, `doc-version`, and `snapshot-date` in the front matter so the snapshot points back at its master.
3. Keep editing the Drive doc — never the committed copy — and re-snapshot whenever the in-repo version needs to catch up.

## Prompts

**Refine from a discussion** — paste a meeting transcript + the brief:

> Fold the refinements from this discussion into the brief. Keep the structure.

**Prototype** — into Claude Design:

> Prototype this in our design system. The brief below is the source of truth — read it, then explore 2–3 directions for the Solution. Stay inside Won't do.
>
> [paste brief]

**Build** — into Claude Code:

> Build a working prototype of this. The brief (and design direction) below are the source of truth — build toward the intent, not just the visuals. Where the design is ambiguous, make a sensible call. Don't build anything under Won't do.
>
> [paste brief + prototype link]
