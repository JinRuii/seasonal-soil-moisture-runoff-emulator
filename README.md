# Seasonal Soil Moisture and Runoff Emulator for Great Britain

This repository contains code used to build, run and validate a seasonal 1 km emulator for soil moisture and runoff-related variables across Great Britain under future climate scenarios.

The workflow uses historical CHESS-land hydrological targets, CHESS-met/CHESS-SCAPE climate predictors, PFT/land-use information, soil properties, terrain features and related hydroclimatic covariates. The main preferred model is a process-informed hybrid emulator. A five-model comparison workflow is also included.

## Repository Structure

```text
scripts/
  data_preprocessing/   Data download and preprocessing scripts
  modeling/             Model input checks, model fitting and prediction scripts
  visualization/        Figure generation and summary plotting scripts
  validation/           G2G validation processing scripts

slurm/                  Example KCL CREATE HPC Slurm job scripts
docs/                   Method notes and upload documentation
```

## Main Workflow

1. Prepare seasonal 1 km predictor datasets from CHESS-met, CHESS-SCAPE, PFT/land-use, soil, terrain and hydroclimatic sources.
2. Prepare seasonal CHESS-land hydrological targets for soil moisture and runoff.
3. Train and compare five emulator families, including linear, tree-based, neural-network and process-informed hybrid approaches.
4. Run the selected process-informed hybrid emulator for 2020-2079 under RCP2.6, RCP4.5 and RCP8.5.
5. Validate projected soil moisture and runoff-related behaviour using G2G soil moisture and river-flow products driven by UKCP18 Regional RCM RCP8.5.

## Main Scripts

- `scripts/modeling/run_model_all_scenarios.py`  
  Runs model fitting and future prediction for all selected scenarios and members.

- `scripts/modeling/check_inputs_v2.py`  
  Checks the required seasonal NetCDF inputs before model execution.

- `scripts/modeling/check_reasonableness_v2.py`  
  Performs post-processing checks on predicted trends and hydrological consistency.

- `scripts/visualization/make_ppt_figures_all_rcps_by_model.py`  
  Generates publication/PPT-style figures comparing RCP trajectories and model outputs.

- `scripts/validation/process_g2g_validation_full_hpc.py`  
  Processes full G2G soil moisture and river-flow validation NetCDF files into seasonal 1 km validation grids.

## HPC Usage

The Slurm scripts in `slurm/` are written for KCL CREATE HPC. Paths may need to be adapted for another environment.

Example:

```bash
cd /scratch/users/USER/emulator_seasonal/scripts/HPC_code_v2_5models
sbatch run_all_5models_array.slurm
```

For G2G validation:

```bash
cd /scratch/users/USER/emulator_seasonal/validation_g2g
sbatch run_g2g_validation_full_hpc.slurm
```

## Python Environment

The code was run with Python 3.11. Key packages include:

- numpy
- pandas
- scipy
- scikit-learn
- lightgbm
- xgboost
- netCDF4
- xarray
- matplotlib
- seaborn
- joblib
- tqdm
- psutil
- pygam
- shap

See `requirements.txt` for a draft environment specification.

## Data Availability

Processed emulator outputs and validation products are intended for deposition on Zenodo. The raw source datasets are not redistributed in this repository. Users should obtain raw datasets from the original providers and follow their licensing terms.

## Validation Note

G2G soil moisture provides a useful external process-level validation for future soil moisture change. G2G river flow is not identical to local grid-cell total runoff, so runoff validation should be interpreted as hydrological consistency evidence rather than direct one-to-one validation.

## License

The code is released under the MIT License. Check upstream data licenses before redistributing processed datasets.

