# Financial Profitability Analysis
## Finding the Most Profitable Segments and Products

**Author:** Shah Tahsin  
**Project Type:** Exploratory Data Analysis | Commercial Analytics  
**Tools:** Python, Pandas, NumPy, Matplotlib, Seaborn, SciPy  
**Environment:** Google Colab / Jupyter Notebook

---

## Table of Contents

1. Project Overview
2. Business Problem
3. Executive Summary
4. Dataset
5. Analytical Methodology
6. Exploratory Data Analysis
7. Commercial Performance Analysis
8. Statistical Hypothesis Testing
9. Financial Loss Assessment
10. Business Recommendations
11. Commercial Value
12. Project Limitations
13. Repository Structure
14. Installation and Execution
15. Conclusion

---

## 1. Project Overview

This project examines financial performance across customer segments,
products, countries and discount categories to identify profitable
business opportunities and areas of financial underperformance.

Using Python-based exploratory data analysis and statistical testing,
the project investigates financial relationships, evaluates commercial
performance and provides recommendations for resource allocation,
pricing and marketing strategies.

The analysis covers 700 financial observations across five countries,
five customer segments and six products.

---

## 2. Business Problem

Businesses need to understand which products, customer segments and
geographical markets generate the highest financial returns.

Revenue alone does not provide a complete picture of business performance.
High sales volumes may coexist with low margins or financial losses.

The project addresses the following business questions:

- Which customer segments generate the highest total profit?
- Which segments operate with the highest profit margins?
- Which products contribute most to overall profitability?
- Which geographical markets provide the strongest financial returns?
- How is discounting associated with financial performance?
- Where are financial losses concentrated?
- How has profitability changed over time?

### Stakeholders

| Stakeholder | Business Application |
|---|---|
| Executive Management | Strategic planning and resource allocation |
| Finance Department | Profitability assessment and cost control |
| Sales Department | Customer segment and product prioritisation |
| Marketing Department | Campaign targeting and discount evaluation |
| Operations Department | Inventory and distribution planning |

---

## 3. Executive Summary

| Financial Indicator | Result |
|---|---:|
| Gross Sales | $127,931,598.50 |
| Net Sales | $118,726,350.26 |
| Total Discounts | $9,205,248.24 |
| Cost of Goods Sold | $101,832,648.00 |
| Total Profit | $16,893,702.26 |
| Overall Profit Margin | 14.23% |
| Overall Discount Percentage | 7.20% |
| Profitable Observations | 637 |
| Unprofitable Observations | 58 |
| Break-even Observations | 5 |
| Unprofitable Observation Rate | 8.29% |
| Combined Negative Profit | $777,321.25 |

### Key Findings

- Government generated $11.39 million in profit.
- Channel Partners achieved the highest profit margin at 73.13%.
- Enterprise generated an overall loss of $614,546.
- Paseo generated the highest product profit at $4.80 million.
- Amarilla achieved the highest product profit margin at 15.86%.
- France generated the highest geographical profit at $3.78 million.
- Germany achieved the highest geographical profit margin at 15.66%.
- High-discount observations recorded significantly lower mean profit
  than observations without discounts.
- 58 loss-making observations generated combined negative profit
  of $777,321.

---

## 4. Dataset

