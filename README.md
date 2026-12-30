# Computational Fatigue Analysis and Surrogate Modelling of Offshore Wind Turbine Monopile Structures

## Project Overview

This repository presents a computational framework for evaluating fatigue damage in offshore wind turbine monopile foundations under varying environmental conditions.

The framework combines simplified hydrodynamic loading calculations, structural fatigue analysis, and machine learning to investigate the feasibility of rapid fatigue damage estimation.

## Engineering Methodology

The computational workflow consists of:

1. Generating synthetic offshore environmental conditions.
2. Calculating hydrodynamic loads using Morison's equation.
3. Estimating structural bending stresses.
4. Identifying fatigue cycles through rainflow counting.
5. Calculating cumulative fatigue damage using Miner's rule and an S-N curve.
6. Training Random Forest and XGBoost surrogate models.
7. Evaluating prediction accuracy and computational efficiency.

## Data and Scope

The dataset contains 5,000 synthetically generated environmental conditions.

The analysis uses a simplified offshore monopile model and should not be interpreted as a validated assessment of an operating offshore wind turbine.

## Repository Structure

- `data/` - Environmental and fatigue datasets
- `figures/` - Simulation and model evaluation figures
- `models/` - Trained surrogate models
- `src/` - Python source code
- `results.json` - Model evaluation results
- `physics_timing.json` - Computational timing results
- `requirements.txt` - Python dependencies

## Reproducibility

Install the dependencies:

`pip install -r requirements.txt`

Run the scripts in the following order:

1. `src/environmental_data.py`
2. `src/dataset_builder.py`
3. `src/train_model.py`
4. `src/generate_plots.py`

## Limitations

- Environmental conditions are synthetically generated.
- Wave loading uses a simplified regular-wave approximation.
- Wind loading is represented using a quasi-static approximation.
- The model assumes a fixed water depth and monopile geometry.
- Predictions have not been validated against field measurements.

## Computational Verification

The complete computational workflow was executed successfully using GitHub Actions with Python 3.12.

The workflow includes environmental data generation, fatigue dataset construction, surrogate model training, evaluation, and figure generation.

### Model Performance

| Metric | Random Forest | XGBoost |
|---|---:|---:|
| R² (log space) | 0.9986 | 0.9954 |
| R² (raw space) | 0.9571 | 0.9173 |
| MAE (log space) | 0.0123 | 0.0203 |
| MAPE | 2.8% | 4.8% |
| Training time | 0.70 s | 0.14 s |
| Inference time | 67.08 µs/sample | 3.83 µs/sample |

## Results and Visualisation

### 1. Predicted vs Actual Fatigue Damage

![Predicted vs Actual Fatigue Damage](figures/predicted_vs_actual.png)

This figure compares fatigue damage predicted by the surrogate model with values calculated using the physics-based fatigue framework. The comparison illustrates the model's ability to approximate the computational fatigue results.

### 2. Residual Analysis

![Residual Analysis](figures/residuals.png)

The residual plot illustrates the differences between predicted and calculated fatigue damage values, providing insight into prediction errors and potential systematic deviations.

### 3. Feature Importance

![Feature Importance](figures/feature_importance.png)

This figure illustrates the relative influence of environmental input parameters on the surrogate model's predictions, helping identify the variables most relevant to fatigue damage estimation.

### 4. Computational Speed Comparison

![Computational Speed Comparison](figures/speed_comparison.png)

This figure compares the computational performance of the evaluated models, highlighting the trade-off between predictive accuracy and computational efficiency.

### Engineering Interpretation

Random Forest achieved higher predictive accuracy, while XGBoost demonstrated substantially faster inference.

XGBoost was selected as the preferred surrogate model for applications where computational speed is prioritized.

The Random Forest results reproduced the original reported values to the displayed precision. Minor differences were observed in XGBoost performance.

These results were obtained using synthetic environmental data and a simplified physics-based fatigue model. They do not establish predictive accuracy against measured offshore fatigue damage.

### Reproducibility

The computational workflow can be executed through GitHub Actions using the `Verify Offshore Fatigue Model` workflow.

https://github.com/TusharKanamaluru/Computational-Fatigue-Analysis-and-Surrogate-Modelling-of-Offshore-Wind-Turbine-Monopile-Structures/actions/runs/50242970446

The workflow regenerates results within the GitHub Actions environment without overwriting the original repository files.


