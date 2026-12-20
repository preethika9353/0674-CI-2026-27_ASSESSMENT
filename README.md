# PaySim Fraud Dataset: EDA and Feature Engineering

## About the project
This project does Exploratory Data Analysis (EDA) and Feature Engineering on the PaySim dataset. The dataset has mobile money transactions, and the goal is to understand which transactions are fraud.

## Dataset
- Source: PaySim, Synthetic Financial Datasets for Fraud Detection (Kaggle)
- Original size: 6,362,620 rows and 11 columns
- Target column: `isFraud` (1 = fraud, 0 = not fraud)
- The notebook in this repository uses a 50,000 row random sample (`PS_50k.csv`) so it runs quickly.

### Main columns
| Column | Meaning |
|---|---|
| step | Hour number (1 step = 1 hour) |
| type | CASH_IN, CASH_OUT, DEBIT, PAYMENT, TRANSFER |
| amount | Money sent |
| oldbalanceOrg, newbalanceOrig | Sender balance before and after |
| oldbalanceDest, newbalanceDest | Receiver balance before and after |
| isFraud | 1 means fraud |

## What I did
1. **Load and inspect:** Checked the shape, columns, data types and memory.
2. **Cleaning:** Checked empty values, repeated rows, invalid values and outliers, and changed data types.
3. **EDA:** Looked at one column, two columns and many columns using histograms, bar charts, boxplots, a heatmap and scatter plots.
4. **Feature engineering:** Made 12 new columns, then checked their data types, empty values and fraud rate.
5. **Final analysis:**  saved the final dataset.

## Key findings (full dataset)
- Only 0.13% of transactions are fraud.
- Fraud happens only in TRANSFER and CASH_OUT.
- Fraud amounts are bigger than normal amounts.
- Fraud is highest at night (hours 2 to 4).
- In about 98% of fraud, the full sender balance is sent.
- In about 65% of fraud, the receiver balance was 0 before.
- The old `isFlaggedFraud` rule caught only 16 of 8,213 frauds.

## New features
`hour_of_day`, `day`, `is_night`, `error_balance_orig`, `error_balance_dest`, `amount_ratio`, `amount_log`, `dest_is_merchant`, `orig_emptied`, `dest_zero_before`, `is_risky_type`, `amount_bin`

## Files
- `fraud_detection.ipynb`: the notebook with all the tasks
- `PS_50k.csv`: the sample dataset
- `fraud_detection.csv`: the dataset after feature engineering 

## How to run
1. Install the libraries: `pip install pandas numpy matplotlib seaborn`
2. Keep `PS_50k.csv` in the same folder as the notebook.
3. Open `fraud_detection.ipynb` in Jupyter Notebook and run all cells.


## Tools used
Python, Pandas, NumPy, Matplotlib, Seaborn
