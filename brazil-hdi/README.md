# Brazil · Human Development (IDHM / HDI)

Two self-contained, **bilingual (EN/PT)** interactive data visualizations of Brazil's human-development story. No build step, no dependencies — plain HTML/SVG/JavaScript. A language toggle (top-right) switches all text, region/country names, and number formatting (0.766 ↔ 0,766).

**Live demo:** https://YOUR-USERNAME.github.io/brazil-hdi/

## What's inside

| File | View |
|------|------|
| `index.html` | Landing page linking the two visualizations |
| `maps.html` | **IDHM by region, 1991–2021** — four choropleths of Brazil's five macro-regions on a shared red→yellow→green scale, hover values, cross-map highlighting |
| `trajectories.html` | **HDI trajectories, 1990–2023** — Brazil vs. six large developing countries (>20M people) on one consistent UNDP series; hover any year, mute any country |

## Data sources

- **Regional IDHM (1991, 2000, 2010):** Atlas do Desenvolvimento Humano no Brasil — PNUD, Ipea & Fundação João Pinheiro, based on IBGE censuses.
- **National HDI (1990–2023):** UNDP *Human Development Report 2025* (data through 2023), via Our World in Data.
- **Region geometry:** Brazilian state boundaries dissolved into the five macro-regions; borders simplified for display.

## Caveats

- The **2021 IDHM** panel in `maps.html` is an **estimate** (clearly flagged), consistent with the Radar IDHM / PNAD trajectory — the official 2021 IDHM is published by state, not consolidated by macro-region with the same census methodology.
- **IDHM ≠ UNDP HDI.** The two indices use different scales, so the size of a gain differs between them (Brazil's 1991→2021 rise looks larger on the IDHM than on the comparable UNDP series).

## Tech

Vanilla HTML + inline SVG + JavaScript; bilingual via an in-memory string dictionary (no localStorage). Fonts from Google Fonts with system fallbacks.

## License

MIT — see `LICENSE`.
