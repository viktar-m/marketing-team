---
name: content-opportunities
description: 'Find what content to create or fix next - keyword and question research for a topic (intent, demand, clusters mapped to pages) and competitor gap analysis (topics they cover that we do not, where they outrank us, our thin or stale pages) - prioritised into a short list of actions. Use for "what should we write about", "what keywords should we target", "where are competitors beating us", or monthly content planning.'
---

# Content opportunities

Pick the mode and read only that file:

- **Keywords and questions** for a topic, feature or page → `${CLAUDE_SKILL_DIR}/keywords.md`
- **Gaps versus competitors** → `${CLAUDE_SKILL_DIR}/gaps.md`, then run the keywords mode only on the top 3 gaps whose keyword isn't obvious

Budget: at most 15 searches and 10 page fetches per run unless the user asks for more. Use connected SEO tools first when they exist. End with at most 5 recommended actions, best first; offer to write the first one.
