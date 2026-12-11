# Usability test task sheet (for the group to run)

Purpose: check whether a newcomer can answer the site's five core questions
without help. Run with 3–5 participants; think-aloud; do not lead them.

## Setup
- Give the participant the site opened at `index.html` (no briefing beyond
  "This is a tool to explore where to rent in Singapore").
- Set the browser to a laptop-size window (~1366×768). Ask them to speak their
  expectations before clicking.
- Record: task success (done / partial / fail), time, clicks, confusion points,
  and any wrong answer they give aloud. Do not correct them mid-task.

## Tasks

**T1 — Find what you can afford. (Question 1)**
"Using the default settings, tell me how many towns have a published median rent
within your budget."
- Success: reads the count in the ranking (11 of 25 at S$3,300 / 4-room / Q4).
- Watch: do they notice the quarter and flat-type controls? Do they confuse
  "towns within budget" with "leases within budget"?

**T2 — Understand what the median hides. (Questions 1–2)**
"Compare Sengkang and Tampines. Which one has more real leases at or below
S$3,300, and what percentage is that?"
- Success: finds Budget coverage (Sengkang 202/270 = 74.8%; Tampines 109/235 =
  46.4%) via map tooltip, ranking or profile.
- Watch: do they look only at the median? Can they explain coverage in their own
  words? Do they see numerator and denominator?

**T3 — Read the distribution. (Question 2)**
"In the Rental distribution chart, roughly where are most Sengkang 4-room leases,
and what do the green and orange parts mean?"
- Success: identifies the peak around S$3,000–3,250; says green = ≤ budget,
  orange = above; notes the dashed median and solid budget lines.
- Watch: do they misread the orange as "unavailable"? Do they understand the
  first/last open bins?

**T4 — What-if. (Question 3 / budget trade-off)**
"How many more Tampines leases would fit if you raised the budget by S$100?"
- Success: uses +100 and reports 22 more leases, 46.4% → 55.7% (+9.3 pts).
- Watch: do they use the What-if panel or manually subtract? Do they notice the
  values are for the selected area/quarter/flat type?

**T5 — Convenience. (Question 4)**
"Find a hawker centre within 800 m of an MRT station in your shortlisted area."
- Success: turns on MRT + hawker layers, clicks a station, reads a named centre
  and its distance from the tooltip or profile.
- Watch: do they find the layer toggles? Do they understand the radius is
  straight-line, not walking distance?

**T6 — Build a shortlist and reset. (Question 5)**
"Put Sengkang and Tampines side by side, then switch the ranking to Budget
coverage, then return to the default view."
- Success: adds a comparison (up to 4), sorts by coverage, uses Reset / Reset view.
- Watch: selection persistence across quarter/budget changes; do they find the
  exit from comparison mode?

**T7 — Comprehension / honesty probe**
"In one sentence, what does '74.8% budget coverage' NOT tell you?"
- Desired: it does not mean 74.8% of flats currently on the market are available
  at that price; it is historical approvals.
- Watch: any participant who treats coverage as current availability indicates
  the caveat needs to be more prominent.

## Post-task questions
1. Which view was most useful, and which was confusing?
2. Did you trust the numbers? What made them trustworthy or not?
3. Was the Guided Story helpful, or would you start in Explore Freely?
4. Could you explain a median vs. a distribution after using the site?
5. Anything you expected to find that was missing?

## Scoring sheet (copy per participant)
| Task | Success (Y/P/N) | Time | Key quote | Issue | Severity (1–3) |
|---|---|---|---|---|---|
| T1 | | | | | |
| T2 | | | | | |
| T3 | | | | | |
| T4 | | | | | |
| T5 | | | | | |
| T6 | | | | | |
| T7 | | | | | |

Severity: 1 = cosmetic, 2 = slows user, 3 = blocks correct answer.
Prioritise fixing any Severity-3 issue before Week 14.
