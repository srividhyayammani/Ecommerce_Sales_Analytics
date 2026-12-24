# E-Commerce Sales Analytics

An end-to-end analytics portfolio project designed to study online retail transactions, revenue trends and customer purchasing behaviour using Python, SQL and Power BI.

## Business problem

An e-commerce team needs a reliable view of revenue, order volume, customer activity and repeat-purchase behaviour. This project is intended to turn transaction-level data into clear business metrics and customer segments.

## Planned analysis workflow

1. Validate and clean transaction data (dates, quantities, prices, missing values and duplicates).
2. Use SQL to query transaction and customer-level summaries.
3. Calculate RFM features:
   - **Recency:** time since the customer's latest purchase.
   - **Frequency:** number of distinct purchases.
   - **Monetary:** total customer spend.
4. Build Power BI views for revenue, customers, average order value and trends.
5. Compare customer segments and document reproducible findings.

## Tools

Python (pandas, scikit-learn where applicable), SQL and Power BI.

## Dataset

The project draft references the UCI Online Retail dataset. Obtain it from the [UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/352/online+retail) and follow its terms of use. Do not commit private customer data.

## Reproduce the analysis

The repository's original README describes a notebook, SQL scripts, a Power BI report and screenshots. Check the actual files and paths in this repository before running the workflow; the project archive should be extracted into clearly named `data/`, `notebooks/`, `sql/`, `powerbi/` and `screenshots/` folders as the next cleanup step.

A reproducible version should document the exact dataset filename, Python environment, SQL engine, notebook execution order and Power BI refresh steps.

## Results

No numeric business results are claimed in this README until the underlying files have been inspected and the calculations rerun. Replace draft placeholders with verified metrics, including the period analysed, number of transactions, revenue definition, customer count and RFM segment rules.

## Limitations

RFM is a descriptive segmentation method, not a prediction of future customer behaviour. Forecasts and customer lifetime value claims require separately documented methods and validation.

## License

Add the license that matches the dataset and original project assets before redistributing them.

## Author

Srividhya Yammani
