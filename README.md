# FlightFinder

Track any flight from your browser. Type a flight code like **SQ321** and see the plane live on a map, plus links to its full status, schedule and gate.

Live at: https://saisajiv.github.io/FlightFinder/

## How it works

- **Live position** comes from a snapshot this repo refreshes every 15 minutes
  (`.github/workflows/live-snapshot.yml`): a GitHub Action fetches live aircraft
  positions from [OpenSky Network](https://opensky-network.org/) (worldwide), or
  from [adsb.lol](https://api.adsb.lol/) around Singapore, Bangkok, Hong Kong,
  Delhi and Dubai if OpenSky is unreachable, and publishes a compact
  `data/live.json` to the `data` branch. The page reads that file — no API key,
  no sign-in, and no CORS problems, since it is just a file in this repo.
- A plane only shows while it is in the air and inside receiver coverage, so
  long flights over the ocean may not appear. Positions are up to ~15 minutes
  old; the page says when the snapshot was taken.
- **Full status, schedule & gate** open on FlightAware, Flightradar24 and Google
  — the page builds those links from the flight code you type (and the date you
  pick).
- The map is [Leaflet](https://leafletjs.com/) with OpenStreetMap tiles. The plane
  marker follows the aircraft and leaves a trail.

## Files

- `index.html` — the whole app (single file)
- `.github/workflows/live-snapshot.yml` — the snapshot job
- `logo.png`, `icon-192.png`, `icon-512.png`, `apple-touch-icon.png`, `manifest.json` — share preview + Add to Home Screen

Built by Muse for Saisajiv.
