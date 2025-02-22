This section documents the key SQL queries used in **Cancer Atlas** for **data retrieval, filtering, and analysis**.  

---

## 🔍 Fetch Cancer Types  
```sql
SELECT id, name 
FROM cancer_types 
ORDER BY name;
```
**📌 Purpose:**  
- Retrieves all available cancer types from the `cancer_types` table, sorted alphabetically.  
- Used to **populate dropdown menus** for filtering cancer types in the app.  

---

## 🔍 Fetch Races  
```sql
SELECT id, name 
FROM races 
ORDER BY name;
```
**📌 Purpose:**  
- Retrieves race categories from the `races` table, sorted alphabetically.  
- Used for filtering and analyzing data based on racial groups.  

---

## 🔍 Fetch Years  
```sql
SELECT DISTINCT year 
FROM cancer_data 
ORDER BY year;
```

**📌 Purpose:**  
- Retrieves distinct years from `cancer_data`, sorted in ascending order.  
- Used to **populate dropdown menus** for filtering data by year.  

---

# 🗺️ Construct Heatmap Query

The heatmap query is **complex** because we perform calculations **directly in SQL** instead of handling them in Python.  

## **📌 Input Filters:**  
- **Basic Filters:**  
  - `cancer_type`: (int) Cancer Type ID or `"-"` for all.  
  - `year`: (int) Year to filter by.  
  - `is_female`: (0 = Male, 1 = Female, `"-"` for all).  
  - `is_alive`: (0 = Mortality, 1 = Incidence, `"-"` for both).  
  - `race_id`: (int) Race ID or `"-"` for all.  

- **Advanced Filters:** _(None = No filter applied)_  
  - **Socioeconomic:** `unemployment_rate`, `median_income`, `insurance_rate`.  
  - **Risk Factors:** `inactivity_rate`, `cigarette_use_rate`.  
  - **Environmental:** `air_quality_index`, `co2_emissions`.  

## **📌 Output Fields:**  
- `name`: State name.  
- `abbreviation`: State abbreviation.  
- `latitude`, `longitude`: Coordinates (for mapping).  
- `total_count`: Total cases or deaths.  
- `filtered_population`: Population segment based on filters.  
- `rate`: Percentage of cases relative to the filtered population.  
- `normalized_rate`: **Standardized rate (0-1) for heatmap visualization.**  

---

## 🏗️ **Template Query:**  
```sql
    WITH base_data AS (
    SELECT 
        s.name,
        s.abbreviation,
        s.latitude,
        s.longitude,
        COALESCE(SUM(c.count), 0) AS total_count,
        {filtered_population} AS filtered_population
    FROM states s
    LEFT JOIN cancer_data c ON s.id = c.state_id
    LEFT JOIN demographics d ON s.id = d.state_id
    LEFT JOIN socioeconomic_data sd ON s.id = sd.state_id
    LEFT JOIN risk_factors rf ON s.id = rf.state_id
    LEFT JOIN environmental e ON s.id = e.state_id
    WHERE 1=1
        {filter_conditions}
    GROUP BY s.id
),
rate_data AS (
    SELECT
        base_data.*,
        ROUND(
            CASE
                WHEN total_count > 0 AND filtered_population > 0 THEN
                    (total_count / filtered_population) * 100
                ELSE 0
            END, 2
        ) AS rate
    FROM base_data
),
final_data AS (
    SELECT 
        rate_data.*,
        CASE 
            WHEN rate_bounds.max_rate > rate_bounds.min_rate THEN 
                (rate_data.rate - rate_bounds.min_rate) / (rate_bounds.max_rate - rate_bounds.min_rate)
            ELSE 0
        END AS normalized_rate
    FROM rate_data,
        (SELECT MIN(rate) AS min_rate, MAX(rate) AS max_rate FROM rate_data) AS rate_bounds
)
SELECT * FROM final_data;
```
## Example Query

