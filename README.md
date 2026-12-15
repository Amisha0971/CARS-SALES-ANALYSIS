# 🚗 Car Sales Analysis Dashboard – Tableau

An interactive Tableau dashboard that tracks car sales performance for a car dealership, built on 23,906 sales records from January 2020 to December 2021.

---

## 📌 Project Overview

The dealership wants one dashboard to monitor sales, understand trends, and spot growth opportunities. The dashboard shows three KPIs, five charts, and filters so the sales data can be explored by date, transmission, body style, engine, and gender.

---

## 💡 Why I Built This Project

I built this project to learn Tableau by building a complete dashboard from a business problem statement. It helped me practice KPI calculations, year-over-year comparisons, chart building, and dashboard layout in Tableau. The problem statement and dataset came from a learning resource; I built the calculated fields, charts, and dashboard in Tableau myself.

---

## 🎯 Objective

- Track Year-to-Date (YTD) total sales and its Year-over-Year (YOY) growth
- Track YTD average price and its YOY growth
- Track YTD cars sold and its YOY growth
- Show sales by week, body style, colour, dealer region, and company

---

## 🛠️ Tools & Technologies

- Tableau Desktop
- Microsoft Excel (data source)

---

## 🗂️ Dataset

| Detail | Value |
|---|---|
| Records | 23,906 car sales |
| Period | 2 Jan 2020 – 31 Dec 2021 |
| Key columns | Date, Company, Model, Body Style, Color, Engine, Transmission, Price ($), Dealer_Region, Gender, Annual Income |
| Categories | 30 companies, 5 body styles, 3 colours, 7 dealer regions |

The data is in [View Dataset](https://github.com/Amisha0971/CARS-SALES-ANALYSIS-TABLEAU-PROJECT/blob/main/Car%20Sales%20Data.xlsx). Because the data ends on 31 Dec 2021, "YTD" here means the full year 2021, compared with the full year 2020.

---

## 🔄 Project Workflow

1. Connected the Excel file to Tableau
2. Created the KPI calculated fields (YTD, previous-year YTD, and YOY growth)
3. Built one worksheet for each KPI and each chart
4. Added filters for date, transmission, body style, engine, and gender
5. Combined everything into one dashboard
6. Formatted the dashboard with a dark theme and icons

The Tableau workbook is here: [Car_Sales_Analysis_Tableau_Project.twbx](https://github.com/Amisha0971/CARS-SALES-ANALYSIS-TABLEAU-PROJECT/blob/main/Car_Sales%20Analysis%20Tableau%20Project.twbx)

---

## 🧮 KPI Calculations

**YTD Total Sales** (sales in the latest year of the data):

```
SUM(IF YEAR([Date]) = {MAX(YEAR([Date]))} THEN [Price ($)] END)
```

**Previous-year YTD Total Sales** (same logic, one year earlier):

```
SUM(IF YEAR([Date]) = {MAX(YEAR([Date]))} - 1 THEN [Price ($)] END)
```

**YOY Growth** = (YTD − Previous-year YTD) / Previous-year YTD

The same approach is used for **Cars Sold** (counting `[Car_id]` instead of summing price). **Average Price** = YTD Total Sales / YTD Cars Sold.

---

## 📊 Dashboard

[./car sales dashboard.png](https://github.com/Amisha0971/CARS-SALES-ANALYSIS-TABLEAU-PROJECT/blob/main/Car%20Sales%20Analysis%20Dashboard.png))

**KPIs**

- YTD Total Sales
- YTD Average Price
- YTD Cars Sold

**Charts**

- YTD Sales Weekly Trend (line chart)
- YTD Sales by Body Style (pie chart)
- YTD Sales by Colour (donut chart)
- YTD Cars Sold by Dealer Region, split by transmission (bar chart)
- Company-Wise Sales Trend (grid with cars sold, average price, total sales, and % of total sales)

**Filters:** Date, Transmission, Body Style, Engine, Gender

---

## 📈 Key Observations (From Dashboard)

| KPI | 2021 | Change vs 2020 |
|---|---|---|
| Total Sales | $371.19M | +23.59% |
| Cars Sold | 13.26K | +24.57% |
| Average Price | $27.99K | −0.79% |

- Sales grew mainly because more cars were sold; the average price stayed almost the same
- SUV is the top body style at $99.89M, followed by Hatchback ($82.77M) and Sedan ($73.69M)
- Pale White is the top colour at $174.53M (about 47% of sales), followed by Black ($125.24M) and Red ($71.41M)
- Austin has the highest sales among dealer regions (about $65M), followed by Janesville and Scottsdale
- Chevrolet has the highest sales among companies ($27.11M, about 7.3% of total), followed by Ford and Dodge
- In every dealer region, automatic cars sell slightly more than manual cars

Figures are based on the dataset provided.

---

## 🧠 Skills Demonstrated

- Connecting Tableau to an Excel data source
- Calculated fields and LOD expressions
- YTD and YOY KPI calculations
- Building different chart types (line, pie, donut, bar, table)
- Interactive filters and dashboard design

---

## 👩‍💻 Author

**Amisha Ninawe** – Data Analyst (Fresher)
[LinkedIn](https://www.linkedin.com/in/amisha-ninawe/) | [GitHub](https://github.com/Amisha0971)
