Diabetes workbook: grouping, repair check and modelling

## Reproducing the report

Use Python 3.12.16 in a fresh environment. From this folder, run `python -m pip install -r requirements.txt` before running the analysis. This installs the library versions used to reproduce the report, including XGBoost 3.1.2.

The notebook diabetes_pipeline.ipynb reads the MLNN diabetes workbook, repairs the text cells, groups identical records, draws the plots in quiet blue and compares random forests with XGBoost on group-safe holdouts (seed 521).

Folder layout

  data/MLNN_assignment_data_2026A.xlsx        input workbook, one level above this folder
  diabetes_pipeline/                          this folder
    README.md
    requirements.txt
    diabetes_pipeline.ipynb
    outputs/                                  figures at 300 DPI, created on the first run
    results_summary.json                      written by the notebook

How to run

  pip install -r requirements.txt
  jupyter execute diabetes_pipeline.ipynb

Run both commands from this folder, because the notebook reads the workbook from ../data/ and writes outputs/ and results_summary.json next to itself. The run takes about 80 seconds. To work interactively instead, run jupyter lab in this folder, open the notebook and choose Run All Cells.

What the notebook checks

  776 rows, 722 repaired strings and 157 preserved missing cells.
  768 groups of identical records. All rows are kept, and group_id and group_size are added.
  No group appears on both sides of the test split, the inner validation split or any of the five group folds.

What it writes

  outputs/01_record_counts.png        outcome counts with percentages and majority reference
  outputs/02_outcome_ecdf.png         feature ECDFs by outcome
  outputs/03_pearson_lower.png        lower triangle Pearson correlation
  outputs/04_missing_vs_zeros.png     missing cells and clinical zeros per column
  outputs/05_confusion_matrices.png   confusion matrices
  outputs/06_feature_importance.png   importance of the tuned models
  outputs/07_inner_curves.png         inner validation curves by tree and round
  results_summary.json                test scores and error group feature values

Notes

  Read the workbook with keep_default_na=False. Otherwise pandas turns N/A, n/a, null and None into NaN before they can be counted as missing.
  The ECDF and correlation plots use a masked copy, and the model pipeline applies the same masking as its first step.
