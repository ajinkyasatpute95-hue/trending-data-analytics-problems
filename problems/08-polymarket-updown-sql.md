# 08 · Prediction-market "Up/Down" analysis

**Level:** Intermediate–Advanced · **Skills:** SQL, calibration, market microstructure
**Source:** [Kaggle dataset: Polymarket Updown Analysis 2026-12](https://www.kaggle.com/datasets/qiuqiuslowchillchill/pm-updown-analysis-2026-12) (17 files, SQLite + JSON, ~9 MB), updated within hours on 12 Dec 2026

## Context

Prediction markets let people trade on whether something will happen. Short-term "Up/Down" markets ask whether an asset's price will be higher or lower at the end of a window. Market prices act as crowd probabilities. Are those probabilities **well calibrated**? And does the price drift in predictable ways before a market resolves?

## Data

SQLite database(s) plus JSON files describing markets, prices/trades and outcomes. Start by listing tables and schemas; the data card describes the structure.

**Watch out for:**
- Time zones (store everything in UTC).
- Markets with very little volume; their prices are noisy.
- Survivorship: make sure you include markets that resolved both ways.

> This is an analytics exercise on historical data, not trading advice.

## Tasks

### Level 1 · Warm-up (SQL only)
1. List every table with its row count and columns.
2. How many markets are there, by asset and window length? What share resolved "Up"?

### Level 2 · Core analysis
3. **Calibration:** for each market, take the price at a fixed time before resolution (e.g. 5 minutes). Bucket prices into deciles and compare average price with the actual "Up" rate. Plot a calibration curve.
4. Compute the Brier score overall and by asset. Where is the crowd most and least accurate?
5. Use window functions to measure the price path in the final minutes. Do prices tend to overshoot or converge smoothly?

### Level 3 · Stretch
6. Does trading volume or liquidity predict calibration quality?
7. Write all of Level 2 as a set of reusable SQL views (DuckDB or SQLite) with a short README.

## Deliverable

A SQL file (or notebook with SQL cells) plus a short report with the calibration curve and Brier scores.

## Self-review rubric

| Criterion | Good looks like |
|---|---|
| SQL quality | CTEs, clear names, window functions where they fit |
| Method | Fixed-time snapshot avoids look-ahead bias |
| Insight | Calibration explained in plain words |
| Reproducibility | Views run end to end on a fresh copy |
