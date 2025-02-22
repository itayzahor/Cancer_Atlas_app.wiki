## 📌 Prerequisites  
Before you begin, ensure that your system has the following installed:  

- 🐍 Python 3  
- 📦 pip (Python’s package manager)  
- 🗄️ MySQL Server  

---

## ⚙️ Installation Steps  

### 1️⃣ Clone the Repository  
Clone the repository to your local machine:  

`git clone https://github.com/itayzahor/Cancer_Atlas_app.git cd Cancer_Atlas_app`

---

### 2️⃣ Create a Virtual Environment (Optional but Recommended)  
It’s best to use a virtual environment to manage dependencies:  

`python -m venv venv`


### 3️⃣ Activate the Virtual Environment (Optional)  
- **Windows:**  

`.\venv\Scripts\activate`


- **Linux/macOS:**  

`source venv/bin/activate`

---

### 4️⃣ Install Required Libraries  
Run the following command to install dependencies:  

`pip install -r requirements.txt`

If installation fails, refer to **Python_libraries_installs.txt**, which contains the manually installed libraries.

---

## 🗄️ Database Setup  

Follow these steps to configure the **MySQL database**:  

### 1️⃣ Start MySQL Server  
Ensure that **MySQL Server** is running on your machine.

### 2️⃣ Create the Database  
Open MySQL and run:  
`CREATE DATABASE cancer_atlas;`

### 3️⃣ Import Data  
- Open **MySQL Workbench** (or another MySQL client).  
- Navigate to **Server** → **Data Import**.  
- Select `data.sql` from the repository and import it.

### 4️⃣ Configure Database Connection  
- The application connects to MySQL using `db_connector.py`.  
- Open `db_connector.py` and update the credentials to match your setup:  
`db_config = { "host": "your_host", "user": "your_username", "password": "your_password", "database": "cancer_atlas" }`

---

## 🚀 Running the Application  

To start the Flask application, run:  

`python run.py`

Once the server is running, access the application at: 
 
[http://127.0.0.1:5000/cancer_atlas](http://127.0.0.1:5000/cancer_atlas)

---

## 🛠️ Troubleshooting  

### ❌ 404 Error  
If you encounter a **404 error**, ensure:  
✔ You’re using the correct URL.  
✔ The application is running (`python run.py`).  

### 🔗 Database Connection Issues  
If the application fails to connect to MySQL:  
✔ Check if **MySQL Server** is running.  
✔ Verify that `db_connector.py` has the correct **host, user, password, and database name**.  

---

✅ **Next Steps:**  
- 📜 [Schema Overview](https://github.com/your-repo/wiki/Schema) – Learn about database structure.  
- 📊 [How It Works](https://github.com/your-repo/wiki/How-It-Works) – Understand heatmap and filtering.  
- 🚀 [Insights & Correlations](https://github.com/your-repo/wiki/Insights) – Explore data-driven findings.  

---