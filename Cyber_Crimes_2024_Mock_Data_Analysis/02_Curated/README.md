# 📂 Curated Layer 🥈 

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

**Field**: `crime_type`  

- **Observation**:  
  Multiple variations of the same crime type were present.  
  Issues included:  
  1. Extra whitespaces in different positions.  
  2. Mixed letter casing.  
  3. Minor spelling mistakes.


    <img src="assets/phase1_crime_type_issue.png" alt="crime_type_issue" width="700" />


- **Assessment**:  
  Without standardization, the analysis would fragment crime categories and lead to misleading counts (e.g., `Phishing`, `phishing`, and `Phising` treated as separate).  

- **Resolution Steps**:  
  1. Created a reference query **Standard Crime Types**.
  2. Applied **Fuzzy Match** against this reference.
  3. Expanded standardized values and dropped the raw version.
  4. Renamed the cleaned field back to `crime_type`.<br></br>
- **Final Outcome**:
  A clean, standardized `crime_type` column, ensuring consistency across the dataset. 


    <img src="assets/phase1_crime_type_resolved.png" alt="crime_type_resolved" width="600" />


---

**Field**: `crime_date`  

- **Observation**:  
  Mixed date formats caused errors during type conversion.  
  Formats identified:  
  1. `MM/DD/YYYY` (US)  
  2. `YYYY-MM-DD` (Canada/Invariant)  


    <img src="assets/phase1_crime_date_issue.png" alt="crime_date_issue" width="800" />


- **Assessment**:  
  Inconsistent formats risk incorrect parsing, which can shift dates (e.g., `03/04/2024` misread as March 4 vs. April 3). A reliable transformation method was required.  

- **Resolution Steps**:  
  1. Detected column format inconsistencies.  
  2. Applied **Change Type Using Locale** → English (United States).  
  3. Ensured conversion handled both `MM/DD/YYYY` and ISO `YYYY-MM-DD`.<br></br>
- **Final Outcome**:  
  A consistent date column standardized to `MM/DD/YYYY`.  
  Example conversions:  
  - `12/31/2024` → Dec 31, 2024  
  - `2024-12-31` → Dec 31, 2024  


    <img src="assets/phase1_crime_date_resolved.png" alt="crime_date_resolved" width="800" />


---

**Field**: `time_of_day`  

- **Observation**:  
  Raw values were inconsistent across multiple patterns:  
  - Separators used (`22-30`, `01.02`)  
  - Missing colons in numeric-only values (`900`, `1525`)  
  - Empty cells  
  - Mixed AM/PM and 24-hour formats  


    <img src="assets/phase1_time_of_day_issue.png" alt="time_of_day_issue" width="800" />


- **Assessment**:  
  Without standardization, time-based analysis (e.g., crime distribution by hour) would be unreliable.  

- **Resolution Steps (Part 1)**:  
  1. Replaced separators (`-`, `.`) with `:`.  
  2. For numeric-only values: padded with zeros, inserted colon (e.g., `900` → `09:00`).  
  3. Converted entire column to **Time** data type, which normalized both AM/PM and 24h formats.  
  4. Left empty values as `null`.<br></br>
- **Outcome (Part 1)**:  
  Column largely standardized to **24-hour HH:MM format**.  

---

- **New Observation**:  
  After fixing the above issues, I noticed some **invalid times** remained (e.g., `99:00`, `45:99`).  

    <img src="assets/phase1_time_of_day_invalid.png" alt="time_of_day_invalid" width="400" />
    <br></br>
    <img src="assets/phase1_time_of_day_invalid_error.png" alt="time_of_day_invalid_Error" width="800" />

- **Resolution Steps (Part 2)**:  
  1. Identified invalid values that could not be parsed.  
  2. Replaced them with `null`.  
  3. Dropped the original raw column.  
  4. Renamed the cleaned field back to `time_of_day`.<br></br>
- **Final Outcome**:  
  A fully standardized **24-hour time column** with invalid values nullified and ready for further profiling in Phase 2.  

    <img src="assets/phase1_time_of_day_resolved.png" alt="time_of_day_resolved" width="400" />

---

**Field**: `time_bucket`  

- **Observation**:  
  Found unwanted special character `â€“` instead of the expected hyphen `-`.  

    <img src="assets/phase1_time_bucket_issue.png" alt="time_bucket_issue" width="400" />

