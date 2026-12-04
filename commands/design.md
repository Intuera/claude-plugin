---
description: "Design a section or page — research-grounded, on a canvas you can iterate"
argument-hint: "[what to design, e.g. \"hero for homepage\"]"
allowed-tools: mcp__plugin_intuera_intuera__intuera_design, mcp__plugin_intuera_intuera__intuera_extract_brand, mcp__plugin_intuera_intuera__intuera_set_brand, mcp__plugin_intuera_intuera__intuera_set_note, Artifact, Write
---
Design "$ARGUMENTS" for this session's project.

1. If it's unclear WHAT to design (which section, which page), ask that one question. Ask nothing else up front — infer goal, audience and industry from the shop and earlier findings.
2. Call intuera_design with phase="design", what, surface (the page from my request, e.g. "homepage") and the project. If the response has `surface_note`, my wording matched no surface: pick the closest one from `surfaces` and call again with its slug, once. If none fits, continue without a surface; never invent one.
3. Brand: the response has the shop's `brand` (the saved kit, or read from the live shop by the server and saved, see `brand_source`). Use those exact colours, fonts and logo; never a neutral palette. If `brand_source` is "extracted_saved", say in one line: "Brand read from your theme's styles and saved — /intuera:brand reads the colours your shop really uses." If it's "none": if I gave you the shop URL, call intuera_extract_brand with it and call intuera_design again; if not, ask me once for the URL or suggest /intuera:brand, and stop. If extraction returns no brand, say in one line that /intuera:brand reads it through the browser, and stop. Never read the brand yourself (no WebFetch, no guessing from screenshots) and never design with made-up brand values.
4. Tone: if the response has `brand_voice` (no tone saved yet), name the tone in 3 words, in English, from the shop's own words and save it with intuera_set_brand. In notes, save the shop's language, the form of address and any inconsistency; mark it "low confidence" if there is too little text. Write the design's copy in that tone and the shop's language, and say so in one line.
5. Canvas: use the Artifact tool. Call it with action "quickstart" and intent "design"; it returns the Design type's `type_url`. Create the canvas by publishing with that `type_url` and a short title (e.g. "<shop> — homepage hero"), then fill it the way that publish result says. The brand kit is the source of colours, fonts and logo: if quickstart offers design systems, use none of them unless one is this shop's own. Iterate by publishing to the same `url`. If there is no Artifact tool or no Design type, write a single self-contained HTML file with Write (e.g. `intuera-design/<name>.html`), give me its path and say in one line that no design canvas is available here. Never paste code into chat as the design.
6. Content: `research` is a list of studies (title, link, up to 2 excerpts), not ready-made layouts. Base the layout on those excerpts, the `surface_checklist` items (prefer patterns that satisfy them) and `benchmarks` if present.
   - If brand colours fail contrast for text or buttons, keep them, say so in one sentence and show an accessible variant next to it.
   - Use only text, prices and images from the shop, the brand kit or what I gave you. Never invent prices, discounts, reviews, ratings, badges or guarantees. Where something is missing, use a clearly marked placeholder.
   - Copy in the shop's language; everything else in mine.
7. Under the canvas: its link, then the key decisions as a table (Decision | Why | Source), max 5 rows. A decision taken from a study's excerpt gets that study's [R#]. A decision based on a checklist item says so in Why, with an empty Source. A decision you added yourself has an empty Source and "Own judgement:" at the start of Why. Never attach a [R#] to a decision it didn't come from.
8. Ask what to change. Iterate on that same canvas — update it in place, never create a second one. If I ask for alternatives, put them on the same canvas.
9. Do NOT write Liquid, PHP or JSX. intuera_design doesn't store designs, so when I approve, save the design note (intuera_set_note with kind="design"): what was designed (page and section), the canvas link (or the HTML file path), and the key decisions with their [R#], so `/intuera:build` can pick it up in a later session. Confirm in one sentence which design is approved, then tell me to run `/intuera:build <platform>` (the platform from the brand kit, if known).

Device: design mobile-first and always deliver both versions side by side on the same canvas: mobile (390 px wide) and desktop (1280 px wide). WCAG AA: sufficient contrast, tap targets at least 44 px, visible focus. Never ask which one.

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
