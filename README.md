<p align="center">
  <img src="assets/logo.png" alt="" width="72" height="72">
</p>

<h1 align="center">DashDist</h1>

<p align="center">Distribution grids in 113 countries: the access gap, consumption, network length, mapped.</p>

<p align="center">
  <a href="https://electrifysimon.github.io/dashdist/"><img alt="live" src="https://img.shields.io/badge/live-open-FFB020?style=flat-square&labelColor=0E1116"></a>
  <img alt="licence" src="https://img.shields.io/badge/licence-MIT-9AA3AD?style=flat-square&labelColor=0E1116">
  <img alt="stack" src="https://img.shields.io/badge/Python%20%2B%20MapLibre-9AA3AD?style=flat-square&labelColor=0E1116">
  <img alt="last commit" src="https://img.shields.io/github/last-commit/ElectrifySimon/dashdist?style=flat-square&color=9AA3AD&labelColor=0E1116">
</p>
<p align="center">
  <img src="assets/screenshot.png" alt="DashDist map with country indicators" width="900">
</p>

## What you can do here

- Map the access gap by country, then open a country panel: access rate, the urban and rural split, consumption, losses and network length in one place.
- Switch to the network view for predicted distribution lines and the density leaders, on the 2D map, in 3D, or on the globe.
- Read access against population density, to see where grid extension meets sparse demand.
- Check data coverage before trusting a country figure.
- Export the country table as CSV.

## Data

| Source | Used for |
|---|---|
| World Bank World Development Indicators | Access, consumption, losses |
| ESMAP gridfinder | Predicted network |
| Natural Earth | Boundaries |

Everything is baked at build time. The page makes no data request at runtime, and `data/MANIFEST.md` records every file with its hash.

## Run it

Live page, passphrase protected: https://electrifysimon.github.io/dashdist/

Plain local build, no gate:

```bash
python3 build.py
python3 -m http.server 8098 --bind 127.0.0.1
# open http://127.0.0.1:8098/dist/
```

`bash publish.sh` rebuilds, inlines and encrypts `gated/index.html` for the live page.

## Limits

- A snapshot per source release, not a live feed.
- 113 countries have usable data. A missing country is a gap in the sources, not a zero.
- The network is modelled from gridfinder, not surveyed infrastructure.
- The published page is passphrase protected, so a crawler and a link preview see the gate.

## Licence

The code in this repository is MIT licensed; see LICENSE. Third-party data republished here remains subject to the terms of its original publisher, and those terms, not the MIT licence, govern its reuse.
