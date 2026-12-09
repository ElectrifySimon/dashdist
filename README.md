<p align="center">
  <img src="assets/logo.png" alt="" width="72" height="72">
</p>

<h1 align="center">DashDist</h1>

<p align="center">How far the distribution grid reaches, and what it delivers, in 113 countries.</p>

<p align="center">
  <a href="https://electrifysimon.github.io/dashdist/"><img alt="live" src="https://img.shields.io/badge/live-open-FFB020?style=flat-square&labelColor=0E1116"></a>
  <img alt="licence" src="https://img.shields.io/badge/licence-MIT-9AA3AD?style=flat-square&labelColor=0E1116">
  <img alt="stack" src="https://img.shields.io/badge/Python%20%2B%20MapLibre-9AA3AD?style=flat-square&labelColor=0E1116">
  <img alt="last commit" src="https://img.shields.io/github/last-commit/ElectrifySimon/dashdist?style=flat-square&color=9AA3AD&labelColor=0E1116">
</p>
<p align="center">
  <img src="assets/screenshot.png" alt="DashDist map with country indicators" width="900">
</p>

DashDist puts the distribution grid on the same map as the national statistics that describe it. For 113 countries it reports what share of households have power, how much electricity each person consumes, what the network loses in transit, and how much line exists per person and per square kilometre, with the modelled network drawn underneath. Comparison is the purpose: countries with similar access rates carry grids of very different reach, and the density measures are what separate them.

## 1. Summary

| Field | Value |
|---|---|
| What it is | Static single-page dashboard of distribution-grid indicators, one row per country |
| Coverage | 113 countries above 5 million population |
| Indicators | Access rate, urban and rural split, consumption per capita, losses, network length, network density |
| Views | Access gap, consumption and losses, predicted network, data coverage; map in 2D, 3D and globe |
| Output | One HTML page built offline from `data/dashboard.json` and local map tiles; no server, no API, no third-party request at runtime |
| Live page | https://electrifysimon.github.io/dashdist/ |
| Machine-readable | `data/dashboard.json`, field list in `llms.txt`, release hashes in `data/MANIFEST.md` |
| Build | `python3 build.py`, then serve the repository |

## 2. Interface

Comparison across borders is the work of the 2D map, while a 3D view lifts consumption and losses above the terrain and a globe shows the shape of the access gap at world scale. Predicted distribution lines and the ranking of countries by network density sit in the network view. Country panels carry the access rate, the urban and rural split, consumption per capita, losses and network length, so one profile answers a question that a table of indicators answers slowly. Charts carry the access ranking and the relation between access and density, and the country table exports as CSV for readers who want the figures behind the map.

## 3. Data sources

Three public sources carry the page. World Development Indicators supply access, consumption and losses, ESMAP gridfinder supplies the predicted network, and Natural Earth supplies boundaries.

| Source | Used for |
|---|---|
| World Bank World Development Indicators | Access, consumption, losses |
| ESMAP gridfinder | Predicted network |
| Natural Earth | Boundaries |

Nothing is requested at runtime, because the figures are written into the page at build time and `data/MANIFEST.md` records every file with its hash, so a release can be checked against the sources it came from.

## 4. Local build

The live page is at https://electrifysimon.github.io/dashdist/, and a local build serves the same page from the repository.

```bash
python3 build.py
python3 -m http.server 8098 --bind 127.0.0.1
# open http://127.0.0.1:8098/dist/
```

`bash publish.sh` rebuilds the page and inlines the data for publication.

## 5. Constraints

Coverage follows the sources, so a country without usable data is left off the map, and absence marks missing data. Network lines come from gridfinder, a model of where lines are likely to run, so installed infrastructure is not recorded, and each release is a snapshot of the source vintage that makes the page a baseline for comparison.

## 6. Licence

The code in this repository is MIT licensed; see LICENSE. Third-party data republished here remains subject to the terms of its original publisher, and those terms, not the MIT licence, govern its reuse.
