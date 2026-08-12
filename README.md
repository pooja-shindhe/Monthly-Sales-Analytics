# Monthly-Sales-Analytics
# Monthly Sales Analytics Dashboard

## 📊 Project Overview

This project demonstrates an end-to-end **Data Analytics workflow** using Excel, Python, MySQL, and Power BI.

The project starts with raw sales data stored in Excel. The data was cleaned and transformed using Python, loaded into a MySQL database, and then connected to Power BI to create an interactive sales dashboard.

### 🔄 Data Analytics Workflow

**Excel → Python → MySQL → Power BI → Interactive Dashboard**

---

## 🛠️ Tools & Technologies

* **Microsoft Excel** – Raw data source
* **Python** – Data cleaning and transformation
* **Pandas** – Data manipulation
* **MySQL** – Data storage and SQL analysis
* **MySQL Workbench** – Database management
* **Power BI Desktop** – Data visualization and dashboard creation
* **Git & GitHub** – Version control and project documentation

---

## 📁 Dataset

The original dataset contains sales transaction information including:

* Order ID
* Order Date
* Customer
* Region
* Product
* Sales
* Cost

### Raw Dataset

* Records: **520**
* Columns: **7**

### Cleaned Dataset

* Records: **482**
* Columns: **10**
* Duplicate records removed
* Missing order dates handled
* Profit calculated
* Year extracted from Order Date
* Month extracted from Order Date

---

## 🐍 Data Cleaning Using Python

Python and Pandas were used to clean and transform the raw Excel data.

### Main Data Cleaning Steps

1. Loaded the Excel file using Pandas.
2. Checked the dataset for missing values.
3. Identified duplicate records.
4. Removed duplicate transactions.
5. Handled missing Order Date values.
6. Converted Order Date into a proper date format.
7. Created a **Profit** column.

```python
df['Profit'] = df['Sales'] - df['Cost']
```

8. Extracted **Year** from Order Date.

```python
df['Year'] = df['Order_Date'].dt.year
```

9. Extracted **Month** from Order Date.

```python
df['Month'] = df['Order_Date'].dt.month
```

10. Exported the cleaned dataset as CSV.

```python
df.to_csv('sales_cleaned.csv', index=False)
```

---

## 🗄️ MySQL Database

After cleaning the data in Python, the cleaned dataset was loaded into MySQL.

The cleaned sales data was stored in a MySQL table and used as the database source for Power BI.

### Database Workflow

```text
Python / Pandas
      ↓
Cleaned CSV
      ↓
MySQL Database
      ↓
Sales Table
      ↓
Power BI
```

The project demonstrates practical experience with:

* Database creation
* Table creation
* Data loading
* SQL queries
* Data validation
* Connecting MySQL with Power BI

---

## 📈 Power BI Dashboard

The cleaned data stored in MySQL was imported into Power BI Desktop to create an interactive sales dashboard.

The dashboard is designed to analyze sales performance across different dimensions such as:

* Total Sales
* Total Cost
* Total Profit
* Sales by Region
* Sales by Product
* Monthly Sales Trend
* Profit Analysis
* Year-wise performance

### Key Business Metrics

Based on the cleaned dataset:

| KPI                |       Value |
| ------------------ | ----------: |
| Total Sales        | ₹19,809,635 |
| Total Cost         | ₹14,817,481 |
| Total Profit       |  ₹4,992,154 |
| Total Transactions |         482 |
| Regions            |           4 |
| Products           |           5 |

---

## 📊 Dashboard Analysis

The Power BI dashboard can be used to answer business questions such as:

* What is the total sales revenue?
* What is the total profit?
* Which region generates the highest sales?
* Which products contribute the most revenue?
* How do sales change month by month?
* Which products generate the highest profit?
* How does sales performance vary across regions?
* What are the overall sales and profit trends?

---

## 🔍 Data Quality Checks

Data validation was performed during the Python cleaning stage.

### Before Cleaning

* Total records: **520**
* Duplicate records: **20**
* Missing Order Dates: **18**

### After Cleaning

* Total records: **482**
* Duplicate records: **0**
* Missing values: **0**
* Duplicate Order IDs: **0**

This ensured that the dataset used for SQL analysis and Power BI reporting was consistent and reliable.

---

## 📂 Project Structure

```text
Monthly-Sales-Analytics/
│
├── data/
│   ├── sales_raw_500.xlsx
│   └── sales_cleaned.csv
│
├── python/
│   └── data_cleaning.py
│
├── sql/
│   └── sales_data.sql
│
├── powerbi/
│   └── monthlysales_dashboard.pbix
│
├── screenshots/
│   └── dashboard.png
│
└── README.md
```

---

## 🚀 How to Run the Project

### Step 1: Download the Repository

Clone the repository:

```bash
git clone https://github.com/your-username/monthly-sales-analytics.git
```

Navigate to the project:

```bash
cd monthly-sales-analytics
```

### Step 2: Run Python Data Cleaning

Install the required Python libraries:

```bash
pip install pandas openpyxl
```

Run the Python cleaning script:

```bash
python data_cleaning.py
```

This generates the cleaned sales dataset.

### Step 3: Load Data into MySQL

Open **MySQL Workbench** and create the required database and table.

Load the cleaned dataset into MySQL and verify the records using SQL queries.

### Step 4: Open Power BI

Open:

```text
powerbi/monthlysales_dashboard.pbix
```

Connect Power BI to the MySQL database and refresh the data if required.

---

## 💡 Skills Demonstrated

This project demonstrates practical knowledge of:

### Excel

* Working with raw datasets
* Data inspection
* Data preparation

### Python

* Pandas
* Data cleaning
* Missing value handling
* Duplicate removal
* Date transformation
* Calculated columns
* CSV export

### SQL / MySQL

* Database and table creation
* Data loading
* Data validation
* SQL querying
* MySQL Workbench

### Power BI

* MySQL data connection
* Data modeling
* Data visualization
* KPI creation
* Interactive reports
* Business analysis

### Git & GitHub

* Repository management
* Version control
* Project documentation

---

## 🎯 Project Objective

The main objective of this project is to demonstrate how raw business data can be transformed into meaningful insights using a complete data analytics pipeline.

```text
Raw Data
   ↓
Data Cleaning
   ↓
Data Transformation
   ↓
Database Storage
   ↓
Data Analysis
   ↓
Visualization
   ↓
Business Insights
```

---

## 👩‍💻 Author

**Pooja Sawant**

Data Analyst | SQL Developer

Skills: **SQL | MySQL | Python | Pandas | Power BI | Excel | Data Analytics**

---

## ⭐ Project Highlights

* End-to-end data analytics project
* 520 raw records processed
* 482 cleaned records
* Duplicate and missing-value handling
* Python-based data transformation
* MySQL database integration
* Power BI interactive dashboard
* Business KPI and trend analysis

If you found this project useful, feel free to ⭐ the repository.
