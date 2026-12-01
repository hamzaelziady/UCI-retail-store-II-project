# UCI-retail-store-II-project
# E-Commerce Data Analytics & Econometric Modeling
## An End-to-End Empirical Investigation Using the UCI Online Retail II Dataset

**Python · Statistics · Exploratory Data Analysis · Customer Segmentation · Hypothesis Testing · Regression Modeling**

An end-to-end data analytics and statistical investigation of more than **1.06 million e-commerce transaction records**, examining customer purchasing behavior, revenue concentration, product performance, international markets, temporal patterns, and customer-level Average Transaction Value (ATV).

---
## Dataset

This project uses the **UCI Online Retail II** dataset, which contains over one million transaction records across two years.

Due to GitHub's file-size limitations, the original dataset is not included in this repository. You can access and download it directly from the official UCI Machine Learning Repository:

**[Download the Online Retail II Dataset – UCI Repository](https://archive.ics.uci.edu/dataset/502/online+retail+ii)**

*Note: The dataset was obtained from the official UCI repository and processed locally for this analysis.*
---

## 1. Project Overview

How is revenue distributed across customers? Which products generate the most revenue? Do purchasing patterns differ across countries and weekdays? Can customer behavior help explain differences in average transaction value?

This project investigates these questions using the **UCI Online Retail II dataset**, which contains historical transactional records from a UK-based online retailer covering December 2009 to December 2011.

The project goes beyond basic exploratory analysis. It combines data engineering, statistical investigation, customer segmentation, correlation analysis, and iterative regression modeling to develop a deeper understanding of the retailer's historical business performance.

The dataset contains approximately 1.07 million raw line-item records. After cleaning and filtering, the analytical sales dataset contained 1,007,912 records, while customer-level analyses focused on 5,878 customers with identified customer IDs.

**The central finding:** Historical revenue was highly concentrated among a relatively small group of identified customers, while purchasing behavior, product mix, international markets, and calendar patterns showed substantial differences.

---

## 2. Project Objectives

The main objectives were:

1. Clean and validate a large transactional dataset while preserving meaningful business information.
2. Understand the distribution of sales revenue, invoice values, and product performance.
3. Identify revenue concentration across customers and evaluate customer purchasing patterns.
4. Segment customers using Recency, Frequency, and Monetary (RFM) analysis.
5. Investigate differences in purchasing activity across time periods, weekdays, and international markets.
6. Apply statistical tests to distinguish observed differences from random variation.
7. Examine relationships among customer behavioral variables using correlation analysis.
8. Develop and evaluate regression models for customer-level Average Transaction Value.
9. Translate the empirical findings into practical business insights.

---

## 3. Dataset

**Source:** UCI Machine Learning Repository — Online Retail II

**Dataset period:** December 1, 2009 – December 9, 2011

**Dataset link:** [Insert UCI Online Retail II Dataset Link]

### Original dataset characteristics

| Attribute | Description |
|---|---|
| Raw records | 1,067,371 |
| Original columns | 8 |
| Data format | Excel workbook |
| Sheets | Year 2009–2010 and Year 2010–2011 |
| Main entities | Invoices, products, customers, countries |
| Analytical customer population | 5,878 identified customers |

The original variables included invoice identifiers, stock codes, product descriptions, quantities, invoice dates, unit prices, customer IDs, and countries.

---

## 4. Data Cleaning and Preprocessing

A major part of the project involved establishing a reliable analytical dataset.

The original records contained duplicate transactions, missing values, cancelled invoices, negative quantities, zero prices, negative prices, and unusual accounting entries.

### 4.1 Duplicate removal

- Original records: 1,067,371
- Exact duplicate records removed: 34,335
- Remaining records: 1,033,036
- Duplicate proportion: approximately 3.22%

### 4.2 Data-quality investigation

Several transaction characteristics were investigated separately:

| Issue | Records identified |
|---|---:|
| Cancelled invoices | 19,104 |
| Negative quantities | 22,496 |
| Zero prices | 6,014 |
| Negative prices | 5 |
| Bad-debt descriptions | 6 |
| Missing product descriptions after deduplication | 4,275 |

These categories were not mutually exclusive.

Missing descriptions were not automatically filled because the associated records often contained unusual or incomplete transaction information.

Negative quantities were also investigated rather than automatically assuming that every negative quantity represented a conventional customer return.

### 4.3 Analytical sales dataset

The ordinary-sales analytical dataset excluded:

- Cancelled invoices.
- Non-positive quantities.
- Non-positive prices.
- Missing product descriptions.
- Identified bad-debt records.

The resulting dataset contained:

**1,007,912 sales line items.**

Missing customer IDs were retained in this dataset because excluding them would have discarded potentially meaningful information from revenue, product, country, and temporal analyses.

However, customer-level analysis required an identified customer ID, resulting in a population of 5,878 customers.

### 4.4 Feature engineering

The project constructed several analytical variables, including:

- Line-item revenue.
- Invoice-level revenue.
- Customer-level Monetary value.
- Customer purchase Frequency.
- Customer Recency.
- Average Transaction Value.
- Average units per invoice.
- Average products per invoice.
- Unique products purchased.
- Calendar-based variables.
- Log-transformed behavioral and spending variables.

A distinction was maintained between sales revenue and profit because the dataset does not provide sufficient cost information to calculate actual profitability.

---

## 5. Analytical Methodology

The project followed a progressive analytical workflow.

| Stage | Main methods | Purpose |
|---|---|---|
| Data preparation | Duplicate removal, validation, filtering | Establish reliable analytical records |
| Overall EDA | Descriptive statistics, distributions, outlier analysis | Understand revenue and transaction characteristics |
| Product analysis | Revenue and quantity rankings, scatterplots | Compare product value and volume |
| Country analysis | Revenue, transaction counts, ATV | Examine international market differences |
| Customer analysis | Revenue rankings, concentration analysis | Understand customer contribution |
| RFM segmentation | Recency, Frequency, Monetary scoring | Identify behavioral customer groups |
| Temporal analysis | Monthly, quarterly, weekday analysis | Investigate purchasing patterns |
| Statistical testing | Kruskal–Wallis, Dunn, chi-square, correlation tests | Evaluate observed differences and relationships |
| Regression modeling | OLS, HC3, VIF, residual diagnostics | Explain and predict customer ATV |

---

## 6. Key Empirical Findings

### 6.1 Overall sales and invoice characteristics

The cleaned sales dataset produced the following historical figures:

| Metric | Result |
|---|---:|
| Total sales revenue | £20,465,198.39 |
| Total units sold | 11,205,147 |
| Unique invoices | 40,076 |
| Average invoice value | £510.66 |
| Median invoice value | £302.22 |

Invoice revenue was extremely right-skewed:

- Skewness: 48.023
- Excess kurtosis: 4,494.972
- Maximum invoice revenue: £168,469.60

The mean invoice value was substantially higher than the median, indicating that a relatively small number of large invoices influenced the average.

Using the IQR method, 3,544 invoices were classified as high-value outliers.

These invoices represented approximately **45.61% of total revenue**.

They were not automatically removed because unusually large invoices may represent genuine bulk purchases.

### 6.2 Product performance

Product rankings revealed that the highest-volume products were not necessarily the highest-revenue products.

**Top physical product by revenue:**

| Product | Revenue |
|---|---:|
| Regency Cakestand 3 Tier | £330,590.32 |
| White Hanging Heart T-Light Holder | £257,724.71 |
| Jumbo Bag Red White Spotty | £180,569.34 |
| Party Bunting | £148,318.28 |
| Assorted Colour Bird Ornament | £129,324.49 |

**Top product by quantity:**

World War 2 Gliders recorded **106,139 units**, despite generating approximately £24,445.61 in revenue.

This highlighted the difference between sales volume and revenue contribution.

#### Unusual bulk transaction investigation

StockCode 23843, Paper Craft Little Birdie, generated £168,469.60 from a single invoice containing 80,995 units.

The transaction was investigated at invoice and customer level.

The evidence established that the unusually large quantity was recorded in the dataset, but did not establish whether it represented a genuine bulk purchase or a recording error.

The transaction was retained, with the limitation documented.

A sensitivity check excluding the invoice removed this product from the top-ten revenue ranking.

### 6.3 International market analysis

The UK dominated total revenue, contributing approximately 85.02% of sales.

Among international markets:

| Country | Revenue | Transactions |
|---|---:|---:|
| EIRE | £658,767.31 | 626 |
| Netherlands | £554,038.09 | 228 |
| Germany | £425,019.71 | 789 |
| France | £350,456.09 | 622 |
| Australia | £169,283.46 | 95 |

The Netherlands recorded the highest ATV among the leading international markets:

**£2,429.99 per transaction.**

EIRE generated the highest international revenue, but this revenue was highly concentrated among two identified customers, who accounted for approximately 98.10% of known-customer revenue in EIRE.

This demonstrates why market revenue alone is not sufficient to understand market structure.

### 6.4 Customer revenue concentration

Customer revenue was highly concentrated.

- Identified customers: 5,878.
- Customers required to reach 80% of identified-customer revenue: 1,353.
- Share of identified customers: approximately 23.02%.

This is a concentration finding rather than an exact 80/20 relationship.

The top ten identified customers accounted for approximately 16.04% of identified-customer revenue.

### 6.5 Customer frequency groups

Customers were grouped into five purchasing-frequency categories.

| Group | Customers | Revenue share |
|---|---:|---:|
| One-time | 1,623 | 3.22% |
| Occasional | 1,608 | 9.21% |
| Regular | 1,348 | 14.14% |
| Frequent | 829 | 19.96% |
| Very Frequent | 470 | 53.47% |

Very Frequent customers represented approximately 8.00% of identified customers but contributed 53.47% of identified-customer revenue.

Frequent and Very Frequent customers together represented approximately 22.08% of customers and contributed 73.43% of revenue.

This suggests a strong association between repeat purchasing behavior and historical customer revenue.

### 6.6 RFM segmentation

Customer segmentation used:

- **Recency:** Days since the customer's last purchase.
- **Frequency:** Number of distinct invoices.
- **Monetary:** Total customer sales revenue.

The reference date was December 10, 2011, one day after the final transaction date.

The resulting segments were:

| Segment | Customers | Share of customers | Revenue share |
|---|---:|---:|---:|
| Champions | 1,297 | 22.06% | 68.26% |
| Loyal | 977 | 16.62% | 16.77% |
| Potential Loyalists | 736 | 12.52% | 4.75% |
| Others | 974 | 16.57% | 4.28% |
| At Risk | 560 | 9.53% | 3.97% |
| Hibernating | 1,280 | 21.78% | 1.86% |
| New | 54 | 0.92% | 0.11% |

Champions and Loyal customers together contributed approximately **85.03% of identified-customer revenue**.

The New segment represented customers with recent purchases and low frequency under the selected scoring rules; it should not be interpreted as a verified first-time-customer group.

### 6.7 Monthly and quarterly purchasing patterns

Monthly revenue showed a clear historical rise during September–November.

November was the highest-revenue month in both full years:

- November 2010: £1,464,293.14.
- November 2011: £1,503,866.78.

January–November revenue increased by approximately 1.78% from 2010 to 2011.

Quarterly analysis showed that Q4 was the strongest full quarter in 2010. However, Q4 2011 was incomplete because the dataset ended on December 9, 2011.

Consequently, the December 2011 and Q4 2011 totals should not be compared directly with complete periods.

### 6.8 Weekday purchasing activity

After accounting for the number of calendar days available for each weekday, Thursday had the highest recorded transaction rate.

| Weekday | Transactions per calendar day |
|---|---:|
| Monday | 60.49 |
| Tuesday | 68.78 |
| Wednesday | 67.78 |
| Thursday | 78.19 |
| Friday | 57.51 |
| Saturday | 0.29 |
| Sunday | 46.05 |

Saturday required special investigation:

- Only 30 Saturday transactions were recorded.
- All 30 occurred on December 5, 2009.
- Only one of the 105 Saturdays in the dataset had any recorded sales activity.

This means the very low Saturday rate reflects the dataset's recorded operating or transaction pattern. It does not independently establish typical customer demand on Saturdays.

After excluding Saturday, transaction-rate differences across the remaining weekdays were still statistically significant, but the effect size was much smaller.

### 6.9 Statistical differences across weekdays

The Kruskal–Wallis test on invoice-level ATV across weekdays produced:

- H = 61.152
- p = 2.63 × 10⁻¹¹
- Epsilon-squared = 0.00138

The result indicated statistically detectable differences in invoice-value distributions, but the effect size was very small.

Dunn's post-hoc comparisons identified nine significant weekday pairs.

A separate chi-square analysis of weekday transaction counts found strong differences in recorded transaction frequency. However, the Saturday operating pattern substantially influenced the original effect size.

### 6.10 International invoice-value differences

Eight countries with at least 100 invoices were selected for the country-level inferential comparison.

The Kruskal–Wallis test produced:

- H = 683.166
- p = 2.94 × 10⁻¹⁴³
- Epsilon-squared = 0.01725

The results indicated statistically significant differences in invoice-revenue distributions across the selected countries, with a relatively small effect size.

Dunn's post-hoc testing identified 12 significant pairwise differences out of 28 comparisons.

The UK differed significantly from all seven other selected countries.

The Netherlands had the largest invoice-revenue IQR, while EIRE had the highest median invoice revenue among the selected countries.

---

## 7. Correlation Analysis

Customer-level correlations were examined to understand the relationships among purchasing behavior and monetary value.

### 7.1 Frequency and Monetary

Pearson correlation between log frequency and log monetary value:

**r = 0.850**

This indicates a strong positive linear association between the transformed variables.

### 7.2 Recency and purchasing behavior

Pearson correlations:

| Variable pair | Correlation |
|---|---:|
| Recency and Log Frequency | -0.505 |
| Recency and Log Monetary | -0.480 |
| Log Frequency and Log Monetary | +0.850 |

Customers with higher recency values tended to have lower frequency and monetary value.

These are historical associations, not evidence that recency changes cause spending to decrease.

### 7.3 Frequency and Average Transaction Value

The original relationship between frequency and ATV was weak.

- Pearson: 0.034
- Spearman: 0.209

The result showed that total customer revenue and average transaction value represent different aspects of purchasing behavior.

A customer can generate substantial total revenue through frequent transactions without necessarily having a high average invoice value.

### 7.4 Additional purchasing features

Average units per invoice and average products per invoice were investigated as additional customer-level features.

Log average units per invoice showed a strong association with Log ATV:

- Pearson: 0.781
- Spearman: 0.811

Log average products per invoice had moderate positive correlations with Log ATV.

These features were subsequently considered in the improved regression specifications.

---

## 8. Regression Modeling and Diagnostics

Four regression models were developed.

The principal regression objective was to investigate and predict customer-level Average Transaction Value.

The target variable was transformed using:

**Log_ATV = ln(1 + ATV)**

Other highly skewed variables were also log-transformed where appropriate.

### 8.1 Model 1 — Total Monetary

**Target:** Log Monetary

**Predictors:**
- Recency
- Log Frequency

Results:

- Training R²: 72.3%.
- Test R²: 73.73%.
- Test MAE on log scale: 0.5270.

The model explained a substantial proportion of variation in historical customer monetary value.

However, its target was total customer revenue, not ATV, so it was evaluated separately from the subsequent ATV models.

Heteroscedasticity was detected using the Breusch–Pagan test, and HC3 robust standard errors were applied.

### 8.2 Model 2 — Baseline ATV model

**Target:** Log ATV

**Predictors:**
- Recency
- Log Frequency

Results:

- Training R²: approximately 4.70%.
- Test R²: 6.07%.
- Original-scale MAE: £168.91.
- Original-scale RMSE: £348.47.

The model was statistically significant, but its predictive explanatory power was weak.

The results suggested that recency and frequency alone were insufficient to explain customer differences in average transaction value.

### 8.3 Model 3 — Adding average units per invoice

**Predictors:**
- Recency
- Log Frequency
- Log Average Units per Invoice

Results:

- Training R²: approximately 60.65%.
- Test R²: 64.25%.
- Original-scale MAE: £108.60.
- Original-scale RMSE: £246.73.

Adding average units per invoice substantially improved test performance.

The selected predictors had low VIF values, indicating no concerning multicollinearity.

However, heteroscedasticity and substantial residual nonnormality remained.

Influential observations were investigated using Cook's distance. Removing the ten most influential training observations increased training R², but test performance improved only marginally. The original model was therefore retained rather than removing observations solely to improve fit.

### 8.4 Model 4 — Adding average products per invoice

**Predictors:**
- Recency
- Log Frequency
- Log Average Units per Invoice
- Log Average Products per Invoice

Model 4 was developed to investigate whether product variety added explanatory information beyond purchasing frequency and average quantity.

Results:

| Metric | Result |
|---|---:|
| Training R² | 61.20% |
| Test R² | 65.01% |
| Log-scale test MAE | 0.30795 |
| Original-scale test MAE | £107.65 |
| Original-scale test RMSE | £253.59 |
| Median absolute error | £56.25 |

VIF values were all low:

| Predictor | VIF |
|---|---:|
| Recency | 1.3792 |
| Log Frequency | 1.3652 |
| Log Average Units | 1.3636 |
| Log Average Products | 1.3155 |

The Breusch–Pagan test continued to indicate heteroscedasticity:

- LM statistic: 273.30.
- LM p-value: 6.20 × 10⁻⁵⁸.

HC3 robust standard errors were therefore used.

All four predictors remained statistically significant under HC3 inference.

Residual normality remained a limitation, with substantial positive skewness and heavy tails.

### 8.5 Final ATV model comparison

| Model | Test R² | Log MAE | Original MAE | Original RMSE |
|---|---:|---:|---:|---:|
| Model 2 | 6.07% | 0.5220 | £168.91 | £348.47 |
| Model 3 | 64.25% | 0.3112 | £108.60 | £246.73 |
| Model 4 | 65.01% | 0.3079 | £107.65 | £253.59 |

Model 4 achieved the highest test R² and lowest MAE, while Model 3 achieved the lowest RMSE.

Model 4 was retained as the preferred ATV model for typical prediction accuracy, with Model 3 remaining a useful alternative when reducing larger errors is more important.

**Important methodological limitation:** Average units per invoice and average products per invoice were calculated using the same historical transactions used to calculate ATV. This makes them useful for explaining contemporaneous historical customer behavior, but they cannot be treated as independent future predictors without calculating them from an earlier observation period.

The random train/test split also evaluates unseen customers from the same historical dataset rather than true future-period forecasting.

---

## 9. Challenges and Lessons Learned

This project involved several technical and analytical challenges.

### Data-quality challenges

- Handling more than one million transaction records.
- Identifying and removing duplicate records.
- Investigating missing customer identifiers and descriptions.
- Distinguishing cancelled transactions from ordinary sales.
- Interpreting negative quantities and unusual accounting entries.
- Investigating extreme transactions without automatically treating them as errors.

### Statistical challenges

- Working with highly skewed revenue and spending distributions.
- Selecting appropriate nonparametric tests.
- Understanding the difference between statistical significance and practical effect size.
- Interpreting multiple-comparison procedures.
- Accounting for unequal calendar exposure in weekday comparisons.
- Diagnosing heteroscedasticity, residual nonnormality, and influential observations.
- Understanding how feature transformations changed regression relationships.

### Modeling challenges

- Improving a weak baseline ATV model.
- Selecting additional predictors without introducing multicollinearity.
- Comparing performance on the log scale and original currency scale.
- Recognizing the limitations of contemporaneous predictors.
- Avoiding the removal of genuine business observations simply to improve model fit.

### Personal learning experience

This project was completed while I was a third-year university student balancing university coursework and other academic responsibilities.

The project required a considerable time commitment, and progress was not always straightforward. There were unexpected outputs, technical difficulties, statistical concepts that required further study, and interpretations that had to be reconsidered after additional investigation.

Working through these challenges strengthened my ability to approach analytical problems systematically, question initial assumptions, investigate unusual results, and communicate findings with appropriate statistical caution.

---

## 10. Strategic Business Recommendations

The findings suggest several potential business applications.

**1. Customer retention and account management**

Prioritize retention strategies for Champions, Loyal, and Very Frequent customers, whose historical revenue contribution is substantial.

**2. Customer reactivation**

Use recency and RFM classifications to identify customers whose purchasing activity has declined and consider targeted reactivation campaigns.

**3. Inventory planning**

Differentiate high-volume products from high-revenue products. Inventory decisions should consider unit demand, revenue contribution, and product-specific purchasing patterns.

**4. Seasonal planning**

Prepare inventory and fulfillment capacity ahead of the observed September–November revenue increase.

**5. International market investigation**

Investigate the customer and transaction structures behind high-value markets such as the Netherlands and EIRE before making expansion decisions.

**6. Operational scheduling**

Consider the recorded Tuesday–Thursday purchasing activity when planning campaigns and operational resources, while first validating the retailer's actual operating schedule.

These are recommendations derived from historical patterns, not proven causal interventions.

---

## 11. Limitations

The project has several important limitations:

1. The dataset covers historical transactions from 2009–2011 and may not represent current retail behavior.
2. Missing customer IDs mean customer-level results do not cover every sales transaction.
3. Revenue concentration calculations refer to identified-customer revenue.
4. The dataset does not provide sufficient cost information to calculate product profitability or customer profit.
5. Some unusual transactions could not be conclusively classified as genuine bulk purchases or recording errors.
6. December 2011 is incomplete, affecting monthly and quarterly comparisons.
7. Saturday transaction activity is heavily affected by the fact that only one Saturday contained recorded transactions.
8. Statistical significance does not necessarily imply a large practical effect.
9. Regression residuals exhibited heteroscedasticity and substantial departures from normality.
10. The final ATV model uses contemporaneous purchasing features and a random holdout; it has not been validated as a future-period forecasting model.
11. Back-transforming logarithmic predictions introduces potential retransformation bias in the original currency scale.

---

## 12. Conclusion

This project demonstrates how a large transactional dataset can be transformed into a structured empirical investigation of business performance and customer behavior.

The analysis identified substantial customer revenue concentration, differences between product volume and revenue contribution, international market asymmetries, historical calendar patterns, and strong associations between purchasing frequency and monetary value.

The customer segmentation analysis showed that a relatively small proportion of customers contributed a substantial share of identified-customer revenue.

The regression analysis also demonstrated the importance of feature engineering and model diagnostics. The final ATV model achieved a test R² of approximately 65%, while its remaining limitations highlighted the importance of cautious interpretation and appropriate validation.

Beyond the numerical findings, the project provided practical experience in data cleaning, statistical reasoning, analytical decision-making, and communicating evidence-based business insights.

---

## 13. Repository Structure

```text
UCI retail store II/

├── notebooks/
│   └── E_commerce.ipynb
├── reports/
│   └── [Final project report]
└── README.md
```

The original dataset can be downloaded from the UCI Machine Learning Repository rather than committed directly to GitHub.

---

## 14. Requirements
- dataset: https://archive.ics.uci.edu/ml/datasets/online+retail+II
- Python 3.10 or later
- Jupyter Notebook
- pandas
- NumPy
- SciPy
- statsmodels
- scikit-learn
- Matplotlib
- Seaborn
- scikit-posthocs


## 15. Author

**[Hamza Mahmoud Kamel]**

Third-Year Statistics Student | Aspiring Data Analyst

- LinkedIn: [www.linkedin.com/in/hamzaelziady]
- Email: [hamza.elziady@gmail.com]

