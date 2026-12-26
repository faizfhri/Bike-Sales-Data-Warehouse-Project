# Bike Sales Data Warehouse

A class project that turns raw bike sales data into a data warehouse and a Power BI dashboard. The data is Adventure Works, Microsoft's sample data for a made-up bike company.

![Sales dashboard with charts by product, year and territory](dashboard.png)

*Redrawn from the original Power BI file. The dashboard's text is in Indonesian.*

## How it works

```
Excel (80,000 rows)  →  SSIS  →  SQL Server  →  Power BI
```

1. **Excel.** The sales, product, salesperson, territory and shipping data are merged into one file.
2. **SSIS.** The package splits that file, removes duplicates and loads each part into its own table. It also builds the time table from the order dates.
3. **SQL Server.** The data sits in one sales table with five tables around it (a star schema).
4. **Power BI.** The dashboard reads those tables.

## The tables

| Table | What's inside |
|---|---|
| `FactSales` | 80,000 rows: quantity, price, tax, shipping cost, and whether the order was online |
| `DimProduct` | Product, subcategory, category and color |
| `DimTime` | Day, month, quarter, year, and whether it's a weekend |
| `DimTerritory` | Territory, country and region |
| `DimSalesperson` | Name, job title and location |
| `DimShipMethod` | Shipping method |

## What the dashboard shows

- Sales by category and year
- Best-selling bikes in 2012, and best-selling products in Europe
- Online sales compared with offline sales
- Sales for every product in every year
- Filters for salesperson and territory

One thing it shows: bikes bring in most of the money, and about 70% of bike sales are offline.

## Files

| File | What it is |
|---|---|
| `Adventure Works 2022 Dataset.zip` | The original Excel files |
| `Merged_Dataset.xlsx` | The merged data that goes into the warehouse |
| `ETL Process using SSDT.dtsx` | The SSIS package |
| `Dashboard OLAP.pbix` | The Power BI dashboard |

## Open it yourself

**Just the dashboard:** open `Dashboard OLAP.pbix` in Power BI Desktop. The data is already inside, so you don't need SQL Server.

**The whole process:** you need SQL Server and Visual Studio with the SSIS extension.

1. Create a database called `dbtokosepeda` with the six tables above. There's no script for this in the repo.
2. Open the `.dtsx` file and point its Excel connection to `Merged_Dataset.xlsx`.
3. Point its database connection to your SQL Server, then run the package.

## Contact

Muhammad Faiz Fahri: [faizfahri.dev](https://faizfahri.dev)
