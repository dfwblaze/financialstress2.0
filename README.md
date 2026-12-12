# Mobile Money Financial Stress Prediction

## Objective
Predict 30-day customer financial stress using 6 months (180 days) of mobile money transaction history.

## Evaluation
Weighted score combining:
- **Log Loss (60% weight):** Penalizes confident wrong probability estimates.
- **ROC-AUC (40% weight):** Measures ranking between stressed and non-stressed customers.

## Planned Structure
- `src/` — Feature engineering, validation, training, and calibration scripts
- `notebooks/` — EDA, visualizations, experiments, and final walkthrough
- `reports/figures/` — Saved charts and visual deliverables

## Status / Notes
- Initialized repository and project outline.
