# Task 1: Superstore Sales Data Analysis

## 1. Project Overview

This project focuses on cleaning, analysing and interpreting the Superstore sales dataset to identify business performance trends, profitability patterns, product performance and customer-related opportunities.

The analysis was completed using **Python (Pandas, NumPy and Matplotlib)** in Jupyter Notebook.

The objective was not just to analyse the data, but also to translate the results into meaningful business insights that can support better decision-making.

## 2. Project Objectives

- Clean and prepare the raw Superstore sales dataset for analysis.
- Identify sales and profit trends over time.
- Evaluate the performance of product categories and sub-categories.
- Investigate the relationship between discounts and profitability.
- Examine returned orders across different regions.
- Present actionable business findings based on the analysis.

## 3. Data Cleaning and Preparation

The original dataset was inspected and cleaned before analysis.

Key preparation activities included:

- Removing duplicate records.
- Removing unnecessary columns.
- Handling missing values, including missing postal codes.
- Standardising text fields and correcting inconsistent spacing.
- Converting order and shipping dates into appropriate date formats.
- Standardising order ID formatting.
- Separating and cleaning the regional and returned-orders datasets.

### Cleaned datasets

The cleaned datasets are available in the `Cleaned_CSV` folder:

- `sales_cleaned.csv`
- `region_cleaned.csv`
- `goods_returned_cleaned.csv`

The cleaning notebooks are available in the `Cleaning_notes` folder.

After cleaning, the sales dataset contained **9,993 records and 20 columns**.

## 4. Exploratory Data Analysis

The exploratory analysis examined:

- Sales and profit performance by year.
- Sales and profit across product categories.
- Regional sales and profitability.
- Customer segment performance.
- Monthly sales and profit trends.
- The relationship between discount levels and profit.

The Python analysis and visualisations are available here:

[Open the Superstore EDA Notebook](EDA/Superstore_EDA.ipynb)

## 5. Five Key Business Findings

### Finding 1: Sales and Profit Increased Between 2015 and 2018

The business recorded consistent growth in both sales and profit over the four-year period.

| Year | Total Sales | Total Profit |
|---|---:|---:|
| 2015 | $483,966.13 | $49,556.03 |
| 2016 | $470,532.51 | $61,618.60 |
| 2017 | $609,205.60 | $81,795.17 |
| 2018 | $733,215.26 | $93,439.27 |

**Business insight:** Sales and profit both increased substantially by 2018, indicating improved business performance over the period.

**Recommendation:** Management should investigate the products, customer segments and sales strategies contributing to this growth and identify opportunities to sustain it.

### Finding 2: Furniture Generated High Sales but Low Profitability

Furniture generated approximately $741,718.42 in sales but only $18,463.33 in profit.

| Category | Sales | Profit | Profit Margin |
|---|---:|---:|---:|
| Furniture | $741,718.42 | $18,463.33 | 2.5% |
| Office Supplies | $719,047.03 | $122,490.80 | 17.0% |
| Technology | $836,154.03 | $145,454.95 | 17.4% |

**Business insight:** Furniture generated significant revenue but had a much lower profit margin than the other categories.

**Recommendation:** Management should review Furniture pricing, discounts, operating costs and product-level profitability to identify what is reducing its margins.

### Finding 3: The West Region Had the Highest Returned-Order Rate

The West region recorded the highest returned-order rate among the four regions.

| Region | Returned Orders | Total Orders | Return Rate |
|---|---:|---:|---:|
| West | 189 | 1,611 | 11.7% |
| Central | 39 | 1,175 | 3.3% |
| East | 44 | 1,401 | 3.1% |
| South | 24 | 822 | 2.9% |

**Business insight:** The West region's return rate was considerably higher than those of the other regions.

**Recommendation:** Management should investigate possible causes, including product quality, delivery issues, customer expectations and order fulfilment processes in the West region.

### Finding 4: High Discounts Were Associated with Loss-Making Transactions

The analysis showed a strong relationship between some high discount levels and negative profit.

For example:

- At a 30% discount, 207 out of 226 transaction lines were loss-making (91.6%).
- Transaction lines receiving 32%, 45% and 50% discounts recorded negative profit.
- The 70% discount group recorded an overall loss of $40,075.36 across 418 transaction lines.

**Business insight:** High discounts were frequently associated with reduced profitability and, in some cases, losses.

**Recommendation:** Management should review discount policies and introduce profitability checks before approving large discounts.

*Note: This analysis identifies an association between discounts and losses. It does not prove that discounts alone caused the losses, as product costs and other factors may also contribute.*

### Finding 5: Tables and Bookcases Were Loss-Making Sub-Categories

Two sub-categories recorded negative total profit despite generating sales.

| Sub-Category | Sales | Profit |
|---|---:|---:|
| Tables | $206,965.53 | -$17,725.48 |
| Bookcases | $114,880.00 | -$3,472.56 |

**Business insight:** Tables and Bookcases generated revenue but resulted in overall losses during the period analysed.

**Recommendation:** Management should review their pricing, procurement costs, discount levels and sales performance to determine whether corrective action is required.

## 6. Overall Business Recommendations

Based on the analysis, the following actions are recommended:

1. Investigate the factors driving the growth in sales and profit.
2. Review the profitability of the Furniture category.
3. Investigate the unusually high returned-order rate in the West region.
4. Introduce better controls around high-discount transactions.
5. Review the pricing and cost structure of Tables and Bookcases.

## 7. Project Deliverables

| Deliverable | Location |
|---|---|
| Original dataset | `TASK_1/` |
| Cleaned datasets | `Cleaned_CSV/` |
| Data-cleaning notebooks | `Cleaning_notes/` |
| Exploratory analysis and visualisations | `EDA/Superstore_EDA.ipynb` |
| Business findings | `TASK_1/README.md` |

## 8. Conclusion

The Superstore analysis revealed positive sales and profit growth, but also highlighted important areas requiring management attention.

Furniture profitability, regional returns, high discount levels and loss-making sub-categories are areas where targeted improvements could strengthen overall business performance.

This project demonstrates the use of Python for data cleaning and exploratory analysis, as well as the ability to communicate analytical findings in a business-focused manner.
