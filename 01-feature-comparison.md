# Before / After — feature comparison

Baseline = `info visual for group - updated.zip` (the version submitted before this
round). New = the `final/` folder. "Reused" means the existing logic was kept and
only extended.

| Area | Before | After | Status |
|---|---|---|---|
| Positioning / title | "2025 HDB Rent: Where Should I Look First?" | "Where Should I Live? — An Interactive Exploration of Housing Affordability in Singapore"; explicit target users and core question | Changed |
| Data story | None; filters + charts only | Guided Story with 6 linked chapters (budget reach → median trap → distributions → what-if → convenience → decision); Exit to free explore | New |
| Budget metric | Only "median ≤ budget" yes/no | Budget coverage from 39,085 bundled real leases (39,099 raw rows − 14 TENGAH rows), with numerator/denominator, shown in map, ranking, profile and tooltip | New |
| Map colour modes | Rent vs budget only | Median rent **and** Budget coverage (perceptually ordered continuous scale, fixed 0–100%) | Added |
| Distribution | None | SVG histograms: shared S$250 bins, budget line, dashed median line, green/orange split, hover counts, Small Multiples, Leases/Share toggle | New |
| What-if | Budget slider only | Number input, ±50/±100, Reset; live coverage + percentage-point + lease-count change from records | New |
| Area ranking | Numbered list, rent/growth/QoQ/volume | Zero-baseline bar list + coverage ranking, tied ranks, "only within budget" toggle, per-metric definition | Upgraded |
| Sample size | Annual lease count | Current-quarter count (median sample) **and** annual count (activity), shown together | Upgraded |
| Price position | Ranked dots, ties handled | Reused unchanged; still shows tied towns and budget line | Reused |
| Signals | Included hand-estimated "≤20 min to CBD" and generic "Nearby" | Removed hand estimates; labels derived from real rent/lease/census data; definitions in Methodology | Fixed |
| Statistics | "Yearly change"; Q1 QoQ available | "2025 Q1 → Q4 change"; Q1 QoQ disabled and auto-fallback to Rent | Fixed |
| Map facilities | MRT + hawker toggles, no radius | MRT + hawker + **university** layers; zoom/pan/reset; click station → 500/800 m straight-line radius with named hawker centres and distances | Added |
| Area profile | Facts + price position + signals + transport/food + census | Adds Budget coverage bar and coverage fact; secondary census kept but clearly footnoted | Extended |
| Methodology | Footnote paragraph only | Collapsible Data & Methodology with sources, time ranges, cleaning, missing values, formulas, geographic matching, limitations | New |
| Notes | Empty local notes area | Reused unchanged (localStorage only, no fabricated sample data) | Reused |
| Themes / a11y | Light/dark/system; keyboard basics | Reused; added focus states for new controls, aria-pressed on all new toggles, reduced-motion support | Extended |
| Data files | places.js | places.js + **leases.js** (real lease records, offline) | Added |

## What was deliberately NOT changed
- The 26 HDB towns, URA planning-area SVG paths and official quarterly medians are
  the same source data; they were verified against HDB_rental_2025.csv (all 624
  town×flat×quarter lease counts matched).
- Area notes remain local-only; no backend or fabricated user content was added.
- All facility coordinates and the lat/lon → SVG projection are unchanged.
