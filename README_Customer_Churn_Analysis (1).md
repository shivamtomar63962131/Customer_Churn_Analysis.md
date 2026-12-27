# Customer Churn Analysis \| End-to-End Data Analytics Project

## Project Overview

This project analyzes customer churn using a sample dataset of **500
customer records**. It explores how customer tenure, contract type,
payment method, monthly charges, support tickets, late payments, and
risk segments relate to churn.

The workflow uses Python, MySQL, SQL, and Power BI. The final Power BI
report has two pages: - **Customer Churn Analysis Dashboard** -- overall
churn and retention performance. - **Customer Behaviour Analysis** --
customer behaviour patterns associated with churn.

> **Dataset note:** The 500-row dataset is sample/dummy data created for
> learning and portfolio demonstration. Findings should not be treated
> as results from a real telecom company.

## Project Objectives

-   Calculate the overall customer churn rate.
-   Compare churned and retained customers.
-   Identify churn patterns across cities and contract types.
-   Explore churn across customer tenure groups.
-   Analyze payment method and Auto Pay behaviour.
-   Examine support tickets and late payments.
-   Review the distribution of customer risk segments.
-   Present findings in an interactive Power BI dashboard.

## Tools & Technologies

  Tool               Purpose
  ------------------ --------------------------------------------
  Python             Data loading, exploration, and preparation
  Pandas / NumPy     Data manipulation and cleaning
  Jupyter Notebook   Python analysis
  MySQL              Database storage
  SQL                Querying and analysis
  Power BI           Interactive dashboard and visual reporting

## Dataset

The dataset contains **500 rows** and customer-level fields such as:

-   `Customer_ID`
-   `Age`
-   `Gender`
-   `City`
-   `Tenure_Months`
-   `Contract_Type`
-   `Internet_Type`
-   `Monthly_Charges`
-   `Support_Tickets`
-   `Late_Payments_6M`
-   `Payment_Method`
-   `Auto_Pay`
-   `Churn`

Additional fields used in the Power BI report include `Tenure_Band`,
`Risk Segment`, and `customer_type` (where applicable in the prepared
dataset).

## Workflow

1.  **Data loading:** Imported the customer dataset into Python using
    Pandas.
2.  **Data preparation:** Explored the data and prepared fields for
    analysis.
3.  **Database:** Loaded the customer data into MySQL.
4.  **SQL analysis:** Queried customer, churn, contract, and city-level
    information.
5.  **Power BI:** Connected the prepared data and created DAX measures
    and interactive visuals.
6.  **Reporting:** Organized the report into an overview page and a
    customer behaviour page.

## Power BI Dashboard

### Page 1 -- Customer Churn Analysis Dashboard

The overview page presents: - Total Customers - Churned Customers -
Retained Customers - Churn Rate - Average Monthly Charges - Average
Tenure - City-wise churn rate - Churned customers by contract type -
Customer retention overview - Churn rate by tenure band - Monthly
charges by customer type

### Page 2 -- Customer Behaviour Analysis

The behaviour page presents: - Customers by tenure band and churn
status - Customers by payment method and churn status - Customers by
Auto Pay and churn status - Support tickets by churn status - Late
payments by churn status - Customer distribution by risk segment

## Key Project Results

Based on the sample dataset:

  Metric                 Result
  -------------------- --------
  Total customers           500
  Churned customers         179
  Retained customers        321
  Overall churn rate     35.80%
  Retention rate         64.20%

**Churn rate formula:**

`Churn Rate = (Churned Customers / Total Customers) × 100`

These figures describe this sample dataset only.

## Example Business Questions

-   Which cities have the highest customer churn rate?
-   Which contract type has the most churned customers?
-   Which tenure group shows a higher churn rate?
-   How does churn vary by payment method?
-   How does Auto Pay relate to churn status?
-   Do support tickets and late payments differ between churned and
    retained customers?
-   How are customers distributed across risk segments?

## Skills Demonstrated

-   Data cleaning and exploratory data analysis
-   Python and Pandas
-   MySQL database handling
-   SQL querying and aggregation
-   Power BI report building
-   DAX measures and KPI calculations
-   Data visualization
-   Translating data into business questions and insights

## Suggested Repository Structure

Add your actual project files to GitHub. For example:

``` text
Customer-Churn-Analysis/
│
├── data/
│   └── Customer_Churn_500_Rows.csv
├── notebooks/
│   └── churn_analysis.ipynb
├── sql/
│   └── churn_analysis_queries.sql
├── dashboard/
│   └── Customer_Churn_Dashboard.pbix
└── README.md
```

*Update the folder and file names above to match the files you actually
upload.*

## Conclusion

This project demonstrates an end-to-end customer churn analysis
workflow, from preparing sample customer data to storing and querying it
in MySQL and presenting the results through a two-page Power BI
dashboard. It provides practical experience with Python, SQL, data
visualization, DAX, and business reporting.
