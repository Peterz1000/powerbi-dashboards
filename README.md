# Power BI Dashboards Portfolio
### Edem Uyimeabasi Linus | Data Analyst

Screenshots and documentation of Power BI dashboards built
to turn raw data into business decisions.

## Dashboards

### 1. Sales Performance Dashboard
**Purpose:** Track revenue, orders, and product performance across regions  
**Key visuals:** KPI cards, line chart (MoM growth), bar chart (top products), map  
**DAX used:** TOTALYTD, CALCULATE, SAMEPERIODLASTYEAR  
📸 See: [sales-dashboard.png](./screenshots/sales-dashboard.png)

### 2. Equipment Downtime Tracker
**Purpose:** Monitor machine fault frequency and downtime at a mill facility  
**Inspired by:** Olam Agri electrical engineering internship  
**Key visuals:** Gauge chart, matrix (fault type × machine), time-series fault trend  
📸 See: [downtime-dashboard.png](./screenshots/downtime-dashboard.png)

### 3. HR Headcount Report
**Purpose:** Visualise staff distribution by department, location, and contract type  
**Key visuals:** Treemap, donut chart, slicer filters, conditional formatting table  
📸 See: [hr-dashboard.png](./screenshots/hr-dashboard.png)

## DAX Formulas Reference

### YTD Revenue
```DAX
YTD Revenue = TOTALYTD(SUM(Sales[Revenue]), Dates[Date])
```

### Month-over-Month Growth %
```DAX
MoM Growth % =
VAR current = SUM(Sales[Revenue])
VAR previous = CALCULATE(SUM(Sales[Revenue]),
               DATEADD(Dates[Date], -1, MONTH))
RETURN DIVIDE(current - previous, previous, 0)
```

### Running Total
```DAX
Running Total =
CALCULATE(SUM(Sales[Revenue]),
    FILTER(ALL(Dates), Dates[Date] <= MAX(Dates[Date])))
```

## Tools
![Power BI](https://img.shields.io/badge/Power%20BI-Desktop-yellow)
![DAX](https://img.shields.io/badge/DAX-Formulas-orange)

## Connect
[LinkedIn](https://linkedin.com/in/uyimeabasi-edem) • edempeter9@gmail.com
