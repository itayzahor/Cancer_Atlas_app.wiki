# Scheme

![EER diagram](../blob/main/cancer_atlas_EER_diagram.png?raw=true)


## Schema Documentation

### cancer_data
Primary Key (PK):
id: A unique identifier for each record.

Foreign Keys (FKs):
state_id: → states.id.
race_id:→ races.id.
cancer_type_id: → cancer_types.id.

Fields:
id (int unsigned): A unique identifier for the record (auto-incremented, not nullable, unique).
state_id (tinyint unsigned): The ID of the state (foreign key, not nullable).
count (int unsigned): The number of cases or deaths recorded (not nullable).
is_alive (bit(1)): Indicates the event type (0 = Mortality, 1 = Incidence; not nullable).
race_id (tinyint unsigned): The ID of the race (foreign key, not nullable).
is_female (bit(1)): Indicates gender (0 = Male, 1 = Female; not nullable).
cancer_type_id (tinyint unsigned): The ID of the cancer type (foreign key, not nullable).
year (year): The year the record corresponds to (not nullable).

### races
Primary Key (PK):
id: A unique identifier for each race.

Fields:
id (tinyint unsigned): A unique identifier for the race (auto-incremented, not nullable, unique).
name (varchar(100)): The name of the race (unique, not nullable).

### cancer_types
Primary Key (PK):
id: A unique identifier for each cancer type.

Fields:
id (tinyint unsigned): A unique identifier for the cancer type (auto-incremented,unique , not nullable).
name (varchar(100)): The name of the cancer type (unique, not nullable).

### states
Primary Key (PK):
id: A unique identifier for each state.

Fields:
id (tinyint unsigned): A unique identifier for the state (auto-incremented, not nullable, unique).
name (varchar(50)): The full name of the state (unique, not nullable).
abbreviation (varchar(2)): The state abbreviation (unique, not nullable).
latitude (decimal(10,7)): The latitude coordinate of the state (not nullable).
longitude (decimal(10,7)): The longitude coordinate of the state (not nullable).

### socioeconomic_data
Primary Key (PK):
state_id: A unique identifier for each state.

Foreign Keys (FKs):
state_id: → states.id.

Fields:
state_id (tinyint unsigned): The ID of the state (foreign key, not nullable, unique).
unemployment_rate (decimal(5,2) unsigned): The unemployment rate in the state for people over 16 (not nullable).
median_income (int unsigned): The median income in the state (not nullable).
insurance_rate (decimal(5,2) unsigned): The percentage of insured individuals in the state (not nullable).

### risk_factors
Primary Key (PK):
state_id: A unique identifier for each state.

Foreign Keys (FKs):
state_id: → states.id.

Fields:
state_id (tinyint unsigned): The ID of the state (foreign key, not nullable, unique).
inactivity_rate (decimal(5,2) unsigned): The percentage of adults reporting no leisure-time physical activity (not nullable).
cigarette_use_rate (decimal(5,2) unsigned): The percentage of adults reporting cigarette use (not nullable).


### environmental
Primary Key (PK):
state_id: A unique identifier for each state.

Foreign Keys (FKs):
state_id: → states.id.

Fields:
state_id (tinyint unsigned): The ID of the state (foreign key, not nullable, unique).
air_quality_index (decimal(5,2) unsigned): The median AQI (Air quality index) value for the state (not nullable).
co2_emissions (decimal(5,2) unsigned):  metric tons of energy-related carbon dioxide (CO2) emissions per capita (not nullable).

### demographics
Primary Key (PK):
state_id: A unique identifier for each state.

Foreign Keys (FKs):
state_id: → states.id.

Fields:
state_id (tinyint unsigned): The ID of the state (foreign key, not nullable, unique).
total_population (int unsigned): Total population in the state (not nullable).
male_population (int unsigned): Male population in the state (not nullable).
female_population (int unsigned): Female population in the state (not nullable).
white_population (int unsigned): White population in the state (not nullable).
black_population (int unsigned): Black or African American population in the state (not nullable).
asian_population (int unsigned): Asian population in the state (not nullable).
hispanic_population (int unsigned): Hispanic population in the state (not nullable).
native_pacific_population (int unsigned): Native Hawaiian or Pacific Islander population in the state (not nullable).







### Indexes

Automatically Generated Indexes:
These indexes are created by MySQL automatically when defining primary keys, foreign keys, and unique constraints. Their purpose is to:

Primary Keys (PRIMARY): Ensure each record in the table is uniquely identifiable and enable fast lookups.
Foreign Keys (fk_...): Support relationships between tables by indexing the referencing columns.
Unique Constraints (..._UNIQUE): Prevent duplicate entries in columns that must contain unique values.

cancer_data:
PRIMARY: Index on id.
fk_cancer_races: Index on race_id.
fk_cancer_types: Index on cancer_type_id.
fk_states: Index on state_id.

races
PRIMARY: Index on id.

states
PRIMARY: Index on id.

cancer_types:
PRIMARY: Index on id.

demographics:
PRIMARY: Index on state_id (links to the states table).

environmental
PRIMARY: Index on state_id (links to the states table).

risk_factors
PRIMARY: Index on state_id (links to the states table).

socioeconomic_data
PRIMARY: Index on state_id (links to the states table).

Manually Created Indexes
These indexes were specifically added to optimize query performance for frequently used filters or joins. By targeting key query patterns, these indexes enhance the efficiency of data retrieval operations.

idx_cancer_data_composite
Type: Composite Index
Columns: is_alive, cancer_type_id, state_id
Purpose:
Optimizes the performance of queries used in key analyses within the app, Such as
Socio Economic Impact Analysis, Environmental Impact Analysis, Risk Factors Impact Analysis.
Because, it first filters by the is_alive status (e.g., mortality or incidence) used in all of them.
Then filters by cancer_type_id when a specific cancer type is selected.
And in the end, assists in the GROUP BY state_id to complete the analysis.


idx_cancer_data_year
Type: Single-Column Index
Column: year
Purpose:
Improves the performance of queries fetching distinct years from the cancer data, such as populating the years dropdown for filtering or reports.

