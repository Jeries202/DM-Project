# Market Basket Analysis and Customer Segmentation

Applied Data Mining (402333), Fall 2026/2027, American University of Madaba
**Customer Insights Team:** Maria Farajallah (2410096), Jeries Farajallah (2410095)

Which products are bought together, which customer groups exist, and who is likely to buy again? We answer these on one year of transactions from a UK online gift retailer (541,909 rows).

## Phases
| Phase | Folder | What it covers |
|---|---|---|
| 1 | [phase1-proposal](phase1-proposal/) | Business problem, research question, data plan, first data load |
| 2 | [phase2-preprocessing-baselines](phase2-preprocessing-baselines/) | Cleaning, SQLite warehouse, EDA, K-Means, Apriori |
| 3 | [phase3-advanced-models](phase3-advanced-models/) | Feature engineering, ensembles, tuning, error analysis |

## Key results
- 963 product association rules (support ≥ 0.01, confidence ≥ 0.50, lift > 1.2)
- 4 customer segments (K-Means on recency, frequency, spend; silhouette 0.336)
- Repurchase prediction: test ROC-AUC 0.749 (Logistic Regression)
- 96.1% of the top-scored tenth of customers bought again, against 56.9% overall

## How to run
1. Install Python 3.12 or newer, then `pip install -r requirements.txt`
2. Put `data.csv` in the [data](data/) folder
3. Start `jupyter notebook`, open a phase folder and choose **Run All**

