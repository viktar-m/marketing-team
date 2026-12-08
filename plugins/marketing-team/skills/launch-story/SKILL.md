---
name: launch-story
description: 'Write a launch story about a specific startup - from a founder interview, or as an outside read (our own analysis of a recent launch: who it is for, positioning, messaging, visible channels, what works, what is unclear, 3 changes) - as a publish-ready article for Substack with versions for Medium and dev.to. Every claim attributed or linked. Use for "write the article about X", "turn these interview answers into a story", "do an outside read of X", or the weekly-followup routine.'
---

# Launch story

Read `${CLAUDE_PLUGIN_ROOT}/templates/rules.md`, `marketing/context.md` (readers, voice, CTA), the company's line in `marketing/pipeline.md`, and the source material: the interview answers, or the `find-launches` report section for this company. Nothing else.

## Two kinds

- **Interview story:** built on the founder's answers. Quote them; everything they said is attributed. Public facts still need links.
- **Outside read:** our analysis of a small launch that hasn't written about itself, from what anyone can see. Say so in the intro ("I haven't spoken to the team; this is what their launch looks like from outside"). Sections: who it's for, positioning, messaging, the channels you can see, what works, what's unclear, 3 changes we'd make. Fair and specific; never guess at what isn't visible, name it as an open question.

If the workspace plan defines the formats (search `marketing/strategy/` for the series name), its format wins over this one.

## Workflow

1. **The one lesson.** Decide the single thing our readers can take from this launch. The title says it ("How <Company> got its first 100 users from one Reddit post"), no hype.
2. **Check the facts.** Reopen every source you cite. Numbers only with a source or the founder's words. Unverified: `[VERIFY]`.
3. **Draft**, 900 to 1,400 words, in the brand voice:
   - Intro (3 to 4 sentences): who they are, what they launched, the result, the lesson.
   - The launch, in order: before launch, launch day or week, after. A short timeline table if there are dates.
   - What worked, what didn't, with the evidence.
   - "What you can take from it": 3 to 5 concrete moves a small team can copy this month.
   - For an outside read, replace the launch timeline and lessons with the sections above, ending with the 3 changes.
   - Close with the CTA from `context.md`, once, low-key.
4. **Short versions:** a Medium version (same text, canonical link to Substack noted) and a dev.to version (more practical, tags suggested). Put both under `## Cross-posts` in the same file.
5. **For interview stories:** add a line in `needs_you`: "Send the draft to <founder> to check facts".

## Output

Save `marketing/web/<company>-launch-story.md` with the standard header (`type: blog`, `agent: web-content-agent`, `status: draft`). First screen: the article, ready to paste into Substack. Notes for you: sources list, `[VERIFY]` items, suggested subtitle and cover image idea.

Move the company to `drafting` in `marketing/pipeline.md`. Log one line. Reply with the done message.

## Don't

- No internal-linking pass, SEO keyword work or brand-review gate unless the user asks: this goes to Substack, not to the website.
- Never put words in the founder's mouth; paraphrase only what they said.
