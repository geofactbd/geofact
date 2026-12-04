# GeoFact

Live site: https://geofactbd.github.io/geofact/

Maps, science and geography for students in Bangladesh, South Asia and the world.

A static site (no build step): `index.html` plus `countries-50m.json` (Natural Earth borders via world-atlas).
Live data comes from Open-Meteo (weather, air quality, river flow) and USGS (earthquakes); if a feed can't load, the page shows clearly marked sample data.

Run locally: `python3 -m http.server` and open http://localhost:8000.
