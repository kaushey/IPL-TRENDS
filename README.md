# IPL Pulse 🏏

An interactive Power BI dashboard analyzing 15 seasons of Indian Premier League (IPL) cricket, from 2008 to 2022 — covering match results, team performance, and ball-by-ball player statistics.

## Overview

IPL Pulse turns two large historical datasets (950+ matches and 225,000+ ball-by-ball deliveries) into a single interactive report, letting you explore team head-to-heads, top run-scorers and wicket-takers, toss impact on match outcome, venue-wise trends, and season-by-season performance — all through slicers and drill-down visuals instead of static charts.

## Dashboard Highlights

- **Season & team filters** — slice every visual by season (2008–2022) or team using interactive filters
- **Orange Cap / Purple Cap tracking** — top run-scorers and top wicket-takers per season
- **Match outcome analysis** — toss decision (bat/field) vs. win rate, margin of victory (runs/wickets), and super over frequency
- **Venue & city insights** — matches hosted, home-ground advantage patterns
- **Ball-by-ball breakdowns** — boundaries (fours/sixes), extras, and scoring patterns at the delivery level
- **Team branding** — official team logos and imagery integrated into the report for a polished look

## Data Sources

| File | Description | Rows |
|---|---|---|
| `dataset/ipl_matches_2008_2022.csv` | Match-level data: teams, venue, toss, result, player of the match, umpires | ~950 |
| `dataset/ipl_ball_by_ball_2008_2022.csv` | Delivery-level data: batter, bowler, runs, extras, wickets, dismissal type | ~225,000 |

Data covers all IPL seasons from 2008 through 2022.

## Tech Stack

- **Power BI Desktop** — data modeling, DAX measures, and report visuals
- **Power Query (M)** — data cleaning and transformation from raw CSVs
- **DAX** — calculated measures for aggregates like strike rate, economy, win %, and season leaders

## Project Structure
```
IPL-Pulse/
├── IPL Pulse.pbix          # Main Power BI report file
├── dataset/
│   ├── ipl_matches_2008_2022.csv
│   └── ipl_ball_by_ball_2008_2022.csv
├── assets/                 # Team logos, icons, and background images used in the report
├── LICENSE
└── README.md
```

## Getting Started

1. Install [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (Windows only).
2. Clone this repo.
3. Open `IPL Pulse.pbix` in Power BI Desktop.
4. If prompted, update the data source file paths to point to the local `dataset/` folder.

## Possible Improvements
- Publish to Power BI Service for a shareable web-based dashboard
- Add player career trend pages (career strike rate/economy over time)
- Extend the dataset with post-2022 seasons

## License
MIT — see [LICENSE](LICENSE). Match data is sourced from publicly available IPL statistics for educational/analytical use.
