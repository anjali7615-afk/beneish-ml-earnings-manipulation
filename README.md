# Can Machine Learning Beat the Beneish M-Score?

### Detecting Potential Earnings Manipulation with Interpretable Models

## Project Overview

This research project investigates whether machine learning
models can identify potential earnings manipulation more
effectively than the traditional Beneish M-Score.

The study compares the performance of the traditional
accounting-based screening method against machine learning
approaches using financial statement indicators.

## Research Objectives

1. Compare machine learning models against the published
   Beneish M-Score.
2. Investigate whether extended financial features improve
   predictive performance.
3. Understand model predictions using explainable AI.
4. Evaluate model performance using audit-budget and
   cost-sensitive metrics.

## Models Used

- Beneish M-Score
- Logistic Regression
- Random Forest
- XGBoost

## Feature Sets

**Beneish-8 Features**

The eight traditional Beneish financial indices.

**Extended Features**

Additional financial indicators covering receivable growth,
inventory growth, profitability, soft assets, leverage
and gross margin.

## Evaluation Metrics

- PR-AUC
- ROC-AUC
- Recall@10%
- F1 Score
- Cost-sensitive evaluation

## Explainability

The research uses SHAP and feature importance analysis
to understand which financial indicators influence
model predictions.

## Repository Structure

- data/ - Dataset documentation and data files
- src/ - Python implementation
- results/ - Evaluation results and visualisations
- notebooks/ - Exploratory analysis
- tests/ - Project tests

## Current Status

Repository setup and documentation are in progress.

The original Python implementation and dataset are
pending recovery and verification.

## Limitations

The dataset identifies cases associated with SEC
enforcement actions. Therefore, the models identify
patterns associated with detected potential manipulation,
rather than proving that manipulation occurred.

## Authors

Puneet Sharma  
Anjali Yadav

Goa Institute of Management
