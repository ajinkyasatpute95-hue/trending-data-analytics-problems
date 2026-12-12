# 09 · Name That LLM: text analytics

**Level:** Advanced · **Skills:** Stylometry, text feature engineering, multiclass classification
**Source:** [Kaggle Featured Competition: Name That LLM](https://www.kaggle.com/competitions/name-that-llm), "Identify the model behind the text". $50,000 prize pool, ~9,100 teams, about a month left on 12 Dec 2026. Several of this month's trending *Text Data* datasets are community-built companions to it.

## Context

As AI-written text spreads, publishers, educators and platforms want to know *which* model wrote a passage. Different models leave different fingerprints: word choice, sentence length, punctuation habits, formatting and hedging. This competition asks you to identify the model behind a piece of text.

## Data

Competition train/test files of passages labelled with the model that produced them (see the competition's Data tab for exact files, labels and metric). Community datasets such as "NTL ... Matched Pairs" add extra examples. **Check the competition rules on external data before using them.**

## Tasks

### Level 1 · Warm-up
1. Label distribution: how many classes, how balanced?
2. Basic text stats per model: average length, sentence count, vocabulary richness (type-token ratio), share of markdown/bullets.

### Level 2 · Core analysis
3. Build **interpretable stylometric features**: punctuation rates (em dash, semicolon, colon), function-word frequencies, average sentence length, use of hedges ("however", "it's important to note"), list and heading usage.
4. Train a baseline: TF-IDF (word and character n-grams) + logistic regression. Report the competition metric in cross-validation.
5. Which features best separate the two most-confused models? Show a confusion matrix and the top distinguishing n-grams.

### Level 3 · Stretch
6. Fine-tune a small transformer (e.g. DeBERTa-v3-small) and compare with the baseline.
7. Robustness: if you paraphrase or truncate passages, how much does accuracy drop? What does that say about real-world use?

## Deliverable

A notebook plus a writeup: "What gives each model away", with 3 to 5 charts of fingerprint features.

## Self-review rubric

| Criterion | Good looks like |
|---|---|
| EDA | Fingerprints shown, not just a model score |
| Modelling | Strong baseline, clean CV, no test leakage |
| Interpretation | Confusions explained with evidence |
| Rules | External data only if the rules allow it |
