# Raipur Airbnb scouting report

[Open the interactive report](https://goleprateek.github.io/raipur-airbnb-scouting/)

A November 2026 snapshot of 59 Raipur short-term rental listings grouped into ten scouting areas. Filter by area, property type or bedroom count, sort financial metrics, and follow Airbnb and approximate map links. AirROI figures are estimated gross revenue, not profit; map pins are not verified addresses. The Airbnb audit column distinguishes current page evidence from unverified AirROI classifications.

## Files

- `airroi_raipur_listings.csv`: source-linked analytical dataset and audit evidence.
- `raipur_map_pins.json`: AirROI map marker snapshot.
- `build_report.py`: standard-library report generator (Python 3).
- `raipur_scouting_report.html`: standalone report for offline use.
- `docs/index.html`: identical report served by GitHub Pages.

## Update and publish

Edit the CSV, review any narrative affected by the changes, then run `python3 build_report.py`. Open the generated report in a browser and verify row counts, filters and source links. Commit the data, generator changes and both generated HTML files. Pages deploys from `main` → `/docs` on push. There is no server, API key or live data refresh.
