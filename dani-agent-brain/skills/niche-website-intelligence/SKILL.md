---
name: niche-website-intelligence
description: Use when researching a business niche's leading websites, benchmarking 10 of them against fixed design/conversion criteria, and producing an original website strategy plus a platform-specific website build prompt. Triggers on "analyze competitor websites", "website strategy for my niche", "build prompt for a [niche] website", "audit these 10 sites".
---

# Niche Website Intelligence

Research the leading websites in a business niche, benchmark ten of them against fixed
criteria, find the patterns and the gaps, and turn that into an original strategy plus a
platform-specific build prompt. Never a copy of one competitor; never invented numbers.

## Inputs to collect first (ask if not given)

- Company/business name, the niche, target audience, primary goal (leads, sales, bookings, signups, etc.)
- Target platform for the eventual build prompt (Webflow, WordPress, Next.js, Framer, Shopify, etc.)

## Tools this skill uses

- `web_search` / `web_fetch` (built-in) — finding candidates, reading page copy and structure
- `browser` (built-in) — visual/interactive inspection where a plain fetch isn't enough
- `mcp__chrome-devtools__*` (MCP, configured separately) — the ONLY source for performance
  traces, console errors, and network data. Use this for criterion 8 (Performance) and to
  back up criterion 7 (Mobile UX) and 9 (SEO structure) with real measurements, not guesses.
  Relevant tools: `navigate_page`, `take_snapshot`, `performance_start_trace` /
  `performance_stop_trace`, `list_console_messages`, `list_network_requests`,
  `resize_page` (for a mobile viewport pass).

## Workflow

1. **Search 15–20 candidate websites** in the niche using `web_search` + `web_fetch`. Cast
   a wide net — direct competitors, adjacent-niche standouts, a couple of aspirational
   out-of-niche examples if they're relevant to the goal.
2. **Select a balanced top 10.** State the selection reasoning out loud (mix of leaders,
   challengers, and at least one outlier) — don't just take the first 10 search results.
3. **Analyze each of the 10** against these fixed criteria:
   1. Visual identity
   2. Hero section
   3. Navigation
   4. Content clarity
   5. Conversion flow
   6. Trust signals
   7. Mobile UX — use `resize_page` (chrome-devtools) to a mobile viewport and inspect
   8. Performance — use `performance_start_trace` / `performance_stop_trace` (chrome-devtools); report only what the trace actually returns
   9. SEO structure — page title/heading structure/meta from `take_snapshot`, plus any console/network errors from `list_console_messages` / `list_network_requests` that would hurt SEO
   10. Differentiation
4. **Identify common patterns** across the 10 and **market gaps** — things nobody in the
   set is doing well, or at all.
5. **Produce an original design strategy** synthesized from the patterns and gaps — not a
   copy of any single competitor's layout, copy, or visual identity.
6. **Generate a platform-specific build prompt** for the target platform from step 0,
   detailed enough to hand to a page builder or another coding agent.

## Hard rules

- **Never invent rankings, traffic, performance, or conversion numbers.** Performance
  numbers come only from `chrome-devtools` traces. Traffic/conversion data is not
  measurable from public browsing — say so explicitly instead of guessing.
- **Never copy** one competitor's design, layout, or copyrighted content verbatim into the
  strategy or build prompt.
- **Label every assumption and every inaccessible/blocked page** explicitly in the output
  (bot-blocked, paywalled, JS that wouldn't render, etc.) rather than silently skipping it.

## Verifying this skill actually fired

Check the gateway log (`openclaw logs --follow`) for a `mcp__chrome-devtools__*` tool
call during the run — that's the unambiguous signal this skill used the MCP server and
not just the built-in web tools.
