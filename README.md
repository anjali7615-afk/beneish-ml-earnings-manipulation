# Can Machine Learning Beat the Beneish M-Score?

### Detecting Potential Earnings Manipulation with Interpretable Models

An academic research project exploring whether machine learning models can improve the detection of potential earnings manipulation compared with the traditional Beneish M-Score.

---

## Project Overview

Earnings manipulation can distort the financial information used by investors, lenders, auditors and regulators.

The Beneish M-Score is a widely used accounting-based screening model that identifies financial patterns associated with potential earnings manipulation.

This project investigates whether machine learning techniques can improve upon the traditional M-Score by comparing Logistic Regression, Random Forest and XGBoost models using both traditional Beneish financial indices and an extended set of financial features.

The study also explores model interpretability to understand which financial indicators influence predictions.

## Research Objectives

The project addresses four primary research questions:

1. **Model Performance:** Do machine learning models outperform the published Beneish M-Score when using the same financial indices?
2. **Feature Engineering:** Do additional financial indicators improve predictive performance?
3. **Model Interpretability:** Which financial variables drive model predictions, and how closely do they align with the Beneish M-Score weights?
4. **Robustness:** How do models perform under ranking-based, audit-budget and cost-sensitive evaluation metrics?

## Dataset

The research uses the Compustat–AAER dataset compiled by Bao et al. (2020).

**Dataset characteristics:**

- Geographic coverage: United States
- Observation period: 1990–2014
- Initial observations: 146,045 firm-years
- Final analytical sample: 109,588 firm-years
- Positive observations: 806
- Positive class prevalence: 0.74%

A firm-year is classified as a potential manipulator when an SEC Accounting and Auditing Enforcement Release (AAER) alleges a misstatement in that year's financial statements.

**Note:** The labels represent detected cases associated with enforcement actions, not every instance of actual earnings manipulation.

The original dataset is not included in this repository. Refer to the `data/README.md` file for dataset source information and instructions.

## Methodology

The research follows a time-respecting machine learning pipeline.

### 1. Data Preprocessing

- Removal of observations with unavailable or undefined financial indices.
- Winsorisation at the 1st and 99th percentiles.
- Median imputation.
- Feature scaling applied to Logistic Regression models.
- Preprocessing fitted using training data only.

### 2. Feature Engineering

**Beneish-8 Feature Set**

The traditional financial indices include:

- DSRI – Days Sales in Receivables Index
- GMI – Gross Margin Index
- AQI – Asset Quality Index
- SGI – Sales Growth Index
- DEPI – Depreciation Index
- SGAI – Sales, General and Administrative Expenses Index
- TATA – Total Accruals to Total Assets
- LVGI – Leverage Index

**Extended Feature Set**

Additional indicators include:

- Receivable growth
- Inventory growth
- Return on Assets (ROA)
- Soft assets ratio
- Leverage level
- Gross margin level

### 3. Machine Learning Models

The study compares:

- Beneish M-Score (traditional benchmark)
- Logistic Regression
- Random Forest
- XGBoost

The machine learning models are evaluated using both the Beneish-8 and extended feature sets.

### 4. Model Validation

An expanding-window validation approach is used, with test years from 2003 to 2008.

A two-year gap is maintained between training observations and each test year to account for enforcement delays.

Hyperparameter tuning uses three-fold firm-grouped cross-validation, ensuring that observations from the same firm remain within one fold.

### 5. Evaluation Metrics

The study uses:

- PR-AUC (Precision-Recall Area Under Curve)
- ROC-AUC (Receiver Operating Characteristic Area Under Curve)
- Recall@10%
- F1 Score
- Cost-sensitive evaluation

These metrics are particularly relevant because the dataset contains a highly imbalanced target variable.

## Results and Performance

The following results are reported in the research paper and accompanying experiment outputs.

### Out-of-Sample Performance

