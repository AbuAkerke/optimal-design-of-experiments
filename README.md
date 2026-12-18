# Optimal Design of Experiments

A Python simulation study for MAT517, completed with Group 6 at SDU University.

## Question

If we can run only a limited number of experiments, how does the choice of design affect our estimates, predictions, and statistical tests?

## Method

- Compared full and fractional factorial designs with designs selected by an optimality criterion.
- Used coordinate exchange to improve candidate designs.
- Compared D-optimality (joint precision of coefficient estimates), A-optimality (average coefficient variance), and I-optimality (average prediction variance).
- Simulated repeated experiments under correctly specified and misspecified models to compare false positives and power.

## Takeaway

A design optimized for one model does not protect against omitted effects. In the simulated setting with an omitted interaction, a half-fraction design could confound that interaction with a main effect. This is a result of the simulation setup, not a universal ranking of designs.

The inputs were generated in code. This case study documents team work and does not claim sole authorship.
