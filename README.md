# 🛒 Python E-Commerce Analysis

> An end-to-end e-commerce data analysis project using Python and its libraries, including Pandas, NumPy, Matplotlib, and Seaborn, to transform raw data into actionable business insights.

---

## 📌 Project Status

✅ **Project Completed**

✅ Project Setup Completed

✅ Data Acquisition Completed

✅ Data Cleaning Completed — 9/9 Datasets

✅ Data Preparation and Integration Completed

✅ Data Transformation and Validation Completed

✅ Exploratory Data Analysis (EDA) Completed — 10/10 Steps

✅ Business KPI Calculations Completed

✅ Customer Segmentation and Business Analysis Completed

✅ Data Visualization Completed — 8 Charts

✅ Reports and Documentation Completed

This project covers the complete e-commerce data analysis process, from acquiring and cleaning the data to analyzing business performance, creating visualizations, and preparing the final reports.

---

## 🎯 Project Objective

The objective of this project is to analyze real-world e-commerce data and extract meaningful business insights related to the following areas.

- Customer behavior and purchasing patterns
- Orders and sales performance
- Product and category performance
- Seller performance
- Payment methods and transaction patterns
- Customer reviews and satisfaction
- Delivery performance and logistics
- Sales value and growth trends
- Geographical business performance
- Customer segmentation
- Overall business performance

---

## 📊 Dataset Information

This project uses the [Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) from Kaggle.

| No. | Dataset | Cleaning Status |
|---|---|---|
| 01 | Orders | ✅ Completed |
| 02 | Customers | ✅ Completed |
| 03 | Order Items | ✅ Completed |
| 04 | Order Payments | ✅ Completed |
| 05 | Order Reviews | ✅ Completed |
| 06 | Products | ✅ Completed |
| 07 | Sellers | ✅ Completed |
| 08 | Geolocation | ✅ Completed |
| 09 | Product Category Translation | ✅ Completed |

**Total Datasets — 9**

**Data Cleaning Progress — 100%**

---

## 🚀 Project Roadmap

### Phase 1 — Project Setup

**Status — ✅ Completed**

- [✓] Project structure
- [✓] Virtual environment
- [✓] Python verification
- [✓] Requirements setup
- [✓] Dependency installation
- [✓] Package verification
- [✓] Jupyter verification
- [✓] `.gitignore` configuration
- [✓] Git initialization
- [✓] GitHub repository configuration

### Phase 2 — Data Processing, Analysis & Outputs

**Status — ✅ Completed**

- [✓] Dataset acquisition
- [✓] Data inspection
- [✓] Data profiling
- [✓] Missing value analysis
- [✓] Duplicate record analysis
- [✓] Data cleaning — All nine datasets
- [✓] Data transformation
- [✓] Data standardization
- [✓] Data type conversion
- [✓] Initial feature engineering
- [✓] Data quality validation
- [✓] Geographical data aggregation
- [✓] Data reconciliation checks
- [✓] Cleaned dataset export
- [✓] Data preparation and integration
- [✓] Dataset merging
- [✓] Referential integrity validation
- [✓] Business-focused feature engineering
- [✓] Exploratory Data Analysis (EDA)
- [✓] Business KPI calculations
- [✓] Customer segmentation
- [✓] Business analysis
- [✓] Business insights and recommendations
- [✓] Data visualization
- [✓] Reports and documentation

---

## 🧹 Data Cleaning and Transformation

The following data cleaning and transformation techniques were applied across the nine datasets.

- Missing value identification and handling
- Duplicate record detection
- Data type conversion
- Date and timestamp standardization
- Primary key validation
- Composite key validation
- String normalization
- Postal code standardization
- Regular expression-based validation
- Numerical range validation
- Geographical coordinate validation
- Data anomaly identification
- Data quarantine
- Feature engineering
- GroupBy and aggregation
- Median-based geographical aggregation
- Reference data cleansing
- Data reconciliation checks
- Cleaned data export

---

## 🔗 Data Preparation and Integration

I integrated nine relational e-commerce datasets using Pandas. I grouped items, payments, and reviews by order before joining them to the orders table to avoid counting the same sale more than once.

### Analytical Master Datasets

| Dataset | Granularity | Purpose |
|---|---|---|
| `orders_master.csv` | One row per order | Order-level business analysis |
| `order_items_master.csv` | One row per order item | Product and seller analysis |

### Integration Techniques

- Schema validation
- Primary and composite key validation
- Relationship cardinality analysis
- Referential integrity checks
- Data aggregation and reconciliation
- Validated left joins
- Business-focused feature engineering
- Haversine distance calculation
- Automated data quality checks
- Analytical dataset export

---

## 🔍 Exploratory Data Analysis

All 10 planned EDA steps are complete. The [EDA notebook](notebook/third_deta.ipynb) contains the code and results for each step.

- [✓] **Step 1 — Environment Setup and Library Configuration**  
  I imported Pandas and NumPy to work with the data, then set up Matplotlib and Seaborn to create charts.

- [✓] **Step 2 — Data Loading and Initial Inspection**  
  I loaded the order and item tables and checked their rows, columns, and data types. I used the order table to count orders and the item table to analyze products.

- [✓] **Step 3 — Descriptive Statistical Analysis**  
  I calculated the mean, median, minimum, and maximum to understand typical order values and delivery times. Comparing the mean with the median helped me see how large orders affected the average.

- [✓] **Step 4 — Univariate Analysis**  
  I examined one variable at a time. For example, I plotted delivery times to see how many orders arrived within different time ranges.

- [✓] **Step 5 — Bivariate Analysis**  
  I compared two variables at a time, such as delivery distance and delivery time, to see whether orders traveling farther usually took longer to arrive.

- [✓] **Step 6 — Multivariate, Correlation, and Outlier Analysis**  
  I compared review scores across distance groups and delivery statuses. I checked how strongly delivery time and review scores were related. I used the spread of the middle 50% of order values, called the interquartile range (IQR), to flag unusually large or small orders.

- [✓] **Step 7 — Sales, Product, and Seller Performance Analysis**  
  I grouped delivered orders by purchase month to find peak sales periods. I then ranked product categories and sellers by the value of the items sold.

- [✓] **Step 8 — Customer Behavior and Payment Analysis**  
  I used `customer_unique_id` to identify buyers who ordered more than once. I also compared the total amount paid through each payment method.

- [✓] **Step 9 — Delivery, Geographical, and Customer Satisfaction Analysis**  
  I compared sales across Brazilian states and grouped deliveries by whether they arrived early, on the promised date, or late. For each group, I calculated the share of reviewed orders with an average rating of at least 4 out of 5.

- [✓] **Step 10 — Key Business Findings and EDA Summary**  
  I summarized the results in one place. Sales peaked in November 2017, health and beauty led the product categories, and São Paulo led the states. I also reported the leading payment method, repeat buyer rate, late delivery rate, and number of unusual order values.

---

## 📁 Processed Datasets

After data cleaning and transformation, the following datasets were exported to `data/processed/`.

| File Name | Status |
|---|---|
| `cleaned_orders.csv` | ✅ Completed |
| `cleaned_customers.csv` | ✅ Completed |
| `cleaned_order_items.csv` | ✅ Completed |
| `cleaned_order_payments.csv` | ✅ Completed |
| `cleaned_order_reviews.csv` | ✅ Completed |
| `cleaned_products.csv` | ✅ Completed |
| `cleaned_sellers.csv` | ✅ Completed |
| `cleaned_geolocation.csv` | ✅ Completed |
| `cleaned_category_translation.csv` | ✅ Completed |

---

## 🛠️ Tech Stack

- **Python 3.14** — Programming Language
- **Pandas** — Data Manipulation and Analysis
- **NumPy** — Numerical Computing
- **Matplotlib** — Data Visualization
- **Seaborn** — Statistical Visualization
- **Jupyter Notebook** — Interactive Development
- **OpenPyXL** — Excel File Handling
- **VS Code** — Development Environment
- **Git** — Version Control
- **GitHub** — Repository and Portfolio Management

---

## 📂 Project Structure

```text
python_e-commerce_analysis/
│
├── data/
│   ├── raw/                                  # 9 original Olist CSV files
│   └── processed/
│       ├── cleaned_*.csv                     # 9 cleaned files listed above
│       ├── orders_master.csv
│       └── order_items_master.csv
│
├── notebook/
│   ├── first_data_cleaning.ipynb
│   ├── second_data_integration.ipynb
│   ├── third_deta.ipynb
│   ├── Business_calculation_Anaysis_Insights.ipynb
│   └── fifth_data_visualization.ipynb
│
├── outputs/
│   ├── figures/
│   │   ├── 01_monthly_sales_trend.png
│   │   ├── 02_top_product_categories.png
│   │   ├── 03_top_sellers.png
│   │   ├── 04_customer_segmentation.png
│   │   ├── 05_payment_methods.png
│   │   ├── 06_delivery_performance.png
│   │   ├── 07_customer_satisfaction.png
│   │   └── 08_geographical_sales.png
│   │
│   └── reports_and_informations/
│       ├── key_validation_report.csv
│       ├── relationship_report.csv
│       ├── referential_integrity_report.csv
│       ├── financial_validation_report.csv
│       ├── feature_validation_report.csv
│       ├── orders_master_missing_values.csv
│       ├── order_items_master_missing_values.csv
│       ├── final_validation_report.csv
│       ├── business_report.md
│       └── business_report.html
│
├── src/
│   └── business_report.py
│
├── .gitignore
├── requirements.txt
└── README.md
```

The visualization notebook saves charts in `outputs/charts/` when it is a folder. If a file named `charts` already exists, the notebook uses `outputs/figures/` as shown above.

---

## ⚙️ Installation and Setup

### 1. Clone the repository

```powershell
git clone https://github.com/nikhilkumar0847/python-ecommerce-analysis.git
```

### 2. Navigate to the cloned project directory

```powershell
Set-Location python-ecommerce-analysis
```

### 3. Create a virtual environment

```powershell
python -m venv .venv
```

### 4. Activate the virtual environment (Windows PowerShell)

```powershell
.\.venv\Scripts\Activate.ps1
```

### 5. Install project dependencies

```powershell
python -m pip install -r requirements.txt
```

### 6. Download the dataset

Download the original Olist dataset from Kaggle and place the nine CSV files inside `data/raw/`. Create `data/processed/` if it does not already exist.

### 7. Launch Jupyter Notebook

```powershell
jupyter notebook
```

Open the five files in `notebook/` in the order shown in the project structure. Run each notebook from top to bottom using the `.venv` kernel.

To generate the HTML and Markdown reports, run the following command from the project root with the virtual environment active.

```powershell
python .\src\business_report.py
```

---

## 📈 Business Analysis

The completed analysis covers the following areas.

- Sales and order performance
- Monthly and yearly sales trends
- Product category performance
- Customer purchasing behavior
- Customer retention and segmentation
- Seller performance
- Payment method analysis
- Delivery delays and logistics performance
- Customer satisfaction and review analysis
- Geographical sales distribution
- Business KPI development
- Actionable business recommendations
