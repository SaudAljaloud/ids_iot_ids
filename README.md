# IoT IDS Reproducible Pipeline

Reproducible Python pipeline for intrusion detection experiments on CICIDS2017 and BoT-IoT.

## What This Repository Contains

This project includes:

1. Baseline models: Decision Tree (DT) and Random Forest (RF)
2. Hybrid feature selection: Mutual Information filter + RF importance ranking
3. XGBoost training and evaluation
4. Explainability workflows (LIME and SHAP)
5. Efficiency profiling (model size and inference latency)
6. Table and figure generation for reports

## Datasets

| Dataset | Description | Source |
|---|---|---|
| CICIDS2017 | Enterprise network traffic with benign and attack classes | https://www.unb.ca/cic/datasets/ids-2017.html |
| BoT-IoT | IoT-focused botnet traffic dataset | https://research.unsw.edu.au/projects/bot-iot-dataset |

Place raw CSV files under:

- data/raw/cicids2017/
- data/raw/bot_iot/

## Project Layout

```
ids_iot_ids_paper/
  data/
    raw/
    interim/
    processed/
  outputs/
    figures/
    tables/
    models/
    logs/
  src/
    01_smoke_test_inputs.py
    01b_list_raw_files.py
    02_preprocess_cicids2017.py
    03_preprocess_bot_iot.py
    04_train_baselines.py
    05_train_ensemble_xgb.py
    06_profile_efficiency.py
    07_xai_lime.py
    08_make_figures_tables.py
    09_extra_experiments.py
    config.py
  requirements.txt
  README.md
  LICENSE
```

## Quick Start

From the repository root:

```bash
python -m venv .venv
# Windows PowerShell
.venv\Scripts\Activate.ps1

pip install -r requirements.txt
```

Run the standard pipeline in order:

```bash
python src/01_smoke_test_inputs.py
python src/02_preprocess_cicids2017.py
python src/03_preprocess_bot_iot.py
python src/04_train_baselines.py
python src/05_train_ensemble_xgb.py
python src/06_profile_efficiency.py
python src/07_xai_lime.py
python src/08_make_figures_tables.py
```

Optional extended experiments:

```bash
# all extras
python src/09_extra_experiments.py

# or specific parts only
python src/09_extra_experiments.py a   # multiclass XGBoost
python src/09_extra_experiments.py b   # ablation study
python src/09_extra_experiments.py c   # SHAP plots
```

## Outputs

Generated artifacts are written to:

- outputs/models/: trained model files
- outputs/tables/: CSV and LaTeX-ready tables
- outputs/figures/: confusion matrices, explainability plots, comparison charts

## Reproducibility Notes

- Global random state is configured in src/config.py.
- Several scripts use dataset sampling to keep runtime and memory practical.
- For full-scale runs, ensure enough RAM and disk space for intermediate files.

## License

This project is licensed under the MIT License. See the LICENSE file.
