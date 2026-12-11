# Design decisions — mapping to the course concepts

This note explains why each chart / interaction was chosen and how it addresses
the Week-14 rubric. Every decision is traceable to a class topic.

## 1. Text Story + Interactive Visuals (highest priority)
The brief requires a story, not a dashboard alone. The **Guided Story** is a
lightweight six-step overlay: each chapter sets the exact filter state (2025 Q4,
4-room, S$3,300) and writes a short natural-language paragraph **computed from
the live data**. "Explore Freely" exits instantly. Rationale: a guided path makes
the "median trap" discoverable, while free exploration preserves user control —
a human-centred balance between guidance and agency.

## 2. Partition / Proportion
- **Map** partitions towns by median vs budget (Median mode) and, in Coverage
  mode, encodes a proportion with a sequential colour ramp.
- **Budget coverage bar** in the profile is a single stacked proportion
  (within / total) with the fraction printed, so proportion is never colour-only.
- **Ethnic mix** bars remain a 100% stacked proportion (Census 2020).

## 3. Contrast
Contrast is carried by one consistent semantic: **green = within budget,
orange = over**, on the map, ranking chips, histogram bars and What-if readout.
Red/green is avoided for the coverage ramp (a single-hue teal light→dark ramp is
used instead) so the site stays readable for colour-vision differences and in
both themes.

## 4. Trend
The quarterly line chart keeps a **shared y-scale across selected areas** and a
budget reference line; the current quarter is shaded. Changing Q1→Q4 and QoQ
metrics is a ranking feature, not a second chart, to avoid duplicating encodings.

## 5. Distribution (new)
A histogram is the only honest way to show that a median above budget does not
mean "no affordable leases". Shared S$250 bins and a shared x-domain across
towns/quarters make areas comparable; **Small Multiples** avoid overplotting when
up to four areas are selected. The **Share % / Leases** toggle solves the unequal
sample-size problem (Tampines 235 vs Sengkang 270 leases) without hiding n. Bars
are split at the exact budget value — not the bin midpoint — preserving graphical
integrity at the boundary.

## 6. Overall + graphical integrity (Tufte)
- Ranking bars use a **zero baseline** and a common scale per metric.
- Missing medians are shown as "No data" / excluded with an explicit denominator,
  never drawn as zero.
- Data density is high but decoration is low: no gradients on data marks, no
  3-D, no redundant legends; each chart has a title, axis units and a legend.
- The same area keeps the same colour (A/B/C/D) in map outlines, pills, trend
  lines, histogram small multiples and profile cards — consistent selection.
- Coverage is explicitly labelled "historical approvals, not current
  availability" wherever it appears, so the visual cannot overclaim.

## 7. Data-driven visualisation
Every figure is computed at runtime from `leases.js` (39,085 real approved
leases) or the official medians. The acceptance numbers (74.8% / 46.4% /
82.6% / 55.7%, 25/11, three-way tie) are deliberately **not** hard-coded; they
are regression tests. No hand-estimated commute/amenity values remain; the old
"≤20 min to CBD" and generic "Nearby" labels were removed rather than silently
kept.

## 8. HTML / CSS / JS / SVG (no framework, offline)
Native JS + hand-built SVG keep the project inspectable for a classroom demo and
dependency-free: no build step, no CDN at runtime, works from `file://` and on
GitHub Pages. `places.js` and `leases.js` are plain data modules. This directly
satisfies "HTML, CSS, JavaScript, SVG and D3.js" — the existing native SVG
components were reused rather than rewritten in D3, which would add a library
without improving the visual result.

## 9. Human-centred interaction
- Progressive disclosure: filters and four headline cards first; distribution,
  profile detail and methodology appear below or on demand.
- Linked views: hover highlights map + ranking; selection drives trend, histogram
  and profile together; cross-filtering via "only within budget"; details on
  demand via tooltips and the methodology panel.
- Reset controls for filters (presets / + reset), map view (Reset view) and
  comparison (remove / done).
- Keyboard operation on every new control (aria-pressed, focus-visible),
  reduced-motion support, touch-friendly buttons, and dual encoding (colour +
  text + position) so no information is colour-only.
- Light / dark / system themes for projection and laptop readability.

## 10. Known trade-offs
- A fixed bin domain across quarters keeps comparisons valid but compresses extreme
  rents into open end bins; this is disclosed in the chart note.
- Planning-area boundaries approximate HDB towns; Central and Kallang/Whampoa are
  not drawn but remain selectable. Disclosed on the map and in Methodology.
- Facility distances are straight-line, not walking routes; radius circles are
  illustrative. Disclosed in the tooltip, profile and footer.
- Area notes are local-only; shared comments would need a backend, which would
  break the offline/no-key deployment requirement, so it was intentionally omitted.
