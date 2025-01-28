# Queries
## Fetch Cancer Types
“””
SELECT id, name 
FROM cancer_types 
ORDER BY name;
“””
Purpose:
This query retrieves all the available cancer types from the cancer_types table, sorted alphabetically.
It is used to populate dropdown menus in the app where users can filter or select specific cancer types.

## Fetch Races
“””
SELECT id, name 
FROM races 
ORDER BY name;
“””
Purpose:
This query retrieves all the race categories from the races table, sorted alphabetically.
It is used to populate dropdown menus in the app, allowing users to filter or analyze data based on specific racial groups.

## Fetch Years
“””
SELECT DISTINCT year 
FROM cancer_data 
ORDER BY year;
“””

Purpose:
This query retrieves all the distinct years from the cancer_data table, sorted in ascending order.
It is used to populate dropdown menus in the app, enabling users to filter data or analyses by specific years.



## Construct Heatmap
The query is so complex because we wanted the calculations to be on the server and not 
in the code itself. That is why this query is a nightmare to read.
Input:

### Filters: default is “-” for the All option.
cancer_type: (int) ID of the cancer type or “-” for all cancer types.
year: (int) Year to filter data.
is_female: (string) Gender filter (1 for Female, 0 for Male, or "-" for all genders).
is_alive: (string) Filter for incidence or mortality (1 for Incidence, 0 for Mortality, or "-" for both).
race_id: (int) Race ID or “-” for all races.

### Advanced filters: in case of None received then there is no limit.
unemployement_min, unemployement_max: (float) Range for unemployment rate.
median_min, median_max: (int) Range for median income.
insurance_min, insurance_max: (float) Range for insurance rate.
inactivity_min, inactivity_max: (float) Range for inactivity rate.
cigarette_min, cigarette_max: (float) Range for cigarette use rate.
aqi_min, aqi_max: (float) Range for air quality index.
co2_min, co2_max: (float) Range for CO2 emissions.


### Output:

name: (string) Name of the state.
abbreviation: (string) State abbreviation (used for the map).
latitude: (float) Latitude of the state (used for the map).
longitude: (float) Longitude of the state (used for the map).
total_count: (int) Total cases or deaths in the state.
filtered_population: (float) Subset of the population based on filters.
rate: (float) Percentage of total cases relative to the filtered population.
normalized_rate: (float) Standardized rate (between 0 and 1) for visual comparison in the heatmap.


### Template Query:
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
### Example Query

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


### Explanation

base_data CTE:

Purpose:
This is the first step of the query, where we gather raw data by combining states with other relevant tables (cancer_data, demographics, socioeconomic_data, risk_factors, and environmental).
It calculates:
total_count: The total number of cancer cases or deaths for each state based on the filters provided.
filtered_population: A dynamically calculated subset of the state population, based on race and gender filters.

Joins:
states is joined with:
cancer_data (to get case counts).
demographics (to calculate population by race and gender).
socioeconomic_data (for unemployment, income, and insurance).
risk_factors (for inactivity and smoking rates).
environmental (for air quality and CO2 emissions).


Filters:
The query applies filters for:
Cancer Data: Filters like cancer type, year, gender, survival status, and race.
Socioeconomic Factors: E.g., unemployment rate, median income, insurance rate.
Risk Factors: E.g., inactivity and cigarette use rates.
Environmental Factors: E.g., air quality index (AQI) and CO2 emissions.
Calculations:
filtered_population:
Formula:
{race_population} * (d.gender_population / NULLIF(d.total_population, 0))
Explanation:
race_population is selected dynamically based on the race filter.
If a gender filter is applied (is_female), the population is further adjusted based on the gender ratio.
NULLIF ensures no division by zero.

Results:
This step aggregates and prepares the foundational data, which will later be used to calculate cancer rates and normalized values.

rate_data CTE:

Purpose:
This CTE calculates the cancer rate for each state.
The cancer rate represents the percentage of cancer cases relative to the filtered population.

Rate Formula:
ROUND(
    CASE
        WHEN total_count > 0 AND filtered_population > 0 THEN
            (total_count / filtered_population) * 100
        ELSE 0
    END, 2
) AS rate

Explanation:
total_count: The total number of cancer cases or deaths in the state.
filtered_population: The relevant subset of the population (adjusted by race and gender).
The rate is expressed as a percentage.
If either total_count or filtered_population is 0, the rate defaults to 0 to prevent invalid calculations.

Results:
This step derives the cancer rate for each state, providing a core metric for the heatmap.




final_data CTE:

Purpose:
This CTE normalizes the cancer rate for each state, scaling it to a range of 0 to 1 for better comparison.

Normalization Formula:

CASE 
    WHEN rate_bounds.max_rate > rate_bounds.min_rate THEN 
        (rate_data.rate - rate_bounds.min_rate) / (rate_bounds.max_rate - rate_bounds.min_rate)
    ELSE 0
END AS normalized_rate

