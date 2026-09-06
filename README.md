# Meteor Impact Simulator — demo bundle

This repository is a **desktop** Tkinter app (not a website). Sources live in `websiterepo/`.

It is the same classroom impact simulator as `meteor_v12`: pick an asteroid, run IMPACT, inspect province casualties, the seismic map, and a humanitarian needs plan.

## Run

```bash
cd websiterepo
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python meteor_v12.py
```

Optional data files in `websiterepo/`:

- `neo_feed.csv` — NASA near-Earth object presets
- `turkey_map.gif` — Seismic Map background (add next to the script if you have it)

## Refresh NASA asteroid data

```bash
cd websiterepo
export NASA_API_KEY=your_key   # free key from api.nasa.gov
python neo_fetch.py
```

Without `NASA_API_KEY` the fetcher uses NASA’s `DEMO_KEY` (strict rate limits). The feed window is at most 7 days (`NEO_START` / `NEO_END`).

## Build a Windows exe

```bash
cd websiterepo
pip install pyinstaller
pyinstaller meteor_app.spec
```

## Notes

- Casualty and crater numbers are teaching estimates, not real impact physics.
- The Seismic Map treats a drag as a pan; a short click selects a city.
- Needs Planner can export a CSV.
- The province table lists the worst-hit cities first after IMPACT.
