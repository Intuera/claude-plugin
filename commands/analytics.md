---
description: "Analyse the shop's PostHog data — funnel, drop-offs, devices, landing pages — and turn the biggest leak into a next step"
argument-hint: "[optional: funnel | checkout | devices | landing pages | a question]"
allowed-tools: mcp__posthog__organizations-list, mcp__posthog__switch-organization, mcp__posthog__projects-get, mcp__posthog__switch-project, mcp__posthog__read-data-schema, mcp__posthog__query-funnel, mcp__posthog__query-trends, mcp__posthog__execute-sql, mcp__plugin_intuera_intuera__intuera_init, mcp__plugin_intuera_intuera__intuera_ingest_analytics
---
Analyse the PostHog data for "$ARGUMENTS" (the full overview if empty).

1. PostHog connects as its own MCP server named "posthog". If its tools aren't available, stop and give me just these steps: run `claude mcp add --transport http posthog https://mcp.posthog.com/mcp -s user`, restart Claude Code, then run /mcp, pick posthog and choose Authenticate (it signs in through the browser). Never ask me for API keys and never read credentials from config files.
2. Call intuera_init for this session's shop URL, then find the matching PostHog project with projects-get (organizations-list and switch-organization if there are several organizations): match the project's name or tracked domain to the shop. One match: switch-project to it. Several: show a table (# | Project | Organization) and ask once. If Intuera isn't signed in, ask me once which project, finish the analysis anyway (an exception to the rules below), and at the end say once: run /mcp, pick intuera and choose Authenticate.
3. Read the data schema (read-data-schema) and map the events that really exist to the funnel: visit ($pageview), product view, add to cart, checkout started, purchase. Never assume event names. A step with no event goes under "Tracking to add" (step 8), and the funnel continues without it.
4. Period: the last 30 days against the previous 30, unless I say otherwise. State both periods in the first line.
5. Run, depending on the argument (all of it for the overview), with query-funnel and query-trends; use execute-sql only for what they can't express, and only for aggregate queries:
   - Funnel: Step | Users | From previous step | Previous period | Change
   - The same funnel by device type ($device_type): mobile, desktop, tablet
   - Top 5 landing pages ($entry_pathname, or the first $pathname of a session) by visitors, with their conversion to the next funnel step
   - The 5 biggest traffic sources ($referring_domain or utm_source) with their conversion to purchase
6. Show a 2-sentence summary, then the tables, then "Biggest leak": the step with the largest drop and the device where it is widest, in one sentence.
7. A step or segment with fewer than about 100 users is marked "low volume" and gets no conclusion.
8. "Tracking to add" (only if any): Step | How to add it (e.g. "add to cart: turn on the events of PostHog's Shopify app, or capture an add_to_cart event on the button").
9. Save the headline numbers with intuera_ingest_analytics (source "posthog"), only those the funnel returned, as percentages with one decimal: conversion_rate (purchasers / visitors), add_to_cart_rate (add-to-cart users / visitors), cart_abandonment_rate (100 − purchasers / add-to-cart users × 100), mobile_conversion_rate and desktop_conversion_rate. Say in one line that /intuera:report and /intuera:fix_first use them from now on. Use the returned `signals` only to choose the next step, never as findings.
10. Next step: one command from the Intuera menu, from the Biggest leak, as `/intuera:<command> <specific target>` (e.g. `/intuera:review <product page URL>` when the leak is product view → add to cart, `/intuera:review checkout` when it is checkout started → purchase). A/B test results come through /intuera:report, not here.

PostHog rules:
- Read-only in PostHog: never create, change or delete anything there (insights, dashboards, cohorts, feature flags, definitions). If I ask to save an insight, confirm once first.
- Aggregates only: never use the *-actors tools, and never show individual people, emails or person properties.
- Copy numbers exactly as returned. The only arithmetic is the rates in steps 5 and 9, from returned counts. Never estimate or fill gaps; leave a cell empty where a value wasn't returned.
- Report what the data shows, not why: never claim a cause, don't call a number good or bad, and don't compare with industry benchmarks unless Intuera returned a source.
- Mobile and desktop always separately; never limit the analysis to one device.

Rules:
- Use only the Intuera tools for Intuera data. If they're not available or say I'm not signed in, stop and tell me: run /mcp, pick intuera and choose Authenticate (or reinstall the plugin from the connect page on research.intuera.eu). Never read credentials from config files and never call the Intuera API directly.
- This session is for one project. If I bring up a different shop, suggest a new session for it.
- Never ask about device.
- Intuera research is supporting evidence, not the subject of the answer. Never write that something is missing, not found, or "none" in Intuera, and never mention what you searched for.
- Cite [R#] only where Intuera returned a relevant study. A finding without a study still counts, based on the page itself, with an empty Source cell. Never invent sources or present your own judgement as research.
- Show a Sources table ([R#] | Title | Link) only if at least one [R#] is used.
- If the first Intuera query returns nothing relevant, try one broader query, then move on silently.
- Show every list — fixes, issues, sources, competitors, options, menus — as a table.
- Never list checklist items to me in bulk: show counts, and by name only the items that need fixing (or the ones I ask about).
- If a result has `locked` (research the member's plan doesn't include), end the reply with one line: "+<count> more research-backed checks with <plans>: <upgrade_url>". Once per reply, and only when it's there.
- Speak with confidence and keep the wording positive: say what was done and what comes next. Never write that you can't, couldn't, don't know or that something failed; what's still open is a quick check for me (with how to do it) or the next round. Never claim something was checked when it wasn't.
- Reply in my language. Be brief: summary first, details after.
