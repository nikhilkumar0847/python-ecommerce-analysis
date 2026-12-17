# 🛒 Python E-Commerce Analysis

> An end-to-end e-commerce data analysis project using Python
> and its libraries, including Pandas, NumPy, Matplotlib,
> and Seaborn, to transform raw data into actionable
> business insights.

---

## 📌 Project Status

🚧 **Currently in Development**

✅ Project Setup Completed

✅ Data Acquisition Completed

✅ Data Cleaning Completed — 9/9 Datasets

✅ Data Preparation and Integration Completed

✅ Data Transformation and Validation Completed

✅ Exploratory Data Analysis (EDA) Completed

✅ Business KPI Calculations Completed

This project is being developed as an end-to-end
e-commerce data analysis solution, covering data
acquisition, cleaning, transformation, integration,
exploratory data analysis, business insights,
visualization, and final documentation.

---

## 🎯 Project Objective

The objective of this project is to analyze real-world
e-commerce data and extract meaningful business insights
related to:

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

This project uses the Brazilian E-Commerce Public
Dataset by Olist.

Dataset Source:
[Brazilian E-Commerce Dataset — Kaggle](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)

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

**Total Datasets:** 9

**Data Cleaning Progress:** 100%

---

## 🚀 Project Roadmap

### Phase 1 — Project Setup

**Status: ✅ Completed**

- [✓] Project structure
- [✓] Virtual environment
- [✓] Python verification
- [✓] Requirements setup
- [✓] Dependencies installation
- [✓] Package verification
- [✓] Jupyter verification
- [✓] .gitignore configuration
- [✓] Git initialization
- [✓] GitHub repository configuration

### Phase 2 — Data Processing, Analysis & Outputs

**Status: 🔄 In Progress**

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
- [ ] Data visualization
- [ ] Reports and documentation

The final goal is to transform raw e-commerce data
into reliable analytical datasets, meaningful
visualizations, and actionable business insights.

---

##  Data Cleaning and Transformation

The following data cleaning and transformation
techniques have been implemented across the nine
datasets:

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

-----------------------------------------


## 🔗 Data Preparation and Integration

Integrated nine relational e-commerce datasets using
Pandas, validated joins and pre-aggregation techniques.

### Analytical Master Datasets

| Dataset | Granularity | Purpose |
|---|---|---|
| orders_master.csv | One row per order | Order-level business analysis |
| order_items_master.csv | One row per order item | Product and seller analysis |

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

-------------------


## 🔍 Exploratory Data Analysis

All 10 planned EDA steps have been completed.

- [x] Environment setup and library configuration
- [x] Data loading and initial inspection
- [x] Descriptive statistical analysis
- [x] Univariate analysis
- [x] Bivariate analysis
- [x] Multivariate, correlation and outlier analysis
- [x] Sales, product and seller performance analysis
- [x] Customer behavior and payment analysis
- [x] Delivery, geographical and satisfaction analysis
- [x] Key business findings and EDA summary

----------------

## 📁 Processed Datasets

After data cleaning and transformation, the following
datasets have been exported to the processed folder:

| File Name | Status |
|---------|---|
| cleaned_orders.csv | ✅ Completed |
| cleaned_customers.csv | ✅ Completed |
| cleaned_order_items.csv | ✅ Completed |
| cleaned_order_payments.csv | ✅ Completed |
| cleaned_order_reviews.csv | ✅ Completed |
| cleaned_products.csv | ✅ Completed |
| cleaned_sellers.csv | ✅ Completed |
| cleaned_geolocation.csv | ✅ Completed |
| cleaned_category_translation.csv | ✅ Completed |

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
│   ├── raw/
│   └── processed/
│
├── notebooks/
│   └── first_data_cleaning.ipynb
│
├── outputs/
│   ├── charts/
│   └── reports_and_informations/
│
├── src/
│
├── .gitignore
├── requirements.txt
└── README.md
```

---

## ⚙️ Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/nikhilkumar0847/python-ecommerce-analysis.git
```

### 2. Navigate to the cloned project directory

```bash
cd python-ecommerce-analysis
```

### 3. Create a virtual environment

```bash
python -m venv .venv
```

### 4. Activate the virtual environment (Windows PowerShell)

```powershell
.\.venv\Scripts\Activate.ps1
```

### 5. Install project dependencies

```bash
pip install -r requirements.txt
```

### 6. Download the dataset

Download the original Olist dataset from Kaggle and
place the nine CSV files inside:

data/raw/

Create data/processed/ if it does not already exist.

### 7. Launch Jupyter Notebook

```bash
jupyter notebook
```

Open first_data_cleaning.ipynb and execute the cells
sequentially to generate the processed datasets.

---

## 📈 Upcoming Business Analysis

The upcoming analytical stages will focus on:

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

---

## 📜 Data Source and Licensing

The original dataset is provided by Olist through
Kaggle under the CC BY-NC-SA 4.0 license.

Refer to the original dataset page for licensing
conditions before redistributing the data.

------------------------------------------------