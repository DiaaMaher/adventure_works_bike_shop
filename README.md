# :bar_chart: AdventureWorks Bike Shop — End-to-End Power BI Business Intelligence Dashboard

## :bulb: Project Overview
This repository contains an end-to-end Business Intelligence and Data Analytics solution built in **Microsoft Power BI Desktop** for **AdventureWorks Bike Shop**, a global manufacturer and retailer of cycling equipment, accessories, and apparel[cite: 1, 13]. 

The objective of this project is to transform raw CSV transactional and lookup datasets into an automated, interactive reporting suite that enables leadership to track core KPIs (revenue, profit, order volume, and return rates), evaluate regional performance, simulate pricing scenarios, and identify high-value customer segments[cite: 13, 195].

---

## :white_check_mark: Project Workflow & Visual Walkthrough

### Step 1: Data Ingestion & Exploration (Data View)
Raw data was imported from multiple CSV sources into Power Query, cleaned, standardized (locale formatting, text extraction, conditional columns), and loaded into the Power BI data model[cite: 13, 31, 32].

* **Customer Lookup (`18,148 rows`)** — Contains cleaned customer demographic attributes including `CustomerKey`, full name, `BirthDate`, `MaritalStatus`, `Gender`, `AnnualIncome`, `EducationLevel`, `Occupation`, `HomeOwner`, and calculated segmentation fields such as `Customer Priority`[cite: 8].
  ![Customer Lookup Table](photos/lookup.png)

* **Sales Data (`56,046 rows`)** — The primary transactional fact table capturing `OrderDate`, `StockDate`, `OrderNumber`, `ProductKey`, `CustomerKey`, `TerritoryKey`, `OrderLineItem`, `OrderQuantity`, and a Power Query conditional column (`Quantity Type`) classifying orders as *Single Item* vs. *Multiple Items*[cite: 9, 59, 77].
  ![Sales Data Table](photos/sales.png)

---

### Step 2: Relational Data Modeling (Model View)
To ensure fast query performance and accurate filter propagation without data redundancy, a normalized **Star & Snowflake Schema** was constructed[cite: 76, 83, 84]:
* **Fact Tables:** `Sales Data` and `Returns Data` are kept separate and connected exclusively through shared dimension tables rather than directly to each other[cite: 7, 91].
* **Dimension (Lookup) Tables:** `Territory Lookup`, `Customer Lookup`, `Calendar Lookup`, and a 3-tier product snowflake (`Product Lookup` $\rightarrow$ `Product Subcategories` $\rightarrow$ `Product Categories Lookup`) sit above the fact tables with **one-to-many (`1:*`)** relationships and single-direction downstream filter flow[cite: 7, 83, 92].
* **Date Handling:** `Calendar Lookup[Date]` maintains an active relationship with `Sales Data[OrderDate]` and an inactive relationship with `Sales Data[StockDate]`[cite: 7, 86, 87]. Foreign keys in fact tables are hidden from Report View to enforce proper filtering through dimension primary keys[cite: 7, 98].
  ![Data Model Schema](photos/data_model.png)

---

### Step 3: Exploratory Data Analysis & DAX Measure Validation
Before designing executive visuals, custom **DAX measures** (using `SUMX`, `CALCULATE`, `DIVIDE`, `ALL`, and Time Intelligence functions like `DATEADD`, `DATESYTD`, and `DATESINPERIOD`) were built and validated using exploratory matrix tables[cite: 5, 6, 123, 154]:

* **Category & Return Rate Validation (`General Analysis_1`)** — Validated order volume, return quantities, and return rates across product categories[cite: 5]. While **Accessories** accounts for the highest share of order volume (`68.68%` of units sold; `16,983` orders) and total returns (`61.64%` of all returns), **Bikes** has the highest category return rate at **`3.08%`** (`427` returns out of `13,929` bike sales), whereas overall company return rate sits at **`2.17%`**[cite: 5].
  ![General Analysis 1](photos/general_analysis_1.png)

* **Financials & Time Intelligence Validation (`G-Analysis_2`)** — Verified annual revenue, cost, and profit growth alongside rolling and month-over-month targets[cite: 6]:
  * **Bikes** generate **`$23.64M`** of the company's **`$24.91M`** total revenue (`$2,688.79` average revenue per customer), compared to `$906.7K` from Accessories and `$365.4K` from Clothing[cite: 6].
  * Annual profit grew from **`$2.60M`** in 2020 to **`$3.97M`** in 2021 and **`$3.89M`** in 2022 (`$10.46M` cumulative profit across `$14.46M` total cost)[cite: 6].
  ![General Analysis 2](photos/general_analysis_2.png)

---

### Step 4: Interactive Dashboard & Key Findings

