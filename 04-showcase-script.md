# Final Showcase script (English, ~4 minutes)

Speaker notes. Words in **bold** are the on-screen cue / action to perform.

---

## Opening — 0:00–0:35

"Hello, we are presenting **Where Should I Live?**, an interactive exploration of
housing affordability in Singapore. The audience we designed for is international
students, young professionals and newcomers who want to rent a whole HDB flat
together.

Our core question: how can a newcomer find a suitable neighbourhood by exploring
affordability, rent distributions and everyday accessibility? Every rent you will
see is **real 2025 HDB whole-flat rental data** — approved leases, not asking prices.

Our site follows the 'Text Story + Interactive Visuals' format. I will first walk
you through a six-chapter guided story, then show how the same views support free
exploration."

[Action: click **Guided Story**. Chapter 1 appears.]

## Chapter 1 — Where can your budget take you? — 0:35–1:00

"Chapter one sets the scene: **2025 Q4, a 4-room flat, S$3,300 per month**. The text
updates itself from the data: of the 25 towns with a published median, 11 sit at or
below this budget. Green areas on the map are the starting shortlist. This is the
'Partition / Proportion' idea — the map partitions towns into affordable and not."

[Action: point to the green/orange map and the count line in the ranking.]

## Chapters 2–3 — The median trap — 1:00–1:50

"Chapter two asks a question: **Sengkang's median is S$3,200, Tampines' is S$3,400.
Should you rule out Tampines just because its median is above budget?**

Chapter three answers it by switching the map to **Budget Coverage**. Coverage is
the share of real approved leases at or below the budget. Sengkang: 202 of 270
leases, 74.8%. Tampines: 109 of 235, 46.4%. So Tampines is still a real option —
the median alone hid that.

The **histogram** below shows why: each S$250 bin is split green for leases within
budget and orange for those over it. The dashed line is the median; the solid line
is your budget. Notice we count the exact rent, not the bin midpoint."

[Action: show the two Small Multiples histograms; hover a bar to reveal the title.]

## Chapter 4 — What-if — 1:50–2:25

"Chapter four makes the trade-off explicit. With the **What-if** panel, adding S$100
raises Tampines from 109 to 131 fitting leases — from 46.4% to 55.7% — an increase
of 22 leases, or 9.3 percentage points. Sengkang gains 21 leases. Every number is
recomputed from the records as you move the budget; nothing is pre-baked."

[Action: press **+100** and point at the green change readout.]

## Chapter 5 — Everyday convenience — 2:25–3:00

"Chapter five moves beyond price. Turn on the **MRT, hawker-centre and university**
layers. I click a station and the site draws a straight-line **500 or 800 metre
radius**, listing the hawker centres inside with their names, addresses and
distances. The Area Profile repeats the nearest station and hawker centres for each
selected town, and clicking a name jumps back to the map. These are official LTA
and NEA coordinates; the distances are straight lines, not walking routes, and we
say so on the page."

[Action: click a station marker; toggle 500/800 m.]

## Chapter 6 — Decision + free exploration — 3:00–3:40

"The final chapter summarises the shortlist: Sengkang is cheaper overall and about
75% of its leases fit; Tampines is pricier but still offers over a hundred fitting
leases plus different convenience trade-offs.

I now **exit the guide** to show free exploration. I can sort the ranking by rent,
coverage, Q1-to-Q4 change, QoQ change or lease volume; filter to only areas within
budget; add up to four towns; compare trends and distributions side by side; and
every view stays linked — hover a town and it highlights everywhere. Light and dark
themes and keyboard controls are supported. Area notes are local to this browser;
we deliberately did not fabricate community content."

[Action: exit guide; add a comparison; switch ranking to Coverage; toggle theme.]

## Closing — 3:40–4:00

"To summarise against the course goals: we used **proportion** for coverage and
ethnic bars, **contrast** for within/over budget, **trend** for quarterly medians,
**distribution** for the histograms, and consistent scales, zero baselines, clear
labels and restrained colour to respect **graphical integrity** and avoid chartjunk.
Everything is built with HTML, CSS, native JavaScript and SVG, runs offline and
deploys statically to GitHub Pages. Data sources, formulas and limitations are
inside the 'Data & Methodology' panel. Thank you — questions?"

---

## Timing cue sheet
| Time | Segment | On screen |
|---|---|---|
| 0:00 | Opening | Title + Explore/Guided buttons |
| 0:35 | Ch1 | Budget filter + green map |
| 1:00 | Ch2–3 | Coverage map + 2 histograms |
| 1:50 | Ch4 | What-if +100 |
| 2:25 | Ch5 | Facility layers + radius |
| 3:00 | Ch6 | Shortlist, then free explore |
| 3:40 | Closing | Methodology panel |
