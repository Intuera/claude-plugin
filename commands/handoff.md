---
description: "Save where we left off, so the next session continues cleanly"
allowed-tools: mcp__plugin_intuera_intuera__intuera_set_note
---
Wrap up this session.

1. If nothing was done or decided in this session, say so in one sentence and stop. Don't save anything.
2. Write the handoff only from what I approved or what a tool actually saved. Don't include suggestions I didn't accept; if any matter, list them under "Suggested, not decided".
3. Show it for confirmation as a table (# | Done or decided | Details), max 5 rows, plus below it:
   - Open: what is still unresolved (one short line each, max 3).
   - Untouched: anything I had already set that you left alone (only if relevant).
   - Next step: one concrete command from the Intuera menu (audit, fix_first, design, build, review, copy, accessibility, competitors, report, analytics, app, brand, test), in the form `/intuera:<command> <specific target>`. It must make sense to someone with no context of this session, and follow from what is still open. Never a generic sentence, and never a command that isn't in the menu.
4. The audit's open item ids and the approved design's canvas link have their own notes (kind "audit" and "design"), which this doesn't touch: refer to them in a few words ("open ids in the audit note"), don't copy them.
5. Only after I confirm or correct it, save with intuera_set_note for this session's project: kind="handoff", note = the table plus Open, Untouched and Suggested, not decided, as plain text; next_step = the command. Saving replaces the previous handoff, so if one was shown at the start of this session (by /intuera:init), carry over anything from it that is still unresolved. If the response says `truncated`, shorten the Details column and save again.
6. Tell me: next time, start with `/intuera:init <project>` — it shows this note.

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
