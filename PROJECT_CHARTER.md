# Project charter

**Status:** draft for review. The previous conversation's detailed plan was not available in full; specific choices below are proposals, not established decisions.

## Purpose

Provide a reproducible, transparent benchmark that helps data scientists choose pricing experiment designs and understand how much information they can obtain under limited exposure and narrow allowable price changes.

## Questions

1. How do exposure and price-range constraints affect the precision and reliability of local price elasticity estimates?
2. How do simple allocation designs compare on estimation, uncertainty, and experiment cost under the same budget?
3. How sensitive are conclusions to demand assumptions, model misspecification, and random variation?

## Scope and principles

Start with synthetic demand with known ground truth and simple, interpretable baselines. Declare assumptions and constraints before running a study; publish negative results, uncertainty, failures, and reproducible configurations. Compare designs at equal exposure and feasible prices. Information gain must have an explicit definition; precision is not a universal proxy for decision value.

Out of scope initially: a novel advanced model, production price recommendations, proprietary data, and claims of universal optimality. Simulations do not establish external validity. Avoid former-employer data, code, confidential information and non-public business details. Check licenses and provenance before incorporating public material.

## Success criteria

- A reviewed protocol with an estimand, design comparisons, scenario grid, metrics, and analysis plan.
- A reproducible small study reporting bias, error, interval coverage, and exposure/cost trade-offs, including limitations.
- A concise decision guide describing when results do and do not apply.

## Open decisions

Select the exact scenario grid, population and business constraints, decision objective, uncertainty method, reproducibility environment, and public-data policy before implementation. The repository has no license at initialization; choose one separately.
