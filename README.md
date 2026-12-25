# Monte Carlo Simulation of Flight Delay Risk: Parametric vs Bootstrap

## Overview
A Monte Carlo study estimating the probability that a SEA→LAX flight arrives more than 30 minutes late, comparing two simulation approaches: sampling from a fitted parametric distribution against resampling the observed data directly (empirical bootstrap).

The bootstrap tracks the observed frequency almost exactly while the parametric fit overstates it by 27 percent. A goodness-of-fit test flagged the parametric model as inadequate before the simulation was run, and the simulation confirmed the warning.

## Dataset
Bureau of Transportation Statistics — On-Time Performance.

The full January 2025 file covers 539,747 US flights and is too large to host here (243 MB), so this repository includes `airdelay_SEA_LAX.csv`, which keeps every original column for the 624 SEA→LAX flights. The full file can be downloaded from the BTS link under Reference.

Filtered to a single route and cleaned:

| Step | Result |
|---|---|
| Filter to Origin = SEA, Dest = LAX | — |
| Drop cancelled and diverted flights | Neither has a meaningful arrival delay |
| Drop missing `ArrDelay` values | — |
| **Final sample** | **620 flights** |

| Statistic | Value (minutes) |
|---|---|
| Mean | −9.3 |
| Median | −14.0 |
| Std. deviation | 23.4 |
| Minimum | −51 |
| Maximum | 152 |

**Observed P(delay > 30 min) = 4.677%**, roughly 1 flight in 21.

The negative mean and median are worth noting: SEA→LAX flights arrive *early* on average. Airlines pad scheduled block times, so the typical flight beats its published arrival. The risk lives entirely in the right tail.

## Step 1: Fitting a Distribution

Delay data is strongly right-skewed — bounded below by scheduling padding, unbounded above by weather, mechanical issues, and cascading delays. A skew-normal was fit to capture that asymmetry.

| Parameter | Value |
|---|---|
| a (skew) | 5.09 |
| loc | −33.26 |
| scale | 33.46 |

**Kolmogorov-Smirnov test: statistic = 0.127, p = 3.44e-09**

The null hypothesis — that the data was drawn from this skew-normal — is decisively rejected. The fit is inadequate.

![Delay distribution with skew-normal fit](delay_distribution_fit.png)

The plot shows why. The actual histogram has a sharp, concentrated mode around −20 minutes with a steep drop-off, while the fitted curve is broad and rounded. To cover that narrow peak the smooth curve has to spread mass outward, pushing extra probability into the right tail — precisely the region the simulation is trying to measure.

Running the KS test *before* simulating is the important methodological step here. It predicts the direction of the error before any Monte Carlo output exists.

## Step 2: Two Monte Carlo Approaches

100,000 trials each, seeded with `np.random.default_rng(42)` for reproducibility.

**(A) Parametric** — draw from the fitted skew-normal:
```python
sim_param = stats.skewnorm.rvs(*params, size=N_SIM, random_state=RNG)
```

**(B) Empirical bootstrap** — resample the 620 observed delays with replacement:
```python
sim_boot = RNG.choice(delays, size=N_SIM, replace=True)
```

The bootstrap makes no distributional assumption. It treats the observed sample as the population and asks what repeated draws from it would look like, so it reproduces the real shape exactly — including the early-arrival cluster the smooth curve could not fit.

## Results

![Three probability estimates](probability_estimates.png)

| Method | P(delay > 30 min) | Deviation from observed |
|---|---|---|
| Observed frequency | 4.677% | — |
| MC — empirical bootstrap | **4.647%** | −0.030 pts |
| MC — fitted skew-normal | 5.960% | **+1.283 pts (+27.4%)** |

**The bootstrap lands within 0.03 percentage points of the observed frequency.** This is expected — resampling the data reproduces the data — but it confirms the simulation machinery works correctly.

**The parametric simulation overstates tail risk by 27.4 percent relative.** In operational terms, it converts a 1-in-21 risk into 1-in-17. For a schedule planner sizing connection buffers, that difference compounds across a network.

## Interpreting the Confidence Interval

The notebook reports a 95% interval of **[4.517%, 4.777%]** on the bootstrap estimate, computed as a binomial standard error over the 100,000 simulation draws.

That interval is correct for what it measures, but it is easy to misread. It quantifies **Monte Carlo noise** — how much the answer would wobble if the simulation were re-run with a different seed. It does **not** quantify uncertainty about the true delay probability for this route.

