# 🛍️ ShopSense: End-to-End Customer Shopping Behavior Analytics

> **A full-stack data analytics project** that turns raw retail customer data into actionable business insights using **Python, SQL and Power BI**.

![Python](https://img.shields.io/badge/Python-pandas%20%7C%20SQLAlchemy-3776AB?logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-PostgreSQL%20%7C%20MySQL%20%7C%20SQL%20Server-336791)
![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-F2C811?logo=powerbi&logoColor=black)
![License](https://img.shields.io/badge/License-MIT-green)

---

## 📌 Project Overview

**ShopSense** simulates the real workflow of a data analyst. Starting from raw customer transaction data, it covers every stage of the analytics pipeline: data cleaning, feature engineering, SQL-based business querying, interactive dashboarding and stakeholder reporting.

- **Dataset:** 3,900 customer records, 18 raw features (20 columns after feature engineering), retail domain
- **Total revenue analysed:** $233,081 | **Average order value:** $59.76

### 🎯 Business Objective

> Understand *who* the customers are, *what* they buy, *when* they buy, and *what drives* their purchasing decisions, then turn the findings into data-driven recommendations.

---

## 📈 Key Findings

All figures below come from the 3,900-record dataset and the 10 SQL queries in this repo (after cleaning).

| # | Question | Finding |
|---|----------|---------|
| 1 | Revenue by gender | Male customers generate **$157,890 (67.7%)** vs female **$75,191 (32.3%)**. Average spend is nearly the same (about $59.5 vs $60.2), so the gap comes from **customer count** (2,652 vs 1,248), not spend per order. |
| 2 | Discount users who still spend above average | **839 of 1,677** discount-using customers (**50%**) still spent at or above the $59.76 average, so discounts do not automatically mean low-value orders. |
| 3 | Top-rated products | Gloves (3.86), Sandals (3.84), Boots (3.82), Hat (3.80) and Handbag (3.78). |
| 4 | Shipping vs spend | Express shipping customers spend slightly more: **$60.48 vs $58.46** for Standard (about 3.5% higher). |
| 5 | Do subscribers spend more? | **No meaningful uplift.** Subscribers average $59.49 vs $59.87 for non-subscribers. They are 27% of customers and 26.9% of revenue ($62,645). |
| 6 | Most discounted products | Hat (50.0%), Sneakers (49.7%), Coat (49.1%), Sweater (48.2%) and Pants (47.4%) of purchases carry a discount. |
| 7 | Customer segments | **Loyal 3,116 (79.9%)**, Returning 701 (18.0%), New 83 (2.1%) based on previous purchase counts. |
| 8 | Top products per category | Accessories: Jewelry, Belt, Sunglasses. Clothing: Blouse, Pants, Shirt. Footwear: Sandals, Shoes, Sneakers. Outerwear: Jacket, Coat. |
| 9 | Repeat buyers (more than 5 prior purchases) | **958 subscribers vs 2,518 non-subscribers**, so only about 27.6% of repeat buyers subscribe. |
| 10 | Revenue by age group | Young Adult (18-31) **$62,143**, Middle-aged (45-57) $59,197, Adult (32-44) $55,978, Senior (58-70) $55,763. Revenue is fairly evenly spread. |

**Revenue by category:** Clothing $104,264 (44.7%), Accessories $74,200 (31.8%), Footwear $36,093 (15.5%), Outerwear $18,524 (7.9%).

### 💡 Business Recommendations

1. **Rethink the subscription programme.** Subscribers do not spend more per order and only about a quarter of repeat buyers subscribe, so add real benefits (early access, free shipping thresholds) to improve conversion.
2. **Target female customers.** They are only 32% of the base but spend as much per order as male customers, so acquisition here has a high upside.
3. **Use discounts selectively.** Half of discounted purchases still exceed the average order value, but items like Hats and Sneakers are discounted about half the time, which risks margin. Test lower discount depth on these.
4. **Promote Express shipping.** It carries a small spend premium.
5. **Grow the New segment.** Only 2.1% of customers are New, so check whether acquisition is slowing or whether the segment thresholds need review.
6. **Lean into Clothing and Accessories**, which together drive about 76% of revenue.

> ℹ️ Figures were reproduced in pandas with the same logic as the SQL file. Re-run the queries on your own database to confirm exact values (age-group boundaries depend on quartile cut points).

---

## 🗂️ Project Structure

```
ShopSense/
│
├── Customer_Shopping_Behavior_Analysis.ipynb   # Python: EDA, cleaning & DB load
├── customer_behavior_sql_queries.sql           # SQL: 10 business queries
├── customer_behavior_dashboard.pbix            # Power BI: interactive dashboard
├── customer_shopping_behavior.csv              # Raw dataset (3,900 rows x 18 cols)
│
├── Business Problem  Document.pdf              # Business context & problem statement
├── Customer Shopping Behavior Analysis.pdf     # Final project report
└── Customer-Shopping-Behavior-Analysis.pptx    # Stakeholder presentation deck
```

## 🔄 Project Pipeline

```mermaid
flowchart TD
    A["Raw Dataset: 3,900 rows x 18 columns"]

    subgraph PY["Stage 1 - Python (Jupyter Notebook)"]
        B["Data Import: pd.read_csv()"]
        C["EDA: info, describe, null checks"]
        D["Cleaning: impute missing Review Ratings with category-wise median"]
        E["Feature Engineering: age_group, purchase_frequency_days, drop promo_code_used"]
        F["Standardise column names to snake_case"]
        B --> C --> D --> E --> F
    end

    subgraph DB["Stage 2 - SQL Database"]
        G["Load via SQLAlchemy: PostgreSQL / MySQL / SQL Server"]
        H["10 Business Queries"]
        G --> H
    end

    subgraph PBI["Stage 3 - Power BI"]
        I["Connect to SQL database"]
        J["Interactive dashboard: KPIs, charts, slicers"]
        I --> J
    end

    subgraph RPT["Stage 4 - Report and Presentation"]
        K["PDF business report"]
        L["PPTX stakeholder deck"]
    end

    A --> B
    F --> G
    H --> I
    J --> K
    J --> L
```

### 🔀 Data Flow Detail

```mermaid
flowchart LR
    CSV["CSV File: 3,900 rows"] -->|"pandas read_csv"| DF["Clean DataFrame: 20 columns"]
    DF -->|"SQLAlchemy to_sql"| SQL[("SQL Database: table customer")]
    SQL -->|"Business Queries"| INS["10 Insights"]
    SQL -->|"Power BI Connector"| DASH["Interactive Dashboard"]
    INS --> RPT["PDF Report"]
    DASH --> PRES["PPTX Deck"]
```


## 🧱 Data Cleaning & Feature Engineering

| Step | Problem | Solution |
|------|---------|----------|
| Missing values | 37 missing `Review Rating` values | Filled with the **median rating of the same product category** (robust to outliers, respects category differences) |
| Column names | Mixed case with spaces | Converted to `snake_case` |
| Age | Continuous | `age_group` using quartiles (`pd.qcut`): Young Adult, Adult, Middle-aged, Senior |
| Purchase frequency | Text labels | `purchase_frequency_days` numeric mapping (7, 14, 30, 90, 365) |
| Redundant column | `promo_code_used` duplicated `discount_applied` | Dropped |

---

## 🗄️ Dataset Overview

| Feature | Description |
| ------- | ----------- |
| `Customer ID` | Unique identifier for each customer |
| `Age` | Customer's age |
| `Gender` | Male / Female |
| `Item Purchased` | Name of the product bought |
| `Category` | Clothing, Footwear, Accessories, Outerwear |
| `Purchase Amount (USD)` | Transaction value in USD |
| `Location` | US state of the customer |
| `Size`, `Color` | Product size and colour |
| `Season` | Season of purchase |
| `Review Rating` | Customer review score |
| `Subscription Status` | Whether the customer has a subscription |
| `Shipping Type` | Standard, Express, Free Shipping, etc. |
| `Discount Applied` | Whether a discount was used |
| `Promo Code Used` | Whether a promo code was used |
| `Previous Purchases` | Number of past purchases |
| `Payment Method` | Credit Card, PayPal, Cash, Venmo, etc. |
| `Frequency of Purchases` | Weekly, Fortnightly, Monthly, Quarterly, Annually, etc. |

---

## 🛠️ Tech Stack

| Tool | Purpose |
| ---- | ------- |
| 🐍 **Python** (pandas, SQLAlchemy) | Data cleaning, EDA, feature engineering, database load |
| 🗃️ **SQL** (PostgreSQL / MySQL / MS SQL Server) | Business querying and analysis |
| 📊 **Power BI** | Interactive dashboard and visualisation |
| 📓 **Jupyter Notebook** | Development environment |
| 📄 **PDF / PPTX** | Reporting and stakeholder presentation |

---

## 🔍 SQL Business Questions Answered

| # | Business Question | SQL Concepts |
| - | ----------------- | ------------ |
| Q1 | Total revenue by male vs. female customers | `GROUP BY`, `SUM` |
| Q2 | Discount users who still spent above average | Subquery, `WHERE` |
| Q3 | Top 5 products by average review rating | `AVG`, `ORDER BY`, `LIMIT` |
| Q4 | Standard vs Express shipping spend | `AVG`, `IN` |
| Q5 | Do subscribers spend more? | `COUNT`, `AVG`, `SUM` |
| Q6 | 5 products with the highest discount rate | Conditional aggregation (`CASE`) |
| Q7 | New / Returning / Loyal segmentation | CTE, `CASE` |
| Q8 | Top 3 products within each category | CTE, `ROW_NUMBER() OVER (PARTITION BY ...)` |
| Q9 | Are repeat buyers more likely to subscribe? | Filtering and grouping |
| Q10 | Revenue contribution by age group | `GROUP BY`, `ORDER BY` |

---

## 🚀 How to Run This Project

### Prerequisites
- Python 3.8+
- Jupyter Notebook or JupyterLab
- One of: PostgreSQL, MySQL or MS SQL Server
- Power BI Desktop (free)

### Step 1: Clone the repository
```bash
git clone https://github.com/Abhishekmnnit6022/ShopSense.git
cd ShopSense
```

### Step 2: Python (cleaning and feature engineering)
Install dependencies for your database:
```bash
# PostgreSQL
pip install pandas sqlalchemy psycopg2-binary
# MySQL
pip install pandas sqlalchemy pymysql
# MS SQL Server
pip install pandas sqlalchemy pyodbc
```
Open `Customer_Shopping_Behavior_Analysis.ipynb` and run all cells. It loads the CSV, runs EDA, cleans the data, engineers features and loads the clean table into your database.

### Step 3: SQL
Create the database (PostgreSQL example):
```sql
CREATE DATABASE customer_behavior;
```
Update the credentials in the notebook (username, password, host, port, database), run it to create the `customer` table, then run `customer_behavior_sql_queries.sql` in your SQL client.

### Step 4: Power BI
1. Open `customer_behavior_dashboard.pbix` in Power BI Desktop.
2. If prompted, go to **Home > Transform Data > Data Source Settings** and update the server and database details.
3. Click **Refresh** and explore the dashboard.

### Step 5: Reports
| Document | Description |
| -------- | ----------- |
| `Business Problem  Document.pdf` | Business context, stakeholder goals and key questions |
| `Customer Shopping Behavior Analysis.pdf` | Full project report with findings and recommendations |
| `Customer-Shopping-Behavior-Analysis.pptx` | Stakeholder presentation deck |

---

## 👤 Author

**Abhishek Rastogi**, B.Tech , MNNIT Allahabad
GitHub: [@Abhishekmnnit6022](https://github.com/Abhishekmnnit6022)

## 📜 License

MIT License
