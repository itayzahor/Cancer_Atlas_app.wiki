# Code Documentation
This section provides an overview of the project's structure, describing the purpose and responsibilities of folders and files.
## db Folder
The db folder contains the database-related code responsible for connecting to the database, executing queries, and managing data operations. Below is a detailed explanation of the files and their roles:

db_connector.py
Handles the connection to the database and executes queries.
Responsible for all direct interactions with the database.

db_operations.py
Provides utility functions to perform database operations like fetching and querying data.
Calls the execute_query function from db_connector.py and executes queries defined in the query files.

queries.py
Stores reusable SQL queries for general application functionality, including the heatmap query.

insights_queries.py
Contains SQL queries designed for generating insights and analysis.
Includes queries that analyze relationships between socioeconomic factors, risk factors, environmental conditions, and cancer data.

## gui Folder

The gui folder is responsible for managing user interactions and presenting visualizations of the data. Each file corresponds to a specific analytical feature, handling user filters and rendering the appropriate analysis or visualization. Below is a brief explanation of the files and their roles:

environmental_analysis.py
Handles user filters and visualizations related to environmental factors, such as air quality and CO2 emissions.

heatmap.py
Generates the heatmap visualization by processing user-selected filters and executing the heatmap query.

risk_factors_analysis.py
Analyzes the impact of behavioral risk factors (e.g., smoking, physical inactivity) on cancer data and presents the results visually.

socioeconomic_analysis.py
Examines socioeconomic disparities in cancer data based on user-provided filters like income, unemployment, and insurance rates.
## Other files
__init__.py
 Initializes the Flask application, configures session handling, and registers Blueprints for different app modules.
Configures server-side session storage using Flask-Session. Sessions are stored in the filesystem and expire when the browser is closed.


home.py
Defines the route for the app's homepage using the /cancer_atlas endpoint.
Renders the home.html template as the app's landing page.
Implements a Flask Blueprint (home_bp) for modular route organization.

utilities.py
Provides shared utility routes for the app.
Allows users to download session-stored data as a CSV file.
Dynamically generates the CSV file from session data identified by a data_key query parameter.
Handles errors if the data_key is missing or no data is available.

run.py
Serves as the entry point for running the Flask application.

templates Folder
Contains the HTML templates used for rendering the web pages in the app. Each template corresponds to a specific feature or page, such as the heatmap, socioeconomic analysis, or risk calculator. Templates follow Flask’s templating system and are dynamically populated with data from the backend.

static Folder
Holds static assets like CSS files for styling the app’s pages. The folder includes shared styles (shared.css), feature-specific styles (e.g., insights.css), and the general layout style (style.css).
