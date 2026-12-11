# Where Should I Live?

**An interactive exploration of housing affordability in Singapore**

SUTD 02.532 Human-Centred Design for Information Visualisation — Group 6 Final Showcase.

An interactive visualisation of 2025 HDB whole-flat rental data. Set a monthly budget and explore which towns have approved leases you can afford — not just by median rent, but by the actual distribution of historical leases.

---

## Live site

<https://yifanduan2000-hash.github.io/hdb-rent-sg/>

_(Deploy from the `main` branch / root folder to activate this URL.)_

## Run locally

No server, internet connection, or API key is required.

- **Option A — full project:** open `index.html` in any modern browser.
- **Option B — single file:** open `Group6_Final_v3.html` (all CSS, JavaScript and data inlined; handy for offline classroom display).

For a local web server (optional):

```bash
python -m http.server 8000
# then visit http://localhost:8000
```

## Files

| File | Purpose |
|------|---------|
| `index.html` | Page structure and all UI text (English) |
| `app.js` | Application state, interactions, SVG charts, guided story |
| `styles.css` | Layout, light/dark themes, responsive design |
| `places.js` | MRT exits, hawker centres and university locations (official coordinates) |
| `leases.js` | 39,085 real 2025 HDB approved-lease records for coverage and histograms |
| `Group6_Final_v3.html` | Standalone single-file backup |
| `docs/` | Feature comparison, data method, test report, showcase script, usability test, design decisions, changelog |

## What it does

- **Guided Story** — a 7-chapter narrative that opens on first visit; every figure is computed live from the current filters.
- **Budget coverage** — the share of real approved leases at or below your budget, shown on the map, ranking, profiles and tooltips.
- **Rental distribution** — per-town histograms with budget and median lines, share/lease modes, and comparable scales.
- **What-if simulation** — compare an original budget against a simulated one.
- **Interactive map** — median / coverage modes, MRT / hawker / university layers, zoom, pan, and 500 m / 800 m station radius.
- **Linked views, personal notes, light/dark themes**, and full keyboard access.

## Data & methodology

See [`docs/02-data-method.md`](docs/02-data-method.md). In short: 2025 HDB approved rents (39,099 source rows, of which 39,085 are bundled — the 14 TENGAH rows are excluded as TENGAH has no published median and is not one of the 26 comparison towns). Rent medians from HDB, boundaries from URA Master Plan, population mix from SingStat Census 2020, MRT exits from LTA, hawker centres from NEA. Coverage describes historical approved leases, not flats currently on the market.

## Deploying to GitHub Pages

1. Create a **public** GitHub repository and upload all files from this folder to its root.
2. In the repository: **Settings → Pages → Build and deployment**.
3. Set **Source = Deploy from a branch**, branch `main`, folder `/ (root)`. Save.
4. After a minute or two, the site is live at `https://<username>.github.io/<repo>/`.
5. Paste that URL into the assignment submission box.

> Keep `index.html` at the repository root so GitHub Pages finds it automatically.

## Tests

See [`docs/03-test-report.md`](docs/03-test-report.md): 28/28 browser interaction checks pass on both the multi-file version and the standalone single file, with zero console errors and zero external network requests.
