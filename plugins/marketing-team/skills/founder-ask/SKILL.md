---
name: founder-ask
description: 'Draft a short personal message asking a founder if we can write about their launch, plus the interview questions, and track it in contacts.csv; also drafts follow-ups that are due. Use for "ask this founder for an interview", "draft outreach to these founders", "what follow-ups are due", or the weekly-find and weekly-followup routines.'
---

# Founder ask

Read `${CLAUDE_PLUGIN_ROOT}/templates/rules.md`, `marketing/context.md` (voice and red lines), `marketing/contacts.csv`, and the founder's rows in `marketing/pipeline.md` or the `find-launches` report. If the workspace has approved outreach templates or interview questions (search `marketing/strategy/` for "interview questions" and "Outreach templates"; `context.md` may point to them), use those instead of the defaults below and follow them exactly. Nothing else.

Skip founders who already have an ask drafted or sent (`contacts.csv` status `drafted`, `sent` or later).

## First ask

For each founder (default 5 per run, or what the workspace plan says):

1. **One real detail.** Find one specific thing from their launch you genuinely found interesting (a post, a choice they made, a number they shared). Link it in the notes, not in the message.
2. **Write the message** for the channel (email or LinkedIn). Human and curious, no pitch, no call link, no invented problem. Under 90 words for email, under 60 for a LinkedIn note. It says:
   - who is asking, in one line
   - the detail that caught their attention
   - the ask: can I write a short piece about how you launched, from a few questions by email (10 to 15 minutes)
   - what they get: a fair, sourced article they can share, and they see it before it's published
3. **Interview questions** (5, sent only after they say yes): how they chose where to launch; what they did in the 2 to 4 weeks before; what worked better or worse than expected; anything not visible from outside (outbound, partners, communities); what they'd do differently. Adjust one or two to the company.

## Follow-ups

Read `contacts.csv` for rows whose `next_followup` is today or earlier and whose status is `sent`. Draft one short follow-up each (2 to 3 sentences, a new small reason to reply, no guilt). Day 7 is the first follow-up, day 14 the last; after that set status `closed-no-reply`.

## Output

Save `marketing/sales/founder-asks-<week>.md` with the standard header (`type: sales`, `status: needs-review`, `needs_you`: "Send N messages"). First screen: each message ready to copy, with the recipient, channel and subject line.

Update `marketing/contacts.csv`: one row per founder (`status: drafted`, `next_followup` empty). When the user says a message was sent, set `status: sent`, `first_contact` to that date and `next_followup` to 7 days later. When they reply, set `status: replied` and move the company to `asked` or `interviewing` in `pipeline.md`.

Log one line. Reply with the done message.

## Don't

- Never send messages yourself, even if a mail tool is connected, unless the user asks in their own words for that specific send.
- Never claim a relationship, an audience size or results we don't have.
