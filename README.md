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
  <img src="assets/screenshot.png" alt="Screenshot of DashDist" width="900">
</p>


## What it shows

- Access gap, consumption and losses, and network length, by country.
- The predicted distribution grid on a 2D map, a 3D view and a globe.
- Country profiles and a comparable country set.
- Every figure traceable to a public source.

## Data

| Source | Used for |
|---|---|
| World Bank World Development Indicators | Access, consumption, losses |
| ESMAP gridfinder | Predicted network |
| Natural Earth | Boundaries |

Nothing is fetched at runtime. `data/MANIFEST.md` lists every file and its hash.

## Build

```bash
python3 build.py     # merge src/data.json with data/network.json
bash publish.sh      # inline, encrypt, stage gated/
```

The page is a single encrypted HTML file with no API keys and no server.

## Limits

- A static snapshot, not a live feed.
- Country coverage follows the sources, 113 countries with usable data.
- The published site is passphrase gated.

## Licence

MIT. See `LICENSE`.


