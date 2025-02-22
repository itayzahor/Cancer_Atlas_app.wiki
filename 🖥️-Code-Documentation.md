This section provides an **overview of the project's structure**, describing the **purpose and responsibilities** of each folder and file.  

---

# 📂 **Project Structure**  

The project is organized into **multiple folders**, each responsible for handling a **specific part of the application**, such as **database operations, user interaction, and visualization**.  

---

## 📂 **db Folder** (Database Operations)  

The `db` folder contains the **database-related code**, handling:  
✅ **Database connections**  
✅ **Query execution**  
✅ **Data operations**  

### **📌 Files & Responsibilities**  

🔹 **`db_connector.py`**  
✔ Handles the **connection** to the database.  
✔ Responsible for **executing SQL queries**.  
✔ Provides an **interface for all database interactions**.  

🔹 **`db_operations.py`**  
✔ Provides **utility functions** for **fetching and querying data**.  
✔ Calls the **`execute_query`** function from `db_connector.py`.  
✔ Executes **queries defined in query files** (`queries.py`, `insights_queries.py`).  

🔹 **`queries.py`**  
✔ Stores **reusable SQL queries** for **general application functionality**.  
✔ Includes **queries for generating the heatmap** and retrieving core data.  

🔹 **`insights_queries.py`**  
✔ Contains **SQL queries for generating insights and analysis**.  
✔ Includes queries analyzing:  
  - **Socioeconomic factors & cancer**  
  - **Risk factors & cancer**  
  - **Environmental conditions & cancer**  

---

## 🎨 **gui Folder** (User Interaction & Visualizations)  

The `gui` folder is responsible for **managing user interactions** and **presenting visualizations** of the data.  

### **📌 Files & Responsibilities**  

🔹 **`environmental_analysis.py`**  
✔ Handles **user filters and visualizations** related to **environmental factors** (e.g., **air quality, CO₂ emissions**).  

🔹 **`heatmap.py`**  
✔ Generates the **heatmap visualization**.  
✔ Processes **user-selected filters** and **executes the heatmap query**.  

🔹 **`risk_factors_analysis.py`**  
✔ **Analyzes the impact of behavioral risk factors** (e.g., **smoking, physical inactivity**) on cancer data.  
✔ **Presents results visually** using **interactive charts**.  

🔹 **`socioeconomic_analysis.py`**  
✔ Examines **socioeconomic disparities in cancer data**.  
✔ Filters data by **income, unemployment, and insurance rates**.  
✔ Generates **visual reports & insights**.  

---

## 📝 **Other Files**  

🔹 **`__init__.py`**  
✔ Initializes the **Flask application**.  
✔ Configures **session handling** and **Blueprint registration**.  
✔ Stores **server-side sessions** in the filesystem (expires when the browser is closed).  

🔹 **`home.py`**  
✔ Defines the **route for the app’s homepage** (`/cancer_atlas`).  
✔ Renders the **`home.html`** template as the **landing page**.  
✔ Implements a **Flask Blueprint (`home_bp`)** for **modular routing**.  

🔹 **`utilities.py`**  
✔ Provides **shared utility routes**.  
✔ Allows users to **download session-stored data as CSV**.  
✔ Dynamically generates CSV files from **session data**.  
✔ Handles **errors gracefully** (if the requested data is missing).  

🔹 **`run.py`**  
✔ **Entry point** for running the Flask application.  
✔ Initializes the **Flask app and routes**.  

---

## 🖼️ **templates Folder** (Frontend HTML Files)  

✔ Contains **HTML templates** used for rendering web pages.  
✔ Each template corresponds to a **specific feature** (e.g., heatmap, insights, socioeconomic analysis).  
✔ Uses **Flask’s templating system** to **dynamically populate pages with data**.  

---

## 🎨 **static Folder** (CSS & Styling)  

✔ Holds **static assets** like CSS files for styling the application.  
✔ Includes:  
  - **Shared styles (`shared.css`)**  
  - **Feature-specific styles (`insights.css`)**  
  - **General layout & design (`style.css`)**  

---