- **Assessment**:  
  The presence of hidden/special characters breaks grouping and makes buckets like `Morning â€“ Afternoon` appear as separate from `Morning - Afternoon`.  

- **Resolution Steps**:  
  1. Identified and replaced `â€“` with the proper `-`.  
  2. Standardized all bucket labels.  

- **Final Outcome**:  
  Clean, uniform `time_bucket` values without hidden/special characters.  

    <img src="assets/phase1_time_bucket_resolved.png" alt="time_bucket_resolved" width="400" />

---

**Field**: `state`  

- **Observation**:  
  All state names were consistent except one error: `Gujrat` instead of `Gujarat`.  

    <img src="assets/phase1_state_issue.png" alt="state_issue" width="500" />

- **Resolution Steps**:  
  1. Replaced with the correct state name (`Gujarat`).<br></br>
- **Final Outcome**:  
  Standardized state names across the dataset.  

    <img src="assets/phase1_state_resolved.png" alt="state_resolved" width="400" />

---

**Field**: `victim_profession`  

- **Observation**:  
  Inconsistencies in profession values:  
  1. Mixed casing.  
  2. Extra spaces in compound words.  
  3. Empty values.

    <img src="assets/phase1_victim_profession_issue.png" alt="victim_profession_issue" width="400" />

- **Assessment**:  
  Such inconsistencies would cause fragmented grouping in analysis (e.g., `Student`, `student`, `Stu dent`).  

- **Resolution Steps**:  
  1. Created a reference query **Standard Professions**.  
  2. Applied **Fuzzy Match** against the reference.  
  3. Expanded standardized values and dropped the raw version.  
  4. Renamed the standardized field to `victim_profession`.<br></br>
- **Final Outcome**:  
  A clean, consistent `victim_profession` column suitable for aggregation and analysis.

    <img src="assets/phase1_victim_profession_resolved.png" alt="victim_profession_resolved" width="400" />

---

**Field**: `victim_gender`  

- **Observation**:  
  Inconsistencies in gender values:  
  1. Mixed casing.  
  2. Both short & full forms present (`M` / `Male`, `F` / `Female`).  
  3. Blank values present.  

    <img src="assets/phase1_victim_gender_issue.png" alt="victim_gender_issue" width="400" />

- **Assessment**:  
  Without standardization, gender-based analysis would fragment across multiple values (e.g., `M` and `Male` treated as different categories).  

- **Resolution Steps**:  
  1. Extracted the **first character** of each value.  
  2. Converted it to **uppercase**.  
  3. Replaced blanks with **null**.<br></br>
- **Final Outcome**:  
  Achieved consistent gender values in `M/F/O` format.  

    <img src="assets/phase1_victim_gender_resolved.png" alt="victim_gender_resolved" width="400" />

---

**Field**: `is_holiday`  

- **Observation**:  
  Values were inconsistent due to:  
  1. Mixed casing.  
  2. Only full forms (`Yes` / `No`) present, but standardization to `Y/N` preferred.  

    <img src="assets/phase1_is_holiday_issue.png" alt="is_holiday_issue" width="400" />

- **Assessment**:  
  Using full forms with mixed casing could lead to fragmented filters. A compact `Y/N` coding is cleaner and easier to use in analysis.  

- **Resolution Steps**:  
  1. Extracted the **first character** of each value.  
  2. Converted it to **uppercase**.<br></br>
- **Final Outcome**:  
  Standardized `is_holiday` field with consistent `Y/N` values.  

    <img src="assets/phase1_is_holiday_resolved.png" alt="is_holiday_resolved" width="400" />

---

**Fields Dropped**: `victim_income`, `remarks`  

- **Observation**:  
  - `victim_income` → Contained ~96% null values.
    
    <img src="assets/phase1_victim_income_quality.png" alt="victim_income" width="400" />
  
  - `remarks` → Free-text, inconsistent, and not useful for analysis.
  
    <img src="assets/phase1_remarks_quality.png" alt="remarks_quality" width="600" />

- **Resolution**:  
  Both fields were dropped to keep the dataset lean and relevant.

- **Final Outcome**:  
  Removal of low-value fields improved dataset quality and focus.  

---

## 📑 Appendix  

