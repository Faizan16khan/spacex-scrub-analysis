# Understanding SpaceX Launch Scrub Decisions: From Weather Prediction to Operational Rules

## TL;DR:
This project began with the goal of predicting SpaceX launch scrubs using weather conditions in the 24 hours prior to launch. Contrary to intuition, weather-only models performed near or worse than random. As the analysis progressed, operational factors, particularly launch window flexibility and booster reuse, emerged as the dominant drivers of scrub decisions. Logistic regression diagnostics revealed nonlinear effects and threshold behavior, motivating a transition to shallow decision trees. The final model focuses on explaining scrub decision structure rather than maximizing predictive accuracy.

## Problem Statement:
Launch scrubs are expensive, operationally disruptive, and sometimes unavoidable. While weather is often cited as the primary reason for scrubs, launch decisions are ultimately made under a combination of technical, scheduling, and safety constraints. Understanding what actually drives scrub decisions is important not only for operational efficiency, but also for building realistic decision-support systems in safety-critical domains. This project asks a simple question: are launch scrubs driven by probabilistic weather risk, or by discrete operational rules?

## Data Sources:

- SpaceX API: launch metadata and operational variables

- NOAA Weather Data: historical weather conditions prior to launch

- Scrub Labels: inferred from mission descriptions using keyword matching, with limited manual augmentation to mitigate extreme class imbalance

## Data Organization

- `data/raw/`: Intended for immutable raw data as ingested from external sources.
  In this project, data was fetched directly from public APIs and transformed in-memory
  within notebooks, so raw API responses were not persisted to disk.

- `data/processed/`: Cleaned and feature-engineered datasets used for analysis and modeling.

## Modeling Approach:

- Operations-only baselines: Modeled operational variables such as launch window length and booster reuse to isolate their contribution.

- Weather-only baselines: Tested whether short-term weather variables alone carry predictive signal. Mutual Information analysis was used to guide feature selection.

- Combined models: Weather and operational features were combined to evaluate interaction effects and relative importance.

- Interpretability focus: Logistic regression diagnostics exposed nonlinear effects and sign reversals, indicating violations of linear assumptions. This motivated a shift toward shallow decision trees to expose threshold-based decision logic.

## Key Findings:

- Weather variables alone provide little predictive signal except in extreme edge cases.

- Operational factors dominate scrub decisions, particularly launch window flexibility and booster reuse count.

- Scrub behavior is not driven by smooth probabilistic risk accumulation, but by discrete thresholds and operational constraints.

- Decision trees consistently prioritize operational variables at early splits, reinforcing a rule-based interpretation of launch decisions.

## Why This Matters:

In safety-critical systems like spaceflight, understanding why a decision is made is often more valuable than predicting outcomes with marginally higher accuracy. This project demonstrates that blindly optimizing predictive performance can obscure underlying decision structure. By shifting focus from prediction to explanation, the analysis provides a clearer view of how real-world operational decisions are made under uncertainty.

## Limitations:

This analysis is constrained by public data availability, limited sample size, and incomplete visibility into internal launch criteria and real-time telemetry. Scrub labels are inferred from mission descriptions rather than authoritative operational records, and a small number of scrubbed launches were manually added to reduce extreme class imbalance—not to claim label completeness. Within these constraints, the project prioritizes interpretability and structural insight over raw predictive performance.

## Repo Structure

```text
spacex-scrub-analysis/
├── README.md
├── data/
│   ├── raw/                 # Intended for immutable raw data (not persisted here)
│   └── processed/           # Cleaned and feature-engineered datasets
│       ├── full_data.csv
│       ├── ops_data.csv
│       ├── ops_eda_data.csv
│       ├── ops_weather_merged.csv
│       └── weather_data.csv
└── notebooks/
    ├── 01_data_collection.ipynb
    ├── 02_ops_eda.ipynb
    ├── 03_weather_eda.ipynb
    ├── 04_baseline_models.ipynb
    ├── 05_combined_analysis.ipynb
    └── 06_decision_tree_interpretation.ipynb