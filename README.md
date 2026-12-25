# MLB Analytics

An independent baseball analytics platform I built on four seasons of public MLB data. It takes raw pitch data through a tested warehouse to player pages, scouting views, forecasts and a question box that answers in plain English.

This repository holds the findings, the methods and the validation results. The application code is private.

*An independent, non-commercial project. Not affiliated with or endorsed by Major League Baseball or any club.*

## In numbers

| | |
|---|---|
| Data | 2.86 million pitches and 9,718 regular-season games, 2023 to 2026 |
| Checked against public sources | 197,008 comparisons, 99.8% within tolerance. [How, and what missed](docs/validation.md) |
| Cost to run | $0, on free tiers |

## Findings

**[1. Can I beat Savant's xwOBA?](analyses/01-expected-woba.md)** At describing contact, yes: 13% lower error on a season the model had never seen. At predicting the next season, no.

![Error per batted ball in 2026: league average 0.577, Savant 0.428, this model 0.372. Lower is better. Correlation with next season: this model 0.571, Savant 0.595. Higher is better.](images/xwoba.svg)

**[2. A column that is not what its name suggests.](analyses/02-run-expectancy.md)** Statcast's `delta_run_exp` gives a two-out solo home run 2.59 runs. A run-expectancy change would be exactly 1.

**[3. A simple projection matched machine learning.](analyses/03-projections.md)** For hitters' rates, a weighted average of past seasons did as well as or better than every learned model I tested.

**[4. Do hot hitters cool off?](analyses/04-results-and-contact.md)** Of 73 hitters whose results ran far ahead of their contact, 85% declined the next season. Among similar hitters without the gap, 67% did.

## How it is built

```mermaid
flowchart LR
  A[Statcast, MLB StatsAPI,<br>Retrosheet, Chadwick] --> B[Parquet files] --> C[dbt models<br>and tests] --> D[(DuckDB)]
  D --> E[Validation<br>reports]
  D --> F[Machine learning<br>XGBoost, LightGBM]
  D --> G[Governed metrics<br>MetricFlow]
  F --> H[Streamlit app]
  G --> I[Question box] --> H
  D --> H
```

| Area | Tools |
|---|---|
| Data and modeling | Python, SQL, Polars, dbt, DuckDB, MetricFlow |
| Machine learning | XGBoost, LightGBM, scikit-learn, SHAP |
| Questions in plain English | Tested query templates first, then language models with a second model checking the numbers |
| App and automation | Streamlit, Plotly, GitHub Actions |

Decisions that shaped it, with what each one cost, are in [docs/decisions.md](docs/decisions.md).

## How I worked

I built this with Claude Code as a coding assistant. I set the goals and the rules, approved the decisions, and kept a dated log of them. Every published number is checked against an outside source or a held-out season.

## Data

No data files are included here. Sources, notices and limits are in [DATA_SOURCES.md](DATA_SOURCES.md).

## Contact

Questions about the methods, or want a walkthrough? Reach me through [my GitHub profile](https://github.com/Vikhyat-2001).