| Model | Feature Set | Mean PR-AUC |
|---|---|---:|
| Beneish M-Score | Fixed coefficients | 0.0119 |
| Logistic Regression | Beneish-8 | 0.0121 |
| Random Forest | Beneish-8 | 0.0151 |
| XGBoost | Beneish-8 | 0.0208 |
| Logistic Regression | Extended | 0.0171 |
| Random Forest | Extended | 0.0136 |
| XGBoost | Extended | 0.0149 |

*Values represent mean PR-AUC across test years 2003–2008.*

### Key Findings

- Machine learning models show improvements over the traditional Beneish M-Score on certain evaluation metrics.
- XGBoost with the Beneish-8 feature set achieves the highest mean PR-AUC of 0.0208.
- Extended financial features improve Logistic Regression performance, but do not improve the PR-AUC of Random Forest or XGBoost compared with their Beneish-8 versions.
- Recall@10% indicates that machine learning models can identify a larger share of detected cases within a limited review budget during the main test period.
- Model importance analysis identifies SGI, TATA and DSRI among the important financial indicators.

### Explainability Analysis

The study uses SHAP-based analysis for tree models and coefficient-based importance for Logistic Regression.

The resulting importance rankings are compared against the traditional Beneish M-Score weights using Spearman rank correlation.

This helps assess whether machine learning models rely on financial indicators similar to those used by the traditional accounting model.

## Repository Structure

```text
beneish-ml-earnings-manipulation/
│
├── data/
│   └── README.md
│
├── docs/
│   └── README.md
│
├── notebooks/
│
├── results/
│   ├── contrasts.csv
│   ├── importance.csv
│   ├── importance_mean.csv
│   ├── metrics_by_year.csv
│   ├── metrics_summary.csv
│   ├── mscore_sensitivity.csv
│   ├── predictions.csv.gz
│   ├── rank_agreement.csv
│   ├── run_metadata.json
│   ├── threshold_metrics.csv
│   ├── thresholds.csv
│   └── ...
│
├── src/
│   ├── analysis.py
│   ├── features.py
│   ├── figures.py
│   ├── make_tables.py
│   └── run_experiment.py
│
├── tests/
│
├── .gitignore
└── README.md
```

## Limitations

The study acknowledges several limitations:

- Enforcement-based labels capture detected cases rather than all instances of manipulation.
- The dataset contains a highly imbalanced target variable.
- Certain financial statement items are unavailable, requiring approximations in the calculation of some Beneish indices.
- Industry and economic regime shifts are not explicitly modelled.
- SHAP and feature importance indicate model associations, not causal relationships.
- The sample's prevalence may differ from actual population prevalence.

## Current Repository Status

The repository contains the Python implementation, experiment outputs, performance metrics and supporting metadata.

The original source dataset is not included and must be obtained separately from the source repository. The processed analytical panel is generated by the experiment pipeline and is not committed.

The reported results are based on the saved experiment outputs. A complete independent end-to-end reproduction of the experiment has not yet been verified.

## Future Scope

Potential extensions include:

- Incorporating industry-adjusted financial indicators.
- Adding textual features from Management Discussion and Analysis (MD&A) sections.
- Evaluating the framework using Indian company financial data.
- Exploring additional explainable machine learning techniques.

## References

1. Beneish, M. D. (1999). The detection of earnings manipulation. *Financial Analysts Journal*, 55(5), 24–36.
2. Bao, Y., Ke, B., Li, B., Yu, Y. J., & Zhang, J. (2020). Detecting accounting fraud in publicly traded U.S. firms using a machine learning approach. *Journal of Accounting Research*, 58(1), 199–235.
3. Lundberg, S. M., & Lee, S. I. (2017). A unified approach to interpreting model predictions. *Advances in Neural Information Processing Systems*.

---

**Project:** Big Data Analytics  
**Institution:** Goa Institute of Management

**Authors:** Puneet Sharma and Anjali Yadav
