# WILDFIREXPLR

**Global Multi-Agency Fire & Environmental Intelligence Dashboard**

High-end operational dashboard for tracking wildfire activity worldwide. Built in the style of a NASA / NWS mission-critical operations floor with real-time multi-source data fusion.

Inspired by [firemap.live](https://www.firemap.live) mapping capabilities (satellite hotspot age-fading, authoritative status layers, multi-sensor thermal detections) while retaining a professional multi-panel Golden Layout command-center UI.

## Live Data Sources

| Source | What it provides | Update cadence |
|--------|------------------|---------------|
| **NIFC WFIGS** | Authoritative US interagency wildfire incident locations + current perimeters (GeoJSON) | Near real-time (agency reports) |
| **NASA FIRMS** | Global VIIRS (Suomi NPP + NOAA-20) + MODIS thermal hotspots with FRP, confidence, age-based styling | ~3 h latency, 24 h window |
| **NASA EONET** | Global open wildfire events | Continuous |
| **CAL FIRE** | California active incidents (GeoJSON) | Frequent during fire season |
| **NWS** | Red Flag Warnings & fire-weather alerts | Continuous |
| **EPA AirNow** | Regional AQI / smoke impact metrics | Hourly |

Additional references used for design & coverage goals:
- https://fire.data.nesdis.noaa.gov/map/ (NOAA NESDIS Wildland Fire Data Portal)
- https://wfca.com/fire-map
- https://firms.modaps.eosdis.nasa.gov/

## Features

- **Golden Layout** resizable multi-panel ops floor (map + incident list + NWS alerts + analytics + FIRMS/EONET + AirNow)
- Leaflet dark basemap (Esri World Dark Gray — no API key) with worldCopyJump for global navigation
- Satellite hotspots rendered with **age-fading + FRP sizing** (newer / higher power = larger & brighter, matching firemap.live visual language)
- Real NIFC perimeter polygons joined by IrwinID
- CAL FIRE isolation mode
- State filter, enable/disable layers, NORAD-style CRT scanline mode
- Auto-refresh every 120 s with visual countdown ring
- Detailed popups, click-to-fly, metrics modal, Chart.js national acreage/containment view

## Quick Start (GitHub Pages)

1. Fork or clone this repo: `https://github.com/jasonsaro-ops/wildfirexplr`
2. Enable **GitHub Pages** (Settings → Pages → Deploy from branch `main` / root)
3. Open the published URL

No build step required — pure static HTML/JS/CSS with CDN libraries.

### Local

```bash
# any static server
npx serve .
# or
python -m http.server 8080
```

## API Keys (optional)

The dashboard works with public FIRMS CSV feeds. Optional keys are embedded for higher-rate area queries and AirNow:

- `FIRMS_MAP_KEY` — free from https://firms.modaps.eosdis.nasa.gov/api/map_key/
- `AIRNOW_API_KEY` — free from https://docs.airnowapi.org/

Replace the constants at the top of `app.js` with your own if the public endpoints rate-limit.

## File Structure

```
wildfirexplr/
├── index.html      # Layout, styles, fonts, Golden Layout + Leaflet shells
├── app.js          # All data fetch, map, panels, state, and interactions
└── README.md
```

## Notes & Limitations

- Global FIRMS can return thousands of points; the UI caps rendered markers (~800) for performance and prioritizes high-FRP / recent detections.
- WFIGS / NIFC coverage is United States interagency. International authoritative points come via EONET + FIRMS.
- Perimeters are US-only (NIFC). Outside the US you will primarily see satellite hotspots and EONET events.
- Always cross-check with official agency sources before operational decisions. This is a situational-awareness tool.

## License

Open for public use. Data remains under the respective agency terms (NASA, NIFC, NOAA, CAL FIRE, EPA).

---

**WILDFIREXPLR** — Global fire intelligence, NASA-grade front end.
