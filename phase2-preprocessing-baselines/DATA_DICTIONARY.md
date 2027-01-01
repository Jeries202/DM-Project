[DATA_DICTIONARY.md](https://github.com/user-attachments/files/37076957/DATA_DICTIONARY.md)
# Data catalog

| Table | Column | Type | Key | Meaning |
|---|---|---|---|---|
| fact_sales | sales_id | INTEGER | PK | Row identifier for a sale line |
| fact_sales | invoice_no | TEXT |  | Invoice number |
| fact_sales | stock_code | TEXT | FK dim_product | Product code |
| fact_sales | customer_id | INTEGER | FK dim_customer | Customer identifier (empty for guests) |
| fact_sales | date_key | INTEGER | FK dim_date | Date as YYYYMMDD |
| fact_sales | invoice_datetime | TEXT |  | Invoice date and time |
| fact_sales | quantity | INTEGER |  | Units on the line (always positive) |
| fact_sales | unit_price | REAL |  | Price per unit in GBP |
| fact_sales | revenue | REAL |  | quantity x unit_price, GBP |
| fact_sales | country | TEXT |  | Customer country |
| fact_sales | quantity_outlier | INTEGER |  | 1 if quantity is above the upper IQR limit |
| fact_sales | unit_price_outlier | INTEGER |  | 1 if price is above the upper IQR limit |
| fact_returns | return_id | INTEGER | PK | Row identifier for a cancellation line |
| fact_returns | invoice_no | TEXT |  | Cancellation invoice number (starts with C) |
| fact_returns | stock_code | TEXT | FK dim_product | Product code |
| fact_returns | customer_id | INTEGER | FK dim_customer | Customer identifier (empty if unknown) |
| fact_returns | date_key | INTEGER | FK dim_date | Date as YYYYMMDD |
| fact_returns | invoice_datetime | TEXT |  | Invoice date and time |
| fact_returns | quantity | INTEGER |  | Units cancelled (negative) |
| fact_returns | unit_price | REAL |  | Price per unit in GBP |
| fact_returns | country | TEXT |  | Customer country |
| dim_product | stock_code | TEXT | PK | Product code |
| dim_product | description | TEXT |  | Most frequent product name for the code |
| dim_customer | customer_id | INTEGER | PK | Customer identifier |
| dim_customer | country | TEXT |  | Latest recorded country |
| dim_date | date_key | INTEGER | PK | Date as YYYYMMDD |
| dim_date | full_date | TEXT |  | Calendar date |
| dim_date | year | INTEGER |  | Year |
| dim_date | month | INTEGER |  | Month number |
| dim_date | day | INTEGER |  | Day of month |
| dim_date | day_name | TEXT |  | Weekday name |
| customer_features | customer_id | INTEGER | PK, FK dim_customer | Customer identifier |
| customer_features | recency_days | INTEGER |  | Days since last purchase |
| customer_features | frequency | INTEGER |  | Number of invoices |
| customer_features | monetary | REAL |  | Total spend, GBP |
| customer_features | avg_order_value | REAL |  | monetary / frequency |
| customer_features | total_quantity | INTEGER |  | Units bought |
| customer_features | unique_products | INTEGER |  | Distinct products bought |
| customer_features | tenure_days | INTEGER |  | Days since first purchase |
| customer_features | cancelled_invoices | INTEGER |  | Number of cancellation invoices |