- **Appendix A**: Standard Crime Types Reference List

    <img src="assets/appendix_standard_crime_type.png" alt="standard_crime_type" width="300"/>

- **Appendix B**: Standard Professions Reference List  

    <img src="assets/appendix_standard_professions.png" alt="standard_professions" width="300"/>

---

### 📊 Data Profiling Summary (Post-Staging, Pre-Curated)
  Here’s the profiling summary before Phase 2

#### 🧩 Section A – Completeness & Uniqueness  

| Field             | Total Count | Distinct Count | Duplicate Rows | Null % | Error % | Note / Next Step                                                                 |
|-------------------|-------------|----------------|----------------|--------|---------|----------------------------------------------------------------------------------|
| crime_id          | 1,050       | 1,000          | 50 🚩     | 0%     | 0%      | Expectation: `crime_id` should be unique → Dropped duplicate rows.               |
| crime_type        | 1,050       | 5              | 1,045          | 0%     | 0%      | OK. Distribution aligned.                                                         |
| crime_date        | 1,050       | 296            | 754            | 0%     | 0%      | Some repeated dates — expected due to multiple crimes per day.                    |
| time_of_day       | 1,050       | 457            | 593            | 23% 🚩 | 0%      | Missing values → Impute using derived `time_bucket_mid`.                          |
| state             | 1,050       | 18             | 1,032          | 0%     | 0%      | Distribution consistent.                                                          |
| victim_age        | 1,050       | 53             | 997            | 08%  🚩 | 0%      | Missing → Impute with median.                                                     |
| victim_profession | 1,050       | 6              | 1,044          | 09%  🚩 | 0%      | Missing → Replace with `"Unknown"`.                                               |
| victim_gender     | 1,050       | 4              | 1,046          | 20% 🚩 | 0%      | Standardized to F/M/O. Missing values → Impute with `U = Unknown`.                |
| is_holiday        | 1,050       | 2              | 1,048          | 0%     | 0%      | Validated with Holiday Lookup.                                                    |
| time_bucket       | 1,050       | 5              | 1,045          | 0%     | 0%      | Validated against time bucket reference.                                          |

---

#### ✅ Section B – Validations

| Check Performed        | Method / Reference                                           | Result                                  | Comments                                                       |
|------------------------|--------------------------------------------------------------|-----------------------------------------|----------------------------------------------------------------|
| Holiday Flag Validation| Cross-check `crime_date` with `Raw_Holiday_Lookup_2024.csv` | ⚠️ Mismatches detected → Correct: 1013, Incorrect: 111 | ✅ Corrected `is_holiday` flag to align with lookup.              |
| Time Bucket Validation | Compare `time_of_day` vs assigned `time_bucket`             | ⚠️ Few mismatches found                 | ✅ Replaced `time_of_day` with `time_bucket_mid` for mismatches.  |

---

#### 🛠️ Section C – Feature Engineering Readiness  

| Derived Field        | Source Fields                        | Notes                                                                    |
|----------------------|--------------------------------------|--------------------------------------------------------------------------|
| time_bucket_label    | time_bucket                          | ✅ Extracted readable label (Morning, Evening, etc.).                    |
| time_bucket_start    | time_bucket                          | ✅ Parsed bucket start time (`hh:mm`).                                   |
| time_bucket_end      | time_bucket                          | ✅ Parsed bucket end time (`hh:mm`).                                     |
| time_bucket_mid      | time_bucket_start & time_bucket_end  | ✅ Derived midpoint time → used for imputing missing `time_of_day`.      |

---

#### 🕳️ Section D – Missing Value Summary  

| Field             | Null % | Imputation Strategy                        |
|-------------------|--------|--------------------------------------------|
| victim_age        | 8%     | ✅ Impute with median age.                |
| victim_gender     | 20%    | ✅ Impute with `"U"` (Unknown).           |
| victim_profession | 9%     | ✅ Impute with `"Unknown"`.               |
| time_of_day       | 23%    | ✅ Impute with `time_bucket_mid`.         |

---

#### 📑 Section E – Reference / Lookup Tables Profiling  

| Table          | Field                 | Issue Found                            | Cleaning / Transformation                         | Next Step                        |
|----------------|-----------------------|----------------------------------------|--------------------------------------------------|----------------------------------|
| Holiday Lookup | Date_Formatted (later renamed to `Date`) | Duplicate dates with multiple holidays | Grouped by Date → combined holiday names & types (`Text.Combine`) | Maintain distinct Date rows for join |

