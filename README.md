# Data Preprocessing Pipeline

A leakage-free preprocessing workflow with scikit-learn `ColumnTransformer` and `Pipeline`: median imputation, `log1p` for the skewed spend column, scaling, mode imputation and one-hot encoding with unseen-category handling, plus date features. Every statistic is fitted on training data only.

> **Provenance:** This is a new portfolio project created with the help of Orion (an AI assistant) at Ebrahim Hosseini's request; it is not presented as work he wrote entirely alone.

## Files

- `data_preprocessing_pipeline.ipynb` — main notebook, executed step by step

## Data

Synthetic subscription-churn data generated inside the notebook with a fixed seed (4,000 rows), so no download is needed. It contains missing values, a skewed `monthly_spend` column, categorical columns and a signup date.

## Run it

```bash
pip install -r requirements.txt
jupyter notebook data_preprocessing_pipeline.ipynb
```

## Results

Majority baseline accuracy **0.7238**. 5-fold CV ROC-AUC **0.7243 ± 0.0123** with preprocessing refit inside every fold. Held-out test accuracy **0.7362** and ROC-AUC **0.7325**. The notebook also predicts a new customer with an unseen city and a missing age value.
