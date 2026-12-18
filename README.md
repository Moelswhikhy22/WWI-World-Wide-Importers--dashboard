# Wide World Importers — Sales Dashboard

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-555555)
![Power Query](https://img.shields.io/badge/Power%20Query-217346)

A full analysis of the **Wide World Importers** data warehouse sample: cleaning and modelling the data, then building an interactive Power BI report of the main sales KPIs, trends and insights.

## Data model

A star schema with one fact table and five dimensions:

```text
              DimDate
                 │
 DimCity ── FactSale ── DimCustomer
               │   │
     DimEmployee   DimStockItem
```

| Table | Rows | Content |
|---|---|---|
| `FactSale` | 26,000+ | Quantity, unit price, tax, profit, totals |
| `DimCustomer` | 403 | Customers and buying groups |
| `DimStockItem` | 673 | Products, brands, sizes, colours |
| `DimCity` | 13,028 | City, state, country, sales territory |
| `DimEmployee` | 212 | Employees and salespeople |
| `DimDate` | 1,460 | Calendar and fiscal dates |

## Process

1. **Cleaning and transformation** in Power Query: types, keys, blanks
2. **Data modelling**: relationships between the fact and dimension tables
3. **DAX measures**: total sales, total cost, total profit, sales performance and profitability
4. **Report pages**:
   - **Sales**: sales, quantity and dry vs chiller items by territory, state, buying group, customer, salesperson and product
   - **Profit**: profit, cost and profitability across the same dimensions
   - **Details**: drill-through by state and city

All pages share slicers for date (year → quarter → month → day), sales territory, buying group and employee.

## Files

| File | Description |
|---|---|
| `WWI  Report.pbix` | Power BI report |
| `FactSale.csv`, `Dim*.csv`, `DimEmployee.xlsx` | Source tables |

## How to open

Open `WWI  Report.pbix` in [Power BI Desktop](https://powerbi.microsoft.com/desktop/).

---

**Author:** [Mostafa Mohamed](https://www.linkedin.com/in/mostafa-mohamed-561633276)
