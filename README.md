# Wildfire Detection from Satellite Data (v2)

![Python](https://img.shields.io/badge/Python-3.11%2B-3776AB?logo=python&logoColor=white)
![Django](https://img.shields.io/badge/Django-5.x-092E20?logo=django&logoColor=white)
![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)

A Django app that downloads NASA FIRMS (VIIRS) heat detections for the
Uttarakhand region, groups them into events, flags possible static heat
sources, enriches them with weather and land-cover data, scores fire risk
with a machine-learning model, and shows the results on web dashboards.

**Live demo:** https://dev-p-riya.github.io/wildfire-v2.html
(browser demo of the core idea; this repository is the full Django app)

## Overview

Satellite heat detections arrive as individual points. This project turns
them into something interpretable: nearby detections are grouped into
events, repeated heat at the same spot is flagged as a possible static
source, weather and land-cover context is attached, and a machine-learning
model scores fire risk for grid cells — all browsable through Django
dashboard pages.

## Architecture

```text
NASA FIRMS (VIIRS) ── ingest_firms ──▶ Hotspot records (SQLite)
                                            │
                                     group_events
                                            ▼
Weather / land cover ─────────────▶ Fire events (flagged, ranked)
                                            │
                          build_dataset ──▶ train_model ──▶ score_risk /
                                                            score_live
                                            ▼
                              Django dashboards (events, risk, live)
```

- `config/` — Django project settings (environment-driven, see below).
- `detection/` — models, FIRMS parsing (`firms.py`), event grouping
  (`analysis.py`), weather (`weather.py`), land cover (`landcover.py`),
  ML modelling (`modeling.py`), views and templates.
- `detection/management/commands/` — the data pipeline steps, run
  individually from the command line.

## Features

- **FIRMS ingestion** — download VIIRS active-fire detections for a
  configurable region bounding box.
- **Event grouping** — cluster nearby detections into fire events and flag
  likely static heat sources (industry, etc.).
- **Weather + land cover** — attach weather observations and land-cover
  class to events and grid cells.
- **Risk scoring** — train a gradient-boosting model on historical
  cell-days and score current/live risk.
- **Dashboards** — map/list views for events, risk scores and live hotspots.

## Setup

Requires Python 3.11+.

```bash
git clone https://github.com/dev-p-riya/wildfire-detection-v2.git
cd wildfire-detection-v2
python -m venv .venv
```

Activate the virtual environment:

- Linux/macOS: `source .venv/bin/activate`
- Windows (PowerShell): `.venv\Scripts\Activate.ps1`
- Windows (cmd): `.venv\Scripts\activate.bat`

Then:

```bash
pip install -r requirements.txt
cp .env.example .env   # Windows: copy .env.example .env
```

Edit `.env` and set at least `DJANGO_SECRET_KEY` and `FIRMS_MAP_KEY`
(see the table below).

```bash
python manage.py migrate
python manage.py ingest_firms
python manage.py group_events
python manage.py runserver
```

Open http://127.0.0.1:8000/ in your browser.

## Environment variables

| Variable | Required | Default | Purpose |
|---|---|---|---|
| `DJANGO_SECRET_KEY` | Yes | — | Django secret key. Generate one, never commit it. |
| `DJANGO_DEBUG` | No | `false` | `true` only for local development. |
| `DJANGO_ALLOWED_HOSTS` | No | `localhost,127.0.0.1` | Comma-separated allowed hostnames. |
| `FIRMS_MAP_KEY` | For ingestion | — | NASA FIRMS API key (free from the FIRMS website). |
| `REGION_BBOX` | No | `77.5,28.7,81.1,31.5` | Region box: `min_lon,min_lat,max_lon,max_lat`. |

## Useful management commands

```bash
python manage.py ingest_firms    # download FIRMS detections
python manage.py group_events    # group detections into events
python manage.py fetch_weather   # fetch weather for cells/days
python manage.py build_dataset   # build ML training dataset
python manage.py train_model     # train the risk model
python manage.py score_risk      # score risk for grid cells
python manage.py refresh_live    # refresh live hotspots
python manage.py score_live      # score live risk
python manage.py backfill        # backfill historical data
python manage.py check_live      # sanity-check live data
```

Run `python manage.py <command> --help` for each command's options.

## Tests

```bash
python manage.py test
```

## Limitations

- Detections are heat anomalies, not confirmed fires.
- It cannot yet separate forest fires from farm or industrial heat reliably.
- Grouping limits and priority weights are hand-chosen and not validated.
- Cloud, smoke and satellite pass times mean some fires are missed.
- Risk scores are experimental and must not be used for emergency decisions.

## Data sources

- NASA FIRMS (VIIRS active fire data)
- Weather and land-cover data fetched by the management commands above;
  check each command's source for provider terms before redistributing data.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md).

## Licence

MIT — see [LICENSE](LICENSE).
