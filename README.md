# Credit Risk Prediction: Loan Default Model and Approval Cutoff

A project that predicts whether a loan will be Good or Bad and tests whether a risk cutoff can add value for a lender. It compares a logistic regression baseline with a tuned XGBoost model.

## Key results

| Model | Cross-validated ROC-AUC | Validation ROC-AUC |
| --- | --- | --- |
| Logistic regression (scaled) | 0.66 | [fill in] |
| XGBoost (tuned) | 0.82 | 0.82 |

- XGBoost ranks risky loans well on the population it was trained on (about 37,400 labelled loans, 11.1% bad).
- On a separately supplied test file (4,310 loans, only 0.56% bad) its AUC was 0.59 (95% bootstrap interval 0.44 to 0.74), so it did not clearly generalise there.
- At the cost ratios tested, approving every loan beat the model's cutoff on that test file, because so few loans were bad.

See the full write-up for the method, the evidence and the limitations.

## Full write-up

[reports/Credit Risk Analysis, Prediction and Optimisation Report.md] (a PDF copy is in the same folder)

## Project structure

```
credit-risk-project/
├── .ipynb.checkpoints
├── README.md
├── Data/
├── Notebooks/        # analysis notebook(s)
├── Figures/
├── Reports/          # the write-up (.md and .pdf)
```

## Data

- data is in two separate files. The train and test data is split.
- source: https://www.kaggle.com/datasets/tahmidmir/credit-risk-dataset

## Method in brief

- Cleaning: label mapping that raises an error on unrecognised values, clipping of numeric features at the 1st and 99th percentiles (limits learned from training data only), scaling for the logistic regression, encoding of binary and categorical columns.
- Models: logistic regression and XGBoost, tuned with stratified 5-fold cross-validation.
- Evaluation: ROC-AUC, PR-AUC, log loss, calibration, bootstrap confidence intervals, and a value-based approval cutoff.

## Limitations

- The supplied test file looks like a different population from the training data, and it has only 24 bad loans, so its results are very uncertain.
- The profit and loss figures used for the cutoff are assumptions, and the best cutoff depends heavily on them.
- When some features are recorded (for example COMPENSATION_CHARGED) could not be confirmed, so results may be optimistic if any are only known after approval.

## Author
Amber https://github.com/ambertang24