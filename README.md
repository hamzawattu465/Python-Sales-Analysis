# Python Sales Analysis

A guided portfolio project analyzing synthetic online-store orders
using Python, pandas and Matplotlib.

## Objective

Explore monthly sales, leading products and categories, customer-city
revenue, and order cancellations.

## Dataset

AI-generated synthetic data, with no real customer information.

- Period: January–December 2025
- 612 raw records, including 12 exact duplicates
- 600 orders after cleaning
- One product type per order; quantity can exceed one
- All monetary amounts are in Pakistani rupees (PKR)

See Dataset_Guide.txt for column definitions and business rules.

## Tools

Python, pandas, NumPy, Matplotlib and Jupyter Notebook.

## Data Preparation

- Removed 12 exact duplicate records.
- Trimmed extra spaces and standardized city names.
- Converted order dates to datetime.
- Validated quantities, prices and discount percentages.
- Retained missing city and payment-method values.
- Calculated gross amounts, discounts and net amounts.
- Verified monthly, category, product and city totals against total sales.

## Calculation Rules

- Gross amount = quantity × unit price.
- Discount amount = gross amount × discount percentage / 100.
- Net amount = gross amount − discount amount.
- Sales include Completed orders only.
- Average order value = completed sales / unique completed orders.
- Cancellation rate = cancelled orders / all cleaned orders × 100.
- City summaries include missing-city orders using dropna=False.

## Results

| Metric | Result |
| --- | ---: |
| Total orders | 600 |
| Completed orders | 490 |
| Cancelled orders | 80 |
| Pending orders | 30 |
| Completed sales after discount | PKR 3,124,840.00 |
| Average order value | PKR 6,377.22 |
| Cancellation rate | 13.33% |

## Key Findings

- Electronics generated the highest category revenue:
  PKR 1,736,355.
- Power Bank led product revenue at PKR 570,960,
  followed by Headphones at PKR 568,575.
- Faisalabad had the highest revenue among known cities:
  PKR 629,122.50.
- Orders with missing city information contributed PKR 75,360.
- Monthly sales peaked in April and were lowest in May.

## Charts

### Monthly Completed Sales
![Monthly completed sales](monthly_sales.png)

### Completed Sales by Category
![Category sales](category_sales.png)

## Project Files

- [Analysis notebook](sales_analysis.ipynb)
- [Raw dataset](online_orders.csv)
- [Cleaned dataset](orders_cleaned.csv)
- [Dataset guide](Dataset_Guide.txt)
- [Report](Python_Sales_Analysis_Report.pdf)

## How to Run

1. Download the project files.
2. Keep online_orders.csv beside sales_analysis.ipynb.
3. Install the required packages:

   pip install pandas numpy matplotlib jupyter

4. Open the notebook in Jupyter or VS Code with notebook support.
5. Run it with the project folder as the working directory.
6. Restart the kernel and run all cells from top to bottom.

The notebook regenerates orders_cleaned.csv, monthly_sales.png
and category_sales.png in the working directory.

## Limitations

The data is synthetic and does not represent real market behaviour.
Costs, taxes, shipping and refunds are not modeled, so revenue is
not profit. The analysis does not establish the causes of sales
changes or cancellations.

## Author

Ali Hamza

[LinkedIn](https://www.linkedin.com/in/ali-hamza-8a34a1362)
