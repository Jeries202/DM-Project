[README.md](https://github.com/user-attachments/files/37076968/README.md)
# Phase 3: Advanced Mining and Ensemble Models

## What was done
- 23 customer features, mutual information and PCA
- Predicting repurchase within 90 days: Decision Tree, Logistic Regression, Random Forest, XGBoost
- Randomized search with grouped 5-fold cross-validation and a later-in-time test set
- Segmentation: K-Means, hierarchical, Gaussian Mixture, DBSCAN
- Apriori against FP-Growth

## Results
| Model | Test ROC-AUC |
|---|---|
| Logistic Regression (all features) | 0.749 |
| XGBoost | 0.743 |
| Random Forest | 0.740 |
| Logistic Regression (RFM baseline) | 0.737 |
| Decision Tree | 0.725 |

![Repurchase rate by score decile](results/figures/04_calibration_deciles.png)

## Files
- `Phase3_Notebook.ipynb`: all experiments (about 10 minutes on 2 cores)
- `Phase3_Report.pdf`: report
- `results/`: figures and tables

The notebook needs only `../data/data.csv`; it does not depend on Phase 2 outputs.