Explanation:
rate_bounds.max_rate and rate_bounds.min_rate are the highest and lowest cancer rates across all states.
Normalization ensures all rates are scaled between 0 and 1, enabling intuitive visual representation on the heatmap.
If all rates are equal (max_rate = min_rate), the normalized value defaults to 0.

Results:
This step prepares the data for visualization, ensuring consistent scaling across different filters.


Summary:
base_data: Gathers and aggregates raw data, calculates filtered population.
rate_data: Calculates the cancer rate as a percentage of the filtered population.
final_data: Normalizes the cancer rate for visualization.

The query is so complex because we wanted the calculations to be on the server and not 
in the code itself. That is why this query is a nightmare to read.



## Socioeconomic_vs_mortality

### Input:
cancer_type: The type of cancer to filter by. If "-" is provided, no filter is applied, and all cancer types are included.
factor: A column name from the socioeconomic_data table (e.g., median_income, unemployment_rate). Determines which socioeconomic factor to analyze in relation to cancer mortality rates.

### Output:
Fields Returned:
state: The name of the state (from states.name).
socioeconomic_factor: The value of the specified socioeconomic factor for the state (from socioeconomic_data).
mortality_rate: The calculated mortality rate per 100 people in the state.


### Template Query:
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

### Example Query: 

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
### Explanation:

Inner Query (mortality):
Calculates the cancer mortality rate for each state.
Filters data to include only records where is_alive = 0 (mortality data).
Optionally filters by cancer_type (if provided).

mortality_rate:
SUM(c.count) / NULLIF(d.total_population, 0) * 100
Numerator (SUM(c.count)): Total cancer deaths for the state.
Denominator (d.total_population): Total state population.
NULLIF: Prevents division by zero if total_population is 0.
The result is multiplied by 100 to express the rate as a percentage.
Groups results by c.state_id to calculate mortality rates per state.



Outer Query:
Joins the mortality data with:
states (to get state names).
socioeconomic_data (to get the specified socioeconomic factor).
Groups results by state, socioeconomic_factor, and mortality_rate to ensure unique rows.

Purpose:
Returns a dataset that links the state’s socioeconomic factor to its cancer mortality rate.

## risk_factors_vs_incidence

### Input:
cancer_type: The type of cancer to filter by. If "-" is provided, all cancer types are included.
factor: A column name from the risk_factors table (e.g., inactivity_rate, cigarette_use_rate).
Determines the specific risk factor to analyze in relation to cancer incidence rates.

### Output:
state: The name of the state (states.name).
risk_factor: The value of the specified risk factor for the state (risk_factors.{factor}).
cancer_incidence_rate: The calculated cancer incidence rate per 100 people in the state.
### Template Query:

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
### Example Query:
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


### Explanation:

Inner Query (incidence):
Calculates the cancer incidence rate for each state.
Filters for cancer cases where is_alive = 1 (indicating incidence data, not mortality).
Optionally filters by a specific cancer type if cancer_type is provided.

Incidence Rate Formula:
SUM(c.count) / NULLIF(d.total_population, 0) * 100
Numerator (SUM(c.count)): Total cancer cases for the state.
Denominator (d.total_population): Total state population.
NULLIF: Prevents division by zero if total_population is 0.
The result is expressed as a percentage by multiplying by 100.
Groups results by c.state_id to calculate incidence rates per state.




Outer Query:
Joins the incidence data with:
states (to get state names).
risk_factors (to get the specified risk factor value for the state).
Groups results by state, risk_factor, and incidence_rate to ensure unique rows.

Purpose:
Returns a dataset that links the state’s risk factor values to its cancer incidence rates.
Dynamic Filters:


## environmental_vs_incidence

### Input:
cancer_type: Specifies the type of cancer to filter by. If "-" is provided, the query includes all cancer types.
factor: A column name from the environmental table (e.g., air_quality_index, co2_emissions).Determines the environmental factor to analyze in relation to cancer incidence rates.

### Output:
state: The name of the state (states.name).
environmental_factor: The value of the specified environmental factor for the state (environmental.{factor}).
cancer_incidence_rate: The calculated cancer incidence rate per 100 people in the state.


### Template Query:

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

### Example Query
For cancer_type = 1 and factor = "air_quality_index":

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


### Explanation:
Inner Query (incidence):
Calculates the cancer incidence rate for each state.
Filters data for cases where is_alive = 1 (indicating incidence data, not mortality).
Optionally filters by a specific cancer type (cancer_type), if provided.

Incidence Rate Formula:
SUM(c.count) / NULLIF(d.total_population, 0) * 100
Numerator (SUM(c.count)): Total cancer cases for the state.
Denominator (d.total_population): Total state population.
NULLIF: Prevents division by zero if total_population is 0.
The result is multiplied by 100 to express as a percentage.
Groups results by c.state_id to calculate incidence rates for each state.


Outer Query:
Joins the incidence data with:
states (to get state names).
environmental (to get the value of the specified environmental factor for each state).
Groups the final results by state, environmental_factor, and incidence_rate to ensure unique rows.

Purpose:
Returns a clean dataset that links the state’s environmental factor values to its cancer incidence rates.
