---
name: fix-page
description: Check one page or blog post for SEO, AEO and GEO problems on Google, Bing and AI assistants and fix them, applying the changes to the site's code when it is open in this session. Use when the user asks to check, fix, improve, optimize or rewrite a specific page, post or URL, or its title, meta description, headings or schema, so it ranks or gets cited.
argument-hint: "<page URL>"
---

# Fix a page

The page is the one the user named. If they named none, ask for its address.

1. Call `scan_page` with the URL. Note the score and each finding.
2. Call `list_sites`. If the page belongs to one of the user's sites:
   - Call `top_fixes` for that site, and `opportunities` if the plan includes it, and keep the fixes whose page is this URL.
   - Call `content_briefs` and keep the briefs for this page: the searches it nearly wins, what AI assistants say, and the steps left.
   - Call `internal_links` and keep the suggested links that point to this page.
   - Call `site_profile` before you write or suggest any copy, so it matches the business, voice and spelling.
3. If a fix needs new copy (title, meta description, content refresh, answer block) and the plan includes the AI Fixer, ask before calling `write_fix` for it, since it uses AI credits. Write one fix at a time. If the reply says the AI Fixer needs another plan, say so with the link it gives.
4. Report: the score, then each problem with what to change, worst first. Estimated extra clicks are estimates; never promise rankings.

## Applying the fixes

If the site's source code is open in this session:

1. Find the file that renders the page (route, template, CMS export or static HTML). Search for the current title or H1 if the route is not obvious.
2. Make the changes: the `<title>` and meta description, headings, missing alt text, canonical and robots tags, structured data, answer blocks, internal links and content changes from the fix.
3. Show the diff and wait for the user's OK before saving. Never change robots.txt, redirects or noindex settings without asking first. A changed URL always needs a 301 redirect.

If the code is not here, give the exact text to paste: the new title, meta description and any blocks, ready to copy. On WordPress, the `write_fix` reply may include a one-click apply link the user opens after reviewing the fix.

## After the change

Change a few pages at a time, not the whole site. Google and Bing re-read changed pages over days or weeks, and rankings often wobble meanwhile. Tell the user to mark the fix done in SEO Rank Fixer once it is live, and to check `fix_results` about 4 weeks later before changing more pages.
