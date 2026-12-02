<div align="center">

# Superstore Sales Performance Dashboard

**An interactive Excel dashboard analyzing four years of US retail sales, profitability, and regional performance**

![Excel](https://img.shields.io/badge/Microsoft_Excel-217346?style=for-the-badge&logo=microsoft-excel&logoColor=white)
![Pivot Tables](https://img.shields.io/badge/Pivot_Tables-Analysis-blue?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Completed-success?style=for-the-badge)

*SkillCraft Technology | Data Analyst Internship | Task 01*

</div>

---

## Table of Contents
1. [Project Overview](#project-overview)
2. [Business Questions](#business-questions)
3. [Dataset](#dataset)
4. [Dashboard Preview](#dashboard-preview)
5. [Headline KPIs](#headline-kpis)
6. [Analysis & Findings](#analysis--findings)
7. [Business Recommendations](#business-recommendations)
8. [Dashboard Features](#dashboard-features)
9. [Methodology](#methodology)
10. [Repository Structure](#repository-structure)
11. [How to Use](#how-to-use)
12. [Skills Demonstrated](#skills-demonstrated)
13. [Author](#author)

---

## Project Overview

This project was completed as **Task 01** of the **Data Analyst Internship at SkillCraft Technology**. The goal was to clean a retail sales dataset and turn it into a single interactive Excel dashboard that lets a decision-maker see sales, profit, and trends at a glance, and spot strong and weak performers without digging through raw data.

**Objective given:** Visualize Total Sales, Profit by Category, and Sales Trends over time, and use Conditional Formatting to highlight high and low performers.

## Business Questions

The dashboard is designed to answer:

1. How much revenue and profit does the business generate, and at what margin?
2. Which product categories and sub-categories drive sales and profit?
3. Which regions perform best and worst?
4. How have sales changed from 2013 to 2016, and is there seasonality?
5. Where is the business losing money?

## Dataset

| Attribute | Details |
|---|---|
| Source | Superstore Sales Data |
| Market | United States |
| Period | January 2013 to December 2016 |
| Size | 9,994 order line records |
| Key fields | Category, Sub-Category, Region, City, Customer, Order Date, Order ID, Sales, Profit, Quantity |

## Dashboard Preview

![Dashboard Preview](dashboard-preview.png)

## Headline KPIs

| Total Sales | Total Profit | Profit Margin | Total Orders | Units Sold |
|:---:|:---:|:---:|:---:|:---:|
| **$2.30M** | **$286K** | **12.5%** | **9,994** | **37,873** |

## Analysis & Findings

### 1. Category performance

| Category | Sales | Share of Sales | Profit | Margin | Status |
|---|---:|---:|---:|---:|---|
| Technology | $836K | 36% | $145K | 17.4% | Top performer |
| Furniture | $742K | 32% | $18K | 2.5% | Needs attention |
| Office Supplies | $719K | 31% | $122K | 17.0% | Average |

- Technology and Office Supplies earn healthy margins of about 17%.
- **Furniture is the second-largest category by sales but earns only 2.5% margin.** It delivers just 6% of total profit from 32% of sales.

### 2. Top 5 sub-categories by sales

| Rank | Sub-Category | Sales |
|:---:|---|---:|
| 1 | Phones | $330K |
| 2 | Chairs | $328K |
| 3 | Storage | $224K |
| 4 | Tables | $207K |
| 5 | Binders | $203K |

- The top five sub-categories together contribute **$1.29M, about 56% of total sales**.
- Phones and Chairs are the clear leaders, each above $325K.
- **Tables**, despite ranking 4th in sales, is the biggest source of losses (-$17.7K profit).

### 3. Regional performance

| Region | Sales | Share |
|---|---:|---:|
| West | $726K | 32% |
| East | $679K | 30% |
| Central | $501K | 22% |
| South | $392K | 17% |

- West and East together generate over 60% of sales.
- South is the weakest region, at roughly half of West's sales.

### 4. Sales trend and seasonality

- **2016 sales reached $734K, up 21% over 2015 and 52% above 2013**, showing steady growth.
- **November is the peak month** ($355K) and **February the weakest**.
- **September to December delivers 52% of annual sales**, so the business is strongly year-end driven.

### 5. Profitability risk

- **19% of order lines are loss-making**, which pulls the overall margin down to 12.5%.
- Furniture, and Tables in particular, is where most of the profit leakage sits.

## Business Recommendations

1. **Fix Furniture margins.** Review discounting and pricing on Tables and other loss-making Furniture items before pushing more volume.
2. **Plan around seasonality.** Build inventory, staffing, and marketing for the Sep-Dec peak, and run targeted promotions to lift the February low.
3. **Grow the South region.** Investigate pricing, customer mix, and product availability to close the gap with West and East.
4. **Double down on Technology.** It already earns about half of all profit at a 17.4% margin, so protect and expand it.
5. **Audit loss-making orders.** Set a discount ceiling or minimum margin rule to cut the 19% of order lines that lose money.

## Dashboard Features

| Component | Purpose |
|---|---|
| KPI cards | Total Sales, Total Profit, Total Orders, Total Quantity |
| Monthly Sales Trend | Month-by-month sales for 2013-2016, split by year |
| Top 5 Sub-Categories | Ranks the best-selling product groups |
| Sales by Region | Compares Central, East, South, and West |
| Profit by Category | Shows which categories generate profit |
| Category Scorecard | Conditional formatting flags Top performer, Average, and Needs attention |
| Slicers | Filter by Category and Month across the charts |
| Key Insights panel | Colour-coded summary of the main findings |

## Methodology

| Step | Description |
|---|---|
| 1. Data cleaning | Prepared the raw data and saved the result in the `cleaned superstore` sheet |
| 2. Pivot analysis | Built pivot tables for KPIs, orders, category profit, monthly trend, region sales, and top sub-categories |
| 3. Visualization | Created pivot charts linked to each pivot table |
| 4. Interactivity | Added Category and Month slicers connected to the charts |
| 5. Highlighting | Applied conditional formatting (colour scales, icons, status labels) to flag high and low performers |
| 6. Dashboard design | Combined KPIs, charts, scorecard, and insights into one `DashBoard` sheet |

## Repository Structure

```
superstore-sales-dashboard-excel/
├── task_1_-skill_craft_technology_internship.xlsx   # Full workbook with dashboard
├── dashboard-preview.png                            # Dashboard screenshot
└── README.md                                        # Project documentation
```

**Workbook sheets:** `Pivot_KPI` · `Pivot_Profit` · `Pivot_Orders` · `Pivot_Category_Profit` · `Sales Trend by Month` · `Pivot_Region_Sales` · `Pivot_Top5_Sales` · `cleaned superstore` · `DashBoard`

## How to Use

1. Download the `.xlsx` file from this repository.
2. Open it in **Microsoft Excel** (2016 or later recommended for slicers).
3. Go to the **DashBoard** sheet.
4. Click the **Category** or **Month** slicers to filter the charts. Hold `Ctrl` to select multiple values, and use the clear-filter icon to reset.

## Skills Demonstrated

`Data Cleaning` · `Pivot Tables` · `Pivot Charts` · `Dashboard Design` · `Conditional Formatting` · `Slicers` · `KPI Analysis` · `Business Insight Generation`

## Author

**B. Devi**
Data Analyst Intern, SkillCraft Technology

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/devi-bhimanathi-484341382/)
[![GitHub](https://img.shields.io/badge/GitHub-Follow-181717?style=flat&logo=github&logoColor=white)](https://github.com/devibhimanathi)

---

<div align="center">

*Part of my SkillCraft Technology Data Analyst Internship. Feedback and suggestions are welcome.*

</div>
