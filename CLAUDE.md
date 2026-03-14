# CLAUDE.md — DashGMR Session Memory

## Project

**Guimarães Municipal Dashboard** — a single self-contained interactive D3.js v7 dashboard
visualising public data about Município de Guimarães, Portugal.

---

## File Structure

```
/storage/self/primary/Documents/DashGMR/
├── index.html      ← main (and only) file; was originally dashboard.html
└── CLAUDE.md       ← this file
```

---

## Deployment

| Item | Value |
|---|---|
| GitHub username | `david12345` |
| Git name | `David Ferreira` |
| Git email | `david.a.ferreira@gmail.com` |
| Repo | https://github.com/david12345/guimaraes-dashboard |
| GitHub Pages (live) | https://david12345.github.io/guimaraes-dashboard |
| Branch | `main` |
| Root path | `/` (index.html served automatically) |

Auth method: Personal Access Token (PAT) embedded in remote URL.
To rotate: `git remote set-url origin https://github.com/david12345/guimaraes-dashboard.git`

---

## Tech Stack

- **D3.js v7** (CDN: `https://d3js.org/d3.v7.min.js`) — only external dependency
- Vanilla HTML/CSS/JS — no build step, no bundler, no framework
- Works directly from `file://` or served via GitHub Pages

---

## Live APIs

| API | URL | Refresh |
|---|---|---|
| Open-Meteo (weather) | `https://api.open-meteo.com/v1/forecast?latitude=41.4435&longitude=-8.2975&...` | on load + every 5 min |
| Overpass API (OSM amenities) | `https://overpass-api.de/api/interpreter` (POST) | on load once |

Both are free, no API key required, CORS-friendly.

---

## Embedded Data (INE Portugal)

**Population censuses:**
1981: 146,473 | 1991: 153,285 | 2001: 159,576 | 2011: 158,124 | 2021: 156,980

**Age groups (2021):**
0-14: 19,497 | 15-24: 15,132 | 25-34: 17,832 | 35-44: 22,453
45-54: 24,675 | 55-64: 21,893 | 65-74: 18,302 | 75+: 17,196

**Employment by sector (2021):**
Services 47.2% | Industry 41.8% | Construction 7.2% | Agriculture 3.8%

**Education (pop. 15+, 2021):**
Higher 23.1% | Secondary 21.8% | 3rd cycle 19.4% | 2nd cycle 15.2% | 1st cycle 14.6% | None 5.9%

**GDP per capita — Ave NUTS III (€k):**
2016: 14.2 | 2017: 15.1 | 2018: 16.3 | 2019: 17.1 | 2020: 15.8 | 2021: 17.4

---

## Charts (D3.js)

| Chart | Type | Container ID |
|---|---|---|
| Population Trend | Line + area gradient, dasharray animation | `#pop-chart` |
| Employment by Sector | Donut (innerRadius 55%), animated arcs | `#donut-chart` |
| Age Distribution | Horizontal bar, animate left→right | `#age-chart` |
| Education Level | Horizontal bar, sorted descending | `#edu-chart` |
| GDP per Capita | Vertical bar (2020 red for COVID) | `#gdp-chart` |
| Weather Forecast | Mini 7-day bar (max/min stacked) | inside `#weather-widget` |

All charts are responsive (redraw on window resize, debounced 250ms).

---

## CSS Theme Variables

```css
--bg: #0a0f1e        /* page background */
--card: #1a2332      /* panel background */
--primary: #60a5fa   /* blue */
--secondary: #a78bfa /* purple */
--accent: #fbbf24    /* amber */
--success: #34d399   /* green */
--danger: #f87171    /* red */
--muted: #94a3b8     /* secondary text */
--border: #2d3f55    /* borders */
```

Responsive breakpoints: 900px (stack 2-col rows), 768px (stack KPIs).

---

## Error Handling

- **Overpass timeout/error** → fallback static counts rendered, note shown
- **Open-Meteo error** → "Meteorologia indisponível" placeholder shown
- Both show loading spinners while fetching

---

## To Deploy Updates

```bash
cd /storage/self/primary/Documents/DashGMR
git add index.html
git commit -m "your message"
git push
```

GitHub Pages updates within ~1 minute of push.
