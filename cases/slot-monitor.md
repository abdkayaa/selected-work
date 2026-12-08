# Appointment slot monitor

**Problem.** Appointment slots were released in batches and disappeared within minutes. Refreshing by hand was the only option and did not scale past one screen.

**Constraints.** The flow required a logged-in session and a one-time code. The calendar had to be navigated before a slot could be selected; credentials could not be stored.

**What I built.**

- Used HAR analysis to split the flow into login, slot scan, one-time code, calendar navigation and selection.
- Kept the session in memory and the one-time code with the operator.
- Polled the slot endpoint and navigated the calendar from the response.
- Selected from the returned slot list.

**Result.** The flow ran end to end with the operator supplying the one-time code.

**Stack.** Python, HAR.

**Withheld.** Target, endpoints, selectors and timing.