```sql
WITH base_data AS (
            SELECT
                s.name,
                s.abbreviation,
                s.latitude,
                s.longitude,
                COALESCE(SUM(c.count), 0) AS total_count,
                d.white_population * (d.female_population / NULLIF(d.total_population, 0)) AS filtered_population
            FROM states s
            LEFT JOIN cancer_data c ON s.id = c.state_id
     AND c.cancer_type_id = 6 
AND c.year = 2020 
AND c.is_female = 1 
AND c.is_alive = 1 
AND c.race_id = 5
        LEFT JOIN demographics d ON s.id = d.state_id
        LEFT JOIN socioeconomic_data sd ON s.id = sd.state_id
        LEFT JOIN risk_factors rf ON s.id = rf.state_id
        LEFT JOIN environmental e ON s.id = e.state_id
        WHERE 1=1
     AND sd.unemployment_rate >= 3.0 AND sd.unemployment_rate <= 10.0 
AND sd.median_income >= 50000 AND sd.median_income <= 100000 
AND sd.insurance_rate >= 80.0 AND sd.insurance_rate <= 100.0 
AND rf.inactivity_rate >= 15.0 AND rf.inactivity_rate <= 50.0 
AND rf.cigarette_use_rate >= 10.0 AND rf.cigarette_use_rate <= 50.0 
AND e.air_quality_index >= 10.0 AND e.air_quality_index <= 50.0 
AND e.co2_emissions >= 20.0 AND e.co2_emissions <= 50.0
        GROUP BY
            s.id
        ),

        rate_data AS (
        SELECT
            base_data.*,
            ROUND(
                CASE
                    WHEN total_count > 0 AND filtered_population > 0 THEN
                        (total_count / filtered_population) * 100
                    ELSE 0
                END, 2
            ) AS rate
        FROM base_data
    ),

        final_data AS (
            SELECT
                rate_data.*,
                CASE
                    WHEN rate_bounds.max_rate > rate_bounds.min_rate THEN
                        (rate_data.rate - rate_bounds.min_rate) / (rate_bounds.max_rate - rate_bounds.min_rate)
                    ELSE 0
                END AS normalized_rate
            FROM rate_data,
                (SELECT MIN(rate) AS min_rate, MAX(rate) AS max_rate FROM rate_data) AS rate_bounds
        )
        SELECT * FROM final_data;

```



---

## 🔍 **Explanation of Query Steps**  

### **1️⃣ base_data CTE (Raw Data Aggregation)**  

**📌 Purpose:**  
- This is the **first step** in the query, where raw data is collected and combined from multiple tables.  
- It calculates:  
  - `total_count`: **Total number of cancer cases or deaths** per state based on selected filters.  
  - `filtered_population`: **Filtered population based on race and gender**.  

**🔗 Joins:**  
The `states` table is **joined** with:  
✔ `cancer_data` → Retrieves cancer cases per state.  
✔ `demographics` → Extracts population data (race & gender).  
✔ `socioeconomic_data` → Includes unemployment, income, and insurance.  
✔ `risk_factors` → Adds inactivity and cigarette use rates.  
✔ `environmental` → Merges AQI and CO₂ emissions.  

**🔍 Filters Applied:**  
✔ **Cancer Data:** Cancer type, year, gender, survival status, race.  
✔ **Socioeconomic:** Unemployment rate, median income, insurance rate.  
✔ **Risk Factors:** Inactivity rate, cigarette use rate.  
✔ **Environmental:** Air quality index (AQI), CO₂ emissions.  

---

### **2️⃣ rate_data CTE (Cancer Rate Calculation)**  

**📌 Purpose:**  
- This step **calculates the cancer rate** as a **percentage of the filtered population**.  

**🧮 Rate Formula:**
```sql
ROUND(
    CASE
        WHEN total_count > 0 AND filtered_population > 0 THEN
            (total_count / filtered_population) * 100
        ELSE 0
    END, 2
) AS rate
```
**⚙️ Explanation:**  
- **`total_count`**: Total cancer cases/deaths per state.  
- **`filtered_population`**: Adjusted population (race & gender).  
- The rate is **expressed as a percentage**.  
- If either `total_count` or `filtered_population` is **0**, the rate **defaults to 0** to prevent errors.  

---

### **3️⃣ final_data CTE (Normalization for Heatmap)**  

**📌 Purpose:**  
- This step **normalizes** the cancer rate for each state, scaling values **between 0 and 1** for consistent heatmap visualization.  

**🧮 Normalization Formula:** 
```sql
CASE 
    WHEN rate_bounds.max_rate > rate_bounds.min_rate THEN 
        (rate_data.rate - rate_bounds.min_rate) / (rate_bounds.max_rate - rate_bounds.min_rate)
    ELSE 0
END AS normalized_rate
```
**⚙️ Explanation:**  
- **`max_rate` and `min_rate`** represent the **highest and lowest cancer rates** across all states.  
- Normalization ensures all values fall between **0 and 1**, allowing for **clear visual comparisons**.  
- If **all rates are equal** (`max_rate = min_rate`), the normalized value defaults to **0**.  

