# Statistics for Data Science Practical Exam

Solutions for the Statistics for Data Science practical exam, written in Python and run in Jupyter / Google Colab.

## Problem Covered

### S1: Call-centre staffing (Poisson)

A bank's customer-care centre receives on average **3.2 calls per minute**. Each agent can handle one call per minute. Call arrivals are simulated for 10,000 minutes:

```python
import numpy as np
rng = np.random.default_rng(10)
calls = rng.poisson(3.2, 10_000)
```

## Tasks

1. Plot the empirical PMF of `calls` next to the theoretical Poisson(3.2) PMF.
2. Compare the sample mean and variance with λ and explain the check.
3. Compute P(X > 7) both theoretically and from the simulation.
4. Find the smallest number of agents k such that P(X ≤ k) ≥ 0.99, using `poisson.ppf` and by searching the CDF.

## Key Results (seed = 10)

| Quantity | Value |
|---|---|
| Sample mean | 3.183 (λ = 3.2) |
| Sample variance | 3.227 (λ = 3.2) |
| Theoretical P(X > 7) | 0.016830 |
| Simulated P(X > 7) | 0.017200 |
| Minutes exceeding capacity with 7 agents | 172 of 10,000 |
| Agents needed for 99% coverage | 8 |
| Agents needed if call rate rises 25% (λ = 4.0) | 9 |

## Tech Stack

- Python 3
- NumPy, pandas
- SciPy (`scipy.stats.poisson`)
- Matplotlib, seaborn

## How to Run

1. Open the notebook in Google Colab or Jupyter.
2. Run all cells from top to bottom (the random seed is fixed, so results are reproducible).
3. Read the markdown cells under each code cell for the explanations.

## Notes

- All datasets are generated from the code given, with the stated random seed (`default_rng(10)`), so every number can be checked.
- Every plot is labelled with a title, axis labels and a legend.
