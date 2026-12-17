# Income & Expense Analysis Dashboard 

## Overview
This Power BI project answers these questions using 1,500 transactions recorded between January 2020 and December 2024.The interactive dashboard tracks income, expenses and net balance over time, compares spending across categories and highlights the highest-value transactions. The analysis shows that income grew 69% from 2020 to 2024, yet expenses exceeded income in every year, leaving a total deficit of €493K. These findings lead to recommendations on budgeting and tracking.

![Dashboard](https://github.com/Tayyar-git/Income-Expense-Analysis-Dashboard-/blob/main/Income%20%26%20Expense%20Analysis%20Dashboard.png?raw=true)

## Business Questions 
**1. Does income cover expenses?**

No. Income was €734K against €1.23M in expenses, a net deficit of €493K. Income covered about 60% of spending.

**2. How did performance change by year?**

| Year | Income | Expense | Net |
|---|---|---|---|
| 2020 | €102K | €256K | -€154K |
| 2021 | €150K | €219K | -€69K |
| 2022 | €148K | €257K | -€109K |
| 2023 | €161K | €244K | -€83K |
| 2024 | €173K | €252K | -€79K |

**3. Which categories cost the most?**

Travel (€169K), Rent (€162K) and Food & Drink (€159K). All eight expense categories fall between €145K and €170K.

**4. Which calendar months are weakest and strongest (2020–2024 combined)?**

June had the largest deficit (-€60K) and March the smallest (-€13K).

**5. Were any quarters positive?**

Only 2 of 20: Q4 2021 (+€20K) and Q1 2023 (+€7K).

## Dataset
-<a href="https://github.com/Tayyar-git/Income-Expense-Analysis-Dashboard-/blob/main/Finance_Dataset.csv">Dataset</a>

## Tools Used
 * Power BI Desktop
 * Power Query (data cleaning and preparation)
 * DAX (KPI measures)
 * CSV dataset
## Dashboard Features
- KPI cards: total expense, total income, total amount, net profit, transaction count
- Monthly income and expense trend
- Amount by category chart
- Quarterly performance line chart with a range slider
- Top 10 transactions table
- Slicers for date, category and type

## Key Insights
- **Expenses outweigh income:** income covered only about 60% of spending, leaving a €493K deficit over five years.
- **Coverage is better than in 2020, but has stalled:** income covered about 40% of expenses in 2020 and 69% in 2024, roughly the same level as in 2021.
- **Income drove the improvement:** it grew 69% from 2020 to 2024, while expenses fell only 2%.
- **Deficits are persistent:** expenses exceeded income in 18 of 20 quarters.
- **No single cost dominates:** the largest expense category, Travel, is only about 14% of total spending.
- **Income sources are unclear:** about half of income is recorded as "Other", which limits analysis of where money comes from.

## Dashboard Preview
<a href="https://github.com/Tayyar-git/Income-Expense-Analysis-Dashboard-/blob/main/Income%20%26%20Expense%20Analysis%20Dashboard.png?raw=true">View Dashboard</a>

## Recommendations
- **Reduce the overall gap:** expenses (€1.23M) are far higher than income (€734K), so review both spending and income.
- **Review the highest spending categories:** start with Travel (€169K) and Food & Drink (€159K).
- **Clarify the "Other" category:** at €371K, it is the largest amount in the category chart, so split it into clearer income sources.
- **Monitor the trend regularly:** use the quarterly chart to spot periods when expenses rise above income.

## Conclusion
Between 2020 and 2024, expenses exceeded income every year, creating a total deficit of €493K. Income grew 69%, which narrowed the gap but did not close it. This Power BI dashboard makes the gap visible and shows where to act: growing income, reviewing major spending categories and monitoring the trend regularly.


