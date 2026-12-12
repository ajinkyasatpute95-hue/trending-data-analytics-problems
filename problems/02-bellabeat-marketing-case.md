# 02 · Bellabeat: smart-device usage for marketing

**Level:** Beginner · **Skills:** Data cleaning, joins, user segmentation, marketing recommendations
**Source:** [Kaggle dataset: Bellabeat Case Study](https://www.kaggle.com/datasets/oliviasavelson/bellabeat-case-study) (7 CSV files, ~117 kB), trending in the *Exercise* category

## Context

Bellabeat makes health-focused smart products for women. Its marketing team wants to know how people actually use fitness trackers (activity, sleep, steps, calories) so it can sharpen the positioning of one of its products. This is the classic "Google Data Analytics capstone" style of problem: a vague business ask that you turn into a clear analysis.

## Data

Several CSVs of daily and/or hourly tracker logs (activity, steps, calories, sleep, weight). Read the data card for the exact files and columns.

**Watch out for:**
- The sample is small. Count unique users per file before drawing conclusions.
- Different files cover different users and date ranges, so joins can quietly drop people.
- Date and time formats differ between files; parse them carefully.

## Tasks

### Level 1 · Warm-up
1. For each file: number of rows, unique users, date range, duplicates, missing values.
2. Clean and standardise dates; remove exact duplicates; document every step.
3. Daily averages: steps, very active minutes, sedentary minutes, sleep hours.

### Level 2 · Core analysis
4. Segment users by average daily steps (for example: sedentary < 5,000; lightly active 5,000–7,499; fairly active 7,500–9,999; very active ≥ 10,000). Show the size and behaviour of each segment.
5. Which weekdays and hours are most and least active? When do users wear the device less?
6. Is there a relationship between activity and sleep? Show it with a scatter plot and a correlation, and say whether it is strong enough to market on.

### Level 3 · Stretch
7. Define a "device engagement" score (days logged, hours worn, sleep tracked). Which segment is most at risk of abandoning the device?
8. Write 3 marketing recommendations, each tied to one finding, one target segment and one channel (app notification, email, social).

## Deliverable

A short slide deck (6–8 slides) for the marketing team: Ask → Data → Findings → 3 Recommendations → Limits of the data.

## Self-review rubric

| Criterion | Good looks like |
|---|---|
| Cleaning | Every step documented and reproducible |
| Honesty | Sample size and bias stated upfront |
| Insight | Segments are actionable, not just descriptive |
| Recommendations | Each one traces back to a chart |
