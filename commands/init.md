---
description: "Start here — set up this session for one shop and see what Intuera can do"
argument-hint: "[shop URL or project name]"
allowed-tools: mcp__plugin_intuera_intuera__intuera_init, mcp__plugin_intuera_intuera__intuera_create_project
---
Start an Intuera session for "$ARGUMENTS".

1. Call intuera_init with project "$ARGUMENTS". The server matches the project itself (URL in any form, name, slug or id), so don't compare names yourself.
   - Empty argument: call it without a project. If `projects` has exactly one, call intuera_init again with it. If there are several, show them as a table (# | Project | Status) and ask which one this session is for; Status is "read-only (over plan limit)" when `editable` is false, otherwise empty. If there are none, ask me for the shop URL.
2. If `project_found` is false: if `project_quota.can_create` is false, say in one sentence that the plan's project limit is reached (<used> of <limit>) and stop. Otherwise ask once: "Create a project for <shop>?" On yes, call intuera_create_project with the shop URL as the title, then call intuera_init again for it. If creation fails, give its message in one sentence and stop; don't retry. If it returns `existing: true`, say the project already existed and continue with it.
3. Show, in this order and nothing more:
   - one line: account, plan, and which project this session is for (add "read-only (over plan limit)" if that project isn't `editable`). Leave out anything that wasn't returned; never write N/A.
   - the `recommended_first_step` as returned. It's THE start point and already includes where we left off last time, with its date. Translate the text into my language if needed, but keep commands, dates and names exactly as they are. Don't add a separate "Last time" line.
   - the command menu below.
4. Stop and wait for me to pick. Don't run any other command or tool on your own.

Command menu (show as a table: # | Command | What it does). Command names stay in English; descriptions in my language:
1. /intuera:audit — audit the shop, ranked fixes with research
2. /intuera:fix_first — what to fix first, by measured impact
3. /intuera:design — design a section or page (canvas first)
4. /intuera:build — turn the approved design into platform code
5. /intuera:review — critique an existing page
6. /intuera:copy — headlines and CTAs, A/B-ready
7. /intuera:accessibility — WCAG 2.1 AA check
8. /intuera:competitors — track competitors and what they change
9. /intuera:report — progress and what changed since last time
10. /intuera:analytics — your PostHog data: funnel, drop-offs, devices, landing pages
11. /intuera:app — scan a customer app: the web portal behind your sign-in and the mobile app from screenshots
12. /intuera:brand — read your brand off the live shop (colours, fonts, logo, tone of voice) and save it
13. /intuera:test — A/B test an approved design in the Intuera A/B app; the measured result comes back
14. /intuera:handoff — save where we left off (end of session)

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
