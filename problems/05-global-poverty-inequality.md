# 05 · Global poverty & inequality dashboard

**Level:** Intermediate · **Skills:** Dashboard design, indicator selection, cross-country comparison
**Source:** [Kaggle dataset: Global Poverty & Inequality Data (OWID)](https://www.kaggle.com/datasets/santiagozazo/global-poverty-and-inequality-data-owid) (Our World in Data), trending in *Social Issues and Advocacy*

## Context

Our World in Data compiles poverty and inequality indicators (poverty headcounts at different lines, Gini index, income shares, and similar) across countries and decades. A policy team wants a single dashboard to answer: *Where has extreme poverty fallen fastest, and has inequality moved with it?*

## Data

Country-year indicators from OWID. Read the data card for the exact columns, poverty lines and survey types.

**Watch out for:**
- OWID mixes **income-based** and **consumption-based** surveys. Don't compare them directly.
- Survey years are irregular; some countries have gaps of 5+ years.
- Regional aggregates sit next to countries. Separate them.
- Poverty lines are in international dollars (PPP); note the PPP base year.

## Tasks

### Level 1 · Warm-up
1. Which columns and poverty lines are available? How many countries and years?
2. Plot the world (or regional) share of people living below the lowest poverty line over time.

### Level 2 · Core analysis
3. Find the 10 countries with the fastest fall in extreme poverty over a comparable window (e.g. 2000 → latest). Use the same survey type within each country.
4. For those 10, did the Gini index rise, fall or stay flat? Plot poverty change vs. Gini change.
5. Compare India with 3 to 4 peer countries on poverty and inequality trends.

### Level 3 · Stretch
6. Build an interactive dashboard (Streamlit, Looker Studio, Power BI or Tableau Public) with a country selector, a poverty-line toggle, and a world map.
7. Add a "data quality" layer: show survey type and the year of the last survey for each country.

## Deliverable

A published dashboard (or screenshots plus the file) and a 1-page "how to read this dashboard" note.

## Self-review rubric

| Criterion | Good looks like |
|---|---|
| Indicator choice | Consistent survey type and poverty line |
| Design | One clear question per view |
| Honesty | Gaps and survey types visible |
| Usability | A non-analyst can answer the headline question in 30 seconds |
