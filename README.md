# Eurostepper

A Euroleague basketball web application: standings, live scores, box scores, shot
charts, team & player stats and rosters, plus derived analytics (power ratings,
lineups, player impact) and game predictions graded against Polymarket.

## Architecture

```
pipeline/   Python ingestion jobs: Euroleague API -> database
api/        FastAPI backend serving the database to the frontend
web/        Next.js (TypeScript + Tailwind) frontend
db/         API notes and the SQLite database
```

Data source: the official Euroleague API at `api-live.euroleague.net`
(see [db/API_NOTES.md](db/API_NOTES.md)).

Both development and the live site use SQLite (one file, `db/euroleague.db`).
The schema is written with SQLAlchemy to stay Postgres-compatible.

## Quick start

```bash
# 1. Ingest data (creates db/euroleague.db)
cd pipeline
python3 -m venv .venv && .venv/bin/pip install -r requirements.txt
.venv/bin/python -m euroleague_pipeline.ingest --season E2026   # 2026-27
.venv/bin/python -m euroleague_pipeline.ingest_details --season E2026
# Season awards are editorial (no API endpoint): data/awards.json -> database
.venv/bin/python -m euroleague_pipeline.seed_awards
# Keep the current season fresh and rebuild ratings, season simulations and
# predictions (cron nightly at 00:30 UK time; also re-applies awards):
./refresh.sh
# Polymarket prices and paper trades (cron every 15 minutes, at :13 :28 :43 :58):
.venv/bin/python -m euroleague_pipeline.market
# Injury list, read automatically from BasketballSphere (the API has no injuries;
# cron at 10:00, 14:00 and 17:00 UK time; see pipeline/INJURY_UPDATES.md):
.venv/bin/python -m euroleague_pipeline.injury_feed
# Live scores on game nights, and results minutes after the final buzzer
# (cron every minute; most runs find no game on and exit at once):
.venv/bin/python -m euroleague_pipeline.live

# 2. Run the API (http://localhost:8000)
cd ../api
../pipeline/.venv/bin/uvicorn main:app --reload

# 3. Run the frontend (http://localhost:3000)
cd ../web
npm install && npm run dev   # development, hot reload
./serve.sh                   # production: type check, build, (re)start on :3000
```

## Backups

`pipeline/backup.sh` (weekly from cron, Sundays 03:00) makes a consistent
online copy of the database, checks its integrity, gzips it to
`~/backups/euroleague/` and keeps the last four.

Restore: stop the API, then
`gunzip -c ~/backups/euroleague/euroleague-YYYY-MM-DD.db.gz > db/euroleague.db`.
To rebuild from scratch instead, re-run the ingest steps for each season and
`seed_awards`; everything else comes from the API.
