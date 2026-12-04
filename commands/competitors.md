---
description: "Track competitors — what they changed, and what they do that your shop doesn't"
argument-hint: "[competitor URLs, \"refresh\", or empty for the comparison]"
allowed-tools: mcp__plugin_intuera_intuera__intuera_get_competitors, mcp__plugin_intuera_intuera__intuera_set_competitors, mcp__plugin_intuera_intuera__intuera_record_competitor_snapshot, mcp__plugin_intuera_intuera__intuera_competitor_report, mcp__plugin_intuera_intuera__intuera_search_recommendations, mcp__plugin_intuera_intuera__intuera_init, WebFetch, mcp__plugin_intuera_playwright__browser_navigate, mcp__plugin_intuera_playwright__browser_resize, mcp__plugin_intuera_playwright__browser_snapshot, mcp__plugin_intuera_playwright__browser_take_screenshot, mcp__plugin_intuera_playwright__browser_wait_for, mcp__plugin_intuera_playwright__browser_close
---
Competitors for this session's project. Input: "$ARGUMENTS".

1. Call intuera_get_competitors (current list and plan limit: Scale 2, Agency 10).
2. If I gave URLs: merge them with the existing list (normalise and remove duplicates; never drop an existing competitor unless I ask) and save with intuera_set_competitors, since the call replaces the whole list. If the limit is reached, say which URLs were not added.
3. Take new snapshots only if I gave URLs, said "refresh", or a competitor has no snapshot yet. Otherwise go to step 4 and state the date of the latest snapshot.
   - Pages: for each competitor, its homepage and the most prominent product page linked from it. Also the same two pages of my own shop (the project's URL from intuera_init), recorded with competitor="self", so the comparison is real.
   - Read them with the Intuera browser (browser_snapshot for the text, at 390×844 and 1280×800); if it isn't available, use WebFetch and say in one line that prices loaded by scripts come with the browser check. A page that doesn't open goes under "Next refresh" and you continue.
   - Record each page with intuera_record_competitor_snapshot (surface "homepage" or "product-page"), using exactly these signal keys, and only for what you actually saw:

     | Signal | Value |
     |---|---|
     | typical_price | number, the main product's price |
     | currency | text, e.g. EUR |
     | free_shipping_threshold | number (0 = free on every order) |
     | delivery_promise | text, as written, e.g. "2–3 days" |
     | returns_days | number |
     | reviews_count | number |
     | rating | number, e.g. 4.7 |
     | trust_badges | number of badges or payment logos shown |
     | payment_methods | number shown |
     | has_urgency | true if stock or countdown messages are shown |
     | has_live_chat | true if a chat widget is shown |
     | has_email_popup | true if a sign-up popup appears |

   - Leave out every signal you didn't see. Never record false or 0 for "not seen": something you didn't see is "not visible", never "they don't have it". Put anything else worth noting in observations, as written on the page.
4. Call intuera_competitor_report and show:
   - "What they changed": Competitor | Change (from → to) | Between (the two snapshot dates). If there is only one snapshot, skip the table and say changes appear after the next refresh.
   - "They do, we don't", max 5 rows, highest impact first: # | Competitor | What they do | Seen on (URL) | Why it matters | Source. Use only comparison rows with state "they_only"; write "not visible on your shop", never "you don't have it". If my shop has no snapshot for that page yet, say the comparison needs a refresh instead of guessing.
   - For "Why it matters", call intuera_search_recommendations for the signal and cite [R#] only where it returned a relevant study.
   - "Next refresh": Competitor | What to try (e.g. the exact product URL) — only if any.
5. Only publicly visible facts. Never guess traffic, sales, stock or conversion rate. Competitor sites may be in another language: record facts as they appear, report in my language.

Device: treat the page as one responsive page. Report issues regardless of device; when ranking, weigh mobile impact first, but never limit the review to mobile.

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
