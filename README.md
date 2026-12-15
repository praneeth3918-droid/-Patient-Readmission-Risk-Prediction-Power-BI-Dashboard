# Patient Readmission Risk Prediction and Power BI Dashboard

A healthcare analytics and classification portfolio project exploring patient readmission risk.

## Contents

- `Hospital Patient Readmission Analysis.ipynb` — original analysis and logistic regression workflow
- `diabetic_data.csv` — patient encounter data used in the analysis
- `patient_readmission_risk_scores.csv` — exported risk scores
- `Screenshot 2026-07-27 214110.png` and `Screenshot 2026-07-27 214136.png` — dashboard screenshots
- `requirements.txt` — Python packages

## Getting started

```bash
python -m pip install -r requirements.txt
jupyter notebook "Hospital Patient Readmission Analysis.ipynb"
```

Inspect the notebook's input paths before running it. Power BI is a separate desktop application; the repository contains **screenshots**, not a downloadable `.pbix` report.

## Scope and limitations

- The project uses a **logistic regression classification** approach with a Power BI visualization of model outputs.
- It **does not contain SQL/MySQL implementation**; the earlier README's mention of “SQL concepts” did not demonstrate database integration and has been removed.
- No clinical deployment, prospective validation, model fairness assessment, or real-world care recommendations are claimed.
- Avoid treating model risk scores as clinical diagnoses or treatment instructions.
- For a reproducible experiment, report the train/test splitting strategy, evaluation metrics, and any risk of data leakage, based on actual notebook results rather than invented model scores.

## Skills demonstrated

Python, data analysis, logistic regression, exported predictions, and Power BI dashboard communication. Additional SQL/database workflows or statistical tests should only be claimed after implementation and verification.
