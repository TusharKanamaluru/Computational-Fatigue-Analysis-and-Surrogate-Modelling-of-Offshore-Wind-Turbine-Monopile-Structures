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

## Source and Attribution

This repository republishes the fatigue surrogate modelling framework developed by Opeyemi Bamidele, with permission. The original numerical results, datasets, and figures are retained. The original MIT license and copyright notice are preserved in the `LICENSE` file.

Original repository:
https://github.com/Opeyemi-Bamidele/fatigue_surrogate_modeling/