**Source:** [Financial Sample Data — Kaggle](https://www.kaggle.com/datasets/nibeditasahu/financial-sample-data)

| Dataset Attribute | Description |
|---|---|
| Original Observations | 700 |
| Original Variables | 16 |
| Final Variables | 18 |
| Customer Segments | 5 |
| Countries | 5 |
| Products | 6 |
| Discount Categories | 4 |
| Reporting Period | September 2013 – December 2014 |

### Dataset Variables

| Variable | Description |
|---|---|
| Segment | Customer category |
| Country | Geographical market |
| Product | Product sold |
| Discount Band | Discount category |
| Units Sold | Sales volume |
| Manufacturing Price | Manufacturing price per unit |
| Sale Price | Selling price per unit |
| Gross Sales | Sales before discounts |
| Discounts | Monetary discount amount |
| Sales | Sales after discounts |
| COGS | Cost of goods sold |
| Profit | Sales less cost of goods sold |
| Date | Reporting date |
| Month Number | Numerical month |
| Month Name | Calendar month |
| Year | Reporting year |

---

## 5. Analytical Methodology

### 5.1 Data Preparation

- Imported the financial dataset using Pandas.
- Examined dataset dimensions and data types.
- Generated descriptive statistics.
- Standardised column names.
- Identified missing values and duplicate records.
- Converted dates into datetime format.

### 5.2 Data Cleaning and Validation

| Data Quality Check | Result |
|---|---:|
| Original Missing Values | 53 |
| Missing Values After Cleaning | 0 |
| Duplicate Records | 0 |
| Sales Calculation Errors | 0 |
| Profit Calculation Errors | 0 |
| Observations Retained | 700 |

All 53 missing Discount Band values corresponded to observations
with zero discounts. These observations were assigned to the
None discount category.

Financial calculations were independently validated using:

- Sales = Gross Sales - Discounts
- Profit = Sales - COGS

A rounding tolerance of $0.02 was applied.

### 5.3 Feature Engineering

| Feature | Calculation |
|---|---|
| Discount Percentage | Discounts / Gross Sales × 100 |
| Profitability Status | Profitable, Unprofitable or Break-even |

Profit margins were also calculated within the segment, product,
country and discount category summary tables.

Profit Margin = Total Profit / Total Sales × 100

### 5.4 Analytical Techniques

- Descriptive statistics
- Frequency distribution analysis
- Histogram and density estimation
- Interquartile range outlier detection
- Pearson correlation analysis
- Financial aggregation
- Profitability segmentation
- Multidimensional pivot table analysis
- Independent two-sample Welch's t-test
- Time-series visualisation

---

## 6. Exploratory Data Analysis

### 6.1 Customer Segment Distribution

![Customer Segment Distribution](screenshots/01_segment_distribution.png)

Government accounts for 300 observations, representing 42.86% of
the dataset. Each remaining customer segment contains 100 observations.

**Business implication:**

Total profit comparisons should be interpreted alongside profit margins
and the number of observations because customer segments are not
equally represented in the dataset.

---

### 6.2 Sales Distribution

![Sales Distribution](screenshots/02_sales_distribution.png)

Sales exhibit a positively skewed distribution, with most observations
concentrated at lower sales values and a smaller number of exceptionally
high-value observations.

| Statistical Measure | Sales |
|---|---:|
| Mean | $169,609.07 |
| Median | $35,540.20 |
| Minimum | $1,655.08 |
| Maximum | $1,159,200.00 |

**Business implication:**

The substantial difference between mean and median sales indicates
that exceptionally large observations influence overall sales averages.

Median sales provide an additional measure of typical performance.

---

### 6.3 Profit Distribution

![Profit Distribution](screenshots/03_profit_distribution.png)

Profit is positively skewed, with most observations generating
relatively small positive profits and fewer observations generating
exceptionally high profits.

| Statistical Measure | Profit |
|---|---:|
| Mean | $24,133.86 |
| Median | $9,242.20 |
| Minimum | -$40,617.50 |
| Maximum | $262,200.00 |
| Standard Deviation | $42,760.63 |

**Business implication:**

Average profit alone does not adequately represent the underlying
profit distribution. Management should also investigate loss-making
observations and exceptional profit contributors.

---

### 6.4 Outlier Analysis

#### Sales Outliers

![Sales Outliers](screenshots/04_sales_outliers.png)

#### Profit Outliers

![Profit Outliers](screenshots/05_profit_outliers.png)

The interquartile range method identified 103 profit outliers.

| Statistical Measure | Result |
|---|---:|
| First Quartile | $2,805.96 |
| Third Quartile | $22,662.00 |
| Interquartile Range | $19,856.04 |
| Lower Boundary | -$26,978.10 |
| Upper Boundary | $52,446.06 |
| Profit Outliers | 103 |
| Outlier Percentage | 14.71% |

Outliers were retained because unusually profitable and unprofitable
observations may contain commercially important information.

**Business implication:**

Investigate exceptional profit contributors and unusually large
losses separately to identify potential opportunities and risks.

---

### 6.5 Profitability Distribution

![Profitability Distribution](screenshots/06_profitability_distribution.png)

| Profitability Status | Observations | Percentage |
|---|---:|---:|
| Profitable | 637 | 91.00% |
| Unprofitable | 58 | 8.29% |
| Break-even | 5 | 0.71% |

Although 91% of observations generated positive profit,
58 observations resulted in financial losses.

**Business implication:**

Overall profitability can conceal individual loss-making activities.
Management should monitor both the frequency and monetary value
of financial losses.

---

### 6.6 Financial Correlation Analysis

![Financial Correlation Matrix](screenshots/07_correlation_matrix.png)

Pearson correlation analysis was performed to examine the strength
and direction of linear relationships between financial variables.

---

### 6.7 Feature Correlation with Profit

![Feature Correlation with Profit](screenshots/08_profit_correlation.png)

| Variable | Correlation with Profit |
|---|---:|
| Sales | 0.8055 |
| Gross Sales | 0.7845 |
| COGS | 0.7255 |
| Sale Price | 0.6505 |
| Discounts | 0.3831 |
| Units Sold | 0.2284 |
| Manufacturing Price | 0.0620 |
| Year | 0.0266 |
| Month Number | -0.0067 |
| Discount Percentage | -0.2118 |

Sales and gross sales exhibit strong positive correlations with profit.

Discount percentage exhibits a weak negative correlation with profit.

**Business implication:**

Higher sales values tend to accompany higher profit values, while
greater discount intensity tends to accompany lower profit.

However, sales, COGS and profit share direct accounting relationships.
Correlation coefficients should not be interpreted as independent
causal effects.

---

## 7. Commercial Performance Analysis

### 7.1 Customer Segment Profitability

![Segment Profitability](screenshots/09_segment_profitability.png)

| Customer Segment | Total Profit | Profit Margin |
|---|---:|---:|
| Government | $11.39M | 21.69% |
| Small Business | $4.14M | 9.77% |
| Channel Partners | $1.32M | 73.13% |
| Midmarket | $660,103 | 27.71% |
| Enterprise | -$614,546 | -3.13% |

#### Key Findings

- Government contributes approximately 67.4% of total profit.
- Channel Partners achieves the highest profit margin at 73.13%.
- Small Business generates substantial profit but operates with
  a comparatively low margin of 9.77%.
- Enterprise is the only segment generating an overall loss.

#### Business Recommendations

- Protect and develop profitable Government business.
- Investigate opportunities to expand the Channel Partners segment.
- Review Small Business pricing and operating costs.
- Prioritise corrective action within the Enterprise segment.

---

### 7.2 Product Profitability

![Product Profitability](screenshots/10_product_profitability.png)

| Product | Total Profit | Profit Margin |
|---|---:|---:|
| Paseo | $4,797,438 | 14.53% |
| VTT | $3,034,608 | 14.79% |
| Amarilla | $2,814,104 | 15.86% |
| Velo | $2,305,992 | 12.64% |
| Montana | $2,114,755 | 13.74% |
| Carretera | $1,826,805 | 13.22% |

#### Key Findings

- Paseo contributes approximately 28.4% of overall profit.
- Amarilla achieves the highest product profit margin at 15.86%.
- Velo records the lowest product profit margin at 12.64%.
- All six products generate positive aggregate profit.

#### Business Recommendations

- Prioritise Paseo in product availability and marketing planning.
- Investigate opportunities to increase Amarilla sales.
- Review Velo pricing, discounts and cost structures.

---

### 7.3 Country Profitability

![Country Profitability](screenshots/11_country_profitability.png)

| Country | Total Profit | Profit Margin |
|---|---:|---:|
| France | $3,781,021 | 15.53% |
| Germany | $3,680,389 | 15.66% |
| Canada | $3,529,229 | 14.18% |
| United States | $2,995,541 | 11.97% |
| Mexico | $2,907,523 | 13.88% |

#### Key Findings

- France generates the highest total geographical profit.
- Germany achieves the highest geographical profit margin.
- The United States records the lowest geographical profit margin.
- All five countries generate positive aggregate profit.

#### Business Recommendations

- Evaluate expansion opportunities in France and Germany.
- Investigate pricing and cost inefficiencies in the United States.
- Allocate commercial resources using both total profit and profit margin.

---

### 7.4 Discount Band Profitability

![Discount Band Profitability](screenshots/12_discount_profitability.png)

| Discount Band | Total Profit | Profit Margin |
|---|---:|---:|
| None | $1,736,455 | 21.86% |
| Low | $6,188,858 | 17.87% |
| Medium | $5,579,523 | 14.39% |
| High | $3,388,867 | 9.07% |

#### Key Findings

- Observations without discounts achieve the highest profit margin.
- Low-discount observations generate the highest total profit.
- Profit margins decline consistently across higher discount categories.
- High-discount observations achieve a margin of only 9.07%,
  compared with 21.86% for observations without discounts.

The margin difference between the two groups is 12.79 percentage points.

#### Business Recommendations

- Review the commercial effectiveness of high-discount campaigns.
- Evaluate whether increased sales volume compensates for lower margins.
- Establish discount approval procedures for low-margin activities.
- Assess discount strategies by customer segment and product.

---

### 7.5 Segment and Country Profitability

![Segment and Country Profitability](screenshots/13_segment_country_heatmap.png)

A multidimensional pivot table was used to investigate the combined
profitability of customer segments and geographical markets.

| Segment-Country Combination | Total Profit |
|---|---:|
| Government – France | $2,709,915 |
| Government – Germany | $2,677,176 |
| Government – Canada | $2,258,472 |
| Government – Mexico | $2,039,159 |
| Government – United States | $1,703,451 |

#### Key Findings

- Government in France is the most profitable segment-country combination.
- Government generates positive aggregate profit in every country.
- Enterprise generates negative aggregate profit in every country.
- Enterprise in the United States records the largest segment-country
  loss at $175,135.

#### Business Recommendations

- Evaluate targeted Government opportunities in France and Germany.
- Investigate Enterprise pricing and cost structures across all markets.
- Prioritise Enterprise corrective action in the United States.

---

### 7.6 Annual Profit Trend

![Annual Profit Trend](screenshots/14_annual_profit_trend.png)

| Reporting Year | Total Profit | Months Observed |
|---|---:|---:|
| 2013 | $3,878,464.51 | 4 |
| 2014 | $13,015,237.75 | 12 |

Total recorded profit was higher in 2014.

However, the reporting periods are unequal. The dataset contains
only four months of observations in 2013, compared with twelve
months in 2014.

The difference in annual totals should not be interpreted as
year-on-year growth.

---

### 7.7 Monthly Profit Trend

![Monthly Profit Trend](screenshots/15_monthly_profit_trend.png)

| Reporting Month | Profit |
|---|---:|
| October 2013 | $1,657,795 |
| June 2014 | $1,473,754 |
| October 2014 | $1,781,986 |
| November 2014 | $604,600 |
| December 2014 | $2,025,766 |

December 2014 generated the highest monthly profit within the
observed reporting period.

November 2014 generated the lowest monthly profit.

**Business implication:**

Monthly financial monitoring can support budgeting, inventory
planning and investigation of fluctuations in commercial performance.

Additional historical data would be required to establish
recurring seasonal patterns.

---

### 7.8 Units Sold by Country

![Units Sold by Country](screenshots/16_units_sold_by_country.png)

| Country | Total Units Sold |
|---|---:|
| Canada | 247,428.5 |
| France | 240,931.0 |
| United States | 232,627.5 |
| Mexico | 203,325.0 |
| Germany | 201,494.0 |

#### Key Findings

- Canada records the highest sales volume.
- France records the highest total profit.
- Germany records the lowest sales volume but the highest
  geographical profit margin.

**Business implication:**

Sales volume alone is not a sufficient measure of market performance.
Commercial decisions should incorporate sales volume, total profit
and profit margin.

---

## 8. Statistical Hypothesis Testing

### Business Question

Is there a statistically significant difference in average profit
between high-discount observations and observations without discounts?

### Hypothesis Formulation

- H0: Mean profit is equal between the two groups.
- H1: Mean profit is different between the two groups.

An independent two-sample Welch's t-test was conducted using
a significance level of 0.05.

### Statistical Results

| Statistical Indicator | Result |
|---|---:|
| High-discount Observations | 245 |
| No-discount Observations | 53 |
| High-discount Mean Profit | $13,832.11 |
| No-discount Mean Profit | $32,763.30 |
| Difference in Mean Profit | $18,931.19 |
| T-statistic | -2.6365 |
| P-value | 0.0107 |
| Significance Level | 0.05 |
| Statistical Decision | Reject H0 |

### Statistical Interpretation

The p-value is below the significance threshold of 0.05.

The difference in mean profit between the two groups is statistically
significant under the test assumptions.

High-discount observations generated approximately 57.8% less
mean profit than observations without discounts.

### Commercial Interpretation

The results provide statistical evidence of an association between
discount categories and financial performance.

Management should investigate whether high-discount strategies
generate sufficient additional sales to compensate for reduced margins.

The test does not establish that discounting alone causes lower profit.
Product mix, customer segment, pricing, sales volume and observation
dependence may influence the results.

---

## 9. Financial Loss Assessment

| Financial Risk Indicator | Result |
|---|---:|
| Total Observations | 700 |
| Profitable Observations | 637 |
| Unprofitable Observations | 58 |
| Break-even Observations | 5 |
| Unprofitable Observation Rate | 8.29% |
| Combined Negative Profit | $777,321.25 |
| Enterprise Net Loss | $614,545.63 |

The analysis identifies Enterprise as a major area of financial
underperformance.

Despite positive overall company profitability, Enterprise
generates negative aggregate profit across all five countries.

### Recommended Corrective Actions

- Investigate loss-making product and customer combinations.
- Review discounts applied to Enterprise activities.
- Assess pricing against the cost of goods sold.
- Establish profitability thresholds for commercial decisions.
- Monitor recurring negative-profit observations.

---

## 10. Business Recommendations

| Commercial Concern | Recommended Action | Supporting Evidence |
|---|---|---|
| Customer segment concentration | Protect profitable Government business | $11.39M total profit |
| Enterprise financial losses | Review pricing and cost structures | $614,546 net loss |
| Channel Partners performance | Evaluate expansion opportunities | 73.13% profit margin |
| Product resource allocation | Prioritise Paseo and assess Amarilla opportunities | $4.80M profit and 15.86% margin respectively |
| Geographical investment | Evaluate France and Germany opportunities | Highest total profit and margin respectively |
| Discount inefficiency | Review high-discount strategies | 9.07% profit margin |
| Financial underperformance | Investigate loss-making observations | $777,321 combined negative profit |

---

## 11. Commercial Value

The analysis provides management with quantified evidence to support
commercial decisions and identify potential areas of financial improvement.

| Opportunity | Financial Evidence | Potential Business Value |
|---|---|---|
| Enterprise restructuring | $614,546 net loss | Reduced segment-level losses |
| Negative-profit review | $777,321 combined negative profit | Improved financial controls |
| Discount optimisation | 12.79 percentage-point margin difference | Improved discount governance |
| Government prioritisation | 67.4% of overall profit | Protection of major profit sources |
| Channel Partners development | 73.13% historical profit margin | Identification of expansion opportunities |
| Product prioritisation | Paseo contributes 28.4% of overall profit | More targeted resource allocation |

### Illustrative Financial Improvement Scenario

If the company could reduce combined negative profit by 10%,
without adversely affecting sales or other profitable activities,
the potential improvement would be:

$777,321.25 × 10% = $77,732.13

If combined negative profit were reduced by 25%:

$777,321.25 × 25% = $194,330.31

These figures represent illustrative scenarios rather than achieved
savings or validated financial forecasts.

---

## 12. Project Limitations

- The dataset contains 700 observations and represents a limited
  historical reporting period.
- No dedicated sales channel variable is available.
- Channel Partners is classified as a customer segment.
- The 2013 reporting period is incomplete.
- Customer segments are not equally represented.
- Financial correlations do not establish causation.
- The hypothesis test does not control for differences in product mix,
  customer segment or sales volume.
- Statistical inference assumes sufficiently independent observations.
- Commercial recommendations require additional operational validation.
- Illustrative financial improvements are not realised business benefits.

---

## 13. Repository Structure

```text
Finding-the-Most-Profitable-Segments-and-Channels/
│
├── README.md
├── Finding_the_Most_Profitable_Segments_and_Channels.ipynb
├── Financial_Sample.csv
├── Financial_Sample_Cleaned.csv
│
└── screenshots/
    ├── 01_segment_distribution.png
    ├── 02_sales_distribution.png
    ├── 03_profit_distribution.png
    ├── 04_sales_outliers.png
    ├── 05_profit_outliers.png
    ├── 06_profitability_distribution.png
    ├── 07_correlation_matrix.png
    ├── 08_profit_correlation.png
    ├── 09_segment_profitability.png
    ├── 10_product_profitability.png
    ├── 11_country_profitability.png
    ├── 12_discount_profitability.png
    ├── 13_segment_country_heatmap.png
    ├── 14_annual_profit_trend.png
    ├── 15_monthly_profit_trend.png
    └── 16_units_sold_by_country.png
```

---

## 14. Installation and Execution

### Required Libraries

```bash
pip install pandas numpy matplotlib seaborn scipy jupyter
```

### Run Using Google Colab

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/shababtahsin/Finding-the-Most-Profitable-Segments-and-Channels/blob/main/Finding_the_Most_Profitable_Segments_and_Channels.ipynb)

