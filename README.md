# CodeAlpha - Credit Scoring Model

## Task Overview

This project was developed as part of the CodeAlpha Machine Learning Internship (Task 1: Credit Scoring Model).

The objective is to predict whether a customer will default on credit payment using historical financial and repayment data.

---

## Dataset

Dataset: Default of Credit Card Clients (UCI), loaded in the notebook from a public GitHub mirror
Records: 30,000 rows, 25 columns. Default rate: 22.12% (6,636 defaulters, 23,364 non-defaulters)
Target Variable: `default_payment_next_month`
- 0: No Default
- 1: Default

---

## Preprocessing Steps

- Median imputation and StandardScaler inside a scikit-learn Pipeline, fit on training data only
- Class imbalance addressed with balanced class weights (class 0: 0.6420, class 1: 2.2603)
- Stratified train-test split 80/20, random_state 42 (test n = 6,000)

---

## Models Implemented

1. Logistic Regression (max_iter 2000)
2. Decision Tree (unrestricted depth)
3. Random Forest (400 trees)

---

## Evaluation Metrics

Models were evaluated using Precision, Recall, F1-Score, ROC-AUC, Accuracy, and Confusion Matrix.

---

## Results Summary

| Model | Precision (1) | Recall (1) | F1 (1) | ROC-AUC | Accuracy |
|---|---|---|---|---|---|
| Logistic Regression | 0.3691 | 0.6217 | 0.4632 | 0.7085 | 0.6813 |
| Decision Tree | 0.4023 | 0.3956 | 0.3989 | 0.6144 | 0.7363 |
| Random Forest | 0.6565 | 0.3399 | 0.4479 | 0.7641 | 0.8147 |

- **Best ROC-AUC:** Random Forest (0.7641). It flags 687 test customers as risky, catches 451 of 1,327 defaulters, and raises 236 false alarms.
- **Best Recall for Default Detection:** Logistic Regression (0.6217). It catches 825 defaulters with 1,410 false alarms.
- **Naive baseline:** predicting nobody defaults scores 0.7788 accuracy with zero recall. Random Forest accuracy beats it by 3.6 points while catching a third of defaulters, which is why accuracy alone misleads here.

**Evaluation honesty:** results above come from one stratified 80/20 split with seed 42 (test n = 6,000). No cross-validation, threshold tuning, or calibration analysis has been run yet. The notebook keeps the ID column in the feature set, which is a known flaw the rebuild removes. Treat these numbers as a baseline, not a deployment claim.

---

## Conclusion

Random Forest achieved the highest ROC-AUC, indicating strong ranking ability for credit risk assessment. Logistic Regression achieved higher recall for detecting defaulters, making it suitable when minimizing financial risk is prioritized. Under an illustrative 5:1 cost ratio for missed defaults versus false alarms, Logistic Regression is the cheapest of the three on this test set, which shows why threshold and cost policy matter more than a single headline metric.

---

## Saved Model

Running the notebook saves `best_credit_model.joblib` in the working folder. The file is generated locally and is not committed to this repo. The rebuild will publish versioned model artifacts with a metrics JSON.

---

## How to Run

1. Install dependencies:

```bash
pip install -r Requirements.txt
```

2. Open `CreditScoringModel.ipynb` and run all cells top to bottom. The notebook downloads the Default of Credit Card Clients CSV from the URL in the load cell. Internet access is required for that download.

3. Check outputs against the Results Summary. Small numeric drift can occur across scikit-learn versions because Requirements.txt is unpinned in v0.1. Pinned versions ship with the rebuild.

---

## Limitations

- Single split evaluation. Cross-validation pending.
- ID column included as a feature in v0.1. Removal and re-evaluation pending.
- Categorical fields scaled as numbers without encoding. Proper encoding pending.
- Default 0.5 threshold only. Cost-based threshold analysis pending.
- Dataset is Taiwan credit card data from UCI via a public mirror. Results do not transfer to Pakistan lending without local validation.

---

## Author

Farhan Ali Baloch
CodeAlpha Machine Learning Internship
