# Test report

Environment: Windows, Node 22 (syntax checks + Chrome DevTools Protocol),
Google Chrome headless. Tests run on the unpacked `final/` folder (file://),
and repeated on the folder extracted from the delivered ZIP — both 26/26 pass.

## A. Acceptance criteria — 2025 Q4, 4-room, S$3,300 (ALL PASS)

| Check | Expected | Observed |
|---|---|---|
| Sengkang median | S$3,200 | S$3,200 |
| Sengkang approved leases | 270 | 270 |
| Sengkang within budget | 202 | 202 |
| Sengkang coverage | 74.8% | 74.8% |
| Tampines median | S$3,400 | S$3,400 |
| Tampines approved leases | 235 | 235 |
| Tampines within budget | 109 | 109 |
| Tampines coverage | 46.4% | 46.4% |
| At S$3,400 — Sengkang within / coverage | 223 / 82.6% | 223 / 82.6% |
| At S$3,400 — Tampines within / coverage | 131 / 55.7% | 131 / 55.7% |
| Towns with published median | 25 | 25 |
| Towns with median ≤ S$3,300 | 11 | 11 |
| Lowest median tied | 3 towns at S$3,000 | Bukit Panjang, Sembawang, Woodlands |

Values are computed live in the browser from `leases.js`; none are hard-coded.

## B. Automated interaction tests (CDP) — 26 / 26 PASS

1. default state 3300 / 4-RM / Q4
2–5. acceptance values and medians above
6–7. S$3,400 scenario values
8–10. 25 towns / 11 under budget / 3-way tie
11. map mode switches to coverage + legend updates
12. coverage ranking renders percentages
13–16. story chapters 1/3/6 titles and synced narrative text
17. What-if +S$100 changes budget and readout
18. two-area Small Multiples render 2 histograms
19. university layer toggles with aria state
20. "only within budget" filter narrows the list
21. Q1 QoQ disabled and falls back to Rent
22. coverage colour scale is monotonic across 0/25/50/75/100
23. histogram/coverage use exact rent at the S$3,300 boundary
24. map zoom and reset
25. MRT focus toggles 800 m / 500 m radius
26. no Chinese text remains in the visible UI

## C2. Edge-case tests (CDP) — 6 / 6 PASS

- Budget S$5,500 beyond the histogram domain → edge marker shown, no crash.
- 1-RM (tiny sample, no Q4 Sengkang records) → "No lease records" shown cleanly.
- Share % mode → 2 histograms with percentage axis.
- All 4 quarters render without error.
- All 6 flat types render without error.
- Zero runtime errors across the whole edge-case run.

## C. Static and rendering checks — PASS

- `node --check app.js` and `node --check leases.js` — no syntax errors.
- Chrome `--dump-dom` on `file://…/index.html` — all sections present
  (story bar, what-if, map modes, ranking, distribution, trend, profile,
  notes, methodology); no runtime error captured.
- Headless screenshots inspected in dark and light themes: narrative panel,
  histogram axes/labels, Small Multiples, ranking bars, map layers and profile
  cards all render without overlap or clipping.
- Theme switch verified via computed body background:
  light = rgb(238,242,245), dark = rgb(15,22,32).

## D. Data integrity checks — PASS

- All 624 town × flat × quarter lease counts in the original `DATA.n` matched
  `HDB_rental_2025.csv` (0 mismatches), confirming the pre-existing counts were
  real.
- Official median table Q4 4-RM: 26 rows, 25 published, Bukit Timah "na";
  11 ≤ S$3,300; lowest S$3,000 tied by 3 towns.

## F. Final pre-submission QA round — 33/33 PASS (this round)

Automated via Chrome DevTools Protocol (`_dev/qa_test.js`). Groups:

- **A Story (7/7):** first visit opens Guided Story; six-step chapter nav;
  Previous disabled on ch1; last chapter hides Next and shows Start Exploring +
  Restart Story; Restart returns to ch1; Start Exploring exits cleanly.
- **B Dynamic text (2/2):** changing the budget while reading updates the
  chapter wording (no stale S$3,300 conclusion); quarter + flat changes also
  propagate into the chapter text (now labelled with flat type and quarter).
- **C What-if (5/5):** Original vs Simulated budgets shown separately; the
  Sengkang 3,300→3,400 example yields +21 leases / +7.8 pts; Reset restores the
  simulated value to the original without touching the main filter; +/− buttons
  edit only the simulated value; budget slider, number input and main slider
  all share S$2,000–S$6,000 range and S$50 step.
- **D Acceptance (3/3):** Sengkang 202/270 = 74.8%, Tampines 109/235 = 46.4%,
  at S$3,400 → 223 / 131; 25 published towns, 11 ≤ S$3,300, three tied at S$3,000.
- **E Histograms (3/3):** multi-area small multiples default to Share %, shared
  S$ bins and % axis; Leases mode uses one shared vertical scale (reported in
  the note); budgets inside a bin counted exactly, no crash.
- **F Coverage / missing data (3/3):** all 4 quarters and all 6 flat types render;
  an area with no published median is handled without runtime error.
- **G Map (3/3):** zoom in/out/reset; all three layers (MRT/hawker/university)
  toggle; clicking a station draws the radius ring.
- **H Themes & viewports (4/4):** light/dark backgrounds differ; no horizontal
  overflow at 1366×768 (laptop), 1920×1080 (projector) or 390×844 (mobile).
- **I Integrity (3/3):** zero runtime errors, zero failed resource loads,
  zero external network requests (Google Fonts removed — system font stack).

Data reconciliation: HDB_rental_2025.csv = 39,099 rows; exactly 14 rows are
TENGAH (excluded: no published median, not on the map); 39,085 rows bundled in
`leases.js`. README, `01-feature-comparison.md`, `02-data-method.md`, the
`leases.js` header and the in-page Data & Methodology panel all state this
consistently.

Deliverables also verified: the single-file build (`where-should-i-live-single-file.html`,
all CSS/JS/data inlined, ~378 KB) was copied alone into an empty folder and
opened via file:// — story, 6 chapters and the 74.8% / 46.4% acceptance figures
all correct, zero external requests. The ZIP was extracted into a fresh empty
folder and the same QA suite re-run: 33/33 pass.

## E. Not yet completed / known limitations

- No cross-browser matrix (only Chrome was available); Safari/Firefox not tested.
- No real multi-user notes test — notes are local-only by design; a backend is
  required for shared comments.
- Touch gestures were not exercised on a physical device; pinch-zoom uses
  Ctrl/⌘ + wheel on desktop, buttons work on touch.
- 500/800 m radius circles are straight-line approximations on a linear map
  projection; they are not walking isochrones.
- No automated visual regression suite was added (screenshots were inspected
  manually).
