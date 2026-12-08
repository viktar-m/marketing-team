# Architecture

```mermaid
flowchart LR
    C[(context.md 3 KB<br/>log.md last 30 lines)] -.read by every skill.-> S
    U[You] --> S[Skill runs in your chat]
    S -->|searches when needed| R[(brand-brief.md<br/>strategy/*.md<br/>brand-kit.md)]
    S --> D[(one deliverable file<br/>+ one log line)]
    S -.parallel lookups only.-> A[subagents]
    T[GitHub Action<br/>ai_visibility.py daily] -->|history.csv| AV[(ai-visibility/)]
    D & AV --> I[hub.py → index.md<br/>optional hub.html]
```

## Roles and skills

Four roles organise 16 skills: the **strategist** (`strategy`, `plan`, `gtm-analysis`, `review`), **SEO & AI visibility** (`seo-audit`, `content-opportunities`, `ai-visibility`), the **writer** (`article`, `page`, `social`, `sales-enablement`) and the **designer** (`graphic`). Paid ads are an optional add-on plugin.

Skills with several jobs keep each job in its own file (for example `social/post.md`, `social/week.md`, `social/video.md`) and read only the one the task needs. That keeps descriptions few and short, and instructions small.

## Speed rules

- **Small shared state.** Every skill reads `templates/rules.md` (2 KB), `marketing/context.md` (under 3 KB) and the last 30 lines of `marketing/log.md`. The brand brief, strategy and work index are reference files that skills search with `grep` instead of reading whole.
- **No hand-offs for single tasks.** A request that matches one skill runs that skill in the current chat. `team-lead` is only for unclear requests, work across several skills, and routines. Agents (subagents) are used to run independent pieces side by side, with a short brief carrying exactly the facts they need.
- **Budgets.** Research-heavy skills cap their searches and page fetches.
- **No paperwork by default.** Briefs only for follow-up work the user agreed to; dashboards only for reports with real measured numbers; the index and optional Hub page are rebuilt once at the end of a routine or when the user asks.

## Routing

Claude routes by **description**: each skill description says what it does and when to use it. Descriptions don't overlap, so routing is predictable.

## Briefs

Briefs (`marketing/queue/`) are notes for later work across skills, such as a campaign's asset list after the user approves the plan. They're files, so a scheduled run can pick up where the previous one stopped.

## AI visibility pipeline

1. `config.json` lists the brand, its aliases, competitors and 20–40 questions customers actually ask.
2. A **GitHub Actions workflow** in the private workspace repository runs `ai_visibility.py run` every day. API keys are stored as repository secrets, so they never enter a chat, a file or a Claude session. The script asks each engine (OpenAI Responses API with web search, Perplexity, Gemini with Google Search grounding, Claude with web search) and appends to `history.csv` and `citations.csv` whether each brand was mentioned, its position, and whether its domain was cited.
3. `ai_visibility.py report` builds the dashboard: visibility, share of voice, citation rate, average position, 7-day trends, results per engine, most-cited sources, and the weakest questions.
4. Each week the `ai-visibility` skill reads the raw answers, scores sentiment, finds why competitors win, and lists the top actions.

Mention detection matches whole words and is case-insensitive, across a brand's name and aliases. A citation counts when the cited domain is the brand's domain or one of its subdomains. Share of voice is a brand's mentions divided by all tracked-brand mentions.

## Dashboards

Dashboards are self-contained HTML files with inline SVG and no external dependencies, so they open offline and can be published as artifacts. They support light and dark mode and use a colour-blind-validated categorical palette, with the brand always in slot 1. `templates/dashboards.md` has the rules. `scripts/hq.py` and `scripts/ai_visibility.py` are the reference implementations.

## Skills load on demand

Agents list their skills in a table and load the one a task needs with the Skill tool, so only the instructions for that task enter the agent's context.
