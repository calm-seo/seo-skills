<p align="center">
  <img src="assets/logo.png" width="72" height="72" alt="CalmSEO" />
</p>

<h1 align="center">SEO Skills for Claude Code, Cursor, and Codex</h1>

<p align="center">
  <strong>Agent skills that do SEO with your real Google Search Console data, not guesses.</strong><br />
  Find your next SEO fix, rewrite low-CTR titles, refresh decaying pages, fix cannibalization and indexing, plan content from live SERPs and keyword data, and find link building prospects from competitor backlinks.
</p>

<p align="center">
  <a href="https://agentskills.io"><img src="https://img.shields.io/badge/format-SKILL.md-2563eb?style=flat-square" alt="Agent Skills format" /></a>
  <a href="https://calmseo.com"><img src="https://img.shields.io/badge/MCP-calmseo.com-10b981?style=flat-square" alt="CalmSEO MCP server" /></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-71717a?style=flat-square" alt="MIT License" /></a>
</p>

---

Most SEO prompts ask an AI to guess. These skills make your agent look first: which pages get impressions, which queries slipped, what Google ranks today, and how many people search for it. Then they end in a concrete change, usually an edit to your codebase that you approve.

Each skill is a plain Markdown `SKILL.md` that runs on the [CalmSEO MCP server](https://calmseo.com). Search Console tools are free. Live SERP, keyword, backlink, and audit tools use CalmSEO credits. Every skill tells you the expected cost, runs paid checks without asking, and asks you first only before a planned batch that would spend more than 50 credits, or more than half of your remaining credits.

## Skills

| Skill | What it does | Cost |
| --- | --- | --- |
| [`find-next-seo-fix`](skills/find-next-seo-fix/SKILL.md) | Picks the one page and query most likely to bring more clicks, then gives the exact title, meta description, H1, and content changes | About 16 to 17 credits |
| [`search-console-report`](skills/search-console-report/SKILL.md) | Plain-English report of what changed in Google, why, and the next three actions | Free |
| [`ctr-title-rewrite`](skills/ctr-title-rewrite/SKILL.md) | Finds pages with low CTR for their position and rewrites their titles and meta descriptions in your code | Free, plus 1 to 2 credits for optional SERP checks |
| [`content-refresh`](skills/content-refresh/SKILL.md) | Finds a page losing traffic, checks what outranks it, and rewrites the weak sections | 1 credit |
| [`keyword-cannibalization`](skills/keyword-cannibalization/SKILL.md) | Finds queries where your own pages compete, and merges, redirects, or re-targets them | Free |
| [`indexing-check`](skills/indexing-check/SKILL.md) | Inspects important URLs with the URL Inspection API and fixes noindex, canonical, robots.txt, and sitemap problems | Free |
| [`keyword-research`](skills/keyword-research/SKILL.md) | Expands seeds into a keyword map grouped by intent and mapped to existing or new pages | About 5 to 11 credits |
| [`content-brief`](skills/content-brief/SKILL.md) | Writes a brief for one keyword from the live SERP: intent, angle, outline, titles, and internal links | About 16 credits |
| [`competitor-keyword-gap`](skills/competitor-keyword-gap/SKILL.md) | Finds keywords a competitor ranks for that you do not, and the pages to build | 4 to 20 credits per competitor |
| [`backlink-gap`](skills/backlink-gap/SKILL.md) | Finds sites that link to your competitors but not to you, qualifies them, and returns a prioritized link building prospect list | About 4 to 24 credits |

New CalmSEO accounts start with 50 free trial credits, enough for two full `find-next-seo-fix` runs.

## Install

### Claude Code (skills and MCP server in one step)

```text
/plugin marketplace add calm-seo/seo-skills
/plugin install calmseo@calmseo
```

Then run `/mcp`, pick `calmseo`, and sign in. Skills show up as `/calmseo:find-next-seo-fix`, `/calmseo:search-console-report`, and so on, or just ask in plain English ("why did my traffic drop last month?").

### Any agent with the skills CLI

Works with Claude Code, Cursor, Codex, OpenCode, Windsurf, and other agents that read `SKILL.md`:

```bash
# All skills
npx skills add calm-seo/seo-skills

# One skill
npx skills add calm-seo/seo-skills --skill find-next-seo-fix
```

Then connect the MCP server if you have not already:

| Agent | Connect CalmSEO |
| --- | --- |
| Claude Code | `claude mcp add calmseo --transport http https://mcp.calmseo.com/mcp`, then `/mcp` to sign in |
| Codex | `codex mcp add calmseo --url https://mcp.calmseo.com/mcp`, then `codex mcp login calmseo` |
| Cursor | [One-click install](https://calmseo.com/connect-google-search-console-to-cursor) |
| Claude.ai, ChatGPT | Add a custom connector with the URL `https://mcp.calmseo.com/mcp` |

Finally, connect Google Search Console in your [CalmSEO dashboard](https://calmseo.com/app). CalmSEO asks Google for read-only access.

## Data and external requests

The skills use the [CalmSEO connector](https://mcp.calmseo.com/mcp) to request reports. CalmSEO reads the Google Search Console properties you authorize. Paid research sends the keywords, domains, or URLs needed for each lookup to DataForSEO through CalmSEO and can spend CalmSEO credits.

Some skills also use your agent's web fetch tool to read public pages, sitemaps, search results, or competitor sites. The web fetch service receives the requested URL, and the destination site receives a request for that page. Only use public URLs without private query parameters or access tokens. You can ask your agent to skip web requests and use local files or content you provide instead.

See the [CalmSEO privacy policy](https://calmseo.com/privacy-policy) for details on stored account information, usage records, and retention.

## Workflows

Skills work on their own, but they also hand off to each other:

1. **Weekly check-in:** `search-console-report` explains what moved and points each problem at the right skill.
2. **More clicks from pages you already have:** `find-next-seo-fix`, or `ctr-title-rewrite` for many pages at once. Both log each change in `seo-fixes.md` with a baseline and a re-check date, and the next run reports what moved.
3. **Win back lost traffic:** `content-refresh`, with `indexing-check` and `keyword-cannibalization` when the cause is technical.
4. **Plan new content:** `keyword-research` or `competitor-keyword-gap` builds the map, and `content-brief` turns one row into a page.
5. **Earn links:** `backlink-gap` finds the sites that link to your competitors but not to you, and the competitor pages that earn the most links.

## Using the skills without an agent

Every `SKILL.md` is readable Markdown. You can paste one into any chat app that has the CalmSEO connector, or read it as a checklist. The tool names map to the [CalmSEO MCP tools](https://calmseo.com/docs).

## FAQ

**Do I need a CalmSEO account?**
Yes. The skills call CalmSEO tools to read your Search Console data and run SERP, keyword, and backlink checks. Search Console tools are free.

**What does a paid call cost?**
A live SERP call takes up to 10 keywords and costs 1 credit per 4 keywords (top 10 results each), so 1 to 4 keywords cost 1 credit. A page audit call takes up to 20 URLs and costs 1 credit per 20 basic audits. Search volume for up to 1,000 keywords is 15, keyword ideas are 5 to 22, and a competitor's ranked keywords are 4 to 20. A backlink summary is 4, and a backlink list or backlink gap is 4 for up to 100 rows or 10 for up to 1,000 (see [backlink tools](https://calmseo.com/backlink-mcp)). Repeating the same lookup is free for a while: up to 12 hours for SERPs, 24 hours for ranked keywords and backlinks, 7 days for keyword volume and ideas, and 1 hour for page audits.

Plans are Lite at $10 a month for 500 credits, Pro at $39 for 2,500, and Agency at $79 for 6,000. Credit packs need no subscription: 400 credits for $10, 900 for $20, or 1,700 for $35. See [calmseo.com](https://calmseo.com) for details.

**Will the agent change my site without asking?**
No. Every skill presents its changes first and edits files only after you agree.

**How is this different from a generic SEO prompt?**
A generic prompt guesses what to fix. These skills start from your own clicks, impressions, and positions, check the live SERP before recommending a title or a page, and plan a re-check so you can see whether the change worked.

## License

MIT. Built by [CalmSEO](https://calmseo.com).
