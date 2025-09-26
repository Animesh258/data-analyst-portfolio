> 💡 Tip: You can expand/collapse each section using the ▶ arrow.

# 📂 Analytical Layer 🥇

- This layer is inspired by the **Medellin Architecture "Gold Layer"** principle, ensuring a trusted, consumption-ready dataset.
- In this layer, the curated datasets are integrated into a **star schema** data model.
- The **data model (fact and dimension tables)** serves as the backbone for all analytics in this project.
- On top of this model, **interactive dashboards** are built to present KPIs, charts, and visual storytelling for stakeholders.
- This layer therefore combines both::
  1. A **semantic model (star schema)** for efficient Analysis.
  2. **Presentation dashboards** (Excel-based) for business consumption.


---
## 📑 Quick Navigation  

<details open>  
  <summary>🧭 <i>Jump to Section</i></summary>  

- [📊 Workbook Pages & Structure](#-workbook-pages--structure)  
- [🛢️ Data Model (Star Schema)](#%EF%B8%8F-data-model-star-schema)  
- [🎛️ Interactivity & Features](#%EF%B8%8F-interactivity--features)  
- [🔗 Relationship with Other Layers](#-relationship-with-other-layers)  
- [📂 Files in this Layer](#-files-in-this-layer)  
- [🚧 Assumptions & Limitations](#-assumptions--limitations)  
- [✅ Outcome](#-outcome)  

</details>  

---  
## 📊 Workbook Pages & Structure

📌 *Refer to the sheet details below.*  

### ⚡ Entry Point  
- **🏠 Home** → Visual landing page with navigation links to all other sheets (except hidden ones); designed to mimic a website homepage.  

### 💹 Dashboard Pages  
- **📈 Dashboard_Overview** → High-level summary of overall crime trends with KPIs and time-series charts.  
- **🕵️ Dashboard_CrimeTypes** → Breakdown of cybercrimes by type with category-level KPIs and comparisons.  
- **👥 Dashboard_Demographics** → Victim demographic analysis (age groups, gender, professions, etc.) with KPIs and charts.  
- **⏰ Dashboard_TimeAnalysis** → Trend and Temporal Pattern analysis with KPIs, distributions, and heatmaps.  
- **🗺️ Dashboard_Geography** → Regional/state-level analysis with hotspot detection and geographic visuals.  

### 🛠️ Backend Sheets  
- **⚙️ Dashboard_Backend** → Pivot tables supporting KPIs and charts of all 5 dashboards.  
- **⚒ Boxplot_Backend** → Dedicated backend for boxplot chart.  
- **📖 Dashboard_Guide** → Documentation of all dashboard pages, their charts, KPIs, and links to backend pivot tables.  

### ⭐ Data Model Sheets (Star Schema)  
- **📊 fct_cybercrimes** → Fact table containing reported crime records.  
- **⏳ dim_time_buckets** → Dimension table for time-of-day buckets.  
- **🧑 dim_gender** → Dimension table for standardized victim gender reference.  
- **🚩 dim_holiday_flag** → Dimension table for holiday vs. non-holiday flag.  
- **🎉 dim_holidays** → Dimension table for holiday calendar with metadata.  

### 🤫 Hidden Utility Sheets  
- **🚫 state_lookup** → Hidden sheet for dynamic state silhouette selection (used in most/least affected state visuals).  


<sub>[⬆️ Back to TOC](#-quick-navigation)</sub>

---  

## 🛢️ Data Model (Star Schema)  

The **Analytical layer is powered by a star schema model**, developed in the Power Pivot editor.  

- **Fact Table**  
  - `fct_cybercrimes` → Central transaction table containing reported cybercrime events.  

- **Dimension Tables**  
  - `dim_holiday_flag` → Binary mapping (Holiday vs. Non-Holiday).  
  - `dim_holidays` → Calendar of holidays with metadata.  
  - `dim_genders` → Standardized victim gender reference.  
  - `dim_time_buckets` → Standardized time-of-day segments (Morning, Afternoon, Evening, Night, Late Night).  

📌 *Refer to the star schema diagram for relationship details.*  

  <table align="center">
    <tr>
      <td align="center"><img src="assets/data_model_diagram.png" alt="Data Model Diagram" width="700"></td>
    </tr>
    <tr><td align="center"><em>Figure 1: Data Model (Start Schema Diagram)</em></td></tr>
  </table>

This design ensures:  
- High **query performance** and optimized aggregation.  
- **Clear separation** between facts and dimensions.  
- Alignment with **Gold Layer principles** of Medallion Architecture.  


<sub>[⬆️ Back to TOC](#-quick-navigation)</sub>

---  

## 🎛️ Interactivity & Features  

- **Slicers/Filters**: Date, Crime Type, Holiday, Time Bucket, Gender.  
- **Drilldowns**: From aggregate trends → individual crime type details.  
- **Navigation**: Back-to-home icons, cross-page jumps.  
- **Dynamic KPIs**: Auto-adjust with slicer context.  


<sub>[⬆️ Back to TOC](#-quick-navigation)</sub>

---  

## 🔗 Relationship with Other Layers  

- **Raw Layer (🥉 Bronze)** → Original unprocessed data  (No direct relationship).  
- **Curated Layer (🥈 Silver)** → Cleaned & standardized datasets, serving as inputs to the model.  
- **EDA Layer (⚪ Sandbox, in-progress)** → Explains the **justification for design choices** (KPIs, slicers, charts) made in this Analytical layer.  


<sub>[⬆️ Back to TOC](#-quick-navigation)</sub>

---  

## 📂 Files in this Layer  

| File Name                           | Description                                           | Format | Location        |
|-------------------------------------|-------------------------------------------------------|--------|-----------------|
| 01_Analytical_Cybercrime_2024.xlsx  | Final Excel Dashboards (with star schema model)       | XLSX   | `04_Analytical/` |
| README.md                           | Documentation (this document)                         | md     | `04_Analytical/` |

> ℹ️ **Note:** An `assets/` folder exists in this directory to store images and screenshots referenced in this README. It is not part of the analysis workflow, so it is intentionally excluded from the above file listing.  


<sub>[⬆️ Back to TOC](#-quick-navigation)</sub>

---  

## 🚧 Assumptions & Limitations  

- Dashboards are optimized for **Excel 2024+**.  
- Dataset (~1,000 mock rows) is scaled for demonstration; real-world scenarios may need **Power BI / SQL integration** for scale.  
- No automated refresh pipeline configured (manual updates required).  


<sub>[⬆️ Back to TOC](#-quick-navigation)</sub>

---  

## ✅ Outcome  

- A **Gold Layer** that combines a **star schema data model** with multiple **interactive dashboards**.  
- Delivers **business-ready insights** by leveraging the trusted curated datasets modeled into facts and dimensions.  
- Serves as the **final consumption and decision-support layer** in the Medallion-inspired architecture.  


<sub>[⬆️ Back to TOC](#-quick-navigation)</sub>

---