# Changelog

## v2.0.1 — 31 Dec 2026
- Fallback: graceful empty state when the live data cannot be read; the dashboard no longer stays on "loading…".
- No live data is invented; the page shows "No live check data is available right now" and tells you to reload to try again. The page does not retry by itself.
- Adds `agent.md`: SOP for this repo, WebMCP guardrails, and the rollback plan for this release.

## v2.0.0 — 11 Nov 2026
- Becomes a change log monitor: each check compares every page's visible text with the last check; no change, no news.
- A graph button on each row opens that page's graph of changes per check, with a text log view.
- Canonical address is https://bucklerfamily.estate/uptime/.

## v1.0.0 — 11 Nov 2026
- The uptime page becomes its own Cedwyn webapp at /uptime/ (repo unclehowell/cedwyn-uptime), with the shared header, footer and Day/Night theme.
- Checks move from every 5 minutes to twice a day (06:00 and 18:00 UTC), with a confirm re-check 5 minutes after a check that differs.
- Live data at /uptime/uptime.json, served by the change-monitor Worker; the old watch.bucklerfamily.estate/uptime addresses answer 301 here.

## v0.1.0 — 24 Oct 2026
- First uptime page on the change monitor (watch.bucklerfamily.estate/uptime), checked every 5 minutes.
