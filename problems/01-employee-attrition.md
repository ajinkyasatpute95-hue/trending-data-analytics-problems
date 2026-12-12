# 01 · Why do employees leave?

**Level:** Beginner · **Skills:** EDA, binary classification, ROC AUC, HR storytelling
**Source:** [Kaggle Playground Series S6E12: Predicting Employee Attrition](https://www.kaggle.com/competitions/playground-series-s6e12)
**Status on 12 Dec 2026:** live, ~1,500 teams, final submission deadline 31 Dec 2026 (UTC)

## Context

Attrition is expensive: every exit costs hiring time, training and lost knowledge. HR leaders don't just want a model that predicts who will leave. They want to know *which levers* they can pull. This month's Kaggle Playground competition gives a light, synthetic dataset built from real-world HR data, which is ideal for practising the full loop from EDA to model to recommendation.

## Data

- `train.csv`: employee features plus the `attrition` target
- `test.csv`: same features, no target
- `sample_submission.csv`: `id,attrition` (predicted probability)
- Metric: **area under the ROC curve**

**Watch out for:** the data is synthetic, so some relationships may be weaker or noisier than in the original dataset. Don't over-interpret small effects.

## Tasks

### Level 1 · Warm-up
1. Profile every column: type, missing values, cardinality, and distribution.
2. What is the overall attrition rate? Is the target imbalanced?
3. For each categorical feature, compute attrition rate by category. Rank the top 5 categories by attrition rate (with counts, so small groups don't mislead you).

### Level 2 · Core analysis
4. Build a baseline logistic regression and a gradient-boosted model (LightGBM, XGBoost or CatBoost). Report 5-fold cross-validated ROC AUC for each.
5. Use permutation importance or SHAP to find the 5 features that drive attrition the most. Are they things the company can change (pay, overtime, promotion gaps) or things it can't (age, distance from home)?
6. Build an **"at-risk segment" table**: 3 to 5 employee segments with their size, attrition rate and the key reason for it.

### Level 3 · Stretch
7. Pick a probability threshold for an HR retention programme. Assume a retention conversation costs ₹5,000 and a lost employee costs ₹3,00,000. Which threshold minimises expected cost?
8. Submit to the competition and compare your public leaderboard score with your CV score. Explain any gap.

## Deliverable

A notebook plus a one-page HR memo: "Top 3 attrition drivers and what to do about each", with one chart per driver.

## Self-review rubric

| Criterion | Good looks like |
|---|---|
| Data understanding | Rates always shown with counts; imbalance handled |
| Modelling | Clean CV, no leakage, baseline beaten |
| Insight | Drivers split into controllable vs. not |
| Communication | Memo a non-technical HR head can act on |
