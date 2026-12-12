# Stara Zagora live overview

A one-page dashboard for Stara Zagora, Bulgaria: city events, public cameras, weather, air quality, planes overhead and nearby earthquakes, all on one dark map.

**Open it:** https://djrnorton.github.io/stara-zagora-dashboard/

## What's on it

| Panel | Source | Refresh |
|---|---|---|
| Street map | OpenStreetMap, shown dark (fallback Esri) | on demand |
| Outline map (works offline) | Natural Earth, built into the page | — |
| Cameras | Stara Zagora Municipality YouTube stream; Windy webcams in Stara Zagora, Kazanlak (2), Pavel Banya, Hut Mazalat and Dimitrovgrad | live video / photos every few minutes |
| Weather | Open-Meteo | 10 min |
| Air quality | Open-Meteo (Copernicus CAMS) | 15 min |
| Planes | adsb.lol (fallback OpenSky) | 15 s |
| Earthquakes | EMSC (fallback USGS) | 10 min |
| Events | Saved list from the city's culture calendar and local news, checked 12 Dec 2026 | manual |

The **Analyst details** switch (top right) shows coordinates, aircraft IDs and transponder codes, pollutant readings, quake depth and source, and feed diagnostics.

## Notes

- Live data only loads when the page is opened from its web address. App and file previews block outside connections; the page says so when that happens.
- The events list does not update itself. Replace `index.html` with a refreshed version to update it.
- Everything shown comes from public sources.
