# Intelligent Network Intrusion Detection with Machine Learning

Detecting cyber-attacks in network traffic, with a strict, leakage-controlled evaluation and an honest test of how far results generalise to a different dataset.

**Author:** Sasidhar Sure · MSc Cloud Computing (Distinction), University of Leicester

## Data

- **CICIDS2017**: modern labelled network flows (DDoS, DoS, PortScan, brute force, web attacks, botnet and more), sampled for Colab-friendly runs.
- **NSL-KDD**: official train / test split, used as a second benchmark and as the target for a cross-dataset transfer study.

## Method

| Phase | What it does |
| --- | --- |
| 1 | Bounded loading, cleaning, removal of train–test overlap, EDA |
| 2 | Independent partitions for base training, tuning, stacking, threshold calibration and testing, so no step sees the test data |
| 3 | Grid search for Random Forest, XGBoost, SVM and decision tree (average precision) |
| 4 | LSTM tuned with Keras Tuner |
| 5 | Leakage-controlled stacked ensemble; decision thresholds chosen on the calibration split only; paired bootstrap comparison of models |
| 6 | Cross-dataset transfer (CICIDS2017 → NSL-KDD) to test generalisation |
| 7 | SHAP explanations for correct detections and false positives |

## Key results (held-out CICIDS2017 test set, 3,627 flows)

| Model | Accuracy | Attack precision | Attack recall | Attack F1 |
| --- | --- | --- | --- | --- |
| XGBoost | 99.6% | 0.996 | 0.977 | 0.987 |
| Random Forest | 99.5% | 0.989 | 0.979 | 0.984 |
| Stacked ensemble | 99.3% | 1.000 | 0.949 | 0.974 |

The cross-dataset study shows that models trained on one network do not transfer well to another, a known open problem that the notebook reports as measured rather than hiding.

## How to run

Open `Network_Intrusion_Detection.ipynb` in Google Colab and run all cells. A `FAST` mode caps data size so the full pipeline runs in a few minutes.

## Tech stack

Python · pandas · scikit-learn · XGBoost · TensorFlow / Keras · Keras Tuner · SHAP · Google Colab
