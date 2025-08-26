# Student Performance Prediction (Linear Regression / ElasticNet)


**Goal**: Predict `Exam_Score` and explain key drivers using an interpretable linear model.


## Results (short)
- Test R² ≈ 0.771, RMSE ≈ 1.80, MAE ≈ 0.44
- Residuals: p05 ≈ −0.744, p95 ≈ 0.401
- 5-fold CV: R² 0.7379 ± 0.1014, RMSE 1.968 ± 0.529


## Repo Contents
- `notebooks/` – main notebook
- `artifacts/` – coefficients, VIF, OLS summary, segment errors, saved pipeline, schema
- `exports/` – HTML/PDF export of notebook


## How to run
```bash
pip install -r requirements.txt # optional: add a requirements file
jupyter lab
