# Monte Carlo simulation of stock prices

I simulated **10,000 price paths** over one year using geometric Brownian motion. The question was how far the middle 90% of simulated prices spread over time, and how closely the sample mean matched the model’s expected price.

![Median price and 5th to 95th percentile band over 252 steps](figures/gbm-percentiles.png)

## One saved run

The [Monte Carlo notebook](notebooks/day4_monte_carlo.ipynb) starts at 100, with 8% annual drift and 20% annual volatility over 252 steps.

| Terminal price statistic | Value |
| --- | ---: |
| 5th percentile | 75.87 |
| Median | 105.80 |
| Mean | 108.00 |
| 95th percentile | 147.52 |

The theoretical mean is $100e^{0.08} \approx 108.33$, about 0.33 above the simulated mean. The mean exceeds the median because a small number of large outcomes pull the average up. The shaded band describes the simulated prices at each time step, not a confidence interval for the mean.

## Run the notebooks

From the repository root, with a Python virtual environment active:

```bash
python3 -m pip install -r requirements.txt
python3 -m jupyter lab
```

Open the fourth notebook for the simulation and run its cells in order. It uses synthetic data and does not set a random seed, so the results will change on each run.

| Notebook | Question |
| --- | --- |
| [Returns](notebooks/day1_returns.ipynb) | How do simple and log returns differ? |
| [Brownian motion](notebooks/day2_brownian_motion.ipynb) | How do random shocks accumulate over time? |
| [Geometric Brownian motion](notebooks/day3_gbm_path.ipynb) | How does compounding turn shocks into price paths? |
| [Monte Carlo](notebooks/day4_monte_carlo.ipynb) | What does the distribution of 10,000 paths look like? |

## Scope

The notebooks currently cover price simulation. Market risk measures and option pricing are planned extensions. The 8% drift is an illustrative input, not a forecast or a risk-neutral pricing rate.
