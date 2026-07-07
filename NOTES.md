# Notes

## One fix explained

The double-booking bug was in `dates_overlap()` in `app.py`. It only checked whether the
*new* booking's start date fell inside the *existing* booking's range
(`start_b <= start_a <= end_b`). Any overlap where the new booking started *before* the
existing one but still overlapped it — or fully contained it — was invisible to that check
and got approved. I replaced it with the standard interval-overlap test:
`start_a <= end_b and start_b <= end_a`, which correctly covers every way two date ranges
can intersect.

## Failure the original code allowed

With the existing Canon DSLR booking for **Jan 10–15**, the original code wrongly allowed a
second booking for **Jan 5–12** (it overlaps on Jan 10–12). The fixed code now returns a 409
conflict for that request.

## AI use

I used Claude Code (an AI coding assistant) to read through the unfamiliar codebase, locate
the root cause of each bug, and apply the fixes. For each one I checked correctness by:

- Reproducing the bug first against the running server with `curl` (e.g. confirming the
  Jan 5–12 overlap was accepted, and that a same-day rental priced at PHP 0.00) before
  changing any code.
- Re-running the same requests after the fix, plus extra edge cases (fully-contained ranges,
  adjacent non-overlapping ranges, multi-day inclusive pricing) to make sure the fix was
  correct and didn't introduce regressions.
- For the frontend end-date bug, there was no browser automation tool available in this
  environment, so I loaded the real `index.html` in a headless DOM (jsdom) and simulated the
  actual user interaction (changing only the end date) to confirm the total updates — and
  verified the same test fails against the original code, so the test is actually meaningful.
- Cleaning up any test bookings I created against `bookings.json` afterward so the repo is
  left in its original data state.
