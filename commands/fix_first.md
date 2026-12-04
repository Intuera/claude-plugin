---
description: "What to fix first — priorities ranked by impact, with evidence"
argument-hint: "[project]"
allowed-tools: mcp__plugin_intuera_intuera__intuera_get_prioritized_fixes
---
Show what to fix first for "$ARGUMENTS" (this session's project if empty).

1. Call intuera_get_prioritized_fixes for the project with limit=5. Don't pass an industry: the tool uses the one saved in the brand kit. It already leaves out items I've marked done, not applicable or deferred, and returns them ranked (severity, then measured uplift for the industry, then easiest first). Never change any status and never re-rank.
2. Show them in the order returned, as a table: # | Fix | Why it matters | Severity | Effort | Source.
   - # is the returned `rank`. Fix is the item title, linked to its `research_url`.
   - Severity and Effort exactly as returned. Never estimate or adjust them. If a status is "in_progress", add "(in progress)" after the title.
   - "Why it matters" is one short sentence taken from that fix's `evidence` excerpts. If it has no evidence, base it on the title and surface, with an empty Source.
   - Source: number the `evidence` studies [R1], [R2], … across the whole reply (one study, one number, by post_id) and cite the ones each sentence came from.
3. Add a Sources table ([R#] | Title | Link) only if at least one [R#] is used.
4. If `fixes` is empty, say in one sentence that there are no open priorities for this project and suggest `/intuera:audit`.
5. End with one line: "`/intuera:design <the top fix, specific>` to design it" and, only if `next_offset` isn't null, "or say 'next' for the next 5 (<open_matching> open in total)."
   When I say "next": call the tool again with limit=5 and offset=<next_offset>. Never show the same items again. When `next_offset` is null, say that was the last of them.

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
