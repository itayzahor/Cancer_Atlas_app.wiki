## 📌 Schema Overview  
The **Cancer Atlas** database schema organizes key datasets such as **cancer cases, socioeconomic data, environmental factors, risk factors, and demographics**. The structure ensures **efficient querying, analysis, and visualization** of cancer-related data.

---

## 🗺️ Entity-Relationship Diagram (EER)  
![EER diagram](../blob/main/cancer_atlas_EER_diagram.png?raw=true)

---

## 📂 Schema Documentation  

### 🏥 **cancer_data**  
**Primary Key (PK):**  
- `id` – Unique identifier for each record.  

**Foreign Keys (FKs):**  
- `state_id` → **states.id**  
- `race_id` → **races.id**  
- `cancer_type_id` → **cancer_types.id**  

**Fields:**  
- `id` (`int unsigned`) – Unique auto-incremented record ID.  
- `state_id` (`tinyint unsigned`) – ID of the state (foreign key).  
- `count` (`int unsigned`) – Number of cases or deaths.  
- `is_alive` (`bit(1)`) – Event type (0 = Mortality, 1 = Incidence).  
- `race_id` (`tinyint unsigned`) – ID of the race (foreign key).  
- `is_female` (`bit(1)`) – Gender (0 = Male, 1 = Female).  
- `cancer_type_id` (`tinyint unsigned`) – ID of the cancer type (foreign key).  
- `year` (`year`) – Year the record corresponds to.  

---

### 🎭 **races**  
**Primary Key (PK):**  
- `id` – Unique identifier for each race.  

**Fields:**  
- `id` (`tinyint unsigned`) – Unique auto-incremented race ID.  
- `name` (`varchar(100)`) – Name of the race (unique).  

---

### 🩺 **cancer_types**  
**Primary Key (PK):**  
- `id` – Unique identifier for each cancer type.  

**Fields:**  
- `id` (`tinyint unsigned`) – Unique auto-incremented cancer type ID.  
- `name` (`varchar(100)`) – Name of the cancer type (unique).  

---

### 📍 **states**  
**Primary Key (PK):**  
- `id` – Unique identifier for each state.  

**Fields:**  
- `id` (`tinyint unsigned`) – Unique auto-incremented state ID.  
- `name` (`varchar(50)`) – Full name of the state (unique).  
- `abbreviation` (`varchar(2)`) – State abbreviation (unique).  
- `latitude` (`decimal(10,7)`) – Latitude coordinate of the state.  
- `longitude` (`decimal(10,7)`) – Longitude coordinate of the state.  

---

### 💰 **socioeconomic_data**  
**Primary Key (PK):**  
- `state_id` – Unique identifier for each state.  

**Foreign Keys (FKs):**  
- `state_id` → **states.id**  

**Fields:**  
- `state_id` (`tinyint unsigned`) – ID of the state (foreign key).  
- `unemployment_rate` (`decimal(5,2) unsigned`) – Unemployment rate (%).  
- `median_income` (`int unsigned`) – Median income of the state.  
- `insurance_rate` (`decimal(5,2) unsigned`) – Percentage of insured individuals.  

---

### 🚬 **risk_factors**  
**Primary Key (PK):**  
- `state_id` – Unique identifier for each state.  

**Foreign Keys (FKs):**  
- `state_id` → **states.id**  

**Fields:**  
- `state_id` (`tinyint unsigned`) – ID of the state (foreign key).  
- `inactivity_rate` (`decimal(5,2) unsigned`) – Percentage of inactive adults.  
- `cigarette_use_rate` (`decimal(5,2) unsigned`) – Percentage of adult smokers.  

---

### 🌍 **environmental**  
**Primary Key (PK):**  
- `state_id` – Unique identifier for each state.  

**Foreign Keys (FKs):**  
- `state_id` → **states.id**  

**Fields:**  
- `state_id` (`tinyint unsigned`) – ID of the state (foreign key).  
- `air_quality_index` (`decimal(5,2) unsigned`) – Median AQI value.  
- `co2_emissions` (`decimal(5,2) unsigned`) – Per capita CO₂ emissions (metric tons).  

---

### 👥 **demographics**  
**Primary Key (PK):**  
- `state_id` – Unique identifier for each state.  

**Foreign Keys (FKs):**  
- `state_id` → **states.id**  

**Fields:**  
- `state_id` (`tinyint unsigned`) – ID of the state (foreign key).  
- `total_population` (`int unsigned`) – Total population.  
- `male_population` (`int unsigned`) – Male population.  
- `female_population` (`int unsigned`) – Female population.  
- `white_population` (`int unsigned`) – White population.  
- `black_population` (`int unsigned`) – Black population.  
- `asian_population` (`int unsigned`) – Asian population.  
- `hispanic_population` (`int unsigned`) – Hispanic population.  
- `native_pacific_population` (`int unsigned`) – Native Hawaiian or Pacific Islander population.  

---

## 📌 Indexes  

### 🔹 **Automatically Generated Indexes**  
These indexes are created by MySQL to optimize data retrieval:  

#### **cancer_data:**  
- `PRIMARY` – Index on `id`.  
- `fk_cancer_races` – Index on `race_id`.  
- `fk_cancer_types` – Index on `cancer_type_id`.  
- `fk_states` – Index on `state_id`.  

#### **Other Tables:**  
- **races:** `PRIMARY` (Index on `id`).  
- **states:** `PRIMARY` (Index on `id`).  
- **cancer_types:** `PRIMARY` (Index on `id`).  
- **demographics, environmental, risk_factors, socioeconomic_data:** `PRIMARY` (Index on `state_id`).  

---

### 🔹 **Manually Created Indexes**  
These indexes were added to **optimize query performance**:  

#### **idx_cancer_data_composite**  
- **Type:** Composite Index  
- **Columns:** `is_alive, cancer_type_id, state_id`  
- **Purpose:**  
  - Optimizes queries analyzing cancer **incidence & mortality**.  
  - Speeds up **socioeconomic, environmental, and risk factor** impact queries.  
  - Improves **GROUP BY state_id** operations.  

#### **idx_cancer_data_year**  
- **Type:** Single-Column Index  
- **Column:** `year`  
- **Purpose:**  
  - Enhances performance for queries fetching **distinct years**.  
  - Used for populating **year selection filters** in the UI.  

---

✅ **Next Steps:**  
- 🔍 [Interaction with the Database](https://github.com/your-repo/wiki/Database-Interaction) – Learn how queries are executed.  
- 📊 [Heatmap & Filtering](https://github.com/your-repo/wiki/How-It-Works) – Understand how data is visualized.  
- 🚀 [Insights & Correlations](https://github.com/your-repo/wiki/Insights) – Explore real-world trends.  

---
💡 **Need help?** Open an issue or check our [Wiki Home](https://github.com/your-repo/wiki).  
