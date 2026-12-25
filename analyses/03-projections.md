# A simple projection matched machine learning

**For hitters' rates, a weighted average of past seasons did as well as or better than every learned model I tested.**

The simple method follows Tom Tango's Marcel: weight recent seasons more, pull toward the league average, adjust for age. Here the weights were learned from data.

## Method

Each season from 2005 to 2025 was predicted using only earlier seasons. The settings were fixed before any result was seen, and 2026 was scored once. Errors are weighted by playing time.

## Hitters: typical miss in wOBA, 2017 to 2025

| Method | Miss (lower is better) |
|---|---|
| **Weighted average (Marcel)** | **.0351** |
| Average of six methods | .0357 |
| LightGBM | .0363 |
| Random forest | .0364 |
| Ridge regression | .0371 |
| XGBoost | .0374 |
| Repeat last season | .053 |

On 2026 the weighted average was best again, at .0328.

## Where learned models helped

| Forecast | Best | Weighted average |
|---|---|---|
| Hitters' playing time, miss in plate appearances | LightGBM, 105 | 113 |
| Pitchers' FIP, miss | Average of six methods, 0.849 | 0.876 |

## Limits

- The differences between the top hitter methods are small.
- These are results for players with at least 100 plate appearances or 150 batters faced.

**Always include the simple method. Without it, LightGBM would have looked like a good answer here.**
