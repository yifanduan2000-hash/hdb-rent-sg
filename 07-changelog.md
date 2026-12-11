# Changelog — final pre-submission QA round

Date: 2026-12-05. Scope: interaction consistency, data accuracy, visual
integrity and showcase stability. Interface remains 100% English.

## 1. File integrity
- Removed the accidental `final/.workbuddy/` preview-cache folder.
- Removed the Google Fonts `<link>` dependency (one external request); switched
  `--font-body` / `--font-num` to a system font stack. The site now makes
  **zero external network requests**.
- Verified root and `final/` copies were byte-identical before cleanup, then
  synced again; `index.html` references only local `styles.css`, `places.js`,
  `leases.js`, `app.js` — all present.

## 2. Guided Story
- **First visit now opens the Guided Story by default** (`goChapter(0)` on load);
  Explore Freely is one click and exits cleanly.
- All six chapter texts are derived only from live state. Fixed the reported bug
  where changing the budget left the original S$3,300 conclusion in the text —
  `render()` now refreshes the active chapter wording on every state change.
  Hard-coded "under/over budget", "lower/pricier median" and "2025 Q4" claims
  were replaced by dynamic comparisons; chapter 2 now names the current flat
  type and quarter.
- Added a clickable **six-step chapter navigation** (dots), automatic **card
  highlight + scroll** on Next/Previous (the chart each chapter discusses),
  and on the last chapter **Start Exploring** and **↺ Restart Story** buttons
  (Next is hidden).

## 3. What-if budget simulation
- Clear **Original budget → Simulated budget** pairing. The simulation edits
  only `state.sim`; it never changes the main budget filter.
- Readout shows before/after lease counts and coverage (e.g. 202/270 74.8% →
  223/270 82.6%) plus the change in leases and **percentage points**.
- Reset restores the simulated value to the original. Added a simulated-budget
  range slider and unified **all three** budget controls to S$2,000–S$6,000 in
  S$50 steps.

## 4. Charts
- Histograms default to **Share %** for fair comparison of areas with unequal
  sample sizes; each chart labels its own n and flags small samples (<30).
- In Leases mode all small multiples now use **one shared vertical scale**, and
  all charts share the same S$ bins and budget/median lines. The note under the
  chart states the scale explicitly.

## 5. Data reconciliation
- Confirmed HDB_rental_2025.csv has 39,099 rows; exactly 14 are TENGAH. TENGAH
  has no published median and no map area, so those 14 are excluded → 39,085
  analysed leases in `leases.js`. Unified this wording across README,
  `01-feature-comparison.md`, `02-data-method.md`, the `leases.js` header, the
  generator script and the in-page Data & Methodology panel.

## 6. Testing
- `_dev/qa_test.js`: 33/33 checks pass (story 7, dynamic text 2, what-if 5,
  acceptance 3, histograms 3, coverage/missing 3, map 3, themes/viewports 4,
  integrity 3). Zero console errors, zero failed resources, zero external calls.
- Light and dark screenshots inspected at full page; no overlap or clipping.
- No horizontal overflow at 1366×768, 1920×1080 or 390×844 after adding
  `min-width:0` to grid children and allowing `.seg`/`.mini` to wrap on narrow
  screens.

## 7. Deliverables
- ZIP: `Where Should I Live - Final.zip` (site + README + docs/).
  Extracted into a fresh empty folder; QA re-run 33/33 pass.
- Offline backup: `where-should-i-live-single-file.html` — all CSS, JS and data
  inlined (~378 KB). Copied alone into an empty folder and opened via file://:
  story, chapters and acceptance figures all correct, zero external requests.
