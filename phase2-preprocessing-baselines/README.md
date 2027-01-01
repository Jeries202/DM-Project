[README.md](https://github.com/user-attachments/files/37076937/README.md)
# Phase 2: Warehouse, Preprocessing and Baselines

## What was done
- Cleaned 541,909 raw rows into 519,814 valid sale lines
- Built a SQLite star schema (`retail.db`)
- Explored sales trends, distributions and correlations
- Baselines: K-Means (k = 4) and Apriori

## Results
- Silhouette 0.336, mean stability (ARI) 0.954
- 963 rules, median confidence 0.628, median lift 11.9

## Files
- `Phase2_Notebook.ipynb`: the full pipeline
- `Phase2_Report.pdf`: progress report
- `DATA_DICTIONARY.md`: warehouse tables and columns

Running the notebook creates the clean data and `retail.db` in `../output/`.
