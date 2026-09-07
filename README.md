# Meteor demo (desktop bundle)

This repository is a **desktop** copy of the Meteor Impact simulator (Tkinter), not a website. The runnable sources live in `websiterepo/`.

## Run

```bash
cd websiterepo
python -m venv .venv
pip install -r requirements.txt
python meteor_v12.py
```

Optional: `pip install pillow` for the Turkey map in Seismic Map.

## NASA close approaches

From `websiterepo/`:

```bash
python neo_fetch.py
python neo_fetch.py --api-key YOUR_KEY --start 2026-09-07 --end 2026-09-10
```

Defaults to today through today+3 days (NASA NeoWs allows at most 7). Use `NASA_API_KEY` rather than hard-coding a key. **Load NASA CSV** then **Filter presets** to find a body in a long list.

## What the buttons do

- **IMPACT** — energy, crater, 81-city table (click headings to sort; export CSV).
- **Seismic Map** — pan/zoom the map; click a city (without dragging) for rings.
- **Needs Planner** — tents/water/calories; **Save CSV**.
- **HOW DOES IT ALL WORK?** — short explanation of the demo math.

`meteor_app.spec` is the PyInstaller recipe if you want a standalone executable.
