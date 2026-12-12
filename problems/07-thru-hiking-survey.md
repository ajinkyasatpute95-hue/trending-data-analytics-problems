# 07 · Thru-hiking survey: gear, pace, injuries, cost

**Level:** Intermediate · **Skills:** Survey analysis, cross-tabs, significance tests, consumer insight
**Source:** [Kaggle dataset: Thru-Hiking Survey: Gear, Pace, Injuries, Cost](https://www.kaggle.com/datasets/opentrailscience/long-distance-trail-hiker-dataset), newly trending in *Exercise*

## Context

Long-distance hikers (think the Appalachian or Pacific Crest Trail) spend months on trail and make big choices about gear, pace and budget. An outdoor-gear brand wants to know: *What separates hikers who finish from those who don't, and where does the money go?*

## Data

One survey table of hikers: trail, gear choices, pack weight, daily distance, injuries, total cost and outcome. Read the data card for exact columns and how responses were collected.

**Watch out for:**
- Self-reported, self-selected respondents. Results describe *this sample*, not all hikers.
- Free-text or multi-select answers that need cleaning or splitting.
- Outliers in cost and distance (typos, unit mix-ups such as km vs. miles).

## Tasks

### Level 1 · Warm-up
1. Profile the respondents: trails, years, experience levels, completion rate.
2. Clean the cost and distance columns; document every outlier rule.

### Level 2 · Core analysis
3. Does base pack weight relate to daily pace? To injury rates? Use cross-tabs and a chi-square or Mann-Whitney test, and report effect sizes, not just p-values.
4. Which injuries are most common, and do they differ by footwear type?
5. Break total cost into categories (gear, food, resupply, town stays). What is the median cost per trail, and per day?

### Level 3 · Stretch
6. Fit a simple logistic regression for trip completion. Which 3 factors matter most, holding the others constant?
7. Turn the findings into 3 product or content ideas for a gear brand.

## Deliverable

A notebook plus an infographic-style one-pager ("The thru-hiker in numbers").

## Self-review rubric

| Criterion | Good looks like |
|---|---|
| Cleaning | Outlier and unit rules stated |
| Stats | Tests fit the data types; effect sizes reported |
| Caveats | Sample bias stated clearly |
| Insight | Findings are useful to a gear brand |
