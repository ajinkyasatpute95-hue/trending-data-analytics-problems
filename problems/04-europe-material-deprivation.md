# 04 · Who can't afford the basics in Europe?

**Level:** Intermediate · **Skills:** Panel data, survey breaks, gap analysis, demographic breakdowns
**Source:** [Kaggle dataset: Europeans Who Cannot Afford Basics (2015–2025)](https://www.kaggle.com/datasets/rabieelkharoua/europeans-who-cannot-afford-basics-2015-2025) (Eurostat table `ilc_mdsd11`, CC BY 4.0)

## Context

The EU tracks the **severe material and social deprivation rate**: the share of people who can't afford at least 7 of 13 basic items, such as a week's holiday, keeping the home warm, or an unexpected expense. It is the official EU 2030 target indicator. The dataset covers 36 countries plus the EU total, by age and sex, every year since 2015.

## Data

- `european_material_deprivation_quickstart.csv`: 384 rows, one per country-year, with columns for total, women, men, children, adults 18–64 and seniors 65+
- `european_material_deprivation.csv` / `.parquet`: 43,571 rows, long format with every age/sex breakdown and Eurostat flags
- `codes.csv`, `data_dictionary.csv`

**Watch out for:**
- **Break flags (`b`)**: 1,302 values mark survey methodology changes (e.g. Germany 2020, Ireland 2019–20). Don't read these as real jumps.
- Age groups overlap (Total, 18–64, 16–24, under 18…). **Never add age groups together**; filter to one level first.
- Exclude `is_country_group = True` rows when comparing countries.
- Coverage differs by country (UK stops in 2018, Iceland in 2020, some 2025 values are still missing).

## Tasks

### Level 1 · Warm-up
1. Plot the EU27 rate from 2015 to 2025. How much has it fallen?
2. Rank countries by their latest available rate. Who is best and worst off?

### Level 2 · Core analysis
3. **Convergence:** which countries closed the gap with the EU average fastest since 2015? Show the gap in percentage points per year.
4. **Reversals:** which countries are *rising*? Check each rise against break flags before calling it real.
5. **Who is most exposed:** for each country in the latest year, compare children vs. seniors and women vs. men. Where are the gaps biggest? In what share of country-years do women have a higher rate than men?

### Level 3 · Stretch
6. Join with another dataset in the same series (for example *Median Household Income in Europe* or *Europeans Unable to Keep Home Warm*) and look for countries where deprivation rises even as income grows.
7. Build a small-multiples chart (one panel per country) that shows break flags visually.

## Deliverable

A policy brief (2 pages) with a headline chart, a convergence ranking, and a "groups at risk" table.

## Self-review rubric

| Criterion | Good looks like |
|---|---|
| Data handling | Breaks flagged, no double-counted age groups |
| Comparisons | Percentage points vs. percent used correctly |
| Insight | Clear story on convergence and reversals |
| Visuals | Small multiples readable; flags visible |
