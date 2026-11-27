# Japan Quake Monitor ・ 日本 地震モニター

A live map and feed of recent earthquakes in Japan, built on open data from the
Japan Meteorological Agency (気象庁). English and Japanese.

**Live site:** https://sryan471.github.io/quake-monitor-japan/

## What it shows

- Epicentres from the past 30 days on a map of Japan — circle size is magnitude,
  colour is the maximum JMA seismic intensity (震度, *shindo*).
- A feed of the same events with time (JST), magnitude and depth.
- Filters for minimum intensity and time period (24 h by default).
- Click or tap any event — on the map, in the feed, or in the summary strip — to
  pin its details, including a plain-language description of the shaking.

Intensity (shindo) measures the shaking felt at the surface and is not the same
as magnitude. This is an unofficial viewer: for warnings and emergency
information, always refer to [JMA](https://www.jma.go.jp/).

## How it works

Everything lives in a single file, `index.html` (HTML, CSS and JavaScript inline),
served by GitHub Pages from the `main` branch. There is no build step.

- **Data** — JMA's `list.json` earthquake feed, fetched through a small Cloudflare
  Worker that adds CORS headers. The `PROXIES` array lists the fallbacks tried in
  order if the Worker is unreachable.
- **Fallback** — if no live source responds, the page shows the `SNAPSHOT` sample
  embedded in the file, with a banner saying so and a retry button.
- **Refresh** — the feed is re-checked every two minutes while the tab is visible.
- **Language** — all interface text goes through the `I18N` dictionary. The first
  visit follows the browser language; the choice is then remembered.

## Running locally

Serve the folder with any static server and open it in a browser:

```
python -m http.server 8322
```
