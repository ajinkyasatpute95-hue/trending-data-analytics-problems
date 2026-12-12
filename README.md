# Trending Data Analytics Problem Sets (December 2026)

A curated set of 12 hands-on data analytics problems, built around datasets and challenges that are trending on Kaggle right now. Each problem has real, downloadable data, a business or research question, tiered tasks (warm-up → core → stretch), a deliverable, and a self-review rubric.

Snapshot taken: **12 December 2026**, from Kaggle's Trending Datasets and live Competitions/Hackathons pages. Team counts, download counts and deadlines change daily, so check each link before you start.

## The problem sets

| # | Problem | Data source | Level | Core skills |
|---|---------|-------------|-------|-------------|
| 01 | [Why do employees leave?](problems/01-employee-attrition.md) | Kaggle Playground S6E12 | Beginner | EDA, classification, ROC AUC, HR storytelling |
| 02 | [Bellabeat: smart-device usage for marketing](problems/02-bellabeat-marketing-case.md) | Kaggle dataset | Beginner | Data cleaning, segmentation, marketing recommendations |
| 03 | [GTA VI launch vs. history: reading company disclosures](problems/03-gta-vi-launch-disclosures.md) | Kaggle dataset (SEC EDGAR) | Beginner–Intermediate | Time series, financial metrics, comparing like with like |
| 04 | [Who can't afford the basics in Europe?](problems/04-europe-material-deprivation.md) | Kaggle dataset (Eurostat) | Intermediate | Panel data, survey breaks, gap analysis |
| 05 | [Global poverty & inequality dashboard](problems/05-global-poverty-inequality.md) | Kaggle dataset (Our World in Data) | Intermediate | Dashboards, indicator design, cross-country comparison |
| 06 | [Bolivia's dollar: official vs. parallel rate](problems/06-bolivia-fx-parallel-market.md) | Kaggle dataset | Intermediate | Time series, spreads, volatility, event analysis |
| 07 | [Thru-hiking survey: gear, pace, injuries, cost](problems/07-thru-hiking-survey.md) | Kaggle dataset | Intermediate | Survey analysis, cross-tabs, significance tests |
| 08 | [Prediction-market "Up/Down" analysis](problems/08-polymarket-updown-sql.md) | Kaggle dataset (SQLite) | Intermediate–Advanced | SQL, calibration, market microstructure |
| 09 | [Name That LLM: text analytics](problems/09-name-that-llm-text-analytics.md) | Kaggle Featured Competition | Advanced | Stylometry, text features, classification |
| 10 | [Soccer feature design across two data providers](problems/10-soccer-two-provider-features.md) | Kaggle Community Hackathon | Advanced | Feature engineering, data reconciliation, event data |
| 11 | [NFL Big Data Bowl 2027: Combine → NFL performance](problems/11-nfl-big-data-bowl-2027.md) | Kaggle Featured Hackathon | Advanced | Tracking data, metric design, sports analytics writeup |
| 12 | [Early warning for dengue & malaria in Colombia](problems/12-colombia-disease-early-warning.md) | Kaggle Community Competition | Advanced | Forecasting, spatial panel data, public-health analytics |

## New: learning roadmaps

**Fresher or beginner?** Start with [`roadmap/beginner-track.md`](roadmap/beginner-track.md): an 8-step path from Python basics to your first AI app, with free resources and a portfolio plan.

**Already know Python?** [`roadmap/python-ai-ml-roadmap.md`](roadmap/python-ai-ml-roadmap.md) is an 8-stage path through the Python tools and algorithms that matter most for AI/ML right now: uv and Ruff, Polars and DuckDB, PyTorch, a transformer from scratch, LoRA fine-tuning, RAG and agents with MCP, MLOps, and one advanced algorithm (MoE, Mamba, flow matching, GRPO and more). Each stage has a mini-project, and several reuse the problem sets below.

## How each problem is structured

1. **Context**: the question and why it matters.
2. **Data**: link, files, and the traps to watch for.
3. **Tasks**: Level 1 (warm-up), Level 2 (core analysis), Level 3 (stretch).
4. **Deliverable**: what "done" looks like.
5. **Self-review rubric**: how to judge your own work.

## Suggested learning paths

- **New to analytics:** 01 → 02 → 03 → 07
- **Business / marketing analyst:** 02 → 01 → 05 → 03
- **Economics / public policy:** 04 → 05 → 06 → 12
- **SQL focus:** 08, then redo 01 and 04 entirely in SQL (DuckDB works well with CSV and Parquet)
- **Portfolio-grade (competition-backed):** 09, 10, 11, 12

## Getting started

```bash
# Python environment
pip install pandas numpy matplotlib seaborn scikit-learn duckdb jupyter

# Kaggle CLI (needs a Kaggle account and API token)
pip install kaggle
kaggle datasets download -d rabieelkharoua/europeans-who-cannot-afford-basics-2015-2025 -p data/ --unzip
kaggle competitions download -c playground-series-s6e12 -p data/
```

For competitions, join the competition on Kaggle and accept its rules before downloading the data.

Use [`templates/solution-template.md`](templates/solution-template.md) to write up each solution, and put your work in `solutions/<problem-number>-<your-name>/`.

## Repo layout

```
.
├── README.md
├── problems/              # 12 problem statements
├── roadmap/
│   ├── beginner-track.md
│   └── python-ai-ml-roadmap.md
├── templates/
│   └── solution-template.md
└── solutions/             # your notebooks and writeups go here
```

## Notes and licences

- The problem statements in this repo are original. The data belongs to its publishers; each problem links to the source and its licence on Kaggle (for example CC0, CC BY 4.0 or competition rules).
- Competition data usually can't be redistributed. Download it from Kaggle and don't commit it to this repo (`data/` is in `.gitignore`).
- Check deadlines and rules on Kaggle before entering any competition or hackathon.
