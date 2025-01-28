The application follows a modular approach for database interactions, ensuring clarity and maintainability. The responsibilities for building and executing queries, as well as handling results, are divided across specific files:

Building Queries: The queries are built in queries.py and insights_queries.py. These files store reusable SQL query functions, which dynamically construct queries based on parameters. 

Executing Queries: Query execution is centralized in db_connector.py. 
It provides two main functions:
get_db_connection: Establishes a connection to the database and returns a connection object and cursor.
execute_query: Executes SQL queries passed as functions from the query files and fetches the results.

Handling Results:
The db_operations.py file is responsible for processing the raw results returned by execute_query. 
It contains utility functions like get_cancer_types, which:
Call query functions from queries.py.
Use execute_query to run the query and fetch results.
Format or augment the data before passing it to the application.
Integration with the GUI:
The GUI modules call the utility functions in db_operations.py to retrieve data for visualizations. While most data handling is done in db_operations.py, the GUI is responsible for ensuring data validity. Specifically, the GUI checks if the retrieved data is None to handle errors gracefully, as this is critical for applications relying on dynamic visualizations.

This structure ensures a clear separation of responsibilities: query construction is centralized, execution is abstracted, and results are formatted before use. It simplifies code maintenance and ensures reliability in database interactions.

