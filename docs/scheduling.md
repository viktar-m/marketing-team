# Recurring routines

Routines are defined in the `team-lead` skill. Set each one up as a scheduled task in Claude, or ask Claude to "schedule the weekly SEO routine". Each run starts fresh and works from the workspace files. In a git workspace, each run pulls first and commits and pushes at the end.

| Routine | Suggested time | What happens |
|---------|----------------|--------------|
| AI visibility tracking | daily (GitHub Action, not Claude) | Asks the AI engines your questions and records the results. See [ai-visibility.md](ai-visibility.md) |
| `weekly-ai-visibility` | Monday | Sentiment, diagnosis of lost questions, top actions |
| `weekly-seo` | Tuesday | Audit of commercial and recently changed pages; top 3 fixes |
| `weekly-social` | Thursday | Next week's posts and the graphics for them |
| `weekly-ads` | Friday | Ad performance review and recommended changes (ads add-on, only if ads are running) |
| `monthly-gaps` | 1st | Competitor gap analysis and keyword research; top 3 actions |
| `monthly-refresh` | 15th | The 3 pages most in need of a refresh, refreshed |
| `quarterly-strategy` | first week of the quarter | Strategy files reviewed and updated against results |

Every routine ends by refreshing the Marketing Hub.

## Prompt pattern

> Use the marketing-team `team-lead` skill to run the `<routine>` routine for the workspace in `<folder or repo>`. Pull the latest files first, read `marketing/context.md` and the last 30 lines of `marketing/log.md` (search the brand brief and strategy only when needed), commit and push the results, rebuild the index once, and finish with a short summary of what was done and what needs my review.

## Tips

- Nothing is published, posted or changed in ad accounts automatically. Routines produce drafts, reports and recommendations for you to review.
- Connect Search Console, Analytics and your ad platforms before scheduling the SEO and ads routines.
- If you're away for a while, queued work stays `ready` and the next run picks it up. Ask "what needs me?" (`status`) to see anything overdue.
