# CLAUDE.md — Brazil HDI / IDHM Artifacts

Context file for Claude Code. This project is a set of interactive, bilingual data visualizations of Brazil's human development, built to be hosted on GitHub Pages.

## What this is

A **single-file, dependency-free** web app (`index.html`) plus two optional standalone pages. Plain HTML + inline SVG + vanilla JavaScript. No build step, no framework, no npm. Fonts load from Google Fonts (with system fallbacks). Bilingual **EN/PT** via an in-memory string dictionary — **no `localStorage`** (it breaks in sandboxed previews).

- **Repo:** https://github.com/wanderleimoraes/Brazil-hdi-artifacts
- **Pages URL (note capital B, case-sensitive):** https://wanderleimoraes.github.io/Brazil-hdi-artifacts/
  - If files are nested in a `brazil-hdi/` subfolder, URL becomes `.../Brazil-hdi-artifacts/brazil-hdi/`. `index.html` must be at repo root for the clean URL.
- **Deployment status as of handoff:** pushed; GitHub Pages enablement (Settings → Pages → Deploy from branch → main / root) to be confirmed.

## File structure

```
index.html          # Self-contained app: landing + maps + chart, hash-routed (#maps, #chart)
maps.html           # Standalone: IDHM regional maps (optional deep-link page)
trajectories.html   # Standalone: HDI line chart (optional deep-link page)
README.md
LICENSE             # MIT (update author name)
.gitignore
```

`index.html` is the canonical artifact. The two standalone files duplicate its content and can be deleted without breaking the landing page (the cards navigate in-page via hash routes, not relative links).

## The two visualizations

1. **IDHM by region, 1991–2021** — four choropleth maps of Brazil's 5 macro-regions (Norte, Nordeste, Centro-Oeste, Sudeste, Sul) on a shared red→yellow→green scale (domain fixed 0.40–0.82 for cross-year comparability). Hover shows value + development band; hovering a region highlights it across all four maps. Region geometry was produced by dissolving Brazilian **state** boundaries into the 5 macro-regions (shapely `unary_union`), simplified, and pre-projected to SVG paths (equirectangular w/ cos-latitude correction). The projected paths/centroids are embedded as JSON in the file.

2. **HDI trajectories, 1990–2023** — line chart of Brazil vs. six large (>20M pop.) developing countries on one consistent UNDP series. Crosshair tooltip ranks all countries at the hovered year; legend toggles mute countries. Brazil is the bold hero line.

## Data (authoritative values, already embedded)

### Regional IDHM — official 1991/2000/2010; 2021 = ESTIMATE (flagged in UI)

| Region | 1991 | 2000 | 2010 | 2021* |
|---|---|---|---|---|
| Norte | 0.416 | 0.527 | 0.667 | ~0.730 |
| Nordeste | 0.397 | 0.516 | 0.663 | ~0.725 |
| Centro-Oeste | 0.511 | 0.639 | 0.757 | ~0.800 |
| Sudeste | 0.553 | 0.676 | 0.766 | ~0.805 |
| Sul | 0.528 | 0.660 | 0.754 | ~0.800 |
| Brasil | 0.493 | 0.612 | 0.727 | ~0.766 |

Source for 1991/2000/2010: Atlas do Desenvolvimento Humano no Brasil (PNUD, Ipea, Fundação João Pinheiro), pub. "Desenvolvimento Humano nas Macrorregiões Brasileiras", IBGE censuses. **2021 is an author estimate** consistent with the Radar IDHM / PNAD trajectory — official 2021 IDHM is published by state, not consolidated by macro-region with the same census methodology. Treat 2021 as approximate.

### National HDI 1990→2023 (UNDP HDR 2025, via Our World in Data)

Endpoints and absolute gains (full annual series 1990–2023 embedded in file):

| Country | 1990 | 2023 | Gain |
|---|---|---|---|
| China | 0.491 | 0.797 | +0.306 |
| Bangladesh | 0.397 | 0.685 | +0.288 |
| Vietnam | 0.499 | 0.766 | +0.267 |
| Turkey | 0.598 | 0.853 | +0.255 |
| India | 0.446 | 0.685 | +0.239 |
| Indonesia | 0.531 | 0.728 | +0.197 |
| **Brazil** | **0.641** | **0.786** | **+0.145** |

