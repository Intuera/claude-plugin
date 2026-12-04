---
description: "Progress report — what changed since last time and what to do next"
argument-hint: "[project]"
allowed-tools: mcp__plugin_intuera_intuera__intuera_report, mcp__plugin_intuera_playwright__browser_navigate, mcp__plugin_intuera_playwright__browser_evaluate, mcp__plugin_intuera_playwright__browser_pdf_save, Write, SendUserFile
---
Report for "$ARGUMENTS" (this session's project if empty).

1. Call intuera_report for the project. Don't pass an industry: the tool uses the brand kit's. It reports on this one project only.
2. Show, copying numbers exactly as returned (never recalculate, round or estimate):
   - Progress table: Metric | Now | Since <date of `change_since_last.since`>. Rows: Score (`score_pct`% and `grade` if present: the same number the checklist tracker shows), Done (`done` of `applicable`), In progress, Postponed (`deferred`), Open high-severity (`open_high`). The last column comes from `change_since_last.change`: "+3" / "−1" / "0", and "pp" for the score (e.g. "+8.5 pp"); leave a cell empty where the change is null. Don't say whether a change is good or bad.
   - Under it, one line only if `not_applicable` > 0: "<n> items marked not applicable are left out of the score."
   - "Top 3 open fixes": # | Fix | Severity | Effort | Surface, from `top_open_fixes` in the order returned (postponed and not applicable items are never in it).
   - If `ab_tests` isn't empty, an A/B tests table, max 5 tests, in the order returned (newest first): Test | Status | Goal | Result | Shipped. Result is `result_text` and Shipped is `shipped_text`, copied exactly. Never add words like "win", never draw a conclusion from a running test and never claim a cause the tool doesn't. If there are more tests, add one line "<n> more tests".
   - If `benchmark_gaps` isn't empty, a table (max 3 rows): Metric | You | Peer median.
   - One line with the next step, as a concrete command from the Intuera menu in the form `/intuera:<command> <specific target>`, derived from the Top 3. Never a generic sentence.
3. If `is_baseline` is true, say this is the baseline that future reports compare against, and leave out the comparison column. If `comparison_note` is set, give it in one line and leave out the column.
4. Keep it to one screen, then ask in one line: "Want this report as a PDF?"
5. On yes: build one self-contained HTML page with the same content and numbers (title "Intuera report — <shop> — <date>", the tables, the next step, a small "research.intuera.eu" footer; inline CSS only, A4-friendly, the brand kit's primary colour for headings if known; use text colours and borders rather than background fills, which don't print). Open about:blank in the Intuera browser (browser_navigate), call browser_evaluate with a function that writes the page (`() => { document.open(); document.write(<the HTML as one JavaScript string>); document.close(); }`), then save it with browser_pdf_save as `intuera-report-<shop>-<date>.pdf`. Hand the PDF over, at the path browser_pdf_save returns, as a download card with the SendUserFile tool (display "attach"); without that tool, give its full path as a link. Without the browser, write the HTML file with Write instead and say in one line: open it and choose Print → Save as PDF.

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
