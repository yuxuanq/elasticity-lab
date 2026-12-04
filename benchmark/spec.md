# Benchmark specification: draft v0

This is a proposed specification, not a finished benchmark. Freeze a reviewed version before executing a study.

## Task and estimand

Estimate local point elasticity at a reference price p0: epsilon(p0) = (p0 / q(p0)) × dq(p)/dp at p0, where q is expected purchase probability or demand per eligible user. Require p0 > 0 and q(p0) > 0. The estimand applies to the stated target population; restricted eligibility may change it. Simulated truth is derived from the generating curve, not the fitted model.

## Constraints and comparisons

Specify eligible population, exposure fraction and sample budget, admissible price interval around p0, assignment unit, feasible arms, and any revenue or risk constraint. Compare allocations on the same realized sample size, admissible prices and simulation scenarios. Include a reference price arm where specified. Record how ineligible and non-exposed users are handled. Do not extrapolate conclusions beyond the tested price range.

## Inputs and outputs

Each run should record scenario and design IDs, demand parameters, population and eligibility mechanism, p0 and allowed prices, sample size, allocation probabilities, random seeds, estimator and interval procedure, software version, and failures. Output estimates, intervals, truth, per-run costs and aggregate metrics. Define a machine-readable schema in a later revision.

## Evaluation

Across independent replicates report signed bias, RMSE, empirical interval coverage, interval width and failure rate; include Monte Carlo uncertainty for summaries. Report experimental revenue relative to assigning all exposed users p0, and define the cost horizon and any downside measure. Distinguish local elasticity precision from decision value. If reporting information gain, predefine it (e.g. expected reduction in posterior entropy under a stated prior and model), units, and comparability; no information-gain calculation is required for v0.

## Validity and reproducibility

Document assumptions, assignment probabilities, seeds, dependency versions and execution instructions; separate scenario-generation from estimation. Check simulated truth, assignments, constraints and interval behavior on simple cases. Report all prespecified scenarios and numerical failures; don't silently discard them. Results from synthetic data are conditional on its generating assumptions. Changes to design or metrics require a new protocol version.
