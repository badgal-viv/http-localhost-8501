# Savanna Fresh branch app (BIT 2401 capstone demo)

Synthetic data: 10 of the 50 branches, 182 trading days to 21 Dec 2026.

## Run it on Windows
1. Install Python 3.11+ from python.org. Tick "Add Python to PATH".
2. Extract the zip.
3. Double-click `run_demo.bat` (first run needs internet for packages).
4. Opens in your browser. If not, go to http://localhost:8501

## Put it online (free link for the panel)
1. Push to a public GitHub repo — leave out the `data/` folder.
2. Sign in at share.streamlit.io, pick the repo, set main file to `app.py`, deploy.

## Two-minute demo script
1. **Home, Nakuru branch manager.** Spoilage jumped 12.3 → 20.3%, cold room at 11.3 °C. Open "SMS preview" to show the alert text and deep link.
2. **Investigate.** Bananas drove the rise. Toggle "Show the SQL" briefly, then record a decision.
3. **Forecast.** Tomatoes: today's suggested order, accuracy vs repeat-last-week.
4. **Kisumu manager** (drop-down in the green bar). Nakuru vanishes — including the decision just recorded.
5. **Operations director → Investigate.** Company average barely moved (11.6 → 11.9%); Nakuru is hidden in the noise.

## Mapping to the report
| Report section | File |
|---|---|
| Bronze / Silver / Gold (§ 2.2) | `sql/` |
| Star schema, SCD2 farmer (§§ 3.1–3.4) | `sql/3_gold.sql` |
| Quality checks (§ 3.8) | `pipeline.py` |
| One definition per KPI (§§ 4.2–4.4) | `semantic/metrics.yml` |
| Metric queries + branch filter | `semantic_layer.py` |

## What's different from the report / known limits
- **Spoilage Rate** = cost spoiled ÷ cost received (report used qty spoiled ÷ qty available, which double-counts leftovers and mixes kg with litres).
- DuckDB on one machine stands in for the cloud lakehouse — no Airflow or dbt.
- Row access lives in `semantic_layer.py`, not the database. The role drop-down replaces a real login.
- Cold-room readings are a snapshot file, not a live feed.
- Decision log clears on page refresh.
- SMS is preview only — nothing sent.
- Forecast ignores holidays, promotions and weather.
- Nakuru's cold-room failure is planted on purpose; it demonstrates the app, not actual savings.

## Checks
`python pipeline.py` — rebuilds data, runs 8 quality checks.
`python test_app.py` — 13 checks: every screen × every persona, row-level access, decision filtering, SMS deep-link.

## Authorship
Name: [vivian nyambura karobio SCT221-D1-0066/2024]


