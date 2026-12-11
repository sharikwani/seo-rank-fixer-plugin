---
name: weekly-report
description: A short "what changed on Google, Bing and AI assistants this week and what to fix" summary across all the user's sites. Use when the user asks for a weekly SEO report, an update, or how their sites are doing.
---

# Weekly SEO report

1. Call `list_sites`. Skip sites whose status is not synced and mention them at the end.
2. For each site (at most 5), call `site_performance` with range `7d`, then `top_fixes`. On the Free plan the tool may return the last 28 days, or data up to the end of the last full week, and says so: report what it returns, with its date range, and don't call a 28-day number weekly.
3. For up to two sites (the user's main ones), add what changed this week, where the plan includes it. Skip any tool that returns nothing new, and mention locked ones once at the end:
   - `rank_tracking`: the biggest moves on Google and Bing over 7 days.
   - `backlink_changes` with `days: 7`: links gained and lost, and any spam-link wave.
   - `content_decay`: the page losing the most clicks since its best month.
   - `ai_answers`: whether AI assistants name or cite the site, and any change in share of voice.
   - `fix_results`: fixes that went live and what they did.
   - `site_analytics`, if Google Analytics 4 is connected: organic sessions and key events against the period before.
   - `traffic_forecast`, only if the user asks what to expect. It is an estimate: say so.

   On the Free plan, tool calls in AI apps are limited each day. If a reply says few are left, keep to step 2.

Write one short block per site:

- **example.com:** clicks for the period and the change against the period before, impressions and the change, average position and how many places it moved.
- Say these are Google's numbers.
- **What moved:** the main ranking, link, content or AI-assistant change, if any.
- **Fix this week:** the single fix worth the most clicks, with its estimated extra clicks a month (an estimate) and its first step.

Finish with one line naming the biggest win or drop across all sites, and a reminder to change a few pages at a time and check `fix_results` before changing more. Use only the numbers the tools return, never promise rankings, and keep the whole report readable in under a minute.
