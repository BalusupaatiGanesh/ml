# Diabetes pipeline

## Reproducing the report

Use Python 3.12.16 in a fresh environment. From this folder, run `python -m pip install -r requirements.txt` before running the analysis. This installs the library versions used to reproduce the report, including XGBoost 3.1.2.

Place `diabetes_pipeline.ipynb` in this folder and the workbook at
`../data/MLNN_assignment_data_2026A.xlsx`.

Install the dependencies and run the notebook from this folder:

```bash
python -m pip install -r requirements.txt
jupyter execute diabetes_pipeline.ipynb
```

The notebook retains all records and uses group-aware splits. It saves figures
in `outputs/` and writes `results_summary.json` next to the notebook.

The searches use 25 draws over five folds for each model and split, so
execution may take several minutes.