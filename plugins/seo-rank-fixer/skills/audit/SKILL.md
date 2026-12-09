---
name: audit
description: Full SEO, AEO and GEO review of one of the user's sites for Google, Bing and AI assistants, with the fixes ranked by the clicks they could win. Use when the user asks for an SEO audit, a site audit, a technical check, a review or a health check of their site.
argument-hint: "[site, e.g. example.com]"
---

# SEO audit

Audit the site the user named in `$ARGUMENTS` (or ask which one if they have several and named none).

1. Call `list_sites` and match the site by domain. If it is not there, call `add_site` with the domain (no Google account needed), then `scan_page` on its home page, and tell the user the full site audit is ready a few minutes later.
2. Call `site_audit` for the health score and the problems most worth fixing first. It reads the latest crawl and never starts one.
3. Call `top_fixes` for the fixes worth the most clicks.
4. Call `scan_page` on the home page (skip it if you scanned it in step 1).
5. If Search Console is connected:
   - `site_performance` (28 days) for the snapshot.
   - `index_status` for pages missing from Google, sitemap pages first.
   - `internal_links` for links that could push pages close to page one.
   - If the plan includes them: `opportunities` (limit 25) and `search_report` with `dimension: "query"` and `filter: "losing"`.

   If it is not connected, say so in one line with the connect link the reply gives, and audit with what you have.

Then write the audit:

- **Snapshot:** clicks, impressions, CTR and average position on Google, each with the change against the previous period, and the date range. Leave this out without Search Console.
- **Health score:** the site audit score, its trend, and the top problems with how to fix each.
- **Fix first:** the three fixes worth the most clicks, each with the estimated extra clicks a month (an estimate), why, and the steps.
- **Not in Google:** how many pages Google has checked and indexed, and the pages missing, with the reason.
- **Losing ground:** searches or pages that dropped, if you have them.
- **Home page scan:** the score and the high-severity findings for SEO, answer boxes (AEO) and AI crawlers (GEO).
- **Internal links:** up to three suggested links, if any.
- **Next step:** what to do this week. Keep it to a few pages, and say to check `fix_results` about 4 weeks after the changes are live before changing more.

Keep it under 500 words. Use only the numbers the tools return, call estimates estimates, and never promise rankings. If a step returns a preview or needs another plan, say so once at the end with the link the tool gave.
