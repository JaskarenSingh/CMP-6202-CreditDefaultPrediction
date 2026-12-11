# CMP-6202-CreditDefaultPrediction
# Predicting Credit Card Defaults Using Machine Learning Classification

CMP6202 AI and Machine Learning Project – Student 24125519

Predicts whether a credit card client will default on their next payment, comparing
Logistic Regression, Random Forest and XGBoost on a stratified 5,000-row sample of the
UCI Default of Credit Card Clients dataset.

## Test-set results (1,500 unseen clients)

| Model | Accuracy | Precision | Recall | F1 | ROC-AUC |
|---|---|---|---|---|---|
| Logistic Regression | 0.775 | 0.493 | 0.542 | 0.516 | 0.749 |
| Random Forest | 0.797 | 0.545 | 0.515 | 0.529 | 0.770 |
| **XGBoost (final)** | 0.799 | 0.548 | 0.536 | 0.542 | 0.772 |

## Files
- `CreditDefaultPrediction.ipynb` – annotated notebook with all code and outputs
- `UCI_Credit_Card.csv` – raw dataset (30,000 rows)
- `requirements.txt` – Python packages used

## How to run
1. Open the notebook in Google Colab (or Jupyter).
2. Install packages: `pip install -r requirements.txt`
3. Upload `UCI_Credit_Card.csv` (or place it in Google Drive) and set `DATA_PATH`
   in the notebook to its location.
4. Run all cells from top to bottom (Runtime → Run all). All random steps use
   random_state=42, so results are reproducible.

## Dataset and licence
Yeh, I.-C. (2009) Default of credit card clients [Dataset]. UCI Machine Learning
Repository. https://doi.org/10.24432/C55S3H – licensed under CC BY 4.0.
