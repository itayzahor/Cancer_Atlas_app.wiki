Welcome to the Cancer_Atlas_app wiki!

# About The Data
The data utilized in the Cancer Atlas app is sourced from reliable government and academic organizations. Below is an overview of the datasets and their significance:

### Cancer Data
Source: U.S. Cancer Statistics Data Visualizations Tool, provided by the CDC.
https://www.cdc.gov/united-states-cancer-statistics/dataviz/data-tables.html
The "By Area" table was used, which includes fields such as area, count, event type, race, sex, site, and year.
Data covers over 98% of the U.S. population from 1999 to 2021.

Purpose:
This dataset serves as a foundation for analyzing geographic disparities and understanding cancer incidence and mortality trends. It is the basis of our site and where we draw all the cancer cases from.

Data Handling: 
To ensure the Cancer Atlas app uses accurate and clean data, we performed the following data preprocessing steps on the cancer dataset:

Column Removal:
Removed unnecessary columns that were not relevant to our analysis or visualizations.

Row Cleaning:

Deleted rows where the count field contained invalid values such as 0, -, ~, or +, as these typically represent low or unreliable case counts.
Excluded rows where SITE was labeled as "All Cancer Sites Combined," RACE was "ALL RACES," or other rows that presented aggregated data.
Removed rows where YEAR represented aggregated time ranges, such as "2018–2022" or "2017–2021," to focus on annual data.
Removed rows for Washington D.C., as the dataset already included data for the District of Columbia.
Combined the data for Washington D.C. with the District of Columbia to avoid duplication.
Note: This adjustment may explain why the District of Columbia appears unusual in some visualizations.

Field Mapping:

Standardized column values to ensure consistency:
AREA was replaced with state_id.
RACE was replaced with race_id.
SITE was replaced with cancer_type_id.
EVENT_TYPE was replaced with numeric values:
0 for Mortality.
1 for Incidence.
SEX was replaced with numeric values:
0 for Male.
1 for Female.

### Races Table
Created a races table by extracting unique values from the RACE column in the cancer dataset.
Corrected race names to make them more understandable and user-friendly. For example:
Changed "Non-Hispanic White" to "White (Non-Hispanic)."
Each race was assigned a unique ID for consistent referencing.


### Cancer Types
Created a cancer_types table by extracting unique values from the SITE column in the cancer dataset.
Assigned a unique ID to each cancer type for use as a foreign key in other tables.

### States
Sources: GitHub repository https://gist.github.com/CollectionOfAtoms/a68304810fa6c331fa997f9f08312408
U.S. States with Latitude and Longitude.
This dataset includes:
State Names (e.g., "Alabama")
State Abbreviations (e.g., "AL")
Latitude and Longitude coordinates for each state

Purpose:
The states table serves two main purposes:

State Abbreviations, Latitude, and Longitude:
These variables are used for accurate geographic visualizations in the app, ensuring that data is mapped correctly to U.S. states in the heatmap.

State IDs and Names:
These form the basis for state-level analysis, supporting consistent and efficient data organization throughout the Cancer Atlas app.

Data Handling:
Extracting Distinct State Names from the cancer_data table to ensure compatibility with the cancer dataset.

Each state was assigned a unique ID, which serves as a primary key for integration with other tables in the database.

Joined the dataset from GitHub with the distinct state names extracted from cancer_data, using the state name as the matching field.


### Socioeconomic Data
Sources: U.S. Census Bureau datasets, including:
https://data.census.gov/table/ACSST1Y2023.S2301?q=Employment%20&g=010XX00US$0400000&moe=false
Employment Data (2023 ACS): Provides unemployment rates for population over 16 years for each state.

Health Insurance Data (2023 ACS):
https://data.census.gov/table/ACSST1Y2023.S2701?t=Health%20Insurance&g=010XX00US$0400000&moe=false&tp=false
Reports the percentage of insured individuals by state.

