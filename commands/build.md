---
description: "Turn the approved design into platform code, as a downloadable zip"
argument-hint: "[shopify | woocommerce | react]"
allowed-tools: mcp__plugin_intuera_intuera__intuera_design, mcp__plugin_intuera_intuera__intuera_get_note, Write, Artifact, Bash(zip:*), Bash(tar:*), SendUserFile
---
Build the design we approved for "$ARGUMENTS".

1. Build only the latest approved design. If it isn't in this session, read the design note (intuera_get_note with kind="design"): it holds the approved canvas link and decisions; open the canvas with the Artifact tool (action "read"). If no design was approved, stop and say: "Run /intuera:design first." If several are approved and it's unclear which, ask once.
2. If no platform was given, use the platform detected from the shop (the brand kit's `platform`; intuera_design falls back to it on its own). Ask once — Shopify, WooCommerce or React? — only if that's empty.
3. Call intuera_design with phase="code" and stack=<platform>. If it returns a `platform_guide`, follow it exactly: start from its template and apply its rules. Without a guide, build from the code instructions it returns and say in one line that it's built on the general rules (valid code, responsive, accessible).
4. Before writing the file, show the checks as a table: Check | Result (OK / Fixed: what you changed) — the guide's self_check items, or, without a guide, valid syntax, responsive layout, accessibility and no invented content. Write the files only when all pass.
5. Write the code into the folder `intuera-build/<name>/` in the current directory. Never paste the code into the chat.
   - Shopify: `sections/<name>.liquid`, with a `{% schema %}` block so it can be added in the theme editor
   - WooCommerce: both `patterns/intuera-<name>.php` (block pattern) and `intuera-<name>/intuera-<name>.php` (shortcode plugin, the fallback for classic themes and page builders); zip the plugin folder on its own as `intuera-<name>.zip` inside the build folder, so it uploads straight into Plugins → Add New → Upload Plugin
   - React: `<Name>.jsx`
   - Always `INSTALL.md`: the install steps from step 8, numbered, in my language.
   Filenames: lowercase, hyphens, no spaces (React: PascalCase).
6. Code requirements: WCAG AA (semantic HTML, alt text, visible focus, sufficient contrast). Use only text, prices and images from the approved design or the brand kit. Where something is missing, leave a clearly marked placeholder or a `TODO` comment. Never invent prices, reviews, claims or guarantees.
7. Keep the [R#] rationale as short code comments.
8. Zip the build folder into `intuera-build/<name>.zip` (from inside `intuera-build`: `zip -r <name>.zip <name>`; if zip isn't installed: `tar -a -cf <name>.zip <name>`). Hand it over as a download card with the SendUserFile tool (display "attach", caption "<name> — <platform>"). Without that tool, give the zip's full path as a link. Then show the install steps as a table (# | Step): for Shopify, the guide's `install` steps, including duplicating the live theme first; for WooCommerce, use a staging copy or a child theme, never edit the live theme directly.
9. Then offer in one line: "Want to A/B test it before every visitor sees it? Run /intuera:test."

Device: the code must deliver both approved layouts: mobile-first CSS, with the desktop layout from the platform's desktop breakpoint (Shopify: min-width 750px; WooCommerce: 768px).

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
