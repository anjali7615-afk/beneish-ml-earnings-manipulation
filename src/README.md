# Source Code

This directory contains the Python scripts used to construct the analytical dataset, run the machine learning experiments, evaluate model performance and generate research outputs.

## Files

| File | Description |
|---|---|
| `features.py` | Constructs the Beneish-8 financial indices and six additional financial features. Also calculates the approximate Beneish M-Score. |
| `run_experiment.py` | Executes the expanding-window experiments using Logistic Regression, Random Forest and XGBoost. Handles preprocessing, hyperparameter tuning, predictions and feature-importance calculations. |
| `analysis.py` | Evaluates model performance, calculates ranking metrics, conducts firm-clustered bootstrap comparisons and performs sensitivity analysis. |
| `figures.py` | Generates research figures from the saved experiment results, including model comparisons, yearly performance and feature importance. |
| `make_tables.py` | Generates LaTeX tables from the experiment results for inclusion in the research report. |

## Execution Order

Run the scripts from the repository's root directory in the following order:

**1. Run the experiments**

```bash
python src/run_experiment.py --input data/data_FraudDetection_JAR2020.csv
```

This generates the processed analytical dataset and saves model predictions, thresholds, feature importance and experiment metadata.

**2. Analyse the results**

```bash
python src/analysis.py --data data/clean_panel.csv.gz
```

This generates performance metrics, statistical comparisons and sensitivity-analysis outputs in the `results/` directory.

**3. Generate figures**

```bash
python src/figures.py
```

This creates the research figures using the saved results.

**4. Generate tables**

```bash
python src/make_tables.py
```

This creates LaTeX tables and copies selected figures into the report directory.

## Requirements

Install the Python dependencies listed in the repository's `requirements.txt` before executing the scripts.
