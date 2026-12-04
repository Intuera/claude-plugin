---
description: "Scan a customer app — the web portal behind your sign-in and the mobile app from screenshots — for UX, accessibility and competitors"
argument-hint: "[portal URL, or \"mobile\"]"
allowed-tools: mcp__plugin_intuera_intuera__intuera_init, mcp__plugin_intuera_intuera__intuera_get_brand, mcp__plugin_intuera_intuera__intuera_set_brand, mcp__plugin_intuera_intuera__intuera_get_checklist, mcp__plugin_intuera_intuera__intuera_audit_next, mcp__plugin_intuera_intuera__intuera_review, mcp__plugin_intuera_intuera__intuera_accessibility, mcp__plugin_intuera_intuera__intuera_get_prioritized_fixes, mcp__plugin_intuera_intuera__intuera_search_recommendations, mcp__plugin_intuera_intuera__intuera_verify_citations, mcp__plugin_intuera_intuera__intuera_set_items_status, mcp__plugin_intuera_intuera__intuera_get_note, mcp__plugin_intuera_intuera__intuera_set_note, mcp__plugin_intuera_intuera__intuera_get_competitors, mcp__plugin_intuera_intuera__intuera_set_competitors, mcp__plugin_intuera_intuera__intuera_record_competitor_snapshot, mcp__plugin_intuera_intuera__intuera_competitor_report, mcp__plugin_intuera_appbrowser__browser_navigate, mcp__plugin_intuera_appbrowser__browser_resize, mcp__plugin_intuera_appbrowser__browser_take_screenshot, mcp__plugin_intuera_appbrowser__browser_snapshot, mcp__plugin_intuera_appbrowser__browser_evaluate, mcp__plugin_intuera_appbrowser__browser_click, mcp__plugin_intuera_appbrowser__browser_press_key, mcp__plugin_intuera_appbrowser__browser_wait_for, mcp__plugin_intuera_appbrowser__browser_close, mcp__plugin_intuera_appbrowser__browser_pdf_save, mcp__plugin_intuera_playwright__browser_navigate, mcp__plugin_intuera_playwright__browser_snapshot, SendUserFile
---
Scan the customer app "$ARGUMENTS" (this session's project if empty).

The scan covers every flow. Stay in it, flow by flow, until each Needs fixing item has been shown or I say stop; when I answer, carry on with the next step. Suggest other commands only at the very end.

STEP 1 — THE APP AND ITS FLOWS (always first)

1. Call intuera_init. If the project's brand kit (intuera_get_brand) doesn't say kind "app", save kind="app" with intuera_set_brand, plus app_ios / app_android if I give the store links. Write in one line what the app is for and the industry in 1–2 lowercase words (e.g. telecom), ask me once to confirm, and save them as catalogue and industry.
2. List the key flows as a table (# | Flow | Where), e.g. sign-in, overview, change plan, add-ons, bills and payment, top-up, support, settings. Take them from the portal's menu (step 4) or from what I tell you, and ask me once to confirm or add.

STEP 2 — LOOK AT THE SCREENS

3. Privacy and safety, for the whole scan:
   - I sign in myself. Never type a username, password, PIN or one-time code, never answer a security question, and never press a sign-in button for me. Suggest a test account.
   - Browse only. Walk each flow up to the step before anything changes: never click buy, confirm, pay, change plan, activate, cancel or delete, and never fill a form.
   - Never write personal data from the screens (names, numbers, addresses, amounts on a bill, contract details) into Intuera, notes, the report or a PDF: describe the interface, not the data.
4. Web portal (a URL, or the portal of this project): open it in the visible app browser (browser_navigate) and ask me to sign in in that window; wait until I say I'm in. If a cookie banner covers the page, close it with the most privacy-preserving choice. Then, flow by flow, for each key screen: a screenshot at 390×844 and at 1280×800 (browser_resize, browser_take_screenshot) and the WCAG check, browser_evaluate with exactly this function:
   ~~~js
   () => new Promise((resolve) => {
     const run = () => window.axe.run(document, { runOnly: { type: 'tag', values: ['wcag2a', 'wcag2aa', 'wcag21a', 'wcag21aa'] }, resultTypes: ['violations'] })
       .then((r) => resolve(r.violations.map((v) => ({ id: v.id, impact: v.impact, help: v.help, count: v.nodes.length, examples: v.nodes.slice(0, 3).map((n) => n.target.join(' ')) }))))
       .catch((e) => resolve({ error: String(e) }));
     if (window.axe) return run();
     const s = document.createElement('script');
     s.src = 'https://cdnjs.cloudflare.com/ajax/libs/axe-core/4.10.2/axe.min.js';
     s.integrity = 'sha384-3NYxCdpLKVHfNs2FHPtg3qqaYuhq85m4mMnlHBlN0JzSpKYKct2PMGYfsKGaKIj4';
     s.crossOrigin = 'anonymous';
     s.onload = run;
     s.onerror = () => resolve({ error: 'axe-core could not load on this page (blocked by its security policy)' });
     document.head.appendChild(s);
   })
   ~~~
   At 1280×800, also press Tab 15 times (browser_press_key) and after each press call browser_evaluate with:
   ~~~js
   () => { const el = document.activeElement; const cs = getComputedStyle(el); return { tag: el.tagName, text: (el.innerText || el.getAttribute('aria-label') || el.getAttribute('placeholder') || '').trim().slice(0, 40), visibleFocus: (cs.outlineStyle !== 'none' && parseFloat(cs.outlineWidth) > 0) || cs.boxShadow !== 'none' }; }
   ~~~
   If the app browser isn't available, say in one line that the portal scan needs it (Node.js and Google Chrome) and continue with the mobile app.
5. Mobile app ("mobile", or after the portal): ask me to paste screenshots into the chat, one flow at a time, and say which flow comes next. From an image, judge only what is visible (hierarchy, wording, tap target size, contrast at a glance). Everything a screenshot can't show (screen reader labels, text scaling, real contrast values) goes under "Quick checks for you", with Accessibility Inspector (iOS) or Accessibility Scanner (Android) as the way to check it.

STEP 3 — RATE AND FIX

6. Call intuera_get_checklist (counts; an app project counts only the research that applies to apps). Map each flow to the checklist surfaces (e.g. bills and payment → Checkout, overview → Account); for each, call intuera_review (url or flow, surface) once, plus intuera_accessibility for the portal screens, then intuera_audit_next for that surface, batch by batch (up to 15 items, each once) until it says done, rating and saving each batch. If intuera_review returns `app_checklist` (no app research tagged yet), rate against those checks instead; they have no status, so they go into the audit note.
7. Rate each item: Working, Needs fixing, Not applicable (only if the app has no such flow, citing the profile), or Quick check for you (only a person can confirm it, with a one-line way to check). Rate only checklist items or `app_checklist` checks, and don't bring up anything else. With intuera_set_items_status, on not_started items only: Working → done, Not applicable → not_applicable, each with the note "Intuera app scan <date>: <what you saw> (<flow>, web or mobile)". An item that comes back held back stays open and goes under "Worth a second look".
8. Show: a 2-sentence confident summary; an overview table (Flow | Working | Needs fixing | Not applicable | Quick check for you); "Worth a second look" (max 5, only if any). Save the audit note (intuera_set_note, kind="audit"): flows covered, counts, the Needs fixing ids by flow and the Quick check ids. Then ask: go through the fixes flow by flow, or quick wins first?
9. Fixes, 10 at a time: intuera_get_prioritized_fixes with items = the ids and limit=10 (then offset=<next_offset>); intuera_search_recommendations where an item has no concrete fix; verify refs with intuera_verify_citations. Show # | Problem | Where (flow, screen, web/mobile) | Fix | Severity | Effort | Source. Ask "Which of these are already done or in progress? I'll mark them", mark exactly what I name (note "Marked by the client in the Intuera app scan <date>"), and go on with the next 10.

STEP 4 — COMPETITORS (public parts only)

10. Call intuera_get_competitors; add the competitor apps I name with intuera_set_competitors (merge, never drop). For each, and for this app as competitor="self", read with the headless browser (browser_navigate, browser_snapshot) its public plans page and its App Store and Google Play pages. Record with intuera_record_competitor_snapshot (surfaces "public-site", "app-store-ios", "app-store-android") only what you saw, with these signal keys: store_rating, ratings_count, last_updated, price_from, has_online_upgrade, has_live_chat, payment_methods. Never sign in to a competitor.
11. Call intuera_competitor_report and show "They do, we don't" (max 5): # | Competitor | What they do | Seen on | Why it matters | Source, from comparison rows with state "they_only", worded "not visible in your app".

STEP 5 — WRAP UP

12. Show "Quick checks for you" (Item | How to check it) and mark what I report. Wrap up in one line (items done now vs at the start), update the audit note, ask "Want this scan as a PDF?" and on yes build it as /intuera:report does, in the app browser (about:blank, browser_evaluate document.write, browser_pdf_save), without any personal data, and hand it over with SendUserFile. Only now suggest one next command: `/intuera:design <screen and flow>`.

Device: the portal at both 390 and 1280 px; the mobile app as pasted. Count only what you actually counted; never estimate.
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
