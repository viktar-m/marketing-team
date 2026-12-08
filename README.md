# AI Marketing Team for Claude

A small marketing team that plugs into Claude: a strategist, an SEO and AI visibility specialist, a writer and a designer. Give it your website and it gives you something useful in about a minute. Keep using it and it remembers your product, your voice and what it already did, through a few small files instead of long prompts.

Built and used by [Viktar Milasheuski](https://www.viktar.co), who launches B2B SaaS products for founders without a marketing team.

## Try it in 5 minutes

Install it (below), open Claude in an empty folder, and type:

```
/marketing-team:start https://your-site.com
```

It reads up to 4 pages of your site, asks at most 3 questions, and runs one quick win of your choice:

- **A. Homepage message check:** what a visitor understands in 5 seconds, what's missing, and 3 headline rewrites
- **B. 3 LinkedIn posts** written from your own site, in your voice
- **C. Search check:** 5 questions your buyers ask, who shows up, and whether you do

It also saves a short `context.md` about your product, so every later task starts from it instead of asking again.

In our tests on two real B2B products, the quick start finished in **45 to 55 seconds** with 3 to 4 page fetches.

## The team

| Role | What it does | Skills |
|------|--------------|--------|
| **Strategist** | Strategy, campaigns, product launches, deep GTM analysis, final review | `strategy` · `plan` · `gtm-analysis` · `review` |
| **SEO & AI visibility** | What to write or fix, and how Google and AI assistants see you | `seo-audit` · `content-opportunities` · `ai-visibility` |
| **Writer** | Articles, web pages, social posts, sales material | `article` · `page` · `social` · `sales-enablement` |
| **Designer** | Brand kit and on-brand graphics in every size | `graphic` |

Plus `start` (the quick start), `setup` (the full workspace and brand brief), `status` (what needs you, in chat) and `team-lead` (routing and weekly routines). **16 skills** in total.

**Ads add-on (optional):** `marketing-team-ads` adds Google, LinkedIn and Meta campaign plans, ad copy and performance reviews. Install it only if you run ads.

Ask in plain words ("write a post about our new feature", "audit our pricing page") or call a skill directly, e.g. `/marketing-team:seo-audit`.

## Why it's fast

Earlier versions were slow and token-hungry: every task made a fresh agent reread the full brand brief, the strategy and the team rules, often twice, and then rebuilt a dashboard. Now:

1. **Every skill reads about 5 KB up front:** `marketing/context.md` (a 3 KB summary of who you sell to, the offer, voice, red lines and current focus) and the last 30 lines of `marketing/log.md` (what the team did recently). The full brand brief and strategy are reference files that skills search, not reread.
2. **Skills run in your chat.** The roles are a way to organise skills, not hand-offs. Subagents are used only to run independent pieces side by side.
3. **Each skill has a research budget**, for example at most 9 page fetches for an article.
4. **No paperwork by default:** no briefs, dashboards or Hub rebuilds unless the work needs them or you ask.

| Test task (same site, same request) | Before (v0.7) | Now (v0.9) |
|---|---|---|
| Blog article, Kanbanq | 98k tokens · 20 tool calls · 2.1 min | 81k tokens · 17 tool calls · 1.8 min |
| SEO audit of 2 pages, Modem | 108k tokens · 29 tool calls · 3.1 min | 75k tokens · 12 tool calls · 1.6 min |
| Quick start | not available | 69k tokens · 8 tool calls · 52 seconds |

Measured on 8 Dec 2026 on the released v0.9 (run directly, as a user would). These were measured on fresh test workspaces with a 2 KB brand brief, so they understate the old cost. In a real workspace that has grown (a 27 KB brief and 54 KB strategy), the old version read another 28,000 to 60,000 tokens of files on every task and paid it again on each hand-off. The new version reads the same 5 KB however large the workspace grows. Token counts include Claude's own fixed overhead for each run.

## Install

**Claude app:** Customize → Plugins → **+** → Add marketplace → `viktar-m/marketing-team`, then install **marketing-team** (and **marketing-team-ads** if you run ads).

**Claude Code:**
```
/plugin marketplace add viktar-m/marketing-team
/plugin install marketing-team@ai-marketing-team
```

## Set up the full workspace

When you want the team working every week, give it a workspace: one per product or client, ideally a private GitHub repo (so scheduled runs work without your computer).

1. Create an empty private repo and open Claude Code in it.
2. Type **"Set up a marketing workspace for <product>. Website: <url>."** The `setup` skill creates the folders and session instructions, drafts the brand brief and `context.md` from your site, and asks you a few questions.
3. Then ask for what you need: "Write our marketing strategy", "Plan next week's posts", "Audit our homepage", "What should we write about next?"
4. Ask "what needs me?" any time for a short list (`status`).
5. When you're ready, schedule routines such as a weekly social plan or SEO check ([docs/scheduling.md](docs/scheduling.md)).

```
marketing/
├── context.md        ← 3 KB summary every skill reads first
├── log.md            ← one line per finished task
├── brand-brief.md    strategy/   ← full reference, searched when needed
├── web/  social/  design/  sales/  research/  launches/  campaigns/
└── hub.html          ← optional board of all work
```

Add your own skills for your workflow in the workspace's `.claude/skills/` folder. They stay private, next to your data.

## Highlights

- **AI visibility (AEO / GEO):** an optional tracker asks ChatGPT, Perplexity, Gemini and Claude your buyers' questions every day and records who gets mentioned and cited. The SEO skill reviews it weekly. See [docs/ai-visibility.md](docs/ai-visibility.md).
- **Senior-advisor depth where it matters:** strategy and GTM analysis follow research and analysis standards, with current primary sources, real decisions with trade-offs, and the math done with your numbers.
- **No invented facts:** unverified claims are marked `[VERIFY]` for you to check. Nothing is published, posted or sent automatically.
- **Claude Design and Motion:** when your account offers them, graphics come as editable Claude Design canvases and videos can be made in Claude Motion. Otherwise the designer renders PNGs and writes a paste-ready video brief.

![AI visibility dashboard](docs/images/ai-visibility.png)

## Customise

- New platform: add a guide in `skills/social/platforms/` and size rows in the `graphic` skill.
- Team-wide rules: `templates/rules.md` (short, read by every skill) and `templates/conventions.md` (full reference).
- Your own workflow: skills in your workspace's `.claude/skills/`.

## Roadmap

- [ ] Email skills: newsletters, nurture and onboarding sequences
- [ ] Analytics: cross-channel performance reports
- [ ] Instagram and YouTube platform guides

## License

MIT. See [LICENSE](LICENSE).
