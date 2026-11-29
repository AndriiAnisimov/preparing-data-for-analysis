# Preparing Data for Analysis (Power BI & Power Query)

## Overview
This repository contains data preparation workflows, source datasets, visual evidence, and analytical reports created in **Power BI Desktop** using **Power Query (M)**. The project focuses on importing data from multiple heterogeneous sources (flat text files, cloud SQL databases, and web-hosted CSVs), performing data cleaning and transformation, and profiling data distributions to ensure high data quality for downstream business intelligence reporting.

## Repository Structure

```text
preparing-data-for-analysis/
├── data/               # Source flat files (Population.txt, Population_Growth.txt)
├── images/             # Screenshots of Power Query transformations, data profiling, and outputs
├── reports/            # Power BI Desktop reports (.pbix) and analytical summaries
├── .gitignore          # Git ignore rules
└── README.md           # Project documentation
```

## Project Tasks & ETL Workflows

### Part 1: Demographic Flat-File Processing
1. **Population Data (`Population.txt`)**
   - **Ingestion & Cleaning:** Imported raw demographic text data into Power BI Desktop, resolved delimiter issues, promoted headers, and enforced appropriate numeric and text data types.
   - **Query Persistence:** Saved the transformation steps as a reusable Power Query script.
2. **Population Growth Data (`Population_Growth.txt`)**
   - **Ingestion & Transformation:** Imported population growth records, filtered out header/footer noise and null rows, unpivoted/reshaped columns where required, and formatted percentage/numeric values.
   - **Pipeline Documentation:** Saved the transformation query and documented the sequential Power Query M steps.

### Part 2: E-Commerce Database & Web Source Integration
1. **OnlineShop Azure SQL Database**
   - **Data Ingestion:** Connected to the `OnlineShop` cloud database (`softserve-academy.database.windows.net`) and imported five core relational tables: `Employees`, `Orders`, `OrderDetails`, `Products`, and `Customers`.
   - **Cleaning & Profiling:** Standardized data types, trimmed text fields, verified primary/foreign key integrity, and saved all transformation queries.
2. **Product Images Web Source (`ProductImages.csv`)**
   - **Data Ingestion:** Imported external product image metadata (`ProductID`, `ProductName`, `ImgPath`) directly via the Web connector from GitHub raw CSV.
   - **Transformation & Integration:** Promoted headers, validated `ProductID` key alignment with the `Products` table, and saved the query.

---

## Key Data Profiling Conclusions & Insights

### 1. Demographic Datasets (`Population` & `Population_Growth`)
- **Data Completeness:** Initial raw files contained metadata headers, empty rows, or missing values (`null`) for certain regions/years that required filtering before aggregation.
- **Skewed Distribution:** Population values exhibit strong right-skewness due to a small number of highly populous countries/regions compared to the global median.
- **Formatting Standardization:** Numeric metrics required explicit locale/type conversion to prevent text-parsing errors during mathematical operations.

### 2. `OnlineShop` Relational Tables
- **Referential Integrity:** Primary keys (`CustomerID`, `EmployeeID`, `OrderID`, `ProductID`) across fact (`Orders`, `OrderDetails`) and dimension (`Customers`, `Employees`, `Products`) tables are 100% unique and valid (`0% errors`), ensuring clean star-schema relationships.
- **Missing Values (`Nulls`):** Optional descriptive fields (such as `Region`, `Fax`, or `ShippedDate` for pending orders in `Customers` and `Orders`) contain expected `null` values, whereas core transactional fields (`UnitPrice`, `Quantity`) are 100% populated.
- **Distribution Patterns:** `OrderDetails` shows a high volume of repeat `ProductID` and `OrderID` entries (many-to-one relationship), with order quantities concentrated in small-to-medium batch sizes and occasional bulk outliers.

### 3. Product Images (`ProductImages.csv`)
- **Completeness & Uniqueness:** Contains **77 records** (`ProductID` 1 to 77) with **100% valid, non-null values** across all three columns (`ProductID`, `ProductName`, `ImgPath`).
- **1-to-1 Key Alignment:** `ProductID` has 77 distinct and unique values, matching the 77 catalog items in the `OnlineShop` `Products` table for seamless enrichment.
- **URL Structure & Formats:** All `ImgPath` links point to valid HTTPS raw GitHub image assets in mixed web formats (`.jpg`, `.webp`, `.png`, `.jpeg`), with URL-encoded characters properly preserved for international product names.

---

## Tools & Technologies
- **Power BI Desktop** – Data modeling, column profiling, and report authoring
- **Power Query (M)** – ETL pipelines, data cleansing, and schema transformations
- **Azure SQL Database** – Relational e-commerce data source
- **CSV / TXT Flat Files** – Demographic and web-hosted product image datasets

## How to Use
1. Clone the repository:
   ```bash
   git clone https://github.com
   ```
2. Open the `.pbix` report files located in the `reports/` folder using **Power BI Desktop**.
3. Open **Transform Data (Power Query Editor)** and enable **Column quality**, **Column distribution**, and **Column profile** under the *View* tab to inspect the saved queries and profiling metrics.
4. *(Optional)* If refreshing the Azure SQL connection, provide valid read-only database credentials when prompted.

## Author
- **Andrii Anisimov** – [GitHub Profile](https://github.com)
