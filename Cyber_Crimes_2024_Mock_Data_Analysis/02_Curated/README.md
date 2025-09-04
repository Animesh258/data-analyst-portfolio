# 📂 Curated Layer  

- This folder contains the **cleaned, standardized, and enriched datasets** derived from the raw layer.  
- The curation process was carried out in **two phases**:  
  1. Raw → Staging (initial cleaning)  
  2. Staging → Curated (validation, profiling, enrichment)  

- The design is inspired by the **Medellin Architecture "Silver Layer"** principle, ensuring a trusted, analysis-ready dataset.  

---

## 🔄 Data Profiling & Cleaning Story  

### Phase 1: Raw → Staging  
**Objective**: Bring the messy raw files into a staging zone where the basics are consistent and trustworthy.  

---

**Field**: `crime_date`  
- **What I Saw**: Dates looked fine at first glance, but soon I noticed a problem — some were in `03/31/2024` format, while others appeared as `2024-12-31`. Two formats in the same column meant trouble for type conversion.  
  - ![crime_date_issue](assets/phase1_crime_date_issue.png)  
- **What I Thought**: “Okay, I can’t let Power Query misinterpret these. If I force a single locale, maybe it will reconcile both formats.”  
- **What I Did**:  
  1. Set column type → `Date`.  
  2. Used “Change Type Using Locale” → English (United States).  
  3. Confirmed that both MM/DD/YYYY and ISO-style YYYY-MM-DD converted properly.  
- **What I Got**: A column with clean, uniform dates. No more confusion.  
  - ![crime_date_resolved](assets/phase1_crime_date_resolved.png)  

---

**Field**: `time_of_day`  
- **What I Saw**: This one was a jungle — `22-30`, `01.02`, `900`, `99:00`, and even `9AM`. Multiple notations, invalid values, and blanks.  
  - ![time_of_day_issue](assets/phase1_time_of_day_issue.png)  
- **What I Thought**: “If I can normalize separators, handle pure numbers as times, and drop the nonsense, I can standardize it.”  
- **What I Did**:  
  1. Replaced hyphens/dots with `:`.  
  2. Checked for purely numeric values, padded zeros → inserted colon.  
  3. Converted all valid values into Time type.  
  4. Invalids like `99:00` → set as null.  
  5. Dropped raw column, renamed the cleaned one.  
- **What I Got**: A neat, consistent `time_of_day` column in 24h format.  
  - ![time_of_day_resolved](assets/phase1_time_of_day_resolved.png)  

---

**Field**: `victim_gender`  
- **What I Saw**: Some said “Male”, some “M”, some “f”, and some were just blank. Not analysis-ready.  
  - ![gender_issue](assets/phase1_gender_issue.png)  
- **What I Thought**: “Keep it simple. First letter, uppercase. That way we stick to M/F/O.”  
- **What I Did**:  
  1. Extracted first character.  
  2. Converted all to uppercase.  
  3. Turned blanks into nulls.  
- **What I Got**: Standardized gender column → clean `M / F / O`.  
  - ![gender_resolved](assets/phase1_gender_resolved.png)  

---

**Field**: `victim_income` & `remarks`  
- **What I Saw**: `victim_income` was mostly empty (96% null). `remarks` was free-text with no analytical value.  
  - ![income_remarks_issue](assets/phase1_income_remarks_issue.png)  
- **What I Thought**: “Dead weight. Keeping these will just clutter the curated dataset.”  
- **What I Did**:  
  1. Dropped `victim_income`.  
  2. Dropped `remarks`.  
- **What I Got**: A leaner dataset with only useful fields.  
  - ![income_remarks_resolved](assets/phase1_income_remarks_resolved.png)  

---

### Phase 2: Staging → Curated  
**Objective**: Once the basics were fixed, I moved into validation, enrichment, and getting the dataset truly “analysis-ready.”  

---

**Field**: `is_holiday`  
- **What I Saw**: The flag was already there, but when I cross-checked against my `Holiday_Lookup` table, I found mismatches.  
  - ![holiday_issue](assets/phase2_holiday_issue.png)  
- **What I Thought**: “I don’t trust this field as-is. Let’s re-derive it from source lookup instead of relying on a pre-flag.”  
- **What I Did**:  
  1. Left-joined with Holiday Lookup.  
  2. Generated holiday flag fresh (`Y` if holiday matched, else `N`).  
  3. Dropped the unreliable original column.  
- **What I Got**: An `is_holiday` column aligned 100% with the lookup table.  
  - ![holiday_resolved](assets/phase2_holiday_resolved.png)  

---

**Field**: `time_of_day`  
- **What I Saw**: Some missing times and some entries not matching the defined `time_bucket`.  
  - ![time_of_day_issue](assets/phase2_time_of_day_issue.png)  
- **What I Thought**: “Let’s use the time bucket midpoint to fix gaps and enforce consistency.”  
- **What I Did**:  
  1. Imputed nulls with `time_bucket_mid`.  
  2. Validated every time vs bucket boundaries.  
  3. If invalid → replaced with midpoint.  
- **What I Got**: A fully aligned `time_of_day` column with no orphans.  
  - ![time_of_day_resolved](assets/phase2_time_of_day_resolved.png)  

---


## 📑 Appendix  

- **Appendix A**: Standard Crime Types Reference List  
- **Appendix B**: Standard Professions Reference List  
- Additional screenshots for field-level transformations  

---

## 📂 Files in this Layer  

| File Name                                   | Description                                    | Format | Location           | Last Updated |
|---------------------------------------------|------------------------------------------------|--------|--------------------|--------------|
| 01_DataCleaning_Transformation_Cybercrime_2024.xlsx | Excel file with cleaning & transformation steps | XLSX   | `02_Curated/`      | 02-Jan-2025  |
| 02_Curated_Cybercrime_2024.csv              | Final curated dataset (post-cleaning)          | CSV    | `02_Curated/`      | 02-Jan-2025  |

---

## 🚧 Assumptions & Limitations  

- Median age imputation assumes missingness is random.  
- `"Unknown"` and `"U"` imputation may reduce granularity.  
- Holiday lookup limited to curated list; may not reflect all regional holidays.  
- Dataset remains **synthetic** and for portfolio purposes only.  

---

## ✅ Outcome  

- Staging dataset resolved raw structural issues.  
- Curated dataset produced as **single trusted source** for downstream analysis.  
- Feeds into:  
  - **03_EDA** → data exploration  
  - **04_Dashboard** → final reporting  

---