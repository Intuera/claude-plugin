# Intuera for Claude Code

Intuera turns Claude into a conversion-rate specialist for your online shop. It audits
the shop against Intuera's library of e-commerce UX research, ranks what to fix first,
designs and builds the fixes, checks accessibility, tracks competitors, plans A/B tests
and reports progress — every recommendation cites the research it comes from.

The plugin adds the `/intuera:*` commands and connects Claude Code to the Intuera MCP
server at `https://research.intuera.eu`. You need an Intuera account; every plan works, the free plan
included, and the research you can use follows your plan.

## Install

```bash
claude plugin marketplace add intuera/claude-plugin
```

```bash
claude plugin install intuera@intuera
```

Then start Claude Code, type `/mcp`, pick **intuera** and choose **Authenticate**. Your
browser opens https://research.intuera.eu; sign in and click **Allow**. There is no key to copy.

Start with `/intuera:init` followed by your shop's address. Type `/intuera` to see
every command.

Using the Claude app, ChatGPT, Cursor or VS Code instead? Connect them on
[research.intuera.eu/mcp](https://research.intuera.eu/mcp/).

## Commands

| Command | What it does |
|---|---|
| `/intuera:init [shop URL or project name]` | Start here — set up this session for one shop and see what Intuera can do |
| `/intuera:audit [shop URL or project]` | Audit the whole shop — what already works, what needs fixing, then every fix in batches |
| `/intuera:fix_first [project]` | What to fix first — priorities ranked by impact, with evidence |
| `/intuera:design [what to design, e.g. "hero for homepage"]` | Design a section or page — research-grounded, on a canvas you can iterate |
| `/intuera:build [shopify / woocommerce / react]` | Turn the approved design into platform code, as a downloadable zip |
| `/intuera:review [page URL, or "checkout"]` | Critique an existing page against the research |
| `/intuera:copy [element, e.g. "product page CTA"]` | Headlines, CTAs and microcopy — research-backed, A/B-ready |
| `/intuera:accessibility [page URL, or "checkout"]` | WCAG 2.1 AA accessibility check of a page |
| `/intuera:competitors [competitor URLs, "refresh", or empty for the comparison]` | Track competitors — what they changed, and what they do that your shop doesn't |
| `/intuera:brand [optional: shop URL, or "refresh"]` | Read the shop's brand off the live site (colours, fonts, logo, theme, tone of voice) and save it |
| `/intuera:test [optional: what to test]` | A/B test the approved design in the Intuera A/B app — the measured result comes back to your checklist |
| `/intuera:analytics [optional: funnel / checkout / devices / landing pages / a question]` | Analyse the shop's PostHog data — funnel, drop-offs, devices, landing pages — and turn the biggest leak into a next step |
| `/intuera:app [portal URL, or "mobile"]` | Scan a customer app — the web portal behind your sign-in and the mobile app from screenshots — for UX, accessibility and competitors |
| `/intuera:report [project]` | Progress report — what changed since last time and what to do next |
| `/intuera:handoff` | Save where we left off, so the next session continues cleanly |

## What runs where

| Part | Where it runs | What it does |
|---|---|---|
| `intuera` | Intuera's server (https://research.intuera.eu) | Research, your projects and checklist, brand kit, competitors, A/B tests, reports. Signs in with OAuth |
| `playwright` | Your computer, headless | Page checks: accessibility (axe-core), screenshots at mobile and desktop width, the checkout walk, saving reports as PDF. Isolated: no saved profile and none of your browser's cookies |
| `appbrowser` | Your computer, in a visible window | `/intuera:app` only: you sign in to your own app yourself; Claude never types credentials, and nothing of the session is saved |

The two browsers need Node.js and Google Chrome. Without them, the commands read pages
as text instead.

Intuera receives only what the commands send to its tools — never your conversation
with Claude. See the [Privacy Policy](https://research.intuera.eu/privacy-policy/) and
[Terms of Service](https://research.intuera.eu/terms/).

## Support

[research.intuera.eu/contact](https://research.intuera.eu/contact/)

## License

Proprietary. You may use this plugin with an Intuera account; see [LICENSE](LICENSE).