1. Open the Jupyter notebook in Google Colab.
2. Download the original dataset from Kaggle.
3. Mount Google Drive or upload the dataset directly.
4. Update the CSV file path to match the dataset location.
5. Run the notebook cells sequentially.
6. Review the analytical results and visualisations.
7. Export the cleaned dataset.

### Technologies Used

| Technology | Application |
|---|---|
| Python | Analytical programming |
| Pandas | Data manipulation and aggregation |
| NumPy | Numerical operations |
| Matplotlib | Financial visualisation |
| Seaborn | Statistical visualisation |
| SciPy | Hypothesis testing |
| Google Colab | Notebook development and execution |
| GitHub | Version control and project documentation |

---

## 15. Conclusion

The project demonstrates how exploratory data analysis, financial
aggregation, statistical testing and visualisation can support
commercial decision-making.

The analysis identifies Government as the largest profit contributor,
Channel Partners as the highest-margin customer segment and Enterprise
as the primary area of segment-level financial underperformance.

Product and geographical analysis further identify opportunities
for targeted resource allocation, while statistical testing highlights
the association between discount intensity and profitability.

The project provides a structured foundation for financial performance
monitoring, commercial strategy and evidence-based business decisions.

---

## Author

**Shah Tahsin**

Business Analytics | Data Analytics | Business Intelligence

[GitHub Profile](https://github.com/shababtahsin)
