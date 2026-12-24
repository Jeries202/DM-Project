# Market Basket Analysis and Customer Segmentation

Applied Data Mining (402333), Customer Insights Team: Maria Farajallah (2410096), Jeries Farajallah (2410095).

## Contents
- `Phase2_Notebook.ipynb`: ETL pipeline, SQLite star schema, EDA, K-Means and Apriori
- `DATA_DICTIONARY.md`: columns, types and keys of the warehouse tables
- `report/`: Phase 2 progress report
- `requirements.txt`: Python libraries

## Dataset
The raw file is not stored here because of its size. Download it from
[Kaggle](https://www.kaggle.com/datasets/carrie1/ecommerce-data) and save it as `data/data.csv`.

## Run
```
pip install -r requirements.txt
jupyter notebook Phase2_Notebook.ipynb
```
Choose **Run All**. The notebook writes `clean_data.csv` and the `output/` folder (including `retail.db`).
