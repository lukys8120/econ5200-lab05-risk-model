# Checking a portfolio risk model

An analyst's model said the risk on a $10M portfolio was well within limits. I tested whether that was true.

**Answer: no.** The model put the 99% daily loss (Value at Risk) at $276,519. The simulated returns themselves gave $316,912, so the model was 12.7% too low.

Lab 5, ECON 5200, Northeastern University, Fall 2026.

## What I did

1. Compared the analyst's model, which assumes a normal distribution, with the actual percentiles of 2,520 simulated daily returns.
2. Measured the average loss on the worst days (Expected Shortfall) in three ways.
3. Counted how often losses went past each limit.
4. Priced a European call option by Monte Carlo and compared two sampling methods.

## What I found

| 99% measure | Normal model | Historical |
|---|---|---|
| Value at Risk | $276,519 | $316,912 |
| Expected Shortfall | $317,193 | $391,464 |
| Days past the limit (target 1%) | 1.71% | 1.03% |

- **The model misses extreme days.** It uses only the mean and standard deviation, and these returns have fatter tails than a normal distribution.
- **The error flips at 95%.** There the normal model is 3.5% too high, so passing a 95% test says nothing about 99%.
- **Paired sampling helped a little.** It cut the Monte Carlo standard error by a factor of 1.26.

## Files

| File | What it is |
|---|---|
| `lab-ch05-diagnostic.ipynb` | Full analysis with output |
| `risk_metrics.py` | Value at Risk and Expected Shortfall functions used in the lab |

AI wrote the backtest function. I checked its output against my own count, and the two matched.

## Run it

Open the notebook in Jupyter. It needs Python with NumPy, pandas, SciPy and Matplotlib. The returns are simulated with seed 42.
