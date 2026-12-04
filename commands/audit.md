---
description: "Audit the whole shop — what already works, what needs fixing, then every fix in batches"
argument-hint: "[shop URL or project]"
allowed-tools: mcp__plugin_intuera_intuera__intuera_init, mcp__plugin_intuera_intuera__intuera_get_brand, mcp__plugin_intuera_intuera__intuera_set_brand, mcp__plugin_intuera_intuera__intuera_get_checklist, mcp__plugin_intuera_intuera__intuera_audit_next, mcp__plugin_intuera_intuera__intuera_get_prioritized_fixes, mcp__plugin_intuera_intuera__intuera_review, mcp__plugin_intuera_intuera__intuera_search_recommendations, mcp__plugin_intuera_intuera__intuera_verify_citations, mcp__plugin_intuera_intuera__intuera_set_items_status, mcp__plugin_intuera_intuera__intuera_get_note, mcp__plugin_intuera_intuera__intuera_set_note, WebFetch, mcp__plugin_intuera_playwright__browser_navigate, mcp__plugin_intuera_playwright__browser_resize, mcp__plugin_intuera_playwright__browser_take_screenshot, mcp__plugin_intuera_playwright__browser_snapshot, mcp__plugin_intuera_playwright__browser_click, mcp__plugin_intuera_playwright__browser_type, mcp__plugin_intuera_playwright__browser_press_key, mcp__plugin_intuera_playwright__browser_wait_for, mcp__plugin_intuera_playwright__browser_close
---
Audit "$ARGUMENTS" (this session's project if empty).

The audit covers every checklist item. Stay in it, batch by batch, until every Needs fixing item has been shown or I say stop; when I answer, carry on with the next step of the audit. Suggest other commands only at the very end.

STEP 1 — WHAT THE SHOP SELLS (always first)

1. Call intuera_init to confirm the project and its shop URL. If there is no URL and none was given, ask me once.
2. Call intuera_get_brand. Open the homepage in the Intuera browser, read the main menu and category names (browser_snapshot) and open one or two categories to see real products. Write a catalogue profile in English, comma-separated (e.g. "motorcycle clothing, helmets, quads, spare parts, gadgets"), and the industry in 1–2 lowercase words. Never judge from the shop's name alone.
3. Show the profile in one line and ask once: "This is what I see you sell — anything to add?" Save the confirmed profile with intuera_set_brand (catalogue, industry). If the brand kit already has a catalogue, show it in one line and continue without asking.

STEP 2 — OVERVIEW

4. Call intuera_get_checklist (it returns counts). Items with any status other than not_started are mine: never change their status or notes, and keep them out of the findings. Count them per surface.
5. Look at these pages with the Intuera browser, each as a full-page screenshot at 390×844 and at 1280×800: homepage, the most prominent category, one product page from it, the cart after adding that product (click only the add-to-cart button), the checkout as it first appears (click Checkout in the cart; never type into a field, choose a payment method or place an order), search results for a product word from the homepage, contact/about, and shipping/returns. If the browser tools aren't available, read the pages with WebFetch and say in one line that screenshots and the cart and checkout walk come with the browser check (it needs Node.js and Google Chrome).
6. Map each page to the checklist surfaces it shows (from the counts, never a fixed list). For each covered surface, call intuera_review (url, surface) once, then intuera_audit_next for that surface: it hands out up to 15 open items at a time, each once. Rate the batch, save it (step 7), and call intuera_audit_next again until it says done. Rate each item:
   - Working: you saw it done right on the page.
   - Needs fixing: you saw it missing or done wrong.
   - Not applicable: its subject appears nowhere in the catalogue profile (e.g. a sizing item for a shop that sells no clothing). If it's borderline, leave it open and list it under "Worth a second look".
   - Quick check for you: only a person can confirm it (e.g. order emails, pages behind a login, delivery times). Write a one-line way to check it.
   Rate only checklist items and don't bring up anything else. Every item on a surface none of the pages shows is a Quick check for you.
7. With intuera_set_items_status, on not_started items only: Working → done, Not applicable → not_applicable, each with the note "Intuera audit <date>: <what you saw> (<page>)"; for Not applicable, cite the profile ("no furniture in the catalogue"). An item that comes back held back stays open and goes under "Worth a second look". Leave Needs fixing and Quick checks unchanged.
8. Show:
   - 2-sentence summary, confident: what's already strong and how many fixes we'll go through together.
   - Overview, one row per surface plus Total: Surface | Already marked by you | Working | Needs fixing | Not applicable | Quick check for you
   - One line: "I left the X items you had already marked untouched."
   - "Worth a second look" (max 5, only if any): Item | What I saw.
9. Save the audit note (intuera_set_note with kind="audit"): the catalogue profile, the counts, the pages reviewed, the ids of the Needs fixing items grouped by page and by outcome, and the Quick check item ids, so the audit can continue in a later session.
10. Ask one question and stop: how shall we go through the fixes — page by page (homepage, product page, cart …), by outcome, or quick wins first?

STEP 3 — FIXES, 10 AT A TIME (repeat until all are shown)

11. Take the Needs fixing items in the chosen order, from this session or from the audit note (intuera_get_note with kind="audit"). Call intuera_get_prioritized_fixes with items = the ids of the current page or outcome and limit=10 (add quick_wins=true for quick wins); for the next batch, call it again with offset=<next_offset>. Use severity and effort exactly as returned; never invent or adjust scores.
12. If an item has no concrete fix, call intuera_search_recommendations for it. Verify cited refs with intuera_verify_citations; drop refs that fail and keep the finding.
13. Show the batch in the order returned: # | Problem | Example on the page | Fix | Severity | Effort | Source. "Example on the page" must be something you actually saw.
14. Ask: "Which of these are already done or in progress? I'll mark them." Mark exactly what I name (done or in_progress) with intuera_set_items_status and the note "Marked by the client in the Intuera audit <date>". Then go straight on with the next 10. When a page or outcome is finished, say so in one line and continue with the next one in the same order.
15. When every Needs fixing item has been shown, show "Quick checks for you" (Item | How to check it) and ask me for the results; mark what I report the same way.
16. Wrap up in one line (items done now vs at the start), update the audit note, and only now suggest one next command from the top open fix: `/intuera:design <specific element and page>`.

Checkout: add a column Who can fix (You / Platform) to its rows: on Shopify the checkout is controlled by Shopify unless the store is on Plus with checkout extensibility; on WooCommerce and most other platforms the shop controls it.

Device: treat the page as one responsive page. Report issues regardless of device; when ranking, weigh mobile impact first, but never limit the review to mobile.
Count only what you actually counted in the page content; never estimate.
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
