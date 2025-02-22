## 📌 About the Data  
The data used in **Cancer Atlas** is sourced from **trusted government and academic organizations**. It integrates **cancer statistics, socioeconomic data, risk factors, environmental metrics, and demographic distributions** to provide a comprehensive research tool.

---

## 📁 Data Sources & Preprocessing  

### 🧬 Cancer Data  
**📌 Source:** [U.S. Cancer Statistics (CDC)](https://www.cdc.gov/united-states-cancer-statistics/dataviz/data-tables.html)  
- Uses the **"By Area"** table (fields: area, count, event type, race, sex, site, year).  
- Covers **98% of the U.S. population (1999-2021)**.  

#### 🔍 Purpose  
- Provides a foundation for analyzing **geographic disparities, incidence, and mortality trends**.  
- **Primary dataset** for all cancer-related cases in the app.  

#### ⚙️ Data Handling  
- **Column Removal:** Dropped irrelevant fields.  
- **Row Cleaning:**  
  - Removed invalid or aggregated values (`0`, `-`, `~`, `+`).  
  - Excluded **"All Cancer Sites Combined"** and **aggregated year ranges**.  
  - Combined **Washington D.C. and District of Columbia** to prevent duplication.  

- **Field Mapping:**  
  - `AREA → state_id`  
  - `RACE → race_id`  
  - `SITE → cancer_type_id`  
  - `EVENT_TYPE`:  
    - `0 = Mortality`  
    - `1 = Incidence`  
  - `SEX`:  
    - `0 = Male`  
    - `1 = Female`  

---

### 🎭 Races Table  
- Extracted unique race values from the **RACE** column in cancer data.  
- Standardized race names (e.g., `"Non-Hispanic White"` → `"White (Non-Hispanic)"`).  
- Assigned **unique race IDs** for database consistency.  

---

### 🩺 Cancer Types  
- Extracted unique cancer types from the **SITE** column.  
- Assigned **unique IDs** for use as foreign keys in the database.  

---

### 📍 States Table  
**📌 Source:** [GitHub Dataset](https://gist.github.com/CollectionOfAtoms/a68304810fa6c331fa997f9f08312408)  

#### ⚙️ Data Handling  
- **State Name Matching:** Extracted state names from cancer data and matched them with latitude/longitude.  
- **Standardized State IDs:** Ensures **correct mapping for visualizations and analysis**.  

---

### 💰 Socioeconomic Data  
**📌 Sources:** U.S. Census Bureau  
- [Unemployment Data (2023)](https://data.census.gov/table/ACSST1Y2023.S2301)  
- [Health Insurance Coverage (2023)](https://data.census.gov/table/ACSST1Y2023.S2701)  
- [Median Income (2023)](https://data.census.gov/table/ACSST1Y2023.S1901)  

#### ⚙️ Data Handling  
- **Column Standardization:** Mapped state names to `state_id`.  
- **Data Integration:** Cleaned & inserted into the `socioeconomic_data` table.  

---

### 🚬 Risk Factors Data  
**📌 Sources:** CDC  
- [Smoking Rates (2019)](https://www.cdc.gov/statesystem/cigaretteuseadult.html)  
- [Physical Inactivity (2017-2020)](https://www.cdc.gov/physical-activity/php/data/inactivity-maps.html)  

#### ⚙️ Data Handling  
- **Smoking Data:** Used `Data_Value` as smoking rate; assigned missing values by averaging other states.  
- **Inactivity Data:** Standardized using state names for compatibility.  
- **Merged both datasets** into `risk_factors` table.  

---

### 🌍 Environmental Data  
**📌 Sources:**  
- [Air Quality Index (2024, EPA)](https://www.epa.gov/outdoor-air-quality-data)  
- [CO₂ Emissions (2022, EIA)](https://www.eia.gov/environment/emissions/state/)  

#### ⚙️ Data Handling  
- Used **Median AQI** for robust air quality representation.  
- Calculated **state-level AQI averages** from county data.  
- Standardized `state_id` mappings for **CO₂ emissions per capita**.  

---

### 👥 Demographics Data  
**📌 Source:** [U.S. Census Bureau (2023)](https://data.census.gov/table/ACSDP1Y2023.DP05)  

- Includes **total population, gender-specific counts, and race-specific populations**.  
- Mapped state names to `state_id`.  
- Extracted fields for **consistency with cancer dataset**.  

---

# 🔗 Interaction With The Database  

## ⚙️ Database Structure & Query Execution  

The **Cancer Atlas** application follows a **modular approach** for handling database interactions, ensuring maintainability and efficiency.  

---

## 🔹 How Queries Are Structured  

### 🛠️ Query Building  
- Queries are **dynamically constructed** in:  
  - `queries.py` (Standard queries for data retrieval).  
  - `insights_queries.py` (Queries for analytical insights).  

---

### 📡 Query Execution  
- **Centralized in** `db_connector.py`:  
  - `get_db_connection()`: Establishes **database connection** and returns a cursor.  
  - `execute_query()`: Runs SQL queries and fetches results.  

---

### 📊 Data Handling & Processing  
- **Results are processed** in `db_operations.py`, which includes:  
  - Utility functions like `get_cancer_types()`.  
  - Formatting and augmenting retrieved data **before passing it to the application**.  

- **Integration with the GUI:**  
  - GUI modules retrieve data via `db_operations.py`.  
  - The GUI **validates results** (e.g., handling `None` values).  

---

## 📌 Why This Structure?  
✔ **Modularity** – Separation of concerns for easy debugging & updates.  
✔ **Efficiency** – Optimized query execution to prevent bottlenecks.  
✔ **Reliability** – Ensures valid data retrieval & error handling.  

---

✅ **Next Steps:**  
- 🔍 [Schema Overview](https://github.com/your-repo/wiki/Schema) – Learn about the database structure.  
- 📊 [Heatmap & Filtering](https://github.com/your-repo/wiki/How-It-Works) – Understand how data is visualized.  
- 🚀 [Insights & Correlations](https://github.com/your-repo/wiki/Insights) – Explore real-world trends.  

---
💡 **Need help?** Open an issue or check our [Wiki Home](https://github.com/your-repo/wiki).  
