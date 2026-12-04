---
description: "Headlines, CTAs and microcopy — research-backed, A/B-ready"
argument-hint: "[element, e.g. \"product page CTA\"]"
allowed-tools: mcp__plugin_intuera_intuera__intuera_copy, mcp__plugin_intuera_intuera__intuera_set_brand, mcp__plugin_intuera_playwright__browser_navigate, mcp__plugin_intuera_playwright__browser_snapshot, WebFetch
---
Write copy for "$ARGUMENTS".

1. If no element was given, ask me once which one (e.g. product page CTA, homepage headline, cart microcopy) and stop. Max 3 elements per run; if I name more, do the first 3 and say so.
2. For each element, call intuera_copy with what=<the element>, surface=<the page it's on>, goal=<the metric it should move, if clear> and the project. There are no length or element-type parameters: the lengths below are yours to apply. Each call numbers its studies from R1, so renumber across elements: one study (same post_id) keeps one [R#] for the whole reply.
3. Tone, once per run: if a call returns `brand_voice` (no tone saved yet), name the tone in 3 words, in English, from the shop's own words and save it with intuera_set_brand. In notes, save the shop's language, the form of address and any inconsistency (e.g. buttons mixing formal and informal). If there is too little text to judge, still save it, mark it "low confidence" in notes and say so. Say in one line: "Tone read from your shop: <3 words> — saved." If there is neither a tone nor `brand_voice`, write in a clear, neutral tone and say so in one line. Never ask me for the tone.
4. Current text: if I pasted it, use it. Otherwise open the page the element is on, starting from `shop_url` (for a product page, the first product linked from the homepage), in the browser (browser_navigate, then browser_snapshot), or with WebFetch if the browser isn't available, and copy the element's text exactly. If it isn't on the page, leave out the Current row and offer once: paste the current text and it becomes the test's control. Never invent it.
5. `research` is a list of studies, each with a title, a link and up to 2 excerpts. It doesn't hand you ready-made patterns: take each approach from an excerpt and cite the study that excerpt came from. Show 3 variants per element, as a table: Variant | Copy | Chars | Hypothesis (the approach and why it should work) | Source, with Current as the first row (Source empty). The 3 variants use 3 different approaches, never rewordings of one idea. If fewer than 3 studies are relevant, fill the rest with your own approach, leave Source empty and start the Hypothesis with "Own judgement:". Never attach a [R#] to a variant whose approach didn't come from that study.
6. Only the Copy column is in the shop's language and form of address (e.g. formal "Vi"), unless I say otherwise. If the shop's language is unknown, write in mine and say so. Everything else is in my language.
7. Use only facts I gave you, Intuera returned or you read on the shop. Never invent prices, discounts, shipping thresholds, guarantees, review counts, stock levels or deadlines, and never write fake urgency or scarcity. Where a fact is needed and unknown, write a placeholder such as [X €].
8. Recommend which variant to test first, in one sentence, with the metric to watch (e.g. add-to-cart rate). Then offer in one line: "Want to test it on live traffic? Run /intuera:test."

Copy requirements:
- Mobile first: headline up to about 60 characters, button/CTA up to about 25, microcopy up to about 90. Chars is the character count of the Copy cell, spaces included. If a variant goes over, shorten it, or say why it can't be shorter.
- Buttons and links say what happens next (never "click here").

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
