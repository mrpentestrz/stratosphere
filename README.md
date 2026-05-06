# STRATOSPHERE

> Atmospheric Intelligence — a single-file, zero-dependency weather command center

A standalone HTML weather tool with live doppler radar, NWS severe weather alerts, hyperlocal precipitation nowcasting, 10-day forecasts, air quality, pollen, stargazing conditions, a "what to wear" advisor, saved locations, and more. No build step, no API keys, no install. Just open the file.

![License](https://img.shields.io/badge/license-MIT-blue.svg)
![No Dependencies](https://img.shields.io/badge/dependencies-zero-success)
![Single File](https://img.shields.io/badge/files-1-success)
![No API Keys](https://img.shields.io/badge/API_keys-none_required-success)

---

## Features

### Core weather
- **Current conditions** — temperature, feels-like, humidity, dew point, pressure (with rising/falling trend), visibility, UV index, cloud cover
- **Wind compass** — animated rotating arrow showing live wind direction with speed and gust readings
- **48-hour forecast** — scrollable hourly strip plus an interactive temperature chart with hover tooltips
- **10-day extended forecast** — daily highs/lows on a color-graded temperature bar, with precipitation, wind, and conditions
- **Unit toggle** — switch between °F/mph/miles and °C/km·h/kilometers; everything converts

### Live doppler radar
- Animated precipitation radar with past 2 hours of data plus 30-minute nowcast forecast
- Three layers: precipitation reflectivity, clouds, satellite IR
- Play/pause with adjustable speed, scrubbable timeline
- NWS-style dBZ intensity legend
- Storm cell indicators (toggle) showing active thunderstorms within ~150 miles

### Alerts and warnings
- Live NWS severe weather alerts (US) with severity-based color coding
- Pulsing red banner for severe/extreme alerts
- Expandable advisory text for full details
- Tornado, severe thunderstorm, flood, winter storm, heat advisory, etc.

### Hyperlocal nowcast
- Minute-by-minute precipitation outlook for the next 2 hours
- Banner only appears when relevant ("Rain starting in ~12 minutes" or "Rain stopping in ~30 minutes")
- 8-slot sparkline showing precipitation intensity at 15-minute intervals

### Environmental intelligence
- **Air Quality Index** — US AQI gauge with category coloring, PM2.5, PM10, ozone breakdown
- **Pollen matrix** — tree (alder + birch + olive), grass, weed (mugwort + ragweed), and a derived mold proxy
- **Solar arc** — actual sun position right now between sunrise and sunset, with daylight duration
- **Lunar tracker** — visual moon phase, illumination percentage, next full moon date

### Activity helpers
- **Dress Protocol** — looks at temp, feels-like, wind, rain, UV, humidity, and precipitation type to recommend what to wear with quick tags (PARKA, UMBRELLA, SPF 30+, etc.)
- **Stargazing tonight** — 0-100 viewing score combining cloud cover, moonlight, humidity, and visibility for the upcoming night

### Personalization
- **Saved locations** — pin home, work, family, vacation spots; one-click switching; persisted across sessions via localStorage
- **Three ways to set location** — type a city/ZIP, paste GPS coordinates, or one-click "My Location" with multi-tier fallback (GPS → IP geolocation → default)
- **Live UTC and local clocks** in the header

---

## Quick start

### Easiest — just open the file
Download `stratosphere-weather.html` and double-click it. That's it.

> Note: some browsers limit geolocation when running from `file://` URLs. If your location doesn't auto-detect, either type it in manually or use the launcher below.

### Best — run via the included launcher (Linux/macOS)
```bash
chmod +x launch-stratosphere.sh
./launch-stratosphere.sh
```
This starts a tiny local Python web server on port 8765 and opens your browser. Press `Ctrl+C` in the terminal to stop. Geolocation works reliably this way, and all CORS warnings disappear.

### Manual local server
If the launcher doesn't fit your environment:

```bash
# Python 3 (already installed on most systems)
python3 -m http.server 8765

# Or Node
npx serve .

# Or PHP
php -S localhost:8765
```

Then open http://localhost:8765/stratosphere-weather.html

---

## How to use

1. **First load** — the tool tries GPS, falls back to IP-based geolocation, then to Chicago as a last resort
2. **Set location** — type a city, zip code, or coordinates (e.g. `41.87, -87.62`) into the search bar; suggestions appear as you type
3. **Pin a location** — click "+ SAVE CURRENT" in the pinned bar; up to as many as you want
4. **Switch units** — toggle °F/°C in the search bar; everything converts (temp, dew point, wind speed, visibility)
5. **Animate the radar** — click ▶ PLAY; drag the timeline to scrub; switch layers (PRECIPITATION / CLOUDS / SATELLITE)
6. **Toggle storm cells** — flip the ⚡ LIGHTNING switch on the radar bar to show active thunderstorms within ~150 miles

---

## Data sources

All APIs are free and require no key.

| Source | Used for | Coverage |
|---|---|---|
| [Open-Meteo](https://open-meteo.com) | Forecast, current conditions, hourly, daily, 15-minute nowcast | Global |
| [Open-Meteo Air Quality](https://open-meteo.com/en/docs/air-quality-api) | US AQI, PM2.5, PM10, ozone, pollen | Global |
| [NOAA / NWS](https://www.weather.gov/documentation/services-web-api) | Severe weather alerts | United States |
| [RainViewer](https://www.rainviewer.com/api.html) | Animated radar tiles, satellite IR | Global |
| [OpenStreetMap Nominatim](https://nominatim.org) | Reverse geocoding (precise town/neighborhood) | Global |
| [Carto](https://carto.com/basemaps/) | Dark basemap tiles | Global |
| [ipapi.co](https://ipapi.co) | IP-based geolocation fallback | Global |

---

## Tech stack

- **Plain HTML, CSS, vanilla JavaScript** — no framework, no build, no transpiler
- **Leaflet 1.9.4** — map rendering (loaded from unpkg CDN)
- **Google Fonts** — Major Mono Display, JetBrains Mono, Syne (loaded from CDN)
- **localStorage** — for saved locations
- **No backend, no database, no telemetry**

The entire app is one ~1,800 line HTML file. Everything fits.

---

## Browser support

Tested on recent versions of Chrome, Firefox, Safari, and Edge. Requires:
- Modern JavaScript (ES2020+)
- `fetch`, `Promise.all`, optional chaining
- CSS custom properties, `backdrop-filter`
- Leaflet's standard requirements

Not designed for IE or browsers older than ~2021.

---

## Customization

Every visual choice is driven by CSS variables at the top of the `:root` block:

```css
:root{
  --bg-0:#05060a;        /* deepest background */
  --bg-1:#0a0d14;        /* panel background */
  --accent:#7af5ff;      /* primary cyan accent */
  --accent-2:#ff5b8a;    /* pink accent */
  --accent-3:#ffd84d;    /* yellow accent */
  --warn:#ff7a3c;        /* warning orange */
  --danger:#ff2d55;      /* alert red */
  --good:#3affb1;        /* good/safe green */
  ...
}
```

Tweak these to retheme the entire app. Fonts are imported at the top of `<head>` — swap them out the same way.

The radar's default zoom (`9`) and max zoom (`10`) are in `initOrUpdateMap`. The `maxNativeZoom: 8` on the radar tile layer lets Leaflet upscale tiles past their source resolution if you want to zoom tighter.

---

## Known limitations

- **NWS alerts are US-only.** Outside the US, the alerts panel just stays empty — Open-Meteo handles forecast data globally, but severe weather alert standards vary by country and there's no universal free feed.
- **Storm cell layer ≠ live lightning strikes.** The toggle samples a 7×7 grid for active thunderstorm conditions (WMO codes 95/96/99). Real strike-by-strike data requires a paid API (Vaisala, Earth Networks) or unstable auth-token-rotated public sources (Blitzortung) that don't work from static HTML.
- **No ISS pass predictions.** The free ISS API only gives current position; pass predictions need an API key (n2yo). The stargazing panel shows everything else but skips this.
- **Geolocation on `file://` URLs varies by browser.** Some browsers restrict it entirely; Chrome on Linux throws warnings about Google's geolocation service. Use the launcher script or any local web server to avoid this.
- **Pollen mold count is derived, not measured.** CAMS provides pollen but not mold spores; the mold cell uses a heuristic combining humidity and recent rain. Treat it as an estimate.
- **Pressure trend is calculated from forecast data**, not actual barometer measurements; it's a rough indicator.

---

## License

MIT — do whatever you want with this. Attribution appreciated but not required.

The underlying data sources have their own terms; check each provider's docs if you're using this commercially or at scale.

---

## Disclaimer

This tool is provided as-is, for general informational use only. No forecast is 100% accurate, and weather data is best-effort across multiple sources.

**Do not use this tool for life-safety decisions.** For severe weather, hurricane evacuation, aviation, marine, or any situation where lives or significant property may be at risk, always consult official sources (NWS, NOAA, your local meteorological agency, NOAA Weather Radio).

---

## Contributing

This started as a personal project, but PRs are welcome. Some ideas if you want to extend it:

- Wildfire / smoke layer (NASA FIRMS)
- Hurricane tracker (NOAA NHC active storm cones)
- Marine conditions (wave height, swell direction)
- USGS earthquake feed
- USGS streamflow / flood gauges
- Year-to-date precipitation vs. normal
- "On this day in history" climate comparison
- Headache / migraine pressure tracker
- Custom alert thresholds with browser notifications
- Multi-location comparison view
- Time-machine view (historical date scrubbing)

---

## Acknowledgments

Built with weather data from NOAA, the National Weather Service, Open-Meteo, RainViewer, OpenStreetMap, and others. Map styling from Carto. Fonts from Google Fonts.
