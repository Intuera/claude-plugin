---
description: "WCAG 2.1 AA accessibility check of a page"
argument-hint: "[page URL, or \"checkout\"]"
allowed-tools: mcp__plugin_intuera_intuera__intuera_accessibility, WebFetch, mcp__plugin_intuera_playwright__browser_navigate, mcp__plugin_intuera_playwright__browser_resize, mcp__plugin_intuera_playwright__browser_evaluate, mcp__plugin_intuera_playwright__browser_press_key, mcp__plugin_intuera_playwright__browser_snapshot, mcp__plugin_intuera_playwright__browser_click, mcp__plugin_intuera_playwright__browser_wait_for, mcp__plugin_intuera_playwright__browser_take_screenshot, mcp__plugin_intuera_playwright__browser_close
---
Check the accessibility of "$ARGUMENTS" (the homepage of this session's shop if empty).

1. Open the page with the Intuera browser at 390×844 (browser_resize, then browser_navigate) and run the WCAG check: call browser_evaluate with exactly this function, which loads axe-core:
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
   Then resize to 1280×800, open the page again and run the same check. Merge the two runs: one row per rule, marked "mobile only" or "desktop only" where they differ. If axe doesn't load on the page, check from browser_snapshot instead and put colour contrast under Quick checks for you (with a free contrast checker).
2. Keyboard, at 1280×800: press Tab 15 times (browser_press_key); after each press call browser_evaluate with:
   ~~~js
   () => { const el = document.activeElement; const cs = getComputedStyle(el); return { tag: el.tagName, text: (el.innerText || el.getAttribute('aria-label') || el.getAttribute('placeholder') || '').trim().slice(0, 40), visibleFocus: (cs.outlineStyle !== 'none' && parseFloat(cs.outlineWidth) > 0) || cs.boxShadow !== 'none' }; }
   ~~~
   Report elements without a visible focus style, and whether keyboard users can reach the main content and the buy button.
3. Call intuera_accessibility for the page's surface, for research to cite.
4. If the Intuera browser tools aren't available, read the page with WebFetch instead and say in one line that screenshots and the automated checks come with the browser check (it needs Google Chrome and Node.js).
5. Report failures only. Don't list what passes.

Checkout ("checkout" as the page): with the browser, open a product page, add one item to the cart (click only the add-to-cart button), open the cart, go to checkout, and review the checkout page as it first appears. Never type into any field, never choose a payment method, never place an order. If a field must be filled to go further, stop and review what is visible. Add a column Who can fix (You / Platform): on Shopify the checkout is controlled by Shopify unless the store is on Plus with checkout extensibility; on WooCommerce and most other platforms the shop controls it. Without the browser, give the checkout as a quick check for me: add a product, open the checkout and look at the steps, the shipping costs and the payment options shown.

Output, in this order:
- Summary: 1–2 sentences (number of issues, the most serious one).
- Table, sorted by impact on users and conversion: Priority (High / Medium / Low) | Area (images, structure, contrast, forms, keyboard/focus) | Problem | Count | Fix | Also helps (SEO / conversion) | Source [R#]
- "Quick checks for you" if any (see below), then the Sources table if any [R#] is used.
- Last line: suggest one more page worth checking (product page or cart).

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
