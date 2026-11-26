# Coffee Sales Dashboard (2019–2022)

An interactive Microsoft Excel dashboard project exploring coffee sales from 2019 to 2022. The workbook brings together order, customer, and product information to make sales performance easier to explore.

![Coffee sales analysis preview](images/dashboard_preview.png)

## Project Overview

The goal of this project was to organize coffee sales data, analyze sales performance, and present the findings in an interactive Excel dashboard.

## Tools & Excel Features

- Microsoft Excel
- Data cleaning
- `XLOOKUP`
- PivotTables
- Charts
- Slicers and Timeline filters

## How I Did It (My Process)

### 1. Data Cleaning

I started by reviewing the raw data to check its completeness and consistency. I also removed duplicate records to help ensure that the analysis was based on clean data.

### 2. Bringing Data Together with XLOOKUP

Some of the information I needed was stored across separate worksheets. I used `XLOOKUP` to retrieve the relevant fields and bring them together in a main dataset for analysis.

### 3. Analyzing Data with PivotTables

Once the data was prepared, I created PivotTables to summarize the order-level data and explore sales performance from different perspectives.

### 4. Designing the Dashboard

Finally, I transformed the summaries into charts, applied a consistent color theme, and added slicers and a Timeline so users can interactively filter the results.

## Analysis

The workbook includes sales summaries and views such as:

- Sales over time
- Sales by country
- Sales by coffee type
- Sales by roast type
- Top customers

## Repository Contents

| File | Description |
|---|---|
| `Coffee_Sales_Dashboard.xlsx` | The original Excel workbook, including its worksheets and dashboard elements. |
| `images/dashboard_preview.png` | Static preview image for viewing the project on GitHub. |

## Dataset Note

The dataset contains fictional/sample data and is used for learning and portfolio demonstration purposes only. It does not represent real customers or actual commercial transactions.

## How to View

1. Download `Coffee_Sales_Dashboard.xlsx` from this repository.
2. Open it in Microsoft Excel.
3. Go to the `Dashboard` worksheet.
4. Use the available slicers and Timeline filters to explore the dashboard (if supported by your Excel version).

---

Created as a data analytics portfolio project using Microsoft Excel.