That second, larger uncertainty comes from having observed only 620 flights:

| Source of uncertainty | Standard error | 95% interval |
|---|---|---|
| Monte Carlo noise (N = 100,000 draws) | 0.067 pts | [4.52%, 4.78%] |
| **Sampling error (n = 620 flights)** | **0.85 pts** | **[3.01%, 6.34%]** |

The sampling uncertainty is roughly **12.7 times wider**. Increasing simulation trials to a million would tighten the first interval and leave the second untouched, because the binding constraint is the amount of real data, not the amount of computation.

This has a direct consequence for the headline finding: **the parametric estimate of 5.960% falls inside the sampling interval [3.01%, 6.34%]**. The 27 percent overstatement is real and directionally predicted by the KS test, but with 620 observations it is not statistically distinguishable from sampling variation. The correct claim is that the parametric fit is demonstrably poor (p = 3.44e-09) and biases upward, not that 5.96% has been proven wrong.

## Conclusion

**For SEA→LAX, the probability of arriving more than 30 minutes late is approximately 4.7 percent**, about 1 flight in 21. Most flights arrive early — the median is 14 minutes ahead of schedule — but a small fraction run very late, with the worst observation at 152 minutes.

**Empirical bootstrap is the more trustworthy approach when data is plentiful and oddly shaped.** It requires no distributional assumption and reproduces features no smooth curve can capture, such as the concentrated early-arrival cluster driven by schedule padding.

**The parametric approach has a specific and narrow use case.** It remains valuable when data is scarce, when a closed-form distribution is needed for downstream analytical work, or when extrapolating beyond the observed range — a bootstrap can never generate a delay larger than 152 minutes, because it only resamples what was seen.

**The goodness-of-fit test earned its place in the workflow.** The KS p-value of 3.44e-09 flagged the parametric model as unreliable before any simulation ran, and the direction of the resulting error matched what the fit plot suggested. Testing the fit before trusting a simulation built on it is the transferable lesson.

## Limitations

**The reported confidence interval measures simulation noise, not sampling uncertainty.** As detailed above, the binding constraint is 620 observed flights, not 100,000 simulation draws. A bootstrap over *flights* rather than over simulated draws — resampling 620 flights many times and recomputing the proportion — would produce the correct interval.

**Single route, single threshold.** All results describe SEA→LAX at a 30-minute cutoff. The notebook is parameterized to change both, but no other route was evaluated, so nothing here generalizes.

**No temporal structure.** Flights are treated as independent draws. Real delays cluster heavily by season, day of week, and time of day, and delays propagate through aircraft rotations — a late morning flight makes the same aircraft's afternoon flight late. Independent resampling ignores all of this.

**Only one parametric family tested.** A skew-normal was fit and rejected. Log-normal, gamma, or a shifted distribution might fit the right tail substantially better, and testing several would strengthen the comparison.

**Point-in-time snapshot.** The dataset covers a fixed period. Airline schedules, fleet composition, and airport operations change, so the estimate is not a forward-looking forecast.

## Methods and Tools
Analysis performed in **Python** using `pandas`, `numpy`, `scipy`, and `matplotlib`.

Techniques applied:
- Route filtering and removal of cancelled, diverted, and missing-value records
- Maximum likelihood distribution fitting with `scipy.stats.skewnorm.fit()`
- Kolmogorov-Smirnov goodness-of-fit testing against the fitted parameters
- Visual fit assessment overlaying the fitted PDF on a density histogram
- Parametric Monte Carlo sampling via `skewnorm.rvs()`
- Empirical bootstrap resampling with `Generator.choice(replace=True)`
- Reproducible random number generation with `np.random.default_rng(seed)`
- Binomial standard error construction for interval estimation
- Comparison of simulated tail probabilities against observed frequency

## Repository Structure

| File | Contents |
|---|---|
| `montecarlo_simulation.ipynb` | Full pipeline: cleaning, distribution fitting, both simulations, and comparison |
| `airdelay_SEA_LAX.csv` | Source data — BTS On-Time Performance, January 2025, SEA→LAX flights only |

## Reference
Bureau of Transportation Statistics — Airline On-Time Performance Data.
https://www.transtats.bts.gov/DL_SelectFields.aspx?gnoyr_VQ=FGJ&QO_fu146_anzr=b0-gvzr
