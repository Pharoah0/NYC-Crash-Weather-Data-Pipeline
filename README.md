# NYC Motor Vehicle Crashes and Weather

Do New York City crashes rise when it rains? This project pulls 247,137 crash records and 24,840 hours of weather (January 2024 to October 2026) from public APIs, cleans them, joins them by hour and loads them into SQLite.

![Average crashes per hour, rainy vs. dry](images/rain_vs_dry.png)

## Findings

- **Rain is linked to slightly more crashes:** about 10.6 per hour when raining, against 9.8 when dry. The linear correlation with rainfall amount is close to zero (0.03).
- **Time of day matters far more than rain.** Crashes peak at 4 PM, with 15,385 over the period against 4,227 at 3 AM.
- **44% of crashes involved an injury.** In total, 145,752 people were injured and 692 killed.
- **Driver distraction is the top listed cause,** with 43,138 crashes, about three times the next factor (failure to yield).
- **Brooklyn has the most crashes** (71,935) and Staten Island the fewest (8,424). These are raw counts, not adjusted for population or traffic.

![Top contributing factors](images/contributing_factors.png)

## Pipeline

1. **Extract:** page through the NYC Open Data API 50,000 rows at a time, in a stable order so no rows are skipped or repeated. Server errors (HTTP 500, 502, 503, 504) are retried with increasing waits.
2. **Clean:** standardize column names, dates and types, turn zero coordinates into missing values, and report what changed.
3. **Join:** match hourly crash counts to hourly weather.
4. **Load:** write both tables to SQLite and check the row counts.

## Limitations

- The rain comparison does not control for hour of day, season or traffic volume, so it does not show that rain causes crashes.
- One weather point in Lower Manhattan stands in for the whole city.
- 35,316 crashes (14%) have no borough recorded and are left out of the borough chart.
- The midnight hour has about twice as many crashes as 1 AM. Some of these may be crashes with an unknown time recorded as 00:00.

## Run it

```bash
pip install -r requirements.txt
jupyter notebook nyc_crash_weather_analysis.ipynb
```

No API key is needed. The notebook creates `crash_weather.db` and three CSV files, which are not stored in this repository. NYC updates crash records after the fact, so counts may differ slightly from the saved outputs.

## Data

- [NYC Open Data: Motor Vehicle Collisions - Crashes](https://data.cityofnewyork.us/d/h9gi-nx95)
- [Open-Meteo Historical Weather API](https://open-meteo.com/) (CC BY 4.0)

## About

Group project by a team of five at Baruch College (Fall 2026). I led the team: I set up the notebook, coordinated the work and kept the final version consistent.

Pharoah Evelyn
