---
description: "Read the shop's brand off the live site (colours, fonts, logo, theme, tone of voice) and save it"
argument-hint: "[optional: shop URL, or \"refresh\"]"
allowed-tools: mcp__plugin_intuera_intuera__intuera_get_brand, mcp__plugin_intuera_intuera__intuera_extract_brand, mcp__plugin_intuera_intuera__intuera_set_brand, mcp__plugin_intuera_playwright__browser_resize, mcp__plugin_intuera_playwright__browser_navigate, mcp__plugin_intuera_playwright__browser_take_screenshot, mcp__plugin_intuera_playwright__browser_evaluate, mcp__plugin_intuera_playwright__browser_click
---
Set the brand for this session's project.

1. Call intuera_get_brand.
2. If it's empty, or I said "refresh" or gave a URL, read the brand in the Intuera browser, from what visitors actually see (themes often declare one "primary" and use another):
   a. Open the shop's homepage at 1280×800 (browser_resize, then browser_navigate). If a cookie banner covers the page, close it with the most privacy-preserving choice (e.g. "only necessary").
   b. Take a screenshot of the visible area (browser_take_screenshot), then call browser_evaluate with exactly this function, which measures the colours the page really paints:
   ~~~js
   () => {
     const cs = (el) => getComputedStyle(el);
     const clear = (c) => !c || c === 'transparent' || /rgba\([^)]*,\s*0\)$/.test(c);
     const vw = innerWidth, vh = innerHeight;
     const area = (el) => { const r = el.getBoundingClientRect(); return Math.max(0, Math.min(r.right, vw) - Math.max(r.left, 0)) * Math.max(0, Math.min(r.bottom, vh * 2) - Math.max(r.top, 0)); };
     const shown = (el) => { const s = cs(el); return s.display !== 'none' && s.visibility !== 'hidden' && +s.opacity > 0 && area(el) > 0; };
     const txt = (el) => (el.innerText || '').replace(/\s+/g, ' ').trim();
     const banner = '[id*=cookie i], [class*=cookie i], [id*=consent i], [class*=consent i]';
     const top = (o, n) => { const sum = Object.values(o).reduce((a, b) => a + b, 0) || 1; return Object.entries(o).sort((a, b) => b[1] - a[1]).slice(0, n).map(([c, v]) => [c, +(v / sum).toFixed(3)]); };
     const areas = {}, text = {};
     [...document.querySelectorAll('body *')].slice(0, 4000).forEach((el) => {
       if (el.closest(banner) || !shown(el)) return;
       const s = cs(el);
       if (!clear(s.backgroundColor)) areas[s.backgroundColor] = (areas[s.backgroundColor] || 0) + area(el);
       const own = [...el.childNodes].filter((n) => n.nodeType === 3).map((n) => n.textContent.trim()).join('');
       if (own) text[s.color] = (text[s.color] || 0) + own.length;
     });
     const ctaWords = /add to (cart|bag|basket)|buy|shop|order|checkout|kupi|košaric|kosaric|dodaj|naruč|naruc|blagajn|warenkorb|kaufen|panier|acheter|comprar|carrello|pogledaj|istraž/i;
     const buttons = [...document.querySelectorAll('button, [type=submit], [role=button], .button, .btn, a[class*=button i], a[class*=btn i]')].filter((b) => !b.closest(banner) && shown(b) && !clear(cs(b).backgroundColor));
     const score = (b) => area(b) * (ctaWords.test(txt(b)) ? 3 : 1) * (b.getBoundingClientRect().top < vh ? 2 : 1);
     const ranked = buttons.map((b) => [b, score(b)]).sort((a, b) => b[1] - a[1]);
     const btn = {}; ranked.forEach(([b, s]) => { const c = cs(b).backgroundColor; btn[c] = (btn[c] || 0) + s; });
     const lead = ranked[0] && ranked[0][0];
     const header = document.querySelector('header, [class*=header i], #header');
     const home = [...document.querySelectorAll('a[href]')].filter((a) => { try { const u = new URL(a.href); return u.origin === location.origin && /^\/([a-z]{2}(-[a-z]{2})?\/?)?$/i.test(u.pathname); } catch (e) { return false; } });
     const pool = [
       ...(header ? header.querySelectorAll('[class*=logo i] img, img[class*=logo i], [class*=logo i] svg, svg[class*=logo i], [id*=logo i] img, [id*=logo i] svg') : []),
       ...home.flatMap((a) => [...a.querySelectorAll('img, svg')]),
       ...document.querySelectorAll('img[class*=logo i], img[alt*=logo i], img[src*=logo i], .custom-logo, [class*=logo i] img, [class*=logo i] svg'),
       ...(header ? header.querySelectorAll('img, svg') : []),
     ];
     const mark = pool.find((el) => shown(el) && el.getBoundingClientRect().top < vh);
     let logo = '', logo_svg = '';
     if (mark && mark.tagName.toLowerCase() === 'img') logo = mark.currentSrc || mark.src || mark.dataset.src || (mark.getAttribute('srcset') || '').trim().split(/[\s,]/)[0];
     else if (mark && !mark.querySelector('use') && mark.outerHTML.length < 15000) logo_svg = mark.outerHTML;
     if (!logo && !logo_svg) { const el = [...document.querySelectorAll('[class*=logo i], [id*=logo i]')].find(shown); const u = el && cs(el).backgroundImage.match(/url\(["']?([^"')]+)/); if (u) logo = new URL(u[1], location.href).href; }
     const heading = document.querySelector('h1, h2');
     const gen = (document.querySelector('meta[name=generator]') || {}).content || '';
     const wpTheme = ((document.querySelector('link[href*="/wp-content/themes/"]') || {}).href || '').match(/themes\/([^/]+)/);
     const shop = window.Shopify && window.Shopify.theme;
     const ann = document.querySelector('[class*=announcement]');
     return {
       lang: document.documentElement.lang || '',
       title: document.title,
       description: (document.querySelector('meta[name=description]') || {}).content || '',
       platform: window.Shopify ? 'shopify' : (/woocommerce/i.test(document.body.className) ? 'woocommerce' : (wpTheme || /wordpress/i.test(gen) ? 'wordpress' : '')),
       theme: shop ? ([shop.schema_name, shop.schema_version].filter(Boolean).join(' ') || shop.name || '') : (wpTheme ? wpTheme[1] : ''),
       colors: { paper: cs(document.body).backgroundColor, ink: cs(document.body).color },
       measured: { areas: top(areas, 8), buttons: top(btn, 6), text: top(text, 4), cta: lead ? { bg: cs(lead).backgroundColor, text: cs(lead).color, label: txt(lead).slice(0, 40) } : null },
       fonts: { heading: heading ? cs(heading).fontFamily : '', body: cs(document.body).fontFamily },
       logo, logo_svg,
       menu: [...new Set([...document.querySelectorAll('nav a, header a')].map(txt).filter((t) => t.length > 1 && t.length <= 40))].slice(0, 40),
       headings: [...document.querySelectorAll('h1, h2, h3')].filter(shown).map(txt).filter(Boolean).slice(0, 12),
       buttons: ranked.map(([b]) => txt(b)).filter((t) => t && t.length <= 40).slice(0, 10),
       announcement: ann ? txt(ann).slice(0, 200) : '',
       paragraphs: [...document.querySelectorAll('main p, p')].filter(shown).map(txt).filter((t) => t.split(' ').length >= 8).slice(0, 6),
     };
   }
   ~~~
   c. Look at the screenshot and assign the roles: primary = the colour of the main call-to-action buttons (add to cart, shop now); accent = the second colour the shop visibly uses (sale badges, secondary buttons, highlights); ink = the body text; paper = the main background. Take every value from the colours the function measured (`measured.cta`, `measured.buttons`, `measured.areas`, `measured.text`), exactly as returned; never estimate a colour from the image. Leave out a role you're unsure about.
   d. Call intuera_extract_brand with the project, probe = the function's result, and probe.roles = {primary, accent, ink, paper}. The server checks each role against the measured colours and saves the brand kit.
   If the Intuera browser isn't available, call intuera_extract_brand with the project (and the URL if I gave one; refresh=true if I said refresh) so the server reads the theme's styles, and say in one line that the browser reading picks the colours the shop really uses (it needs Node.js and Google Chrome). If the server answers imb_fetch_blocked, offer in one sentence to enter the brand together, and mention that the shop owner can let the user agent "IntueraBrand" through their bot protection. Never make up values.
3. Show the brand as a table (Item | Value | Source): primary, accent, text, background, heading font, body font, logo, platform, theme, industry, catalogue.
   - Source is "live shop" or "saved", only when true.
   - Primary is the saved one: designs use it. Add one row "Main button" with `cta` (colour and label) so I can see where the primary comes from. If `candidates` hold other strong, non-neutral colours the page uses, add one row "Other candidates" with up to 3 of them, and offer to make one of them the primary.
   - Logo: the URL, or "inline SVG (saved)" when the response has `logo_svg`. If there is neither, write "Add your logo URL" in the Value cell.
   - For any other value that wasn't returned, leave the cell empty. Never guess and never write N/A.
4. If the tone is empty, or I said "refresh": use the response's `voice` (or `brand_voice`): the shop's own words (headings, buttons, announcement, description) and signals (language, formal/informal "you", exclamations). Name the tone in 3 words, in English, and save it with intuera_set_brand. In notes, save the shop's language, the form of address and any inconsistency (e.g. buttons mixing formal and informal). If there is too little text to judge, still save it, mark it "low confidence" in notes and say so in one sentence. Add a row Tone | <3 words> | live shop. Never ask me for the tone.
   If the kit has no industry or catalogue (or I said "refresh"), write them from the response's `menu` and what the shop sells: industry in 1–2 lowercase English words (e.g. fashion, motorsport), catalogue in English, comma-separated (e.g. "motorcycle clothing, helmets, quads, spare parts"). Save both with intuera_set_brand and add the rows Industry and Catalogue | … | live shop. Rankings, benchmarks and the audit use them; never judge from the shop's name alone.
5. Say it's saved and used by every design and copy from now on, and ask once whether anything is off. Save corrections with intuera_set_brand and confirm what changed.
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
