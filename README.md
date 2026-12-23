# Credit-Scoring-Underwriting
Credit scoring and loan underwriting decisions using Python and Machine Learning
# Credit Scoring and Underwriting

Predicts credit risk on the German Credit Dataset (5,000 records) and turns the Random Forest probability into a loan decision.

## Results
| Model | Accuracy | AUC |
|---|---|---|
| Logistic Regression | 74.27% | 0.801 |
| Random Forest | 74.73% | 0.800 |
| Decision Tree (depth 4) | 73.60% | 0.767 |

## Decision rule (probability of risk)
- Below 0.3: approve at standard rate
- 0.3 to below 0.5: approve at higher rate or lower limit
- 0.5 and above: reject or manual review

## Tools
Python, pandas, NumPy, Matplotlib, Seaborn, scikit-learn

## How to run
Open the notebook in Google Colab or Jupyter and run all cells. The dataset loads from an online link.
