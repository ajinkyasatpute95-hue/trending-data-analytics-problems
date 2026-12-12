# 03 · GTA VI launch vs. history: reading company disclosures

**Level:** Beginner–Intermediate · **Skills:** Time series, financial metrics, provenance, comparing like with like
**Source:** [Kaggle dataset: GTA VI Launch: Company-Reported Sales and Units](https://www.kaggle.com/datasets/johnnykhan1/gta-vi-launch-company-reported-figures) (CC0, built from Take-Two's SEC EDGAR filings), trending in *Finance*

## Context

Take-Two's November 2026 release put Grand Theft Auto VI's day-one retail sales at an estimated **$3.79 billion** worldwide, with **32.5 million units sold pre-release**. Headlines love comparing this to GTA V's 2013 launch. The analyst's job is to make that comparison *honestly*, because the two figures are measured on different bases.

## Data

- `gta_reported_figures.csv`: 70 rows, one company-reported figure per row (GTA VI launch, GTA V and series cumulative units, Red Dead Redemption units, Take-Two consolidated net bookings by fiscal quarter and year)
- `taketwo_reported_financial_facts.csv`: 1,249 tagged financial facts (revenue, net income, operating income, contract liabilities, cash, diluted EPS)
- `gta_release_dates.csv`, `data_dictionary.csv`, `sources.csv` and others

**Watch out for:**
- "Day-one retail sales" and "pre-release units" are separate measures. The source doesn't say if one includes the other, so **don't add them**.
- The 2013 GTA V figure was first-day sell-through excluding Japan and Brazil. It is not like for like with the GTA VI figure.
- "Sold-in" means shipped to retailers, not sold to players.
- Net bookings are for all of Take-Two, never GTA VI alone.
- Fiscal years end 31 March.
- In the financial facts file, filter `selected_for_chart_derived = true` and never mix period types in one series.
- Keep the `value_qualifier` (over / nearly / approximately / exact) in every chart label.

## Tasks

### Level 1 · Warm-up
1. Plot cumulative GTA V units by `source_date`. What is the latest figure and when was it stated?
2. Build a clean table of Take-Two quarterly net bookings from fiscal 2023 to Q2 fiscal 2027.

### Level 2 · Core analysis
3. Put the GTA VI day-one figure next to the GTA V 2013 day-one figure in a single table that clearly states each figure's basis, scope and qualifier. Write 3 sentences on what *can* and *can't* be concluded.
4. Plot quarterly revenue, operating income and net income from the financial facts file. Is Take-Two profitable in the quarters before launch? How do current contract liabilities (deferred revenue, which includes pre-orders) move as launch approaches?
5. Calculate year-on-year growth in net bookings. Which quarters stand out?

### Level 3 · Stretch
6. Write a short "fact-check" of a hypothetical headline: *"GTA VI sold 4x more than GTA V on day one."* Use only the data to accept, reject or qualify it.
7. When Take-Two reports the launch quarter, the dataset will be updated. Write the analysis plan you'd run on that new data.

## Deliverable

A notebook plus a one-page "analyst note" with 3 charts and a fact-check box.

## Self-review rubric

| Criterion | Good looks like |
|---|---|
| Accuracy | No figures added or compared across different bases |
| Provenance | Every number traced to a filing |
| Finance literacy | Fiscal calendar and metric definitions handled correctly |
| Communication | Caveats visible in charts, not buried in footnotes |
