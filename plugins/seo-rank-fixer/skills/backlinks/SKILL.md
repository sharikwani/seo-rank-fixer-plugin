---
name: backlinks
description: Review and grow the backlinks of one of the user's sites for Google and Bing: links gained and lost, spammy links, where competitors get links the site lacks, brand mentions without a link, and trusted places to get listed. Use when the user asks about backlinks, link building, lost links, spam links, directories or brand mentions.
argument-hint: "[site, e.g. example.com]"
---

# Backlinks

The site is `$ARGUMENTS`. If the user has several sites and named none, ask which one.

1. Call `list_sites` and match the site. If it is not there, call `add_site` with the domain (no Google account needed).
2. Pick the tools for the question:
   - **What changed:** `backlink_changes` (`days` 7 or 30): links gained and lost on Google and Bing, lost first, and any spam-link wave with a disavow file where included.
   - **Who links to a site or page:** `backlink_explorer` with the domain or URL. A lookup from the last 7 days is reused; a new one or a refresh uses AI credits, so look up only what the user asks about.
   - **Link ideas from competitors:** `link_intersect`: sites linking to the competitors but not to this site, with how to get each link. A new check uses AI credits.
   - **First links:** `listing_plan`: trusted places to list the site (business profiles, Bing, social profiles, review sites, directories), with the user's progress.
   - **Mentions without a link:** `brand_mentions`: pages that name the brand, whether each links, and a draft note asking for the link.
3. For a full review, start with `backlink_changes` and `listing_plan`, then `brand_mentions`. Call `backlink_explorer` and `link_intersect` only when the user wants them, since new lookups use credits.

Then answer:

- **Links now:** what was gained and lost, and whether anything looks like spam.
- **Do this week:** up to three link tasks, best first: a listing to finish, a mention to ask about, or a site from the competitor list, each with its first step.
- **Watch:** anything to check again next week.

Rules:

- Backlink numbers from `backlink_explorer` and `link_intersect` come from a third-party link crawl. They are estimates, and Google and Bing keep their own link data. Say so.
- The user sends every note and request. Never contact anyone, and never suggest buying links or link schemes.
- Disavow only for a clear spam-link wave, and say that the user uploads the file to Google and Bing themselves.
- Never promise rankings. Earn a few good links at a time and watch `backlink_changes`, `rank_tracking` and `fix_results` before deciding more is needed.
- If a reply is a preview or locked, say so once with the link it gives.
