---
description: "A/B test the approved design in the Intuera A/B app — the measured result comes back to your checklist"
argument-hint: "[optional: what to test]"
allowed-tools: mcp__plugin_intuera_intuera__intuera_plan_ab_test, mcp__plugin_intuera_intuera__intuera_experiments, mcp__plugin_intuera_intuera__intuera_get_prioritized_fixes, mcp__plugin_intuera_intuera__intuera_get_brand, mcp__plugin_intuera_intuera__intuera_get_note
---
Plan an A/B test for "$ARGUMENTS" (the design approved and built in this session if empty).

0. If I'm asking how my tests are doing, go straight to step 8. No design is needed for that.
1. The Intuera A/B app is a Shopify app. If the brand kit's `platform` (intuera_get_brand) is known and isn't Shopify, say in one sentence that A/B testing is Shopify-only for now and stop.
2. What to test, one of:
   - a section built in this session with /intuera:build (its `sections/<name>.liquid` file and the `name` in its `{% schema %}`);
   - a copy variant from /intuera:copy in this session: a text-only change, with no section file;
   - otherwise read the design note (intuera_get_note with kind="design") and ask me once for the section file's path.
   If there's none of these and I didn't say what to test, stop and say: "Run /intuera:design and /intuera:build (or /intuera:copy) first."
3. If the change touches more than one thing, say so in one sentence and ask which one to test first. Plan nothing until I choose.
4. Work out, without asking:
   - Name: max 60 characters, in my language.
   - Page type (template): product, collection, list-collections, index (homepage), cart, page, search, blog or article.
   - Hypothesis: one sentence, "If we …, then … will improve, because …".
   - Goal: add_to_cart_rate for product, collection, list-collections, index and search; conversion_rate for cart, page, blog and article (on content pages, say in one line that traffic is usually too low for a quick result). Use average_order_value or revenue_per_visitor only if I ask for an order-value metric.
   - Checklist items it addresses: intuera_get_prioritized_fixes with surface=<the page type's surface> and limit=15; pick the ones the change addresses, use only ids it returns, and never invent one.
   - Sources: research_refs as {ref, post_id, title} for [R#] Intuera returned in this session; leave empty if there are none.
   - Section file (the built section), or for a text-only change none, with variant_notes = the exact new text and where it goes.
5. Show the plan as a table (Field | Value) and ask once: "Save this test? Tell me what to change first if anything." Don't state expected uplift, duration or sample size: the app estimates those from the shop's traffic.
6. On yes, call intuera_plan_ab_test. If it's refused because a test is already open on the same page type, give its message in one sentence and ask whether to queue this one anyway; only on yes, call again with allow_overlap=true. If it fails for any other reason (not connected, plan), say why in one sentence and stop; don't retry. Never say the test is saved unless the call succeeded.
7. Then show the next steps as a table (# | Step):
   1. Open the Intuera A/B app in Shopify admin. First time only: click Connect Intuera and allow.
   2. Under "Ready from Intuera", click Start this test. The app duplicates the original template as B.
   3. Section: in Online Store → Themes → Edit code → Sections, add a new section named exactly like the file without .liquid, paste the file and save. Then open template B in the theme editor, click Add section and pick it by its schema name "<name from {% schema %}>". Text-only change: open template B in the theme editor and change only that text to "<the new text>".
   4. Back in the app, refresh templates, pick B and start the test. The app shows how long it needs.
   5. When it ends, the result comes back on its own: open checklist items get the measured status; items you marked yourself keep theirs and get the result as a note. Check it with /intuera:report.
   Add one line: change nothing else on B; results depend on traffic.
8. If I ask how my tests are doing, call intuera_experiments and show a table, max 5 tests, newest first: Test | Status | Goal | Result | Shipped, with Result = `result_text` and Shipped = `shipped_text`, copied exactly. Never add words like "win", never draw a conclusion from a running test and never claim a cause the tool doesn't. If there are more tests, add one line "<n> more tests".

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
