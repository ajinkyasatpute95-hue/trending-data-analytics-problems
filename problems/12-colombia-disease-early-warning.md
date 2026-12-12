# 12 · Early warning for dengue & malaria in Colombia

**Level:** Advanced · **Skills:** Forecasting, spatial panel data, public-health analytics
**Source:** [Kaggle Community Competition: Territorial Convergence: Ahead of the Impact](https://www.kaggle.com/competitions/territorial-convergence-ahead-of-impact) (in Kaggle's Community Spotlight, ~4 months left on 12 Dec 2026). Goal: anticipate dengue, malaria and hydrometeorological emergencies across Colombia's 1,121 municipalities, 1 to 3 months ahead.

## Context

Dengue and malaria outbreaks follow rain, temperature and floods, but with a lag. If health authorities can see a likely spike 1 to 3 months ahead, they can pre-position supplies, run vector control and warn the public. This is a forecasting problem across more than a thousand places at once, where most places have few cases most of the time.

## Data

Municipality-level time series of disease cases and emergency events, likely with climate and territorial covariates. See the competition's Data tab for files, target definitions and metric.

**Watch out for:**
- Many zeros and rare spikes (zero-inflated counts).
- Reporting delays and changes in surveillance over time.
- Leakage: features must only use information available at forecast time.

## Tasks

### Level 1 · Warm-up
1. Map total cases by municipality. How concentrated are dengue and malaria?
2. Plot national weekly or monthly cases. Is there clear seasonality?

### Level 2 · Core analysis
3. Measure lagged relationships: correlate cases with rainfall and temperature at lags of 0 to 6 months. Which lag is strongest, and does it differ by region or altitude?
4. Build baselines: seasonal naive, and the same month last year. Score them with the competition metric over a time-based validation split.
5. Train a gradient-boosted or Poisson/negative-binomial model with lagged cases, lagged climate and neighbour-municipality features. Beat the baselines.

### Level 3 · Stretch
6. Turn forecasts into an **alert system**: choose a threshold that balances missed outbreaks against false alarms, and show its precision and recall by horizon (1, 2, 3 months).
7. Explain the model's top drivers to a non-technical public-health official.

## Deliverable

A notebook plus a 2-page brief with a risk map for the next 3 months and the alert-threshold trade-off.

## Self-review rubric

| Criterion | Good looks like |
|---|---|
| Validation | Strictly time-based; no future information |
| Baselines | Clearly beaten, by horizon |
| Spatial thinking | Neighbours and regions used sensibly |
| Usefulness | Alerts an official could act on |
