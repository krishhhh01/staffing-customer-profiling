# Customer Data Profiling: Staffing & Payroll Agency (Stage 1)

Data cleaning and exploratory data analysis (EDA) for a staffing and payroll agency's customer base.

## Contents
- `staffing_customer_profiling.ipynb`: full notebook (data generation, cleaning, EDA, segments)
- `customers_final_with_segments.csv`: cleaned customer-level dataset (10,500 rows)
- `EDA_Summary.pdf`: 2-page summary of findings
- `raw_customers.csv`: messy input data, `data_quality_log.csv`: cleaning log
- `segment_summary.csv`, `distribution_summary.csv`, `charts/`: supporting outputs

## Approach
1. Generated a synthetic dataset of 10,500 business customers (no real client data was supplied)
2. Cleaned it with pandas: duplicates, inconsistent labels, mixed date formats, text-formatted money, impossible and missing values
3. Analysed key metrics by customer type and by region, plus distributions
4. Built six RFM-style customer segments

## Key findings
- Enterprise customers are 6.8% of customers but 43.0% of revenue
- Region changes order value, not order frequency
- Champions are 12.9% of customers and 53.9% of revenue

## Tools
Python, pandas, NumPy, Matplotlib, Seaborn, Jupyter Notebook

*Prepared step by step with guidance from an AI assistant.*
