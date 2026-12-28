# Retail Sales & Customer Behavior Dashboard

## 1. Project Title / Headline
**Retail Sales & Customer Behavior Dashboard**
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
  * **Payment Method Share (