---


### Phase 2: Staging → Curated  
**Objective**: Once the basics were fixed, I moved into validation, enrichment, and getting the dataset truly “analysis-ready”.  

---

**Field**: `crime_id`  

- **Observation**:  
  Found ≈50 duplicate rows in the dataset.

    <img src="assets/phase2_crime_id_issue.png" alt="crime_id_issue" width="600" />

- **Resolution Steps**:  
  Applied Table.Distinct to retain only unique crime_id values..  

- **Final Outcome**:  
  Cleaned dataset with all duplicates removed. 

    <img src="assets/phase2_crime_id_resolved.png" alt="crime_id_resolved" width="600" />

---

**Fields Imputed**: `victim_age`, `victim_profession`, `victim_gender`, `time_of_day`

- **Observation**:  
  Multiple fields had missing values across age, profession, gender, and time_of_day.  
    <img src="assets/phase2_missing_values_observation.png" alt="missing_values_observation" width="800"/>  

- **Resolution Steps**:  

  | Field                  | Imputation Strategy                                                                 |
  |------------------------|-------------------------------------------------------------------------------------|
  | 🧑 `victim_age`        | Computed **median age** via scalar query and replaced nulls with the median value.  |
  | 👔 `victim_profession` | Replaced nulls with `"Unknown"` for consistency.                                    |
  | ⚥ `victim_gender`      | Replaced nulls with `"U"` (Unknown) for standardization alongside M/F/O categories. |
  | ⏰ `time_of_day`       | Imputed nulls with `time_bucket_mid`.                                               |

- **Final Outcome**:  
  All four fields are now complete and standardized.  
    <img src="assets/phase2_missing_values_resolved.png" alt="missing_values_resolved" width="800"/>

---

**Field**: `time_of_day`  

- **Observation**:  
  Inconsistent with the **time_bucket** table. Some mismatches detected.  
    <img src="assets/phase2_time_bucket_validation.png" alt="time_bucket_validation" width="600"/>  

- **Resolution Steps**:  
  1. Validated time against [bucket_start, bucket_end]. 
  2. Replaced invalid entries with `time_bucket_mid`.<br></br>
- **Final Outcome**:  
  A fully validated and consistent `time_of_day` field.

---

**Field**: `is_holiday`  

- **Observation**:  
  Inconsistent with the **Holiday Lookup 2024** table. Some mismatches detected.  
    <img src="assets/phase2_is_holiday_validation.png" alt="is_holiday_observation" width="600"/>  

- **Resolution Steps**:  
  1. Performed left join with Holiday Lookup 2024.  
  2. Retrieved `holiday_name` against each `crime_date`.  
  3. Validated existing `is_holiday` flag → mismatches found.  
  4. Derived new flag: `Y` if holiday_name exists, else `N`.  
  5. Dropped the old column.<br></br>
- **Final Outcome**:  
  A fully validated and consistent `is_holiday` flag.

---

**Reference Table**: `Holiday Lookup (2024)`  

- **Observation**:  
  Duplicate dates found — same `Date` mapped to multiple holiday names/types.  
  This could cause inconsistencies while validating `is_holiday`.  

    <img src="assets/phase2_holiday_lookup_observation.png" alt="holiday_lookup_observation" width="650"/>  

- **Resolution Steps**:  
  1. Loaded `Raw_Holiday_Lookup_2024.csv` into Power Query.  
  2. Removed redundant column `Date` and standardized `Date_formatted` → renamed as `Date`.  
  3. Grouped rows by `Date` to ensure uniqueness.  
  4. For each group:  
     - Took **max Day** value for a consistent day label.  
     - Combined all `Name_of_Holiday` values using `Text.Combine` with `" | "` separator.  
     - Combined all `holiday_type` values similarly with `" | "` separator.  
  5. Final output: one row per `Date`, retaining multiple holiday names/types in overlap cases.<br></br>
- **Final Outcome**:  
  Cleaned `Holiday Lookup` table with unique dates and consolidated holiday details.  

    <img src="assets/phase2_holiday_lookup_resolved.png" alt="holiday_lookup_resolved" width="650"/>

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