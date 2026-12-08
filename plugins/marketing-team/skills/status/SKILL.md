---
name: status
description: 'Show what the marketing team is doing and what needs the user - a short list in chat of items waiting for them, what is due or late, and what is next, built from the workspace files; optionally the Marketing Hub board page. Use for "status", "what needs me", "what is the team working on", "show me the Hub", at the start of a working session, and at the end of every routine.'
---

# Status

The answer is a short list in chat, not a report. The Hub page is optional.

1. In a git workspace, `git pull` first.
2. Rebuild the task index (fast, no network; also writes the optional Hub page):
   ```
   python3 ${CLAUDE_PLUGIN_ROOT}/scripts/hub.py --workspace marketing
   ```
3. Read `marketing/index.md` (the table of all work, with stage, due date and what needs the user), the last 30 lines of `marketing/log.md`, and `marketing/goals.md` if it exists. Nothing else.
4. Reply in at most 12 lines:
   - **Needs you** (up to 5, most urgent first): the action and the task it belongs to
   - **Due or late** (up to 3)
   - **Next** (up to 3): the top to-do items by priority and due date
   - one line per goal, if goals exist (`2 of 5 done, by Jan 31`)
   - one suggested focus for today
5. Only if the user asks to see the board: point them to `marketing/hub.html` (open it in a browser), or publish it as an artifact from the file if the session can (publish the file from disk; never paste the HTML into a message). Republish the same artifact each time; its link is the "Marketing Hub" row in `marketing/artifacts.md`.
6. In a git workspace, commit (`status: refresh`) and push if the index changed.
