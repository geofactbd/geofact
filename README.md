# GeoFact

Live site: https://geofactbd.github.io/geofact/

Maps, science and geography for students in Bangladesh, South Asia and the world.

A static site (no build step): `index.html` plus `countries-50m.json` (Natural Earth borders via world-atlas).
Live data comes from Open-Meteo (weather, air quality, river flow) and USGS (earthquakes); if a feed can't load, the page shows clearly marked sample data.

Run locally: `python3 -m http.server` and open http://localhost:8000.

## Adding a video

Open `videos.json` on GitHub, click Edit, and add a block like this (commas between blocks):

```json
{
  "youtube": "https://youtu.be/VIDEO_ID",
  "title": "Video title",
  "subject": "Rivers & floods",
  "map": "flood",
  "minutes": 6,
  "summary": "One line about the video.",
  "article": ["First paragraph of the script.", "Second paragraph."]
}
```

Subjects: Weather & climate, Rivers & floods, Earthquakes & plates, Oceans & sea level, Air & health, Space & night Earth.
Maps: weather, rain, temp, humid, air, flood, quake, sea, enso, hazards, night.

## Languages

UI text lives in `i18n.json` (Hindi, Urdu, Arabic, French, German, Spanish); Bangla is inline in `index.html`. Urdu and Arabic switch the page to right-to-left.
