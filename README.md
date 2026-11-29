# E-Commerce Intelligence & Revenue Analytics

## Project Overview

This project analyzes the Brazilian E-Commerce Public Dataset by Olist to understand business performance, revenue trends, customer behaviour, product performance, payment methods, delivery performance, and customer satisfaction.

The project combines Python, SQL, and Power BI to perform data cleaning, exploratory data analysis, business analysis, and interactive dashboard development.

**Analysis Scope:** Business analysis and dashboard metrics focus on successfully delivered orders.

## Tools & Technologies

- **Programming:** Python
- **Data Analysis:** Pandas, NumPy
- **Data Visualization:** Matplotlib, Seaborn
- **Database:** MySQL
- **Dashboard:** Microsoft Power BI
- **Development:** Jupyter Notebook, Git, GitHub

## Dataset

**Brazilian E-Commerce Public Dataset by Olist**

The dataset contains approximately 100,000 e-commerce orders from the Brazilian marketplace, covering the period from 2016 to 2018.

It includes information about orders, customers, products, sellers, payments, reviews, and delivery performance.

### Dataset Download

The original dataset is not included in this GitHub repository because the raw data files are excluded through `.gitignore`.

Download the dataset from Kaggle:

**[Download Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)**

Follow these steps:

1. Open the Kaggle dataset link.
2. Sign in to your Kaggle account or create a free account.
3. Click the Download button.
4. Extract the downloaded ZIP file.
5. Place the original CSV files inside the project's `data/raw/` folder.

The downloaded dataset contains files such as:

- `olist_orders_dataset.csv`
- `olist_order_items_dataset.csv`
- `olist_customers_dataset.csv`
- `olist_products_dataset.csv`
- `olist_sellers_dataset.csv`
- `olist_order_payments_dataset.csv`
- `olist_order_reviews_dataset.csv`
- `olist_geolocation_dataset.csv`
- `product_category_name_translation.csv`

**Important:** Keep the original filenames so that the notebooks can locate the datasets correctly.

## Project Structure

```text
ecommerce-intelligence/
│
├── data/
│   ├── raw/
│   └── processed/
│
├── notebooks/
│   ├── 01_data_understanding.ipynb
│   ├── 02_data_cleaning.ipynb
│   ├── 03_exploratory_data_analysis.ipynb
│   ├── 04_data_preprocessing.ipynb
│   └── 05_business_analysis.ipynb
│
├── sql/
│   ├── 01_database_setup.sql
│   ├── 02_table_creation.sql
│   ├── 03_data_import.sql
│   ├── 04_basic_analysis.sql
│   └── 05_intermediate_analysis.sql
│
├── dashboard/
│   └── Olist_Ecommerce_Analytics_Dashboard.pbix
│
├── images/
│   └── dashboard_overview.png
│
├── reports/
│
└── README.md
```

## Project Workflow

### 1. Data Understanding
- Explored the available datasets.
- Examined columns, data types, and dataset structure.
- Identified important business information.

### 2. Data Cleaning
- Handled missing values and duplicate records.
- Corrected data types.
- Identified and handled data inconsistencies.

### 3. Exploratory Data Analysis (EDA)
- Explored sales and revenue patterns.
- Analyzed customer and product information.
- Examined payment methods and reviews.
- Explored seller and delivery information.

### 4. Data Preprocessing
- Prepared datasets for analysis.
- Combined relevant datasets.
- Created processed datasets for business analysis.

### 5. Business Analysis
- Analyzed revenue and order performance.
- Identified top-performing product categories.
- Examined customer purchasing behaviour.
- Analyzed payment preferences.
- Evaluated delivery performance.
- Examined customer review ratings.

### 6. SQL Analysis
- Created a MySQL database.
- Created database tables.
- Imported processed datasets.
- Performed basic and intermediate SQL analysis.

### 7. Power BI Dashboard
Developed a dashboard to visualize key business metrics and business performance.

## Power BI Dashboard

### Dashboard Preview

![Olist E-Commerce Power BI Dashboard](images/dashboard_overview.png)

### Key Performance Indicators

- Total Revenue
- Total Orders
- Average Order Value
- Total Customers

### Dashboard Visualizations

- Monthly Revenue Trend
- Top 10 Categories by Revenue
- Payment Method Distribution
- Delivery Performance
- Customer Review Distribution

## Key Business Insights

The following findings are based on the delivered-order analysis:

| Business Metric | Result |
|---|---:|
| Total Revenue | R$13.22 million |
| Delivered Orders | 96,478 |
| Unique Customers | 93,358 |
| Average Order Value | R$137.04 |

### Important Findings

1. **Revenue Performance:** The analysis recorded approximately R$13.22 million in delivered product revenue.

2. **Product Categories:** Health & Beauty generated the highest revenue, followed by Watches & Gifts and Bed Bath Table.

3. **Payment Preferences:** Credit cards were the most significant payment method by total payment value.

4. **Delivery Performance:** Approximately 93.23% of delivered orders with valid delivery-delay information arrived on time or early.

5. **Customer Satisfaction:** The average review score was approximately 4.16 out of 5, with around 78.92% of valid reviews receiving a score of 4 or 5.

6. **Customer Retention:** Repeat customers represented approximately 3% of unique delivered customers, indicating an opportunity to investigate customer retention and repeat purchasing.

## How to Explore and Run the Project

### 1. Clone the Repository

```bash
git clone https://github.com/HarshaKR-wq/ecommerce-intelligence-revenue-analytics.git
```

Navigate to the project directory:

```bash
cd ecommerce-intelligence-revenue-analytics
```

### 2. Download the Dataset

Download the original Olist dataset from Kaggle and extract the CSV files into `data/raw/`.

### 3. Set Up Python

Create a virtual environment if required:

```bash
python -m venv .venv
```

Activate it on Windows:

```bash
.venv\Scripts\activate
```

Install the main Python libraries:

```bash
pip install pandas numpy matplotlib seaborn jupyter sqlalchemy pymysql
```

### 4. Explore the Jupyter Notebooks

Open Jupyter Notebook:

```bash
jupyter notebook
```

Run the notebooks in the following order:

1. `01_data_understanding.ipynb`
2. `02_data_cleaning.ipynb`
3. `03_exploratory_data_analysis.ipynb`
4. `04_data_preprocessing.ipynb`
5. `05_business_analysis.ipynb`

Make sure the dataset file paths match your local folder structure.

### 5. Explore SQL Analysis

Open the SQL scripts in MySQL Workbench and execute them in sequence:

1. `01_database_setup.sql`
2. `02_table_creation.sql`
3. `03_data_import.sql`
4. `04_basic_analysis.sql`
5. `05_intermediate_analysis.sql`

Configure your MySQL connection and local CSV file paths where required.

### 6. Explore the Power BI Dashboard

1. Open `dashboard/Olist_Ecommerce_Analytics_Dashboard.pbix` using Power BI Desktop.
2. If prompted, update the data source paths to point to your local processed CSV files.
3. Explore the KPI cards and charts.
4. Select chart elements to explore related visual information and cross-filtering where enabled.

## Project Scope and Limitations

- The dataset represents historical e-commerce transactions from 2016–2018, not current marketplace activity.
- Business analysis and dashboard metrics focus on delivered orders.
- Some records contain missing or inconsistent values.
- Delivery performance calculations exclude orders with missing delivery-delay information where applicable.
- Customer retention findings are descriptive and are not based on a predictive machine learning model.

## Future Improvements

- Customer segmentation using RFM analysis.
- Customer retention prediction.
- Sales forecasting.
- Machine learning-based business insights.

## Author

Harsha K R
