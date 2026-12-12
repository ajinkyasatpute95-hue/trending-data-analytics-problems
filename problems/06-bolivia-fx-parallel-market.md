# 06 · Bolivia's dollar: official vs. parallel rate

**Level:** Intermediate · **Skills:** Time series, spreads, volatility, event analysis
**Source:** [Kaggle dataset: Bolivia USD Exchange Rates: Banks, BCB & Parallel](https://www.kaggle.com/datasets/davidgemioperedo/bolivia-usd-exchange-rates-banks-bcb-and-parallel), one of the most downloaded trending *Finance* datasets this month (~12K downloads), updated almost daily

## Context

When a country's official exchange rate is held fixed but dollars become scarce, a **parallel (informal) market** appears and its rate drifts away from the official one. The gap between the two is a real-time signal of currency stress. This dataset tracks USD rates quoted by the central bank (BCB), commercial banks and the parallel market.

## Data

Read the data card for exact columns and update frequency. Expect a date column plus rate columns by source (official/BCB, bank buy/sell, parallel buy/sell).

**Watch out for:**
- Buy vs. sell quotes. Compare like with like.
- Missing days (weekends, holidays) and different update frequencies per source.
- Units (bolivianos per USD) and any changes to how a source is quoted.

## Tasks

### Level 1 · Warm-up
1. Plot all rate series on one chart. When did the parallel rate start to diverge?
2. Compute the daily **parallel premium**: (parallel − official) / official.

### Level 2 · Core analysis
3. Compute 30-day rolling volatility of daily returns for the parallel rate. When was it highest?
4. Find the 5 largest single-day moves. Look up what happened on those dates (policy announcements, fuel shortages, news) and annotate the chart.
5. Compare bank rates with the official and parallel rates. Are banks priced closer to one or the other, and has that changed?

### Level 3 · Stretch
6. Test whether the premium is mean-reverting or trending (ADF test, half-life estimate).
7. Build a simple "currency stress" indicator combining premium level and volatility, and set alert thresholds.

## Deliverable

A notebook plus a one-page "FX monitor" with the annotated chart and stress indicator.

## Self-review rubric

| Criterion | Good looks like |
|---|---|
| Data handling | Buy/sell and gaps handled consistently |
| Analysis | Premium and volatility computed correctly |
| Context | Major moves tied to dated events |
| Communication | A reader sees the story in one chart |
