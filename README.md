# Sales Intelligence: Customer Purchasing & Behavior Dashboard

## 1. Project Title / Headline
**Sales Intelligence: Customer Purchasing & Behavior Dashboard**
A dynamic, interactive Power BI report designed to analyze retail sales performance, payment preferences, seasonal trends, and customer demographics—backed by a Python and SQL data-preparation pipeline to help teams understand purchasing behavior across age groups and product categories.

---

## 2. Short Description / Purpose
This two-page analytical Power BI dashboard tracks ₹233K in total sales across 4K customers, highlighting key metrics such as an average purchase amount of ₹60, an average review rating of 3.75, and an average customer age of 44. After cleaning and preprocessing raw retail records with Python (`pandas`, `NumPy`) and querying structured aggregations in SQL, the report pairs an executive overview with granular demographic and category breakdowns to uncover who buys what, how often, and through which payment methods.

---

## 3. Tech Stack
The dashboard and its underlying data pipeline were built using the following tools and technologies:
* **Python (`pandas`, `NumPy`)** – Data cleaning, missing-value handling, type casting, and demographic/feature grouping (`age_group`, purchase frequency tiers).
* **SQL** – Querying, filtering, and aggregating transactional sales and customer behavior metrics prior to BI ingestion.
* **Power BI Desktop** – Main data visualization platform used for designing the two-page interactive report (`Overview` and `Gender and Category`) with a persistent left navigation sidebar.
* **Power Query** – Secondary data transformation and schema-shaping layer for final report loading.
* **DAX (Data Analysis Expressions)** – Used for calculated KPIs (Total Sales, Avg Purchase Amount, Avg Review Rating, Average Age, Total Customers) and dynamic cross-filtering.
* **Data Modeling** – Structured schema enabling seamless slicing across `Gender`, `Category`, `Season`, and `Age Group`.
* **File Format** – `.pbix` for interactive development, `.png` for dashboard previews, and supporting Python/SQL scripts for reproducibility.

---

## 4. Data Source
**Source:** Anonymized Retail Customer Shopping & Behavior Dataset.

The raw dataset was cleaned in Python (`pandas`, `NumPy`) and queried in SQL to produce customer-level purchase records covering product categories (`Clothing`, `Accessories`, `Footwear`, `Outerwear`), seasonal sales (`Fall`, `Spring`, `Winter`, `Summer`), payment methods (`PayPal`, `Credit Card`, `Cash`, `Debit Card`, `Venmo`, `Bank Transfer`), review ratings, purchase frequencies, and demographic segments (`Young_Adult`, `Middle_Aged`, `Adult`, `Senior`).

---

## 5. Features / Highlights

### Business Problem
Retail teams collect rich transactional and demographic data, yet often struggle to connect customer profiles directly to revenue, satisfaction, and buying frequency. Key questions include:
* Which payment methods and seasons drive the highest transaction volume and sales?
* How do sales, average purchase amounts, and customer counts vary across age groups (`Young_Adult`, `Middle_Aged`, `Adult`, `Senior`)?
* Which product categories generate the bulk of revenue, and which purchase frequencies contribute most to total sales?

### Goal of the Dashboard
To turn cleaned, SQL-verified retail transaction data into a sleek, two-page decision-support tool featuring intuitive sidebar navigation (`Overview` / `Gender and Category`) and dynamic slicers (`Gender`, `Category`, `Season`, `Age Group`) so stakeholders can shift quickly from top-level sales KPIs to demographic and category-level insights.

### Walkthrough of Key Visuals
* **Page 1 — Executive Sales Overview:**
  * **Executive KPI Cards:** High-level summary tracking Total Sales (`₹233K`), Avg Purchase Amount (`₹60`), Avg Review Rating (`3.75`), Average Age (`44`), and Total Customers (`4K`).
  * **Payment Method Share (Donut Chart):** Displays a balanced payment distribution across `PayPal` (17.36%), `Credit Card` (17%), `Cash` (17.18%), `Debit Card` (16.31%), `Venmo` (16%), and `Bank Transfer` (15.69%).
  * **Total Sales by Season (Column Chart):** Compares seasonal revenue performance, showing steady demand across `Fall`, `Spring`, `Winter`, and `Summer` (around ₹56K–₹60K per season).
  * **Avg Review Rating by Age Group (Area/Line Chart):** Compares review rating volume across customer age segments from `Young_Adult` through `Middle_Aged`, `Senior`, and `Adult`.

* **Page 2 — Gender & Category Breakdown:**
  * **Purchase Amount Distribution by Age Group (Bar Chart):** Highlights highly consistent average ticket sizes across cohorts (`Young_Adult` and `Middle_Aged` at `60`, `Adult` and `Senior` at `59`).
  * **Sales by Category (Column Chart):** Ranks revenue by product line—led by `Clothing` (`₹0.10M`), followed by `Accessories` (`₹0.07M`), `Footwear` (`₹0.04M`), and `Outerwear` (`₹0.02M`).
  * **Sales by Frequency of Purchases (Line Chart):** Tracks revenue contribution by buying cadence, peaking at `Every 3 Months` (`23.5K`), `Quarterly` (`23.3K`), and `Annually` (`23.3K`), ahead of `Weekly` (`21.8K`) and `Monthly` (`21.7K`).
  * **Sales by Age Group (Pie Chart) & Total Customer by Age Group (Donut Chart):** Illustrates revenue and customer distribution across demographics—led closely by `Young_Adult` (`42K` / `26.6%` of sales and `26.36%` of customers), `Middle_Aged` (`39K` / `24.95%`), `Senior` (`38K` / `24.24%`), and `Adult` (`38K` / `24.21%`).

### Business Impact & Insights
* **Category Inventory Focus:** `Clothing` (`₹0.10M`) and `Accessories` (`₹0.07M`) account for the vast majority of sales, supporting prioritized merchandising, bundling, and stock allocation over `Outerwear` (`₹0.02M`).
* **Demographic Parity & Targeting:** Customer counts and average spend (`₹59–₹60`) are evenly distributed across all four age cohorts, with `Young_Adult` slightly leading in total revenue (`26.6%`)—allowing balanced, multi-generational marketing campaigns.
* **Payment Friction Removal:** With all six payment methods holding nearly equal shares (`15.69%–17.36%`), maintaining seamless support across both digital wallets (`PayPal`, `Venmo`) and traditional methods (`Credit/Debit Card`, `Cash`, `Bank Transfer`) prevents checkout drop-off.
* **Retention Cadence Optimization:** Higher sales from `Every 3 Months` and `Quarterly` shoppers (`23.3K–23.5K`) suggest well-timed seasonal promotions can effectively re-engage repeat buyers.

---

## 6. Screenshots / Demos
*(Attach your two Power BI dashboard screenshots here)*
* **Page 1: Executive Sales Overview** : https://github.com/piyushgoyal20067-svg/Retail-Sales-Customer-Behavior-Dashboard/blob/main/Screenshot%20of%20Dashboard%20page%201.png
* **Page 2: Gender & Category Breakdown** 
```[cite: 8, 9]

One small polish tip before you post the Page 1 screenshot to GitHub: on the **Avg Review Rating by Age Group** chart, the y-axis currently displays **`Sum of review_rating`** (`3,600–4,000`) instead of **`Average`**—switching that aggregation to **Average** will make the chart match its title accurately[cite: 8].
