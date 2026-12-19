# Team rules (short version)

Every skill and agent reads this file, not the full `conventions.md`. Open `conventions.md` only for a detail this page doesn't cover (Hub stages, briefs, artifacts).

## Read only what the task needs

Already read one of these in this chat (for example via `team-lead`)? Don't read it again.

1. `marketing/context.md` — who we sell to, the offer, the voice, red lines, current focus. About 3 KB. Always read it.
   - Before writing anything a person will read (copy, posts, outreach, replies, proposals, articles), also read `marketing/voice-and-rules.md` if it exists: the user's own corrections, written down as rules. It wins over the brand brief.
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

## Learn from corrections

When the user corrects tone, wording, structure, positioning or how a task was done, that's a rule for next time, not a one-off fix. In the same task, add it as one dated line to `marketing/voice-and-rules.md` (create it with the standard header if missing; group lines under headings such as Voice, Positioning, Offer wording, Proof, Outreach), and replace any older line it contradicts. Then apply it to everything the task produces, not only the line they pointed at.

## Writing the user's words

- Rough notes from the user are a brief: write a finished piece in their direction and tone, not a near-copy of their words.
- Aim for one good draft at the right length; don't swing between very long and very short versions.
- Natural, full sentences. No generic flattery ("I can tell how much care went into it") and no unexplained jargon.
- In messages to other people, suggestions are ideas, not orders: a short observation, the idea offered softly, then a question. No imperative headers.
- Describe a product in the words its own site uses, and claim only what a source shows.
- On an existing page or visual, make only the change asked for; don't redo work that already works.

## Never without the user's OK

Sending a message, publishing, or writing a draft into the user's own mailbox or accounts. Show the text in chat first and wait for their approval.

## Facts

Never invent statistics, names, quotes, prices or claims. External facts need a source link; anything unverified is marked `[VERIFY]`.

## Reply

Title, one link, up to 3 things that need the user, one suggested next step. No file paths or process narration.

## Hub

Don't rebuild the Hub after every task. A routine rebuilds it once at the end; otherwise rebuild it when the user asks to see it (`marketing-team:status`). In git: commit and push your files.
