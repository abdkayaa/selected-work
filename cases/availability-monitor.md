# Retail availability monitor

**Problem.** A retail page changed price and availability during drops. Manual refresh was too slow, and the rendered page was a noisy source of truth.

**Constraints.** The useful data sat behind a signed-in session and client-side checks; there was no documented API.

**What I built.**

- Drove a real browser session with Playwright.
- Used HAR analysis to find the JSON endpoint behind the rendered product page.
- Read price and availability from that endpoint instead of the page.
- Compared the watched values and alerted only on a real change.

**Result.** Field-level change detection instead of page diffing; layout and copy changes stopped producing false alerts.

**Stack.** Python, Playwright, HAR.

**Withheld.** Target, endpoints, selectors and fingerprints.
