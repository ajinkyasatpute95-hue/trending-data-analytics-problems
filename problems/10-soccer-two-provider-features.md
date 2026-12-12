# 10 · Soccer feature design across two data providers

**Level:** Advanced · **Skills:** Feature engineering, data reconciliation, event data, reproducible notebooks
**Source:** [Kaggle Community Hackathon: Soccer Feature Design Hackathon](https://www.kaggle.com/competitions/soccer-feature-design-hackathon), "Turning Play-by-Play From Two Data Providers Into New Performance Attributes". $10,000 prize pool, ~110 teams, deadline 17 Feb 2027 (UTC)

## Context

Much of the value in soccer analytics comes from **creative, well-defined features**, not fancier models. The same match recorded by two providers (Opta and Wyscout) looks different: different event names, codes and counting rules. This problem asks you to design features that describe how a team played, and to make them work on both providers.

## Data

- 1,000 matches, each with one Opta file and one Wyscout file (2,000 files)
- `index.csv`: every match, its two teams and its two files
- `teams.csv`: links team IDs across providers
- A template notebook that reads both providers and runs an automatic check

**Hackathon rules worth practising even outside the event:**
- One value per team per match (2,000 rows in `features.csv`)
- **Raw aggregates only:** counts, totals, distances, durations. No percentages, ratios, "per X" values, normalised values or model outputs.
- At least 15 features must use the same logic on both providers (`opta_` and `wy_` columns)
- Features should not be highly correlated with each other

## Tasks

### Level 1 · Warm-up
1. Read one match from both providers. Count events by type per team, and map 10 common event types between Opta and Wyscout.
2. Compute 5 "obvious" features on both providers (passes, shots, final-third entries…) and compare the values. Where do the providers disagree, and why?

### Level 2 · Core analysis
3. Design 25 features covering build-up, transitions, pressing/disruption, set pieces and territory over time segments. Write a precise definition for each (inputs, filters, pitch zones, time windows).
4. Compute the correlation matrix. Drop or rework any feature with |r| > 0.8 against another (except its own `opta_`/`wy_` twin).
5. For the 15+ two-provider features, plot Opta vs. Wyscout values. Explain systematic differences.

### Level 3 · Stretch
6. Add "both providers together" features that use a detail only one provider records.
7. Package the pipeline so `features.csv` rebuilds from raw files in one command.

## Deliverable

A notebook that outputs `features.csv` plus a writeup with a feature dictionary (name, definition, provider, how to read it, limits).

> If you enter the real hackathon, follow its rules: the notebook and `features.csv` must stay private and be shared only with the host account until winners are announced. Don't publish your competition solution in this repo.

## Self-review rubric (mirrors the hackathon's)

| Criterion | Weight | Good looks like |
|---|---|---|
| Concept & relevance | 30% | Meaningful features, clear interpretation, low overlap |
| Methodology & rigour | 40% | Precise definitions, correct computation, stated assumptions |
| Execution & quality | 30% | Notebook runs, clean code, correct `features.csv` |
