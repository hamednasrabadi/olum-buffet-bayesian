# Olum-Buffet Survey — Bayesian Analysis

A full Bayesian workflow applied to a real-world survey dataset on breakfast preferences at the Olum (Sciences) Faculty buffet, University of Tehran. The project walks end-to-end from classical estimation, through prior selection and posterior derivation, to predictive forecasting and business decision-making.

> **Course:** Probability 1 — University of Tehran, Statistics undergraduate program.

## Overview

The dataset records survey responses on whether students prefer Monday as their favorite buffet day. Modeling the responses as i.i.d. Bernoulli trials with unknown parameter **θ**, the notebook explores how different prior beliefs affect both the posterior distribution of **θ** and the predictive forecast for a future sample of 500 students.

## What's Inside

### Part 1 — Classical vs. Bayesian Frameworks
Comparison of the frequentist point estimate (MLE) with the Bayesian approach, motivating the need for posterior distributions when quantifying uncertainty.

### Part 2 — Discrete Prior Analysis
Bayesian update with a discrete parameter space for **θ**, computing prior, likelihood, unnormalized posterior, and normalized posterior over a fixed grid.

### Part 3 — Continuous Prior Analysis (Beta-Binomial Conjugacy)
Three posterior derivations under different prior beliefs:
- **Uniform prior** — `Beta(1, 1)` → posterior `Beta(13, 9)`
- **Right-skewed prior** — `Beta(2, 8)` → posterior `Beta(14, 16)`
- **Left-skewed prior** — `Beta(8, 2)` → posterior `Beta(20, 10)`

For each: derivation of posterior parameters via kernel matching, mode calculation, `P(θ > 0.5)`, and 95% credible intervals.

### Part 4 — Posterior Predictive Distribution
Forecasts for a future sample of 500 students using the Beta-Binomial distribution, computed two ways — analytically via `scipy.stats.betabinom` and via Monte Carlo simulation — and the results compared side-by-side. The section closes with a practical capacity-planning interpretation under each prior.

## Methods & Concepts Demonstrated

- Bayes' theorem and posterior derivation
- Conjugate priors (Beta-Binomial conjugacy)
- Kernel matching for posterior identification
- Credible intervals (analytical and simulated)
- Posterior predictive forecasting
- Analytical vs. Monte Carlo approaches
- Sensitivity analysis across informative priors

## Tech Stack

- **Python** (NumPy, SciPy, Pandas, Matplotlib)
- **Jupyter Notebook** for narrative-driven analysis with LaTeX-rendered math

## Viewing the Notebook

GitHub renders Jupyter notebooks directly — just open [`olum-buffet-survey-analysis.ipynb`](./olum-buffet-survey-analysis.ipynb) in the browser to read the full report with plots and math.

To run it locally:

```bash
pip install numpy scipy pandas matplotlib jupyter
jupyter notebook olum-buffet-survey-analysis.ipynb
```

## Author

Hamed Nasrabadi — Statistics student at the University of Tehran.
