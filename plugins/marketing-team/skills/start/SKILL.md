---
name: start
description: 'Quick start for the AI marketing team - give it your website and get a first useful result in about 5 minutes, before any setup: it reads your site, writes a short context file the team will reuse, asks at most 3 questions, then runs one quick win (homepage message check, 3 social posts from your site, or how search and AI answers see you). Use for "/marketing-team:start <url>", "get started", "try the marketing team", or a first session in an empty folder.'
---

# Quick start

Goal: a new user sees something useful about **their own product** within about 5 minutes. No workspace setup, brand brief, strategy or Hub first. Those come later, only if they want more.

Keep it fast: fetch at most 4 pages, ask at most 3 questions in one message, don't start subagents, and don't read any plugin file except `${CLAUDE_PLUGIN_ROOT}/templates/context-template.md`.

## 1. Read the site (about 1 minute)

Input: the website URL (ask for it if missing). Fetch the homepage and up to 3 pages that explain the offer: product or features, pricing, about. From them, draft:

- what they sell, in two sentences, and prices if shown
- who it seems to be for, and the pain it solves
- the positioning in one line, and what looks different
- the voice, in three words, with one real sentence from the site

## 2. Ask at most 3 questions (one message)

Only what the site can't tell you, most important first. Usually:

1. Who buys it, in your words? (job title, company type)
2. What do they use instead of you today?
3. What do you want from marketing this month? (for example first customers, more demos, a launch)

Offer the quick wins in the same message, so one reply answers everything:

> While you answer, pick one to try first:
> **A.** Homepage message check: what a visitor understands in 5 seconds, what's missing, and 3 rewrites of your headline
> **B.** 3 LinkedIn posts written from your own site, in your voice
> **C.** What people find when they search for what you do: 5 buyer questions, who shows up, and whether you do

If the user doesn't answer (for example in an unattended run), go on with your best reading of the site, mark the guesses `[CHECK]`, and run A.

## 3. Save the context file (about 30 seconds)

Create `marketing/context.md` from `${CLAUDE_PLUGIN_ROOT}/templates/context-template.md` with what you learned, under 3 KB. Fill "Current focus" from answer 3. Create `marketing/log.md` with a first line. In a folder that already has `marketing/context.md`, update it instead of overwriting it.

Every other skill reads this file first, so the next task starts fast.

## 4. Run the quick win (about 2 to 3 minutes)

Save the result as one file with the standard header (`title`, `type`, `status: draft`, `date`, `summary`, `needs_you`) and show the key part in the reply.

**A. Homepage message check** → `marketing/web/homepage-check.md`
- The 5-second read: what a first-time visitor would say the product is and who it's for, quoting the hero.
- What's clear, what's missing (buyer, outcome, proof, next step), and the one change that matters most.
- 3 headline and subline rewrites, each with the angle it takes.

**B. 3 LinkedIn posts** → `marketing/social/first-posts.md`
- Three different angles from the site (a problem the buyer has, how the product works, a proof point or opinion). Hook in the first line, short paragraphs, one CTA. No invented numbers or quotes.

**C. Search and AI answers check** → `marketing/research/first-visibility-check.md`
- Write 5 questions the buyer would ask (from the context). Search each one. Note who shows up, which sources are cited, and whether the user appears.
- Say plainly that this is a search-based snapshot, not a measurement of each AI assistant. For real tracking, the `ai-visibility` skill sets up daily checks.
- End with the 3 pages or mentions that would most help them show up.

## 5. Reply

Keep it short:

```
Here's your <quick win> → <link to the file>
<the 3 to 5 most useful lines from it>

I saved what I learned about <product> so the team starts from it next time.
Next? <one of: try another quick win · set up the full workspace (`workspace-setup`) · plan a week of posts>
```

Add one line to `marketing/log.md`. Don't rebuild the Hub, don't create briefs, and don't mention file names other than the one link.
