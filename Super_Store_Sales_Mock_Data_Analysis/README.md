# 🏆 Superstore Sales Analysis: Discount Strategy Recommendation

This project demonstrates a complete **data pipeline workflow**—from raw data ingestion and cleaning to advanced analysis and interactive dashboarding—using a **mock Superstore Sales dataset** sourced from [Kaggle](https://www.kaggle.com/datasets/vivek468/superstore-dataset-final).

---

### 🎯 Project Goal & Key Insights

The primary objective was to analyze sales, profit, and customer data to uncover key business trends, performance indicators, and strategic recommendations for the Superstore.

#### 💡 Dashboard Highlights

| Insight | Description | Strategic Implication |
| :--- | :--- | :--- |
| **📈 Rising Sales, 📉 Declining Margins** | Sales are generally rising, but the **Profit Margin % is declining** (especially noticeable in **2017**). | ⚠️ **Signals Need for Discount Strategy Review**. Urgent review of pricing and cost management is required to sustain profitability. |
| **📊 Discounts & Negative Margins** | Analysis shows a strong link between **Discounts Above 20%** and **Negative Margins**. | **Rethink Pricing Strategy.** Implement clearer guidelines for discount application to protect profitability. |
| **👥 High Customer Loyalty** | A staggering **93.99% of customers are repeat customers**, indicating high loyalty across all segments. | Focus on leveraging this loyalty through upselling, cross-selling, and targeted retention campaigns. |

---

### 🚀 Actionable Business Recommendations

Based on the analysis of declining profit margins and the link between high discounts and negative profit, the following strategic actions are recommended:

1.  **Rework the Discount Strategy (Focus on Profitability)**
    * **Implement a Max Discount Cap:** Establish a strict policy to prevent discounts from exceeding **15–20%** across most product categories, especially for items with low inherent margins.
    * **Targeted Discounting:** Shift from blanket discounts to targeted offers based on **Customer Lifetime Value (CLV)**. Offer higher discounts only to valuable, high-spending repeat customers or for liquidating excess inventory.

2.  **Leverage Customer Loyalty (Maximize CLV)**
    * **Upselling Strategy:** Since **93.99% of customers are repeat buyers**, focus sales efforts on upselling higher-value, high-margin items (like Copiers/Machines) rather than aggressively chasing new customer acquisition.
    * **Segmented Campaigns:** Use the 'isRepeatCustomer' flag to run exclusive promotions or early access sales to reward loyalty.

3.  **Review Top 10 Product Profitability**
    * **Identify Negative Margin Products:** Cross-reference the sales of the **"Top 10 Products"** with their respective profit margins. If high-selling products are generating thin profit, negotiate better supplier pricing or adjust list prices.

---

### 🛠️ Technical Stack & Features Applied

The entire analysis and dashboard were built using Microsoft Excel, showcasing proficiency in the following features:

## 🔧 Excel Features Applied
This project demonstrates proficiency across the following advanced Excel tools and features:

* **Data Cleaning & Formulas:** `IF`, `SUMIFS`, `VLOOKUP`, `TEXTSPLIT`, `DATE`, `YEAR`, `MONTH`.
* **Data Aggregation:** **Pivot Tables** and **Pivot Charts**.
* **Visualization:** KPI Cards with **Conditional Formatting**, Scatter Plots (Discount vs. Profit), Time Series Trendlines, and various charts (Bar, Line).
* **Interactivity:** **Slicers** for dynamic filtering by Year, Quarter, Region, and Segment.

---

## 📁 Navigate the Project
Use the tabs below to explore the project workflow from raw data to final analysis:

| Tab Name | Description | Key Action |
| :--- | :--- | :--- |
| **📦 Raw Data** | Original sales dataset (read-only). | Source of Truth |
| **📊 Cleaned Data** | Dataset after cleaning and feature engineering (helper columns). | Primary Data Source |
| **✅ Quarter Mapping** | Reference/Master dataset for quarter and month mapping. | Lookup Table |
| **🧪 Pivot Tables** | Supporting pivot tables created during the initial exploration phase. | Data Exploration |
| **🛠️ Dashboard Backend** | Supporting formulas, logic, and final pivot tables that drive the dashboard. | Dashboard Calculations |
| **🎯 Dashboard** | **Final Interactive Analysis and Key KPIs.** | Final Output |
| **📓 Project Summary** | Summary of insights, methodology, formulas, and recommendations. | Project Documentation |

---

### ⚙️ Data Cleaning and Feature Engineering

#### Data Cleaning Applied
* **Date Format Standardization:** Applied custom logic to address mixed formats (`mm/dd/yyyy` and `yyyy-mm-dd`) in **'Order Date'** and **'Ship Date'**, standardizing both to the `"yyyy-mm-dd"` format.

#### Feature Engineering
The following calculated columns were added to the dataset to enable deeper analysis:

* `Order Month`, `Order Month Name`, `Order Year`, `Quarter`
* `Profit Margin %`: Calculated as **`=Profit/Sales`**.
* `Quarter and Region Flag`: Categorization into **'core'** (for West region) and **'other'** (for the rest).
* `Customer Lifetime Value`: **Total sales per customer**.
* `isRepeatCustomer flag`: Binary flag used to calculate the **93.99% customer return rate**.

---

### 📊 Dashboard Metrics & Visuals

#### Key Performance Indicators (KPIs)

* **Total Sales** ($\$2,300K$) and **Total Profit** ($\$286K$)
* **Profit Margin %** ($12.03\%$)
* **Top Region by Sales**
* **Sales YoY Growth %**
* **Total Orders** ($\approx 10K$)
* **Avg. Order Value** ($\$229.86$)

#### Charts Included

* Year-on-Year (YoY) Growth (for Sales and Profit Margin %)
* Monthly Sales Trend (Time Series)
* Discount vs. Profit (Scatter Plot)
* Quarter-wise Profit
* Top 4 Customers (most frequent)
* Top 10 Products (based on Sales)
* Sales by Category

---

### 👤 Created By:

* **Author:** Animesh Maity
* **GitHub:** [https://animesh258.github.io/](https://animesh258.github.io/)
* **LinkedIn:** [linkedin.com/in/animesh-maity-5ab563376](https://www.linkedin.com/in/animesh-maity-5ab563376)
* **Email:** [maity.animesh157@gmail.com](mailto:maity.animesh157@gmail.com)

---