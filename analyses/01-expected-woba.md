# Can I beat Savant's xwOBA?

**At describing what happened, yes. At predicting the next season, no.**

Expected wOBA (xwOBA) estimates what a batted ball deserved, given how it was hit. Baseball Savant's version uses exit velocity and launch angle, with sprint speed on some balls. I wanted to know whether more information about the contact would help.

## Method

- The model estimates the chance of an out, single, double, triple and home run, then applies that season's official wOBA weights.
- Inputs: exit velocity, launch angle, direction for balls hit in the air, whether it was a bunt, batter side, and sprint speed.
- Left out on purpose: where the ball was fielded and how far it traveled. They are recorded after the play. Including them cut the 2025 error to 0.258, which looks excellent and is a leak.
- Trained on 2023 and 2024, tuned on 2025, scored once on 2026.

## Describing 2026

123,375 batted balls that Savant also covers.

| Model | Error per ball (RMSE, lower is better) | Correlation with hitters' actual results |
|---|---|---|
| League average | 0.577 | 0.03 |
| My model with Savant's main inputs only | 0.428 | 0.827 |
| Savant's xwOBA | 0.428 | 0.835 |
| **My model** | **0.372** | **0.876** |

## Predicting 2026 from 2025

296 hitters with at least 100 batted balls in both seasons.

| 2025 measure | Correlation with 2026 wOBA on batted balls (higher is better) |
|---|---|
| Actual wOBA | 0.505 |
| My model | 0.571 |
| My model with Savant's main inputs only | 0.591 |
| Savant's xwOBA | 0.595 |

The gap to Savant is -0.025, with a 95% interval from -0.060 to +0.008. That is within noise, but there is no sign that my version is better. Both predict better than raw results.

## Why, and a guess that failed

Direction made the difference in both tables. It lowered the error from 0.428 to 0.372, and it also lowered the year-ahead correlation.

My first explanation was the ballpark: a pulled fly ball is a home run in one park and an out in another, and the model did not know the park. So I added the park and tested again on two pairs of seasons.

| Correlation with the next season | Without the park | With the park | Savant |
|---|---|---|---|
| 2024 to 2025 (303 hitters) | 0.596 | 0.590 | 0.618 |
| 2025 to 2026 (296 hitters) | 0.571 | 0.564 | 0.595 |

The park did not help, so I did not adopt it. The cause is still open. Knowing which park is a blunt measure, and the distance and height of the fence in the ball's direction might do better.

## Limits

- Savant led in both pairs of seasons I tested, but two pairs are not many.
- Sprint speed is the value for the same season, as Savant uses it.
- The model is weakest between 30 and 40 degrees of launch angle.

**Use this model to ask what a ball deserved. Use Savant's to ask what a hitter will do next year.**
