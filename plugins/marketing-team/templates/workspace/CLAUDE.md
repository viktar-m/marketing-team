# Marketing workspace

This folder is the workspace of an AI marketing team (the **marketing-team** plugin: strategist, seo-agent, writer, designer). Everything lives under `marketing/`. The user reads the work in **`marketing/hub.html`** — the Marketing Hub.

- If the plugin's skills (`marketing-team:team-lead` etc.) are available, run the matching skill directly (its description says when). Use `marketing-team:team-lead` only when it's unclear which skill fits, for a request that needs several skills, or for a routine.
- If they are **not** available, tell the user to install the plugin and restart: Claude Code: `/plugin marketplace add viktar-m/marketing-team` then `/plugin install marketing-team@ai-marketing-team`; Claude app: Customize → Plugins → + → Add marketplace → `viktar-m/marketing-team`.

## How to work here

1. **Start of a session:** if this is a git repo, `git pull`. If the user starts without a task or asks "what's going on", show the Hub (`marketing-team:status`) and list what needs them. "Approve / start / drop / reschedule X" moves a task on the board (change its status or due date, rebuild the Hub).
2. **Every request** runs the matching skill here (or `team-lead` when unsure). Read only `marketing/context.md` and the last 30 lines of `marketing/log.md` up front; `brand-brief.md` and `strategy/` are reference files to search, not to read whole.
3. **One task, one deliverable file** with the standard header; no briefs unless the user agrees to follow-up work.
4. **Reply with the short done message** — title, one link, up to 3 things that need the user, one suggested next step. No file paths or process narration.
5. **End of a task:** add one line to `marketing/log.md` and (in git) commit and push. Rebuild the Hub only at the end of a routine or when the user asks to see it.
6. One chat per task. The files are the team's memory: `context.md` (who we are), `log.md` (what happened), `voice-and-rules.md` (the user's corrections as rules).
7. **Learn from corrections.** When the user corrects tone, wording or approach, add a one-line dated rule to `marketing/voice-and-rules.md` in the same task and apply it everywhere in that task. Read that file before writing anything a person will read. Never send, publish or write into the user's mailbox before they approve the text in chat. Your own skills for this workspace go in `.claude/skills/`.

## Status

- Product: {{PRODUCT}}{{WEBSITE_SUFFIX}}
- Workspace created {{DATE}}. Recurring routines: none scheduled yet. Daily AI visibility schedule: {{SCHEDULE_STATE}}.
