# SEO Rank Fixer: SEO, AEO and GEO MCP server for Claude and ChatGPT (Google Search Console and Bing)

[![M8ven Score](https://m8ven.ai/badge/mcp/sharikwani-seo-rank-fixer-plugin-3guueu?v=0dd7b74c3ec5f582d298115e657ba84e)](https://m8ven.ai/mcp/sharikwani-seo-rank-fixer-plugin-3guueu?s=readme)

[SEO Rank Fixer](https://seorankfixer.com) is an SEO MCP server and Claude and ChatGPT plugin for Google, Bing and AI assistants (SEO, AEO and GEO). It connects your Google Search Console and Bing data to your AI assistant, so website owners and developers can ask what to fix and get answers ranked by the extra clicks each fix could win. It also runs site audits and page scans, plans content, tracks rankings, backlinks and AI visibility, and measures whether your fixes worked, all through one remote MCP endpoint: `https://seorankfixer.com/api/mcp`.

<p>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/screenshots/top-fixes-dark.png">
    <img src="assets/screenshots/top-fixes-light.png" alt="SEO Rank Fixer in Claude: a card listing the SEO fixes worth the most extra Google clicks, ranked from your Search Console data" width="720">
  </picture>
</p>

## What it does

SEO Rank Fixer finds what holds a website back on Google, Bing and AI assistants, and ranks every fix (pages stuck on page two, titles that rank but don't get clicked, pages competing with each other for the same search, missing answers) by the extra clicks it could win. It writes the fix, and then measures in your own data whether it worked. You can start with just a domain; connecting Google Search Console adds your real clicks. This repo is the plugin and connector listing that brings that into [Claude Code, Claude.ai, ChatGPT and other MCP clients](https://seorankfixer.com/connectors).

With it you can ask, in plain words:

- How did my site do in Google over the last 28 days, compared with the period before?
- What should I do next to grow on Google, Bing and AI assistants?
- What is the one SEO fix worth the most clicks right now?
- Which searches and pages bring the most traffic, and which are losing it?
- Which of my pages are not in Google's index, and why?
- What are the biggest problems found by a site audit (broken pages and links, redirects, titles, duplicates, indexing)?
- Is this page ready for Google, answer engines and AI crawlers?
- What pages and content is my site missing, and what should I write next?
- Where do I rank on Google and Bing for the searches I track?
- Which links did I gain or lose, and where do competitors get links I don't?
- Do ChatGPT and other AI assistants mention my business?
- Did the fixes I made last month work?

In Claude Code it can also apply a fix to your site's code, and you approve the diff before anything is saved.

## Install in Claude Code

```
/plugin marketplace add sharikwani/seo-rank-fixer-plugin
/plugin install seo-rank-fixer@seo-rank-fixer
```

Then run `/mcp`, pick **seo-rank-fixer** and sign in with your SEO Rank Fixer account. The free plan is enough to start: no card needed.

| Command | What it does |
| --- | --- |
| `/seo-rank-fixer:audit example.com` | Full review: site audit health score, the three fixes worth the most clicks, pages missing from Google, losing searches, internal links and a home page scan |
| `/seo-rank-fixer:weekly-report` | What changed across your sites on Google, Bing and AI assistants (rankings, links, losing pages, fix results) and the one fix to make this week |
| `/seo-rank-fixer:fix-page https://example.com/page` | Scans a page, finds its fixes, briefs and internal links, and applies them to your code (you approve the diff first) |
| `/seo-rank-fixer:content-brief example.com` | What to write or improve next, from the searches the site nearly wins, the pages it is missing and the questions it does not answer, with a brief for the top one |
| `/seo-rank-fixer:backlinks example.com` | Links gained and lost, spam links, competitors' links you lack, brand mentions without a link and places to get listed |

You can also just ask, for example *"Why did my clicks drop last week?"*, and Claude uses the tools below to answer from your real data.

Prefer not to use the plugin? In Claude Code you can add the server directly:

```
claude mcp add --transport http seo-rank-fixer https://seorankfixer.com/api/mcp
```

## Claude.ai and Claude desktop connector

No plugin needed: go to Settings, Connectors, Add custom connector and enter `https://seorankfixer.com/api/mcp`. Sign in with your SEO Rank Fixer account when asked. Fixes, performance and page scans show up as interactive cards in the chat.

To give Claude the same SEO know-how the plugin has, upload [`claude-ai-skill/seo-rank-fixer.zip`](claude-ai-skill/seo-rank-fixer.zip) under Settings, Capabilities, Skills.

<p>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/screenshots/performance-dark.png">
    <img src="assets/screenshots/performance-light.png" alt="Google Search Console performance in an AI chat: clicks, impressions, CTR and average position against the previous period, with a trend chart" width="720">
  </picture>
</p>

## ChatGPT

In ChatGPT, open Settings, Apps & Connectors, Advanced settings, turn on Developer mode, then Create a connector with the URL `https://seorankfixer.com/api/mcp` and OAuth as the authentication. Sign in with your SEO Rank Fixer account and allow access. This repo also carries the [ChatGPT plugin manifest](chatgpt/plugin.json) and its [skill](chatgpt/skills/seo-rank-fixer/SKILL.md).

## Other MCP clients: Cursor, VS Code and more

SEO Rank Fixer is a remote MCP server over streamable HTTP with OAuth sign-in, so any MCP client that supports remote servers can use it. The URL is:

```
https://seorankfixer.com/api/mcp
```

**Cursor** (`.cursor/mcp.json`, or `~/.cursor/mcp.json` for all projects):

```json
{
  "mcpServers": {
    "seo-rank-fixer": {
      "url": "https://seorankfixer.com/api/mcp"
    }
  }
}
```

**VS Code** (`.vscode/mcp.json`):

```json
{
  "servers": {
    "seo-rank-fixer": {
      "type": "http",
      "url": "https://seorankfixer.com/api/mcp"
    }
  }
}
```

Your client will open a browser window to sign in. Step-by-step guides for each app are at [seorankfixer.com/connectors](https://seorankfixer.com/connectors). The server is also described in [`server.json`](server.json) for MCP registries.

## MCP tools

"Preview" means the Free plan shows the top items in full and the rest as a count or as titles and values. Each reply says what the plan includes, and current plan details are on [seorankfixer.com](https://seorankfixer.com).

**Start and overview**

| Tool | What it returns | Plan |
| --- | --- | --- |
| `list_sites` | Your sites, whether Search Console is connected, how fresh the data is, your plan, AI credits left and renewal date. Called first | Free |
| `add_site` | Adds your site with just its domain, no Google account needed. The first site audit starts at once, and you get a one-click link to connect Search Console later | Free (one site) |
| `site_profile` | Your description of the business behind a site (offers, audience, voice, spelling) so AI-written copy stays on-brand | Free |
| `site_story` | The whole picture of one site in one reply: headline numbers, sections, opportunities, a 3-month projection, and how it does in search results, answer boxes and AI assistants | Free (preview); paid plans in full |
| `growth_plan` | A 90-day plan for one site: three goals, this week's tasks with their estimated impact, progress and measured results, re-planned every Monday | Free (preview); paid plans in full |

**Traffic and rankings**

| Tool | What it returns | Plan |
| --- | --- | --- |
| `site_performance` | Google clicks, impressions, CTR and average position against the previous period | Free (28 days); longer ranges Starter |
| `search_report` | Top searches or pages against the previous period, winning or losing; countries and devices | Starter (searches and pages); Pro (countries and devices) |
| `content_decay` | Pages or searches month by month for up to 12 months, the ones losing the most clicks first, with the fix for each | Free (preview); paid plans in full |
| `rank_tracking` | Daily Google and Bing positions of the searches you track, with changes over 1, 7 and 30 days | Starter and up |
| `ctr_curve` | Your click-through rate at each position 1-20 against a typical curve, and the searches getting well under it | Free (preview); paid plans in full |
| `traffic_forecast` | An estimate of Google clicks for the next 13 weeks with an 80% range, and what open fixes could add | Free (the next few weeks); paid plans the full 13 weeks |
| `site_analytics` | What visitors from search engines and AI assistants did after the click, from your Google Analytics 4: sessions, key events, revenue, landing pages | Starter and up, with GA4 connected |

**Fixes and technical health**

| Tool | What it returns | Plan |
| --- | --- | --- |
| `top_fixes` | The SEO fixes worth the most extra clicks, with why they matter and the steps | Free (preview); paid plans in full |
| `opportunities` | Every open SEO opportunity, best first, filterable by site and type | Starter |
| `scan_page` | Scores any public URL out of 100 for SEO, answer-engine and AI-crawler problems, with evidence | Free (limited scans a day, first findings in full); paid plans every finding |
| `site_audit` | The latest site audit crawl: health score and trend, errors, warnings and notices, what is new or fixed, and the problems most worth fixing first. Read-only, never starts a crawl | Free (preview); paid plans every problem |
| `index_status` | Which pages are in Google's index and why others are not (not indexed, blocked by robots.txt, noindex, a different URL) | Free (summary and examples); Starter and up every problem page |
| `internal_links` | Links to add between your own pages to push pages close to page one, with the sentence, link text and a conservative click estimate | Free (preview); paid plans in full |
| `write_fix` | AI-written title and meta description options, content refresh briefs, answer blocks and plans for competing pages. Uses AI credits | Pro and up |
| `fix_results` | Every fix marked done, with its Google clicks and position in the 4 weeks before and after it went live | Free |
| `seo_experiments` | Your SEO experiments (test pages against control pages), each result in plain words with a likely range | Starter and up |
| `migration_compare` | What a domain move, URL change or redesign did: clicks before and after, the pages that lost most, old URLs still showing | Pro and up |

**Content**

| Tool | What it returns | Plan |
| --- | --- | --- |
| `content_briefs` | Briefs for the searches a site nearly wins and the questions its pages do not answer, with what AI assistants say and the steps left | Free (preview); paid plans in full |
| `pages_you_need` | One ranked list of pages to create or improve, with the searches each should win and the competitors that have it | Free (preview); paid plans in full |
| `missing_questions` | Searches, answer boxes and AI-assistant questions where your site is missing, with where to fix each | Free (preview); paid plans in full |
| `keyword_explorer` | Monthly searches, trend, difficulty, intent, related ideas and Google's top 10 for any keyword | Daily lookups on every plan, more on paid plans |

**Competitors**

| Tool | What it returns | Plan |
| --- | --- | --- |
| `competitor_gap` | Searches a competitor ranks for in Google's top 20 that you do not, from the latest report you ran in the app | One free sample report; Pro and up in full |
| `competitor_overview` | Any domain's estimated Google traffic, keywords and top pages, next to your site (third-party estimates) | Daily lookups on every plan, more on paid plans |
| `competitor_pages` | What our crawler read on the competitors you added: their most linked-to pages, recent changes and topics you have no page for | Starter and up |

**Backlinks and mentions**

| Tool | What it returns | Plan |
| --- | --- | --- |
| `backlink_changes` | Links gained and lost lately on Google and Bing, lost first, with a spam-link wave flagged | Free (preview); paid plans in full |
| `backlink_explorer` | Who links to any domain or page, link strength, new and lost links, broken backlinks (third-party estimates). A new lookup uses AI credits | Uses AI credits |
| `link_intersect` | Sites linking to your competitors but not to you, with how to get each link (third-party estimates). A new check uses AI credits | Uses AI credits |
| `listing_plan` | A checklist of trusted places to list a site for backlinks (Google Business Profile, Bing, social profiles, review sites, directories) with your progress | Free (top essentials); paid plans the full list |
| `brand_mentions` | Pages that mention your brand, whether each links to you, and a draft note you can send to ask for the link | Free (preview); paid plans in full |

**AI assistants, local and stores**

| Tool | What it returns | Plan |
| --- | --- | --- |
| `ai_answers` | How AI assistants answered the customer questions you saved, whether they name or cite your site, share of voice and the sources to win | Free sample; Pro and up to compare answers |
| `ai_reports` | Your imported Google AI Overviews and AI Mode report and Bing AI Performance report, plus top-10 pages with no AI impressions or citations | Free |
| `local_grid` | Where a local business ranks on Google Maps from each point of a grid around it, and who leads each point (stored scans) | Pro and up |
| `product_listings` | For online stores: product clicks in Google, which product pages can show as product snippets or merchant listings and what each is missing, and a Merchant Center feed check | Free (counts); paid plans in full |

`write_fix` writes text for you and changes nothing on your site; `add_site` only adds a site to your account. All other tools only read data. The server also offers ready-made prompts: `audit_site`, `biggest_win`, `weekly_review`, `fix_page` and `content_ideas`.

<p>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/screenshots/page-scan-dark.png">
    <img src="assets/screenshots/page-scan-light.png" alt="SEO page scan result in chat: a score out of 100 and each finding with its severity and what to change" width="720">
  </picture>
</p>

## Example prompts

- "Which sites do I have in SEO Rank Fixer?"
- "What should I fix first on example.com to get more Google clicks?"
- "Why did my clicks drop last week?"
- "Which search queries bring example.com the most clicks?"
- "Run through the latest site audit for example.com and tell me what to fix first."
- "Scan https://example.com/pricing for SEO and AI-crawler problems."
- "Which of my pages aren't indexed by Google, and why?"
- "Where should I list example.com to get my first backlinks?"
- "Write a better title and meta description for my slowest-growing page." (Pro)

## Free vs paid

You can start on the free plan with no card. It covers one site and gives you a working preview: the last 28 days of performance, your top fixes, an index summary, the top problems from the site audit, the essential listings, a growth plan and content ideas, and a limited number of page scans a day. In AI apps the free plan also has a daily limit on tool calls. Each answer says what the rest would add up to and which plan includes it.

| | Free | Starter | Pro and up |
| --- | --- | --- | --- |
| Performance, top fixes, site audit, index status, growth plan, content briefs, pages you need, internal links, content decay, link changes, listing plan, page scans | Preview | Full | Full |
| Ranges beyond 28 days, every opportunity, top searches and pages, rank tracking, competitor pages, SEO experiments, Google Analytics 4 | | Yes | Yes |
| Countries and devices, AI Fixer (`write_fix`), full competitor gap reports, AI answer comparisons, Google Maps grid, migration compare | | | Yes |

Current plans and prices are on [seorankfixer.com](https://seorankfixer.com).

## Privacy and permissions

SEO Rank Fixer only reads your data. It never changes your website or your Search Console settings, and the assistant cannot change your plan or billing. You sign in with OAuth and approve access on seorankfixer.com, and you can disconnect any time under Settings, Connected AI apps. This repo holds no code that runs on your machine: the plugin points your assistant at `https://seorankfixer.com/api/mcp` and adds instructions. Read the [privacy policy](https://seorankfixer.com/privacy) and [terms](https://seorankfixer.com/terms).

## FAQ

### Is there a Google Search Console MCP server?

Yes. SEO Rank Fixer is a remote MCP server at `https://seorankfixer.com/api/mcp` that reads your Search Console data (clicks, impressions, CTR, position, indexing) and turns it into ranked SEO fixes. You connect your Google Search Console to your SEO Rank Fixer account first, then your AI assistant to SEO Rank Fixer.

### Can Claude read my Search Console data?

Yes, through this plugin or the Claude.ai connector. Claude asks SEO Rank Fixer's tools and answers from your real numbers, within what your plan includes. It cannot see sites you have not connected.

### Does it work with ChatGPT?

Yes. Add it as a custom connector in ChatGPT with Developer mode, using the URL above and OAuth. See the [ChatGPT section](#chatgpt).

### Can I use it in Cursor or VS Code?

Yes, any MCP client that supports remote servers can use the URL `https://seorankfixer.com/api/mcp`. Config examples for Cursor and VS Code are above.

### Is it free?

There is a free plan with no card needed, which gives a preview of the main tools. Deeper reports and the AI Fixer need a paid plan. See [Free vs paid](#free-vs-paid).

### Can it change my website or Search Console?

No. The tools read your data; `add_site` only adds a site to your SEO Rank Fixer account, and `write_fix` writes suggested text. In Claude Code you can ask Claude to apply it to your code, but you see and approve the diff first.

### Is it a site audit MCP, or only Search Console?

Both. `site_audit` returns the latest crawl of your site (health score, broken pages and links, redirects, titles, duplicates, indexing) and `scan_page` checks any single public URL. `site_audit` only reads the latest audit; it does not start a crawl from the assistant.

## Support

Email support@seorankfixer.com or see [seorankfixer.com/connectors](https://seorankfixer.com/connectors).

## License

[MIT](LICENSE)