---

## **Summary of Query Steps**  

✔ **Step 1:** `base_data` → Gathers and aggregates raw data, calculates `filtered_population`.  
✔ **Step 2:** `rate_data` → Calculates **cancer rate** as a **percentage of the filtered population**.  
✔ **Step 3:** `final_data` → **Normalizes** the rate to **scale values between 0 and 1** for visualization.  

✅ **Why is this query so complex?**  
- We perform **all calculations in SQL**, keeping **data processing on the server** instead of in the application.  
- This **reduces app load** while keeping results **fast and accurate**.  

---
# 📈 Socioeconomic Factors vs. Cancer Mortality Query 

## **📌 Input:**  
- `cancer_type`: Cancer Type ID (`"-"` for all).  
- `factor`: **Socioeconomic factor** (e.g., `median_income`, `unemployment_rate`).  

## **📌 Output:**  
- `state`: State name.  
- `socioeconomic_factor`: Value of selected factor.  
- `mortality_rate`: Cancer mortality rate per 100 people.  

## 🏗️ **Template Query:**  
```sql
SELECT 
    s.name AS state,
    se.{factor} AS socioeconomic_factor,
    mortality.mortality_rate AS mortality_rate
FROM 
    (SELECT 
        c.state_id,
        SUM(c.count) / NULLIF(d.total_population, 0) * 100 AS mortality_rate
     FROM 
        cancer_data c
     JOIN 
        demographics d ON c.state_id = d.state_id
     WHERE 
        c.is_alive = 0  -- Only mortality data
        {cancer_type_filter}
     GROUP BY c.state_id
    ) AS mortality
JOIN 
    states s ON mortality.state_id = s.id
JOIN 
    socioeconomic_data se ON mortality.state_id = se.state_id
GROUP BY 
    s.name, se.{factor}, mortality.mortality_rate;

```

## Example Query: 

```sql
For cancer_type = 3 (e.g., Lung Cancer) and factor = "median_income":

SELECT 
    s.name AS state,
    se.median_income AS socioeconomic_factor,
    mortality.mortality_rate AS mortality_rate
FROM 
    (SELECT 
        c.state_id,
        SUM(c.count) / NULLIF(d.total_population, 0) * 100 AS mortality_rate
     FROM 
        cancer_data c
     JOIN 
        demographics d ON c.state_id = d.state_id
     WHERE 
        c.is_alive = 0  -- Only mortality data
        AND c.cancer_type_id = 3
     GROUP BY c.state_id
    ) AS mortality
JOIN 
    states s ON mortality.state_id = s.id
JOIN 
    socioeconomic_data se ON mortality.state_id = se.state_id
GROUP BY 
    s.name, se.median_income, mortality.mortality_rate;

```

## 🔍 **Explanation of Query Steps**  

### **1️⃣ Inner Query (`mortality`) - Calculating Cancer Mortality Rate**  

**📌 Purpose:**  
- This step **calculates the cancer mortality rate** for each state.  
- It **filters data** to include **only mortality cases** (`is_alive = 0`).  
- Optionally **filters by cancer type** (if provided).  

---

### 🧮 Mortality Rate Formula  
```sql
SUM(c.count) / NULLIF(d.total_population, 0) * 100
```
**⚙️ Breakdown:**  
- **Numerator (`SUM(c.count)`)** → **Total number of cancer deaths** in each state.  
- **Denominator (`d.total_population`)** → **Total population** of the state.  
- **`NULLIF(d.total_population, 0)`** → Prevents **division by zero errors**.  
- **Multiplied by 100** → Expresses the result as a **percentage**.  
- **Groups results by `c.state_id`** → **Calculates mortality rates per state**.  

---

### **2️⃣ Outer Query - Merging Socioeconomic Data**  

**📌 Purpose:**  
- This step **joins the mortality rate data** with **state information and socioeconomic factors**.  
- The results are **grouped by state** for easier comparison.  

### 🔗 Joins:  
✔ `states` → Retrieves **state names**.  
✔ `socioeconomic_data` → Merges **socioeconomic factors** (e.g., `median_income`, `unemployment_rate`).  

