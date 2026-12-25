# A column that is not what its name suggests

**Statcast's `delta_run_exp` should not be used as a change in run expectancy.**

Run expectancy is the average number of runs that score in the rest of an inning, given the runners and outs. The change in it, plus any runs that scored, is the usual way to value a play.

## The clue

A solo home run leaves the bases empty and the outs unchanged. The situation before and after is the same, and one run scored. Its value is therefore exactly 1, whatever the number of outs.

| Play | `delta_run_exp` | Value by definition |
|---|---|---|
| Solo home run, no outs | 1.10 | 1.00 |
| Solo home run, two outs | 2.59 | 1.00 |

A two-out grand slam gets 1.15, less than a two-out solo home run. The values are consistent within each situation, so this looks like a different formula, not an error in the rows. Added up by plate appearance, the column correlates 0.85 with values from my own table.

## Checking my own table

A second table was counted separately from Retrosheet's play-by-play, with the same definition and no shared code. The limits were set first: every cell within 0.02 runs, and 0.005 on average.

| Season | Plate appearances (same in both) | Largest gap in any cell |
|---|---|---|
| 2023 | 165,934 | 0.005 runs |
| 2024 | 164,326 | 0.006 runs |
| 2025 | 164,948 | 0.013 runs |

## Limits

- 2026 uses the same code but was not checked, because Retrosheet had not released it.
- I do not know the formula behind the Statcast column. I only show that it does not behave like a run-expectancy change.

**The lesson: test a column against a case where you already know the answer.**
