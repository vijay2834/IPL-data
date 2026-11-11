# 🏏 IPL Ball-by-Ball Dataset (2008–2019)

Match-level and ball-by-ball data for **12 Indian Premier League seasons**.

| File | Rows | Description |
|---|---|---|
| `matches.csv` | 756 | One row per match: season, city, date, teams, toss winner and decision, result, winner, margin, player of the match, venue, umpires |
| `deliveries.csv` | 179,078 | One row per ball: innings, over, ball, batsman, non-striker, bowler, runs (batsman, extras by type, total), dismissal kind, fielder |

Join key: `deliveries.match_id` = `matches.id`.

## Used in

➡️ **[CricUpbeat-Analysis](https://github.com/vijay2834/CricUpbeat-Analysis)**, an interactive Streamlit dashboard built on this data. It covers batsman, bowler and fielder analytics, powerplay and score analysis, a fantasy XI, and a logistic-regression win predictor.

## Quick start

```python
import pandas as pd
matches = pd.read_csv("matches.csv")
balls = pd.read_csv("deliveries.csv")
top_scorers = balls.groupby("batsman")["batsman_runs"].sum().nlargest(10)
```

Source: public IPL data from Kaggle ("IPL Data Set").