## Key decisions & caveats (don't regress these)

- **IDHM ≠ UNDP HDI.** Different scales. Brazil's 1991→2021 IDHM rise (~+0.27) looks much bigger than its comparable UNDP HDI gain (~+0.145, 1990–2022/23). The README and both viz footers state this; keep it.
- **Years.** User originally asked for 1995/2005/2015/2025. Those are NOT official measurement years and 2025 doesn't exist. Swapped to **1991/2000/2010/2021** (official census years + estimate; exact 30-yr span). Do not silently fabricate the unsupported years.
- **Single consistent series for the chart.** All 7 countries pulled from one UNDP HDR 2025 release so 1990 baselines and lines are directly comparable (this is why some 1990 values differ slightly from figures quoted in news articles, which mix report years).
- **No `localStorage`** anywhere (sandbox breaks). Language state is an in-memory `LANG` variable.
- **Number formatting is locale-aware:** PT uses decimal comma (0,766), EN uses dot (0.766). Helper `f3()` / `fmt()` handles this off `LANG`.

## How the app is wired (for edits)

- Global `LANG` ('en'|'pt'), `VIEW` ('home'|'maps'|'chart'). Toggle buttons set `LANG`; `[data-go]` cards/back-links set `VIEW`. `hashchange` keeps `#maps`/`#chart` deep links in sync.
- All copy lives in JS string dicts: `HOMESTR`, `MAPSTR`, `CHARTSTR` (each keyed `en`/`pt`). Display-name maps: `RD` (regions), `DISPLAY` (countries).
- Embedded data objects: `GEO` (region SVG paths + centroids + viewBox), `MAPDATA` (years/idhm/brasil/estimated), `S` (country HDI series), `META` (country colors/hero).
- Render functions: `renderHome()`, `renderMaps()`, `renderChart()`; `renderCurrent()` dispatches on `VIEW`; `applyLang()` re-renders in place.
- Color scales: maps use a 9-stop RdYlGn interpolator (`mcolor`, domain 0.40–0.82); chart shades dev-category bands (Low/Medium/High/Very high).

### Common edits
- **Add a language:** add a key to each `*STR` dict + `RD`/`DISPLAY`, add a toggle button, extend `f3` formatting rule.
- **Update 2021 IDHM to real population-weighted values:** edit `MAPDATA.idhm[*][3]` and flip `MAPDATA.estimated["2021"]` to false; remove the `~`/badge handling if no longer an estimate.
- **Add a country to the chart:** add to `S`, `META`, `DISPLAY`, and `ORDER`.

## Open / offered next steps (not yet done)

- Add a `/data` folder with raw `hdi.csv` and `idhm.csv` for reproducibility (chart data came from OWID grapher CSV: `human-development-index.csv`).
- Optional GitHub Actions workflow to auto-deploy Pages on push (vs. manual branch source).
- Flatten repo if files ended up under `brazil-hdi/` (move to root for clean Pages URL).
- Possible viz variants: re-base every country to its 1990 level (pure-gain view); overlay Brazil's IDHM line on the HDI chart for scale contrast.
- Update `LICENSE` author name and README demo-link URL.

## Tech notes / gotchas

- Geometry pipeline (if regenerating regions): download Brazil states GeoJSON → map UF→region → shapely `unary_union` dissolve → `simplify(0.02)` → equirectangular project to SVG. Region key order in code is Portuguese canonical names.
- Validated with jsdom: nav between views, EN/PT toggle persistence, 20 region paths (5×4), 7 chart lines, comma formatting in PT — all pass.
- Windows/PowerShell gotcha encountered: `rmdir /s /q` is CMD-only; in PowerShell use `Remove-Item -Recurse -Force`. A stray nested `.git` inside `brazil-hdi/` caused an "embedded git repository" warning — fixed by removing the inner `.git`.
