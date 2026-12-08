# Team rules (short version)

Every skill and agent reads this file, not the full `conventions.md`. Open `conventions.md` only for a detail this page doesn't cover (Hub stages, briefs, artifacts).

## Read only what the task needs

Already read one of these in this chat (for example via `team-lead`)? Don't read it again.

1. `marketing/context.md` — who we sell to, the offer, the voice, red lines, current focus. About 3 KB. Always read it.
2. The last 30 lines of `marketing/log.md` — what the team did recently and what's next (`tail -n 30`).
3. Only the files this task needs: the brief you were handed, the deliverable you're editing, one strategy file for strategy work. Add your own state files (for example a contacts list) when your workflow needs them.

`marketing/brand-brief.md` and `marketing/strategy/*.md` are reference files. Don't read them whole. Search them (`grep -n`) or open the one section you need. No `context.md` yet? Read the brand brief once, then write `context.md` from it (see `setup`, "Write the context file") so nobody has to again.

Don't read `marketing/index.md` or `hub.html` unless you are looking for a specific earlier piece; search with `grep` instead.

## Do the work directly

Run skills in the current chat. Use an agent (subagent) only to split work that runs side by side, such as researching five companies at once, and give it a short brief with exactly the facts it needs. Don't hand off a single task to an agent just to route it.

## One task, one file

Save one Markdown deliverable with the header (`title`, `type`, `agent`, `status`, `date`, `summary`, `needs_you`; conventions §3). The first screen is the usable thing. Supporting material goes in `## Notes for you` at the end.

## Log it

Append one line to `marketing/log.md` when you finish:

```
2026-12-08 | blog | Draft: How to price a B2B pilot | web/pricing-pilots.md | next: user reviews
```

## Facts

Never invent statistics, names, quotes, prices or claims. External facts need a source link; anything unverified is marked `[VERIFY]`.

## Reply

Title, one link, up to 3 things that need the user, one suggested next step. No file paths or process narration.

## Hub

Don't rebuild the Hub after every task. A routine rebuilds it once at the end; otherwise rebuild it when the user asks to see it (`marketing-team:status`). In git: commit and push your files.
