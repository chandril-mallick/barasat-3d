# Barasat 3D — Interactive City Map for Builders

Real OpenStreetMap building outlines of Barasat (2×2 miles, 12,492 buildings, 1,870 roads)
raised into an interactive 3D city with Three.js.

## Features
- Buildings grow from the centre over 8 seconds (Replay button)
- Night mode: dusk sky, lit windows, street lights, tower beacons, glowing screens
- 20-second camera tour with captions + Record button (downloads WebM video)
- Colour-coded project pins (green / yellow / red by price) — sample pins, replace with real listings
- Builder packages panel with WhatsApp CTA

## Data
Fetched from OpenStreetMap via Overpass API (bbox around Barasat Junction).
Heights use OSM `height` / `building:levels` where present, otherwise estimated by building type.
Map data © OpenStreetMap contributors (ODbL).

## Run
Any static server: `npx serve .` — deployable as-is on Vercel (static, no build).
