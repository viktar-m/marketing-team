---
name: launch-story
description: 'Write a launch story - how a specific startup launched - from a founder interview or from sourced public evidence, as a publish-ready article for Substack with short versions for Medium and dev.to. Every claim attributed or linked. Use for "write the article about X", "turn these interview answers into a story", or the weekly-followup routine.'
---

# Launch story

Read `${CLAUDE_PLUGIN_ROOT}/templates/rules.md`, `marketing/context.md` (readers, voice, CTA), the company's line in `marketing/pipeline.md`, and the source material: the interview answers, or the `find-launches` report section for this company. Nothing else.

## Two kinds

- **Interview story:** built on the founder's answers. Quote them; everything they said is attributed. Public facts still need links.
- **Research story:** built only on public evidence. Say so in the intro ("Everything here is from public posts and pages; I haven't spoken to the team"). Never guess at what isn't public; name the open questions instead.

## Workflow

1. **The one lesson.** Decide the single thing our readers can take from this launch. The title says it ("How <Company> got its first 100 users from one Reddit post"), no hype.
2. **Check the facts.** Reopen every source you cite. Numbers only with a source or the founder's words. Unverified: `[VERIFY]`.
3. **Draft**, 900 to 1,400 words, in the brand voice:
   - Intro (3 to 4 sentences): who they are, what they launched, the result, the lesson.
   - The launch, in order: before launch, launch day or week, after. A short timeline table if there are dates.
   - What worked, what didn't, with the evidence.
   - "What you can take from it": 3 to 5 concrete moves a small team can copy this month.
   - For a research story: "What we don't know" (2 to 3 open questions).
   - Close with the CTA from `context.md`, once, low-key.
4. **Short versions:** a Medium version (same text, canonical link to Substack noted) and a dev.to version (more practical, tags suggested). Put both under `## Cross-posts` in the same file.
5. **For interview stories:** add a line in `needs_you`: "Send the draft to <founder> to check facts".

## Output

Save `marketing/web/<company>-launch-story.md` with the standard header (`type: blog`, `agent: web-content-agent`, `status: draft`). First screen: the article, ready to paste into Substack. Notes for you: sources list, `[VERIFY]` items, suggested subtitle and cover image idea.

Move the company to `drafting` in `marketing/pipeline.md`. Log one line. Reply with the done message.

## Don't

- No internal-linking pass, SEO keyword work or brand-review gate unless the user asks: this goes to Substack, not to the website.
- Never put words in the founder's mouth; paraphrase only what they said.