### 📌 **Final Output:**  
- **State Name (`s.name`)** → Name of the state.  
- **Socioeconomic Factor (`se.{factor}`)** → Selected socioeconomic variable.  
- **Mortality Rate (`mortality.mortality_rate`)** → Cancer mortality rate per 100 people.  

---

## 🎯 **Final Purpose**  
- This query **links each state's socioeconomic factor** to its **cancer mortality rate**.  
- Allows **analysis of socioeconomic disparities** in cancer outcomes.  
- Helps **visualize trends** in cancer mortality relative to **income, employment, and insurance**.  

---
# 🚬 Risk Factors vs. Cancer Incidence Query

## **📌 Input:**  
- `cancer_type`: Cancer Type ID (`"-"` for all).  
- `factor`: **Risk factor** (`inactivity_rate`, `cigarette_use_rate`).  

## **📌 Output:**  
- `state`: State name.  
- `risk_factor`: Value of selected risk factor.  
- `cancer_incidence_rate`: Cancer incidence per 100 people.

## 🏗️ **Template Query:**  
```sql
SELECT 
    s.name AS state,
    rf.{factor} AS risk_factor,
    incidence.incidence_rate AS cancer_incidence_rate
FROM 
    (SELECT 
        c.state_id,
        SUM(c.count) / NULLIF(d.total_population, 0) * 100 AS incidence_rate
     FROM 
        cancer_data c
     JOIN 
        demographics d ON c.state_id = d.state_id
     WHERE 
        c.is_alive = 1  -- Only incidence data
        {cancer_type_filter}
     GROUP BY c.state_id
    ) AS incidence
JOIN 
    states s ON incidence.state_id = s.id
JOIN 
    risk_factors rf ON incidence.state_id = rf.state_id
GROUP BY 
    s.name, rf.{factor}, incidence.incidence_rate;
```
## Example Query:
```sql
For cancer_type = 2 and factor = "inactivity_rate":

SELECT 
    s.name AS state,
    rf.inactivity_rate AS risk_factor,
    incidence.incidence_rate AS cancer_incidence_rate
FROM 
    (SELECT 
        c.state_id,
        SUM(c.count) / NULLIF(d.total_population, 0) * 100 AS incidence_rate
     FROM 
        cancer_data c
     JOIN 
        demographics d ON c.state_id = d.state_id
     WHERE 
        c.is_alive = 1  -- Only incidence data
        AND c.cancer_type_id = 2
     GROUP BY c.state_id
    ) AS incidence
JOIN 
    states s ON incidence.state_id = s.id
JOIN 
    risk_factors rf ON incidence.state_id = rf.state_id
GROUP BY 
    s.name, rf.inactivity_rate, incidence.incidence_rate;
```

---

## 🔍 **Explanation of Query Steps**  

### **1️⃣ Inner Query (`incidence`) - Calculating Cancer Incidence Rate**  

**📌 Purpose:**  
- This step **calculates the cancer incidence rate** for each state.  
- It **filters data** to include **only incidence cases** (`is_alive = 1`).  
- Optionally **filters by cancer type** (if provided).  

---

### 🧮 Incidence Rate Formula  
```sql
SUM(c.count) / NULLIF(d.total_population, 0) * 100
```
**⚙️ Breakdown:**  
- **Numerator (`SUM(c.count)`)** → **Total number of cancer cases** in each state.  
- **Denominator (`d.total_population`)** → **Total population** of the state.  
- **`NULLIF(d.total_population, 0)`** → Prevents **division by zero errors**.  
- **Multiplied by 100** → Expresses the result as a **percentage**.  
- **Groups results by `c.state_id`** → **Calculates incidence rates per state**.  

---

### **2️⃣ Outer Query - Merging Risk Factors Data**  

**📌 Purpose:**  
- This step **joins the incidence rate data** with **state information and risk factors**.  
- The results are **grouped by state** for easier comparison.  

### 🔗 Joins:  
✔ `states` → Retrieves **state names**.  
✔ `risk_factors` → Merges **risk factors** (e.g., `inactivity_rate`, `cigarette_use_rate`).  

### 📌 **Final Output:**  
- **State Name (`s.name`)** → Name of the state.  
- **Risk Factor (`rf.{factor}`)** → Selected risk factor value.  
- **Cancer Incidence Rate (`incidence.incidence_rate`)** → Cancer incidence rate per 100 people.  

---