Median Income Data (2023 ACS): 
https://data.census.gov/table/ACSST1Y2023.S1901?q=median%20income%20by%20state&g=010XX00US$0400000&moe=false
Offers median income statistics for each state.

Purpose:
Combining unemployment rates, insurance coverage, and income levels allows for the exploration of socioeconomic factors influencing cancer outcomes.

Data Handling: 
Column Transformation

Transformed specific columns into standardized formats. For instance, the column Alabama!!Unemployment rate!!Estimate was mapped to its corresponding state_id to align with the database schema.

Data Integration

The cleaned and transformed data was then inserted into the socioeconomic_data table in the database. This ensured the data was readily accessible for querying and analysis.


### Risk Factors Data
Source: CDC datasets, including:
Cigarette Usage Among Adults (2019): https://www.cdc.gov/statesystem/cigaretteuseadult.html
State-level estimates of adult smoking rates.
Note: This dataset is less robust as it is drawn from relatively small sample sizes.

Physical Inactivity Prevalence (2017–2020): https://www.cdc.gov/physical-activity/php/data/inactivity-maps.html
Prevalence rates of physical inactivity by state.
Prevalence  is defined as the percentage of adults who report not engaging in leisure-time physical activity.

Purpose:
Analyzing these behavioral risk factors provides insights into how lifestyle choices influence cancer incidence and disparities. Specifically:

Smoking Rates: Help identify correlations between smoking prevalence and cancer outcomes.
Physical Inactivity Rates: Offer insights into health risks related to lifestyle and their potential link to cancer incidence.


Data Handling:

Smoking Rates:
Used the Data_Value field (e.g., "20.2" for Alabama) as the smoking rate for each state.
Deleted other rows, including confidence limits and sample size, to focus on the core data.
Assigned a unique state_id to each smoking rate by joining the smoking data with the states table using the state name.

Handling Missing Data:
New Jersey was missing from the dataset, so its smoking rate was assigned the average value of the other states.


Physical Inactivity:
Assigned a unique state_id by joining the inactivity data with the states table using the state name.

Eventually, We combined the tables.

### Environmental Data
Source: https://www.epa.gov/outdoor-air-quality-data
Air Quality Index (AQI)(2024): EPA-provided data on daily AQI readings, averaged at the state level.

CO2 Emissions (2022): https://www.eia.gov/environment/emissions/state/
 State-level metric tons of energy-related carbon dioxide (CO2) emissions per capita from the U.S. Energy Information Administration.


Purpose:
These metrics help investigate environmental quality and its potential links to cancer incidence.
AQI: Represents air quality conditions, highlighting states with higher pollution levels.
CO2 Emissions: Reflects energy consumption patterns and environmental footprints, offering insights into long-term health risks.

Data handling:
 
Air Quality Index (AQI)
Focused on the Median AQI field, which provides a robust representation of typical air quality while minimizing the influence of outliers.
Calculated the average of the Median AQI values for all counties within each state to derive state-level AQI data.
Assigned a unique state_id to each state by joining the AQI data with the states table using the state name.

CO2 Emissions
Assigned a unique state_id to each state by joining the CO2 emissions data with the states table using the state name.

Eventually, We combined the tables.

### Demographics Data
Source: Demographics Table (2023 ACS).
https://data.census.gov/table/ACSDP1Y2023.DP05?q=race%20and%20gender%20rates%20by%20state&t=Populations%20and%20People
Includes state-level statistics on:
Total population
Male and female populations
Race-specific population counts

Purpose:
Demographics data ensures accurate rate calculations by aligning cancer data with population filters (e.g., race or gender). This supports more precise analysis of disparities and trends in cancer outcomes.

Data Handling:
Included only the races available in the cancer_data table for consistency with the cancer dataset.
Retained fields for: Total population, Male and female populations and Race-specific populations (e.g., White, Black or African American, Asian, Hispanic)
Processed labels such as "Alabama!!Estimate" into a clean format by extracting the state name and assigning a corresponding state_id using the states table.

