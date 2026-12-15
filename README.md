# Patient Readmission Risk Prediction & Power BI Dashboard

**Healthcare data exploration with Python, logistic regression, and Power BI visualizations.**

[Browse the analysis](https://github.com/praneeth3918-droid/-Patient-Readmission-Risk-Prediction-Power-BI-Dashboard)

## Dashboard preview

![Patient-readmission dashboard screenshot 1](Screenshot%202026-07-27%20214110.png)

![Patient-readmission dashboard screenshot 2](Screenshot%202026-07-27%20214136.png)

## Project overview

This project explores patient readmission risk using a logistic regression classification workflow, exports modeled risk scores, and presents results through Power BI dashboard screenshots.

| Component | Repository file |
| --- | --- |
| Jupyter notebook | `Hospital Patient Readmission Analysis.ipynb` |
| Input dataset | `diabetic_data.csv` |
| Exported scores | `patient_readmission_risk_scores.csv` |
| Visualization previews | Two dashboard screenshots |
| Python dependencies | `requirements.txt` |

## Reproduce the notebook

```bash
python -m pip install -r requirements.txt
jupyter notebook "Hospital Patient Readmission Analysis.ipynb"
```

Review input paths before running the notebook. Power BI is a separate desktop application; **a downloadable `.pbix` file is not included**, only screenshots.

## Scope and responsible interpretation

- A logistic regression model is used for **classification**; dashboards communicate the resulting scores.
- No SQL/MySQL integration is present in the repository.
- There is no claim of clinical deployment, prospective validation, or verified clinical benefit.
- Predictions are educational outputs, **not** medical diagnoses or treatment recommendations.
- Model evaluation metrics, leakage checks, and fairness analysis should be verified against actual notebook execution before adding any numerical claims to a resume.

## Skills

Python · Jupyter Notebook · Logistic Regression · Data Analytics · Power BI