#### 1. Executive Dashboard (`Exec Dashboard`)
Designed for leadership to monitor topline business health at a glance[cite: 1, 163]:
* **Headline KPIs:** **`$24.9M`** Total Revenue, **`$10.5M`** Total Profit (`~42%` profit margin), **`25.2K`** Total Orders, and **`2.2%`** Return Rate[cite: 1].
* **Revenue & Monthly Momentum:** Monthly revenue shows a strong upward trajectory from 2020 through 2022, reaching **`$1.83M`** in the latest month (`+3.31%` vs. prior month's `$1.77M`), even as monthly orders dipped slightly (`2,146` orders, `-0.88%`) and returns ticked up to `166` (`+1.78%`)[cite: 1].
* **Product & Category Insights:** **Tires and Tubes** is the most ordered product type (`Water Bottle - 30 oz.` leads individual items with `3,983` orders), while **Shorts** is the most returned product type[cite: 1]. Among the top 10 ordered items, **Sport-100 Helmets** generate high revenue (`$73.4K` Red, `$67.1K` Blue, `$65.3K` Black) but exhibit elevated return rates (`3.33%`, `3.31%`, and `2.68%`)[cite: 1].
  ![Executive Dashboard](photos/exec_dashboard.png)

#### 2. Regional Performance Map (`Map`)
An interactive geospatial report utilizing custom button slicers (**Select All**, **Europe**, **North America**, **Pacific**) to filter global sales distribution across key markets: **United States**, **Canada**, **United Kingdom**, **France**, **Germany**, and **Australia**[cite: 2].
  ![Regional Sales Map](photos/map_view.png)

#### 3. Product Drillthrough & Pricing Simulator (`Product Detail`)
A dedicated drillthrough page allowing stakeholders to inspect individual product performance (e.g., *AWC Logo Cap*) and run what-if pricing scenarios[cite: 3, 188, 195]:
* **Target Gauges:** Tracks Monthly Orders (`232` vs. `221` target), Monthly Revenue (`$4,037` vs. `$3,765` target), and Monthly Profit (`$1,373` vs. `$1,280` target)—all outperforming monthly benchmarks[cite: 3].
* **What-If Price Adjustment Parameter:** Includes an interactive **Price Adjustment (%)** slider (set to `+20%` / `0.20` in the preview) that dynamically models `Adjusted Profit` against baseline `Total Profit` over time, paired with a dynamic field parameter toggle (`Orders`, `Revenue`, `Profit`, `Returns`, `Return %`)[cite: 3, 196, 197].
  ![Product Detail View](photos/product_detail.png)

#### 4. Customer Demographics & Top Performers (`Customer Detail`)
Provides deep visibility into the **`17.4K` unique customers** and **`$1.4K` average revenue per customer**[cite: 4]:
* **Demographic Breakdown:** Customer orders are heavily driven by **Low (`11.1K`)** and **Average (`10.8K`)** income brackets, and by **Professionals (`7.9K`)** and **Skilled Manual (`6.0K`)** workers[cite: 4].
* **High-Value Customer Identification:** Ranks the **Top 100 Customers** by order volume with conditional data bars and revenue heatmaps, and spotlights the #1 overall revenue driver (**Mr. Maurice Shan**, `$12,408` across `6` orders)[cite: 4].
* **Storytelling Bookmarks:** Features a pre-configured **Customer Insight** bookmark and reset action highlighting that *among customers in Skilled Manual roles in 2022, Ruben Suarez drove the most revenue at `$4,683`*[cite: 4, 193, 194].
  ![Customer Detail View](photos/customer_detail.png)

---

## :hammer_and_wrench: Key Technical Skills & Features Demonstrated
* **ETL & Data Shaping (Power Query / M):** Locale-aware type conversion, text delimiter extraction, conditional columns, and query profiling[cite: 31, 34, 45, 53, 59].
* **Data Modeling:** Star & Snowflake schema architecture, active/inactive date relationships, single-directional filter propagation, and report-view field hygiene[cite: 83, 86, 92, 98].
* **DAX Analytics:** Iterator functions (`SUMX`), context modification (`CALCULATE`, `ALL`), safe division (`DIVIDE`), and Time Intelligence (`DATEADD`, `DATESYTD`, rolling periods)[cite: 123, 154].
* **Interactive UX & Storytelling:** Drillthrough pages, custom report tooltips, What-If numeric parameters, Field parameters, KPI target gauges, conditional formatting, and state bookmarks[cite: 1, 3, 4, 188, 195].

---

## :warning: How to Use This Repository
1. Clone the repository and open `general_project_1.pbix` in **Microsoft Power BI Desktop** (Windows)[cite: 1, 14].
2. Navigate between report tabs using the bottom page bar or the custom left-hand navigation icon rail[cite: 1].
3. Right-click any product in the **Exec Dashboard** table and select **Drill through $\rightarrow$ Product Detail** to inspect product-specific targets and test the **Price Adjustment (%)** simulator[cite: 1, 3, 188].
