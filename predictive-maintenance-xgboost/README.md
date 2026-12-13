# AI-Augmented Predictive Maintenance

Predicting machine failures early from sensor data, so maintenance can happen before a breakdown rather than after it.

**Author:** Sasidhar Sure · MSc Cloud Computing (Distinction), University of Leicester

## Data

**AI4I 2020 Predictive Maintenance dataset** (UCI): 10,000 records of air and process temperature, rotational speed, torque, tool wear and product type. Only **3.4% are failures**, so accuracy alone is misleading; the project is evaluated on failure-class recall, F1, ROC-AUC and PR-AUC.

## Method

| Phase | What it does |
| --- | --- |
| 1 | Direct download from source, data-quality audit, data dictionary, removal of leakage columns (failure-mode flags) and IDs, stratified train / validation / test split |
| 2 | EDA, outlier diagnostics, engineered temperature differential, scaler comparison, mutual-information and permutation feature ranking |
| 3 | Logistic Regression, Random Forest, SVM and XGBoost with class weighting and SMOTE; XGBoost tuned by grid search; PR-AUC, MCC, Brier score and probability calibration |
| 4 | SHAP global and local explanations, maintenance risk categories, false-negative analysis, cost-saving logic, executive dashboard |
| 5 | Decision-support prototype: user input → failure risk → maintenance recommendation |

## Key results (unseen test set, 1,500 machines, 51 failures)

| Metric | XGBoost |
| --- | --- |
| Failures caught (recall) | 86% |
| ROC-AUC | 0.985 |
| PR-AUC | 0.89 (chance level 0.034, so 26x better) |
| Matthews correlation | 0.69 |

## How to run

Open `Predictive_Maintenance.ipynb` in Google Colab and run all cells. The dataset downloads automatically.

## Tech stack

Python · pandas · scikit-learn · XGBoost · imbalanced-learn (SMOTE) · SHAP · Matplotlib · Google Colab
