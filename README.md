# Barasat 3D — Interactive City Map for Builders

Real Barasat in interactive 3D: satellite ground imagery, all 12,492 OpenStreetMap
building outlines with procedural windows/balconies/shopfronts, rooftop water tanks,
trees, moving traffic, landmark labels and a personalised project tower.

Live demo: https://barasat-3d.vercel.app

## Features
- **Realistic feel (v2):** Esri satellite ground drape, Bengal building colours,
  believable heights by footprint, facade shader (windows, balcony rails, ground-floor
  shop signs/shutters), lit windows at night, rooftop tanks + AC units, instanced
  trees, moving cars/buses on major roads, gradient sky with sun, drifting clouds,
  ACES tone mapping and soft shadows
- **Builder studio:** type project name / price / BHK — the golden tower, signboard
  and pin update live; "Place my project" drops the tower on the exact plot;
  WhatsApp CTA carries the personalised project details
- **Views:** Overview, Barasat Junction, Champadali, Street level, Hridaypur, Dakbunglow
- Buildings grow from the centre over 8 seconds (Replay)
- Night mode: dusk sky, lit windows, street lights, tower beacons, glowing screens
- 20-second camera tour with captions + Record button (downloads WebM)
- Colour-coded sample project pins (replace with real listings) + landmark labels

## Data
OpenStreetMap via Overpass (bbox around Barasat Junction); imagery © Esri, Maxar,
Earthstar Geographics. Heights use OSM where present, otherwise estimated by footprint.
Map data © OpenStreetMap contributors (ODbL).

## Run
Any static server: `npx serve .` — deployable as-is on Vercel (static, no build, free tier).
