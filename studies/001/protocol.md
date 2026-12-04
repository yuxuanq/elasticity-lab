# Study 001: constrained local elasticity estimation

**Status:** draft; no experiment has been run. Values below are proposed starting points for review, not preregistered or agreed facts.

## Question and hypothesis

How do participant exposure and a narrow price range affect the accuracy and uncertainty of local elasticity estimates, and how do simple price allocations compare under equal constraints? Expect narrower price variation and fewer exposed users to reduce precision; the size and ordering of effects are empirical questions, not guaranteed conclusions.

## Population and data-generating process

Synthetic independent eligible users with a binary purchase outcome. Let p0 = 100 and q(p) = logistic(a + b log(p/p0)), with a = log(0.10/0.90), b = -2. At p0, q = 0.10 and true local elasticity is b × (1 − q) = -1.8. This homogeneous, correctly specified setting is a baseline, not a representation of any employer or market. No real or confidential data are used.

## Proposed design

Generate 10,000 eligible users per replicate. Randomly select exposure fractions 1%, 5%, and 10% independently of potential outcomes; non-exposed users remain at p0 and are excluded from estimation. Compare price ranges ±2% and ±5% around p0. Within each exposed sample, randomize among feasible arms using (A) equal allocation to lower endpoint, p0 and upper endpoint, and (B) equal allocation to the two endpoints. Hold total exposed sample size equal across designs. The endpoint design omits p0 among exposed users; the baseline remains p0 for the revenue comparison. This is an explicit comparison, not a claim of optimality.

Fit a logistic regression with intercept and log(p/p0) to exposed users and compute elasticity at p0 using the fitted coefficients. Use a prespecified delta-method 95% interval, if numerically valid. Separation or convergence failure must be recorded; no automatic exclusion. The eligibility assumption is deliberately favorable and excludes selection bias; later studies should relax it.

## Analysis and reporting

Use 2,000 independent replicates per scenario-design cell as a proposed starting value; report the actual count and Monte Carlo standard error, including for coverage. Use paired scenario seeds where feasible and report paired comparisons. Primary outcomes: bias, RMSE, 95% interval coverage, width, and fit/interval failure rate; show denominators and report conditional metrics alongside failure rates. Secondary outcome: expected revenue difference per exposed user relative to p0, calculated from the generating probabilities, with sign and units stated. Report results by exposure, range and design, not just an overall winner.

## Checks, limitations and decisions before execution

Verify analytical truth, price bounds, sample sizes, randomization and revenue calculation; run a small smoke check and document software and seeds. Sparse outcomes may make the proposed estimator unstable, especially at 1% exposure. This study assumes no interference, time effects, repeat purchases, heterogeneous response or noncompliance; it cannot establish real-world performance or identify a globally optimal price. Before execution review the grid, replicate count, estimator, failure policy, and whether to add a decision-specific information metric; freeze the protocol and record deviations.
