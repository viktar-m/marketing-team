---
name: setup
description: 'Set up the full marketing workspace for a product, company or client - folders, session instructions, the brand brief and the short context file every skill reads - in an empty or partly set-up repository or folder, or update the brand brief later. Use for "set up a marketing workspace for X", a new client or product, "write / update our brand brief", or after the 5-minute start when the user wants the whole team.'
---

# Setup

Two parts. Run them in order for a new workspace; run only part 2 to create or update the brand brief.

1. **Workspace** — read and follow `${CLAUDE_SKILL_DIR}/workspace.md`. Skip if `CLAUDE.md` and `marketing/` already exist.
2. **Brand brief and context file** — read and follow `${CLAUDE_SKILL_DIR}/brand.md`.

If the user already ran `start`, reuse `marketing/context.md` and its answers: don't ask the same questions again.

Keep it fast: fetch at most 5 pages of the user's site, ask at most 8 questions in one message, no subagents.
