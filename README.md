# FlightFinder

Track any flight from your browser. Type a flight code like **SQ321** and see the plane live on a map, plus links to its full status, schedule and gate.

Live at: https://saisajiv.github.io/FlightFinder/

## How it works

- **Live position** comes from the [OpenSky Network](https://opensky-network.org/) (free, no sign-in). A plane only shows while it is in the air — before takeoff or after landing it says "Not in the air right now".
- **Full status, schedule & gate** open on FlightAware, Flightradar24 and Google — the page builds those links from the flight code you type (and the date you pick).
- The map is [Leaflet](https://leafletjs.com/) with OpenStreetMap tiles. The plane marker follows the aircraft and leaves a trail; the position refreshes every 30 seconds while you are tracking a flight.

## Files

- `index.html` — the whole app (single file)
- `logo.png`, `icon-192.png`, `icon-512.png`, `apple-touch-icon.png`, `manifest.json` — share preview + Add to Home Screen

Built by Muse for Saisajiv.
