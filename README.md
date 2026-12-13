# Karakeep — Unbounded body buffering in browserless crawl (DoS)

**Advisory:** [GHSA-jwrw-6pf3-jh68](https://github.com/karakeep-app/karakeep/security/advisories/GHSA-jwrw-6pf3-jh68)
**Severity:** Medium 6.5 — CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:N/I:N/A:H
**CWE:** CWE-400 (Uncontrolled Resource Consumption)
**Tested on:** Karakeep v0.34.0 (commit 28ae675)
**Reported:** 24 November 2026 · **Published:** 6 December 2026, reporter credit @setiabudhi21

## Summary

`browserlessCrawlPage` fetched the full page body with `response.text()` and
no size cap. The only bound was a 5-second timeout, so a fast server could
stream a very large body inside that window and the worker buffered the whole
thing in memory. The probe crawl path already capped the body at 2 MB; the
browserless path passed no `size` at all.

## Impact

Once the browserless path is taken (browser crawling disabled, or no browser
instance available), any bookmarked URL can trigger it. An attacker only has
to host a fast server and get its URL bookmarked — the normal flow of the
application — to exhaust worker memory.

## Proof of concept (summary)

Tested against the real `crawlPage` with `browserCrawlingEnabled: false`, in
an isolated sandbox, against a local test server streaming a fast body with
no `Content-Length`:

- Control (0 MB body): OK, worker RSS peak baseline 305.4 MB.
- 200 MB body: full body returned (209,715,200 bytes) in 997 ms, well under
  the 5-second timeout; worker RSS peak 305.4 MB → 770.9 MB (+465 MB).

## Fix direction

Cap the browserless fetch the same way the probe path is capped (pass a
`size` limit), or stream the response with an enforced limit and reject the
body before it is fully buffered.

## Disclosure

Found during independent security research and reported privately to the
Karakeep maintainers through GitHub Security Advisories. Published with
reporter credit after the fix. Thanks to the Karakeep team for the quick
response.
