# Validation

Every metric is compared with a public source, for players with at least 50 plate appearances or 20 innings. Each metric has a set tolerance. These results are from 23 November 2026.

| Tier | Metrics | Reference | Comparisons | Within tolerance |
|---|---|---|---|---|
| 1. Counting statistics | 20 | MLB StatsAPI, Retrosheet | 97,954 | 100% |
| 2. Basic rates (AVG, OBP, SLG, ERA, WHIP and others) | 6 | MLB StatsAPI | 12,900 | 100% |
| 3. Statcast measures | 18 | Baseball Savant | 75,426 | 99.39% to 99.50% by season |
| 4. Linear weights (wOBA, FIP) | 2 | MLB StatsAPI | 4,311 | 99.91% to 100% by season |
| 5. Adjusted (wRAA, wRC, wRC+) | 3 | MLB StatsAPI | 6,417 | 99.94% to 100% by season |
| **Total** | | | **197,008** | **99.8%** |

## The 421 that missed

| Status | Count | Meaning |
|---|---|---|
| Explained | 274 | The cause was verified, usually by reproducing the source's own method |
| Attributed | 147 | There is evidence for a cause but no public proof. Only Savant's modeled metrics can have this status |
| Open | 0 | Treated as a bug until shown otherwise |

"Attributed" is not the same as solved, so I do not say that every difference is explained.

## What this does not prove

- MLB StatsAPI and Statcast both come from MLB. Agreement shows that my ingestion, joins and formulas are right, not that MLB's own record is.
- Retrosheet is compiled separately, but it appears to reconcile modern seasons with the official record. It is not a blind second count, and its 2026 season was not yet available.
- Players below the minimums are not in these figures.

## The question box

"Unseen" means that the system had not been built with those questions in view.

| Set | Questions | Language model on governed metrics | Language model alone, no data |
|---|---|---|---|
| Factual questions used in development | 15 | 93% | 7% |
| Unseen, first set | 30 | 53% | 0% |
| Unseen, second set | 30 | 77% | 10% |

These sets are small, and the unseen ones were graded by the same AI assistant that helped build the system. **On both unseen sets, every correct result was a correct refusal:** the question needed data or a model that the platform did not have at the time, and it said so instead of inventing an answer. These scores show restraint. They do not show that it answered new questions well.
