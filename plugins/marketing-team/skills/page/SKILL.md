---
name: page
description: 'Write a new web page that answers one specific query (landing, use-case, comparison, glossary or how-to page), or refresh an existing page from its URL or pasted copy - answer-first copy, FAQ, metadata, structured data and internal links. Use for "create a page for X", "write a comparison page", "refresh / improve / rewrite this page", or pages losing traffic.'
---

# Page: create or refresh

Pick the mode and read only that file:

- **New page** answering one query → `${CLAUDE_SKILL_DIR}/create.md`
- **Refresh** of an existing page (URL or pasted copy) → `${CLAUDE_SKILL_DIR}/refresh.md`

Internal links are one step inside both, not a separate job: follow the light version in `${CLAUDE_SKILL_DIR}/linking.md` (3 to 5 links out, up to 3 links in). Run its full audit only when the user asks to fix internal linking across the site.

Budget: read the target page and at most 4 competing pages. No subagents.
