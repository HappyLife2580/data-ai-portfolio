# Uncertainty-Aware Prediction of Building Energy Efficiency

Predicting the **heating load** of buildings from their design features, and quantifying **how much each prediction can be trusted**, using deterministic, probabilistic and Bayesian machine learning models.

**Author:** Sasidhar Sure · MSc Cloud Computing (Distinction), University of Leicester

## Why it matters

A single number ("this building needs 18 kWh/m² of heating") hides how reliable that number is. For energy planning, a prediction with an honest error range is far more useful. This project compares models on accuracy **and** on the quality of their uncertainty estimates.

## Data

- **UCI Energy Efficiency dataset** (id 242): 768 simulated buildings, 8 design features (relative compactness, surface, wall and roof area, overall height, orientation, glazing area and its distribution), targets heating and cooling load (kWh/m²). Heating load is the main target.
- **California Housing dataset** (20,640 records): used in Phase 9 to test whether the modelling pipeline generalises to a larger, noisier dataset.

## Method

| Phase | What it does |
| --- | --- |
| 3 | Data quality checks, exploratory analysis, correlation and multicollinearity (VIF) analysis |
| 4 | Feature engineering (interaction terms) and PCA (5 components keep 95% of variance) |
| 5 | Deterministic models with 5-fold cross-validation: Linear, Ridge, Lasso, ElasticNet, principal-component regression, Random Forest |
| 6 | Probabilistic models with 90% prediction intervals: linear quantile regression, gradient-boosting quantile regression, Gaussian process regression (Matérn kernel) |
| 7 | Bayesian linear regression in PyMC (NUTS sampling, convergence checked with R-hat and effective sample size), 95% credible intervals |
| 8 | Comparison of all 10 models on accuracy (MAE, R²) and uncertainty quality: coverage (PICP), mean interval width (MPIW) and normalised width (PINAW) |
| 9 | Re-run of the deterministic, probabilistic and Bayesian pipeline on California Housing |

## Key results (heating load, held-out test set of 154 buildings)

| Model | Type | MAE (kWh/m²) | R² | Interval coverage | Mean interval width (kWh/m²) |
| --- | --- | --- | --- | --- | --- |
| Random Forest | Deterministic | 0.36 | 0.997 | – | – |
| Gradient-boosting quantile | Probabilistic (90%) | 0.36 | 0.997 | 84.4% | 3.01 |
| **Gaussian process** | Probabilistic (90%) | 0.42 | 0.997 | **92.9%** | **2.29** |
| Linear quantile regression | Probabilistic (90%) | 2.00 | 0.916 | 87.0% | 6.90 |
| Bayesian linear regression | Bayesian (95%) | 2.04 | 0.920 | 87.7% | 10.78 |

- **Selected model: Gaussian process regression.** It matches the best point accuracy and gives the narrowest intervals with coverage closest to the target, so its uncertainty is both honest and useful.
- Tree ensembles predict best, but gradient-boosting intervals under-cover (84% vs 90% target).
- On California Housing, Random Forest reached R² 0.81, against 0.63 for linear models.

## How to run

1. Open `Energy_Efficiency_Uncertainty.ipynb` in Google Colab or Jupyter.
2. Install dependencies: `pip install -r requirements.txt`
3. Run all cells. The dataset is downloaded automatically through `ucimlrepo`; each phase saves its tables, plots and trained models to a `phaseN_outputs/` folder.

## Tech stack

Python · pandas · NumPy · scikit-learn · statsmodels · PyMC · ArviZ · Matplotlib · seaborn · Google Colab
