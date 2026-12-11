# Data & processing method

## 1. Sources and their time ranges

| Dataset | Used for | Period | Source |
|---|---|---|---|
| Median Rent by Town and Flat Type | published quarterly medians, price position, trend | 2025 Q1–Q4 | HDB / data.gov.sg |
| HDB_rental_2025.csv (approved leases) | lease counts, budget coverage, distributions, volatility | Jan–Dec 2025 | HDB / data.gov.sg |
| Census of Population 2020 (resident, ethnic, students, commute) | area population mix | 2020 | SingStat / data.gov.sg |
| Master Plan 2025 Planning Area Boundary (No Sea) | SVG map areas | 2025 | URA / data.gov.sg |
| MRT Station Exits d_b39d3a0871985372d7e1637193335da5 | 185 stations from 613 exits | current | LTA / data.gov.sg |
| Hawker Centres d_4a086da0a5553be1d89383cd90d07ecd | 122 "Existing" centres | current | NEA / data.gov.sg |
| University coordinates | 6 public universities | — | OpenStreetMap Nominatim |

The years above are **not** merged into one metric: rent/lease figures are 2025,
population figures are Census 2020, facility points are current. This is stated
in the site footer and in the in-page methodology panel.

## 2. Lease-level processing (the new part)

`HDB_rental_2025.csv` contains 39,099 valid rows with columns
`rent_approval_date, town, block, street_name, flat_type, monthly_rent`.

1. Parse `rent_approval_date` (YYYY-MM) → quarter 1–4.
2. Map flat labels `1-ROOM…EXECUTIVE` → `1-RM…EXEC` (the IDs used by the app).
3. Keep only the 26 HDB towns present in the original `DATA`. Exactly **14 rows**
   carry `town = TENGAH`; TENGAH has no published median in the HDB source table
   and no area on the original map, so those 14 rows are excluded from the
   comparison set. **39,099 raw rows − 14 TENGAH rows = 39,085 analysed rows.**
4. Group by `town | flat type | quarter` and sort the monthly rents. The 39,085
   records in the 26 towns are bundled offline in `leases.js`, which is the sole
   source for coverage and histograms. No other row is dropped.

## 3. Metric definitions

- **Median rent** — the HDB-published quarterly median (S$/month); the middle
  approved lease, not an asking rent. Values "na"/"-" are **missing, not zero**.
- **Budget coverage** = count(monthly_rent ≤ budget) / count(all approved leases)
  for the same town, flat type and quarter × 100. The comparison uses each real
  amount, never a bin midpoint, so a budget inside a bin is still counted exactly.
- **Quarter sample size** = approved leases in the selected quarter (n).
- **Annual volume** = sum of the four quarterly lease counts; used as an activity
  / reliability signal, not as a rent statistic.
- **2025 Q1 → Q4 change** = (Q4 median / Q1 median − 1) × 100, only when both
  medians are published. **QoQ** uses the previous published quarter; Q1 has none,
  so the QoQ ranking is disabled and falls back to Rent.
- **Quarterly spread / stability** = max − min of the available 2025 medians;
  thresholds on spread/mean are descriptive labels (very stable ≤1.5%, some
  swings ≤4%, volatile otherwise), not forecasts.
- **Price position** = rank of a town among all towns with a published median for
  the current flat type and quarter; equal rents share a rank.
- **Transport & food** = representative station per town; hawker centres within
  800 m by Haversine straight-line distance, sorted ascending. Distances are not
  walking routes.

## 4. Histogram binning

- One fixed `RENT_BINS` per flat type: `[lo, hi, step]` with step S$250, derived
  from the 1st–99th percentile of that flat type's full-year records and rounded
  outward. The same edges are used for every town, quarter and budget, so views
  stay comparable.
- The first bin is open to −∞ and the last to +∞, so **every** lease is counted
  and the histogram total always equals the coverage denominator.
- Each bin is split at the exact budget: green = leases ≤ budget, orange = over.
- Leases / Share % modes: Share divides by each area's own sample size, so areas
  with different n can be compared; n is printed above each chart.

## 5. Geographic matching

lat/lon → SVG uses the single linear projection already in the project:
`x = -212581.0512 + 2051.9268·lon`, `y = 2961.9401 − 2004.2235·lat`.
URA planning areas approximate HDB towns. Central and Kallang/Whampoa have
statistical boundaries that do not match the planning areas, so they are not
drawn on the map but remain selectable in the ranking and profile.
MRT exits are merged by station name; 1 SVG unit ≈ 55.6 m on this projection,
used only to draw the illustrative 500/800 m radius circles.

## 6. Limitations

- Approved leases are historical declarations of whole-flat rentals; they do not
  guarantee a flat is available now at that price.
- Coverage is sensitive to where the budget boundary falls.
- Small quarterly samples make a median unstable; both sample sizes are shown.
- Census 2020 ethnic mix is descriptive only and is not a measure of suitability.
- Area notes live in browser localStorage; nothing is uploaded.
