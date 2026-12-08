---
name: find-launches
description: 'Find recent B2B launches worth writing about - from YC Launches, Product Hunt, Hacker News, Reddit, LinkedIn, X and marketplaces - and sort them into interview candidates (small team, reachable founder) and outside-read candidates (launched 1-3 months ago, nothing written about the launch yet, enough visible on the site and channels to analyse). Use for "find startups to write about", "find founders to interview", or the weekly-find routine.'
---

# Find launches

Read `${CLAUDE_PLUGIN_ROOT}/templates/rules.md`, `marketing/context.md` (who our readers are, current focus), the last 30 lines of `marketing/log.md`, and `marketing/pipeline.md` and `marketing/contacts.csv` (to skip anyone already there). Nothing else.

## Inputs

Optional: a niche or category, a time window (default: launched 1 to 3 months ago), how many (default 5), which kind (interview, outside read or both; the routine says which week it is). If the workspace plan defines the formats (search `marketing/strategy/` for the series name), follow it.

## Workflow

1. **Search** recent launches in the readers' world (from `context.md`): YC Launches, marketplace listings, Show HN, Product Hunt, Reddit posts in the relevant subreddits, founders' LinkedIn and X launch posts, launch announcements. Prefer B2B products made by small teams. Skip anything already in `pipeline.md` or `contacts.csv`.
2. **Shortlist 8 to 10**, then check each one in parallel when you can (one subagent per company with a short brief: company, URL, what to look for). For each, collect what is public, with links:
   - positioning, ICP and message (site, launch post)
   - launch timeline and where they launched (PH, HN, Reddit, LinkedIn, newsletters, communities)
   - visible tactics: waitlist, founder posts, communities, partnerships, ads in the public ad libraries, press
   - any numbers the founders shared (upvotes, signups, revenue, users), with the source
   - the founder: name, role, public profile link, how reachable they are (active on LinkedIn or X, public email on site)
3. **Score each one.**
   - **Interview candidate:** team of roughly 1 to 10, founder active in public, launch within 8 weeks, an interesting angle the public facts don't explain.
   - **Outside-read candidate:** launched 1 to 3 months ago, has **not** written about its own launch (no retrospective or "how we launched" post to retell), and shows enough to analyse from outside: a real site, a clear buyer to infer, and at least 2 visible channels (founder posts, launch page, marketplace listing, ads in the public ad libraries, communities).
   - Drop anything with fewer than 2 sourced facts.
4. **Pick the best 5** for what the week needs, with one line on why each is a story our readers would want.

## Output

Save `marketing/research/launches-<week-or-topic>.md` with the standard header (`type: research`, `agent: seo-agent`, `status: needs-review`, `needs_you`: "Pick who to contact" or "Pick the story to write"). First screen: a table, best first.

| Company | What it is | Launched | Kind | Why it's a story | Evidence found | Founder (link) |
|---|---|---|---|---|---|---|

Then one short section per company with the sourced facts (every fact linked). Mark anything unsure `[VERIFY]`.

Then add each pick to the top of `marketing/pipeline.md`:

```
found | <Company> | interview | <url> | next: <ask founder / write story>
```

Log one line in `marketing/log.md`. Reply with the done message: the table's top 3 in one line each, and what needs the user.

## Don't

- Don't pick companies whose founders already published their launch story; retelling it adds nothing.

- Don't guess at tactics that aren't public (cold outbound, email sequences, real numbers). Say "not public" instead; those are the questions for an interview.
- Don't contact anyone. Drafting asks is `founder-ask`; sending is the user's job.
