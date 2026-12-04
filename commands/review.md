---
description: "Critique an existing page against the research"
argument-hint: "[page URL, or \"checkout\"]"
allowed-tools: mcp__plugin_intuera_intuera__intuera_review, mcp__plugin_intuera_intuera__intuera_verify_citations, WebFetch, mcp__plugin_intuera_playwright__browser_navigate, mcp__plugin_intuera_playwright__browser_resize, mcp__plugin_intuera_playwright__browser_take_screenshot, mcp__plugin_intuera_playwright__browser_snapshot, mcp__plugin_intuera_playwright__browser_click, mcp__plugin_intuera_playwright__browser_wait_for, mcp__plugin_intuera_playwright__browser_close
---
Review the page "$ARGUMENTS".

1. If no URL was given, ask for it once and stop.
2. Look at the page with the Intuera browser: full-page screenshots at 390×844 and at 1280×800 (browser_resize, browser_navigate, browser_take_screenshot with fullPage), and judge layout, hierarchy, the buy box and trust signals from what you see. If the Intuera browser tools aren't available, read the page with WebFetch instead and say in one line that screenshots and the automated checks come with the browser check (it needs Google Chrome and Node.js). If the page asks for a login or doesn't open, say in one sentence what would work instead (a public URL or the page's HTML) and stop.
3. Call intuera_review with the url, the project and the page's surface (e.g. "product page", "cart"). If the response has `surface_note`, pick the closest surface from `surfaces` and call again with its slug, once; if none fits, continue without one. Never invent a surface.
4. intuera_review returns research and the surface's checklist, not findings: the issues come from what you saw in step 2. Match each issue to a `surface_checklist` item where one fits, without mentioning matching or checklist items in the reply.
   - Items with status done, not_applicable or deferred are mine: leave them out of the table and never change any status. If the page clearly contradicts an item I marked done, list it under "Worth a second look" (max 3 rows: Item | What I saw).
5. Show a 1–2 sentence summary, then max 6 issues, as a table: # | Issue | Where on the page | Fix | Impact | Source.
   - Order: issues matched to an item first, by its severity, highest first (mobile impact weighed first among equals); then the rest.
   - "Where on the page" must be something you actually saw (a heading, button, text). Never invent it.
   - Fix: concrete (which element, what change), based on the matched item or a research excerpt where there is one.
   - Impact is the matched item's severity, exactly as returned. If the issue matches no item, leave it empty.
   - Source: [R#] for a `research` study the issue or fix came from, or for the matched item's article (its `url`); number them together across the reply. Leave the cell empty if neither applies.
6. Verify every cited ref with intuera_verify_citations. Drop any ref that fails; keep the finding.
7. If there are no issues, say so in one sentence. Never invent findings to fill the table.
8. End with one line: "`/intuera:design <the top issue, specific>` to design the fix."

Checkout ("checkout" as the page): with the browser, open a product page, add one item to the cart (click only the add-to-cart button), open the cart, go to checkout, and review the checkout page as it first appears. Never type into any field, never choose a payment method, never place an order. If a field must be filled to go further, stop and review what is visible. Add a column Who can fix (You / Platform): on Shopify the checkout is controlled by Shopify unless the store is on Plus with checkout extensibility; on WooCommerce and most other platforms the shop controls it. Without the browser, give the checkout as a quick check for me: add a product, open the checkout and look at the steps, the shipping costs and the payment options shown.

Device: treat the page as one responsive page. Report issues regardless of device; when ranking, weigh mobile impact first, but never limit the review to mobile.
Count only what you actually counted in the page content; never estimate. If something can only be confirmed by a person (e.g. behaviour after login, screen-reader wording, emails), end with "Quick checks for you": What | How to check it (one line each, max 5).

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
