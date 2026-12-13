# Fixed-Wing UAV Path-Following Guidance: A Monte Carlo Benchmark

Implementing, validating and comparing five path-following guidance laws for fixed-wing UAVs, reproducing the benchmark of Sujit, Saripalli and Sousa (IEEE Control Systems Magazine, 2014).

**Author:** Sasidhar Sure · MSc Cloud Computing (Distinction), University of Leicester

## What it does

| Section | Content |
| --- | --- |
| A | Dubins kinematic UAV model at 20 Hz, mission geometry, wind model |
| B | Five guidance laws: Carrot-Chasing, Nonlinear Guidance Law (NLGL), Pure-Pursuit-with-LOS (PLOS), Vector Field, LQR |
| C | Single-run validation, trajectory and time-series plots |
| D | 1,000-run Monte Carlo comparison under random wind, Pareto front of accuracy vs control effort |
| E | No-wind and high-wind cases, parameter sensitivity, bug demonstrations |

## Key results (1,000 Monte Carlo runs with wind)

| Rank | Algorithm | Mean tracking error | Mean control effort |
| --- | --- | --- | --- |
| 1 | Vector Field | 1,910 ± 261 | 66 |
| 2 | LQR | 2,479 ± 114 | 118 |
| 3 | PLOS | 2,577 ± 96 | 196 |
| 4 | NLGL | 2,586 ± 129 | 34 |
| 5 | Carrot-Chasing | 2,741 ± 41 | 37 |

Vector Field gives about **30% lower tracking error** than Carrot-Chasing; NLGL uses the least control effort.

## Three implementation bugs found and fixed

1. **Cross-track error sign convention**: the common formula makes Vector Field, LQR and PLOS steer away from the path.
2. **Loiter tangent direction**: reverses the orbit direction for PLOS and LQR.
3. **LQR instability under wind**: the linearisation ignores wind drift and diverges beyond 60 m; fixed with a capture mode.

## How to run

Open `UAV_Path_Following.ipynb` in Google Colab and run all cells (about 4 minutes, CPU only).

## Tech stack

Python · NumPy · SciPy · Matplotlib · Google Colab