## 🎯 **Final Purpose**  
- This query **links each state's behavioral risk factors** to its **cancer incidence rate**.  
- Allows **analysis of lifestyle influences** on cancer cases.  
- Helps **visualize trends** in cancer incidence relative to **smoking and physical inactivity**.  

---


# 🌍 Environmental Factors vs. Cancer Incidence Query  

This query analyzes the relationship between **environmental factors** (such as **air pollution and CO₂ emissions**) and **cancer incidence rates** at the **state level**.  

---

## **📌 Input Filters:**  
- `cancer_type`: (int) Cancer Type ID (`"-"` for all).  
- `factor`: (string) **Environmental factor** to analyze (e.g., `air_quality_index`, `co2_emissions`).  

## **📌 Output Fields:**  
- `state`: State name.  
- `environmental_factor`: Selected **environmental factor value**.  
- `cancer_incidence_rate`: **Cancer incidence rate per 100 people** in the state.  

---

## 🏗️ **Query Template:**  
```sql
SELECT 
    s.name AS state,
    e.{factor} AS environmental_factor,
    incidence.incidence_rate AS cancer_incidence_rate
FROM 
    (SELECT 
        c.state_id,
        SUM(c.count) / NULLIF(d.total_population, 0) * 100 AS incidence_rate
     FROM 
        cancer_data c
     JOIN 
        demographics d ON c.state_id = d.state_id
     WHERE 
        c.is_alive = 1  -- Only incidence data
        {cancer_type_filter}
     GROUP BY c.state_id
    ) AS incidence
JOIN 
    states s ON incidence.state_id = s.id
JOIN 
    environmental e ON incidence.state_id = e.state_id
GROUP BY 
    s.name, e.{factor}, incidence.incidence_rate;
```
## Example Query
For cancer_type = 1 and factor = "air_quality_index":
```sql
SELECT 
    s.name AS state,
    e.air_quality_index AS environmental_factor,
    incidence.incidence_rate AS cancer_incidence_rate
FROM 
    (SELECT 
        c.state_id,
        SUM(c.count) / NULLIF(d.total_population, 0) * 100 AS incidence_rate
     FROM 
        cancer_data c
     JOIN 
        demographics d ON c.state_id = d.state_id
     WHERE 
        c.is_alive = 1  -- Only incidence data
        AND c.cancer_type_id = 1
     GROUP BY c.state_id
    ) AS incidence
JOIN 
    states s ON incidence.state_id = s.id
JOIN 
    environmental e ON incidence.state_id = e.state_id
GROUP BY 
    s.name, e.air_quality_index, incidence.incidence_rate;
```


---

## 🔍 **Explanation of Query Steps**  

### **1️⃣ Inner Query (`incidence`) - Calculating Cancer Incidence Rate**  

**📌 Purpose:**  
- This step **calculates the cancer incidence rate** for each state.  
- It **filters data** to include **only incidence cases** (`is_alive = 1`).  
- Optionally **filters by cancer type** (if provided).  

---

### 🧮 Incidence Rate Formula  
```sql
SUM(c.count) / NULLIF(d.total_population, 0) * 100
```
**⚙️ Breakdown:**  
- **Numerator (`SUM(c.count)`)** → **Total number of cancer cases** in each state.  
- **Denominator (`d.total_population`)** → **Total population** of the state.  
- **`NULLIF(d.total_population, 0)`** → Prevents **division by zero errors**.  
- **Multiplied by 100** → Expresses the result as a **percentage**.  
- **Groups results by `c.state_id`** → **Calculates incidence rates per state**.  

---

### **2️⃣ Outer Query - Merging Environmental Data**  

**📌 Purpose:**  
- This step **joins the incidence rate data** with **state information and environmental factors**.  
- The results are **grouped by state** for easier comparison.  

### 🔗 Joins:  
✔ `states` → Retrieves **state names**.  
✔ `environmental` → Merges **environmental factors** (e.g., `air_quality_index`, `co2_emissions`).  

### 📌 **Final Output:**  
- **State Name (`s.name`)** → Name of the state.  
- **Environmental Factor (`e.{factor}`)** → Selected environmental factor value.  
- **Cancer Incidence Rate (`incidence.incidence_rate`)** → Cancer incidence rate per 100 people.  

---

## 🎯 **Final Purpose**  
- This query **links each state's environmental factors** to its **cancer incidence rate**.  
- Allows **analysis of air pollution, CO₂ emissions, and cancer cases**.  
- Helps **visualize trends** in cancer incidence relative to **environmental exposure**.  

---