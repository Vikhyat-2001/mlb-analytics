# Decisions that shaped the project

**Validate before showing.** No statistic appears in the app until it has been compared with a public source. This slowed every new feature. It also found differences in the sources themselves, such as [`delta_run_exp`](../analyses/02-run-expectancy.md).

**Respect the sources' terms.** Baseball Reference prohibits automated collection, so I dropped it, along with OPS+ and ERA+. FanGraphs' terms were unclear, so I did not automate it either.

**Look at the test season once.** The expected-wOBA code refuses to score 2026 twice. That removes the temptation to adjust a model until the test looks good.

**Set the pass mark before comparing.** For run expectancy, the limits (0.02 runs per cell, 0.005 on average) were written down before the comparison ran.

**Ship the simple model when it wins.** A weighted average of past seasons does hitters' rates. Learned models are used only for playing time and pitchers, where they did better.

**Answer from tested queries first.** A language model writes a query only when no tested template fits, and a second model has to reach the same numbers. When they disagree, the answer is withheld.

**Keep the application code private.** Methods and results are public so that anyone can judge the work.
