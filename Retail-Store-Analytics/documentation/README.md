Retail Store Analytics Project
Overview

This project is a collaborative retail analytics case study focused on preparing, validating, and exploring transactional retail sales data. The goal is to clean and transform raw data into a reliable dataset and extract actionable insights related to sales performance and product trends.

The dataset was sourced from Kaggle, providing a realistic retail sales scenario. The project follows a structured analytics workflow with clear roles, thorough documentation, and rigorous validation.

Retail-Store-Analytics/
│
├── data/
│   ├── retail_store_sales.csv           # Original, uncleaned dataset
│   └── cleaned_retail_store_sales.csv   # Cleaned, analysis-ready dataset
│
├── retail_store_data_wrangling.ipynb
├── Retail_sales_EDA.ipynb
│
├── README.md
├── issue_register.md
├── process_report.md
├── validation_report.md
├── dashboard/
│   └── retail_sales_dashboard.png       # Dashboard showcasing key insights


Project Components
Part 1: Data Wrangling & Preparation

Notebook: retail_store_data_wrangling.ipynb
Lead: Kamogelo Pilane

This phase involved transforming the raw Kaggle dataset into a clean and reliable dataset ready for analysis. Key activities included:

Data inspection using df.head(), df.info(), and df.describe()

Handling missing categorical values with fillna()

Correcting data types via pd.to_numeric(errors='coerce')

Setting transaction IDs as the DataFrame index (set_index())

Feature engineering such as revenue calculation (price_per_unit × quantity)

Outcome: A validated, consistent dataset saved as cleaned_retail_store_sales.csv.

Part 2: Exploratory Data Analysis (EDA)

Notebook: Retail_sales_EDA.ipynb
Lead: Ashton Giraud

This phase explored sales trends and behavior in the cleaned dataset. Key activities included:

Aggregating sales data with groupby()

Analyzing distributions of quantities sold and revenue

Identifying skewness and outliers

Documenting findings and interpreting their business implications

Outcome: Meaningful insights into product performance and sales trends.

Dashboard Showcase

An interactive dashboard was created and exported as a PNG image using IBM Cognos to visually present key sales metrics. This dashboard highlights applied business intelligence skills and offers a clear visual summary of the analysis.

Supporting Documentation

To ensure transparency and reproducibility, the project includes:

Issue Register (issue_register.md): Logs issues encountered, their impact, and the pandas functions used to resolve them.

Process Report (process_report.md): Details the workflow, roles, and analytical approach.

Validation Report (validation_report.md): Confirms dataset accuracy and reliability through systematic validation.

Tools & Technologies

Python

Pandas

Jupyter Notebook

Matplotlib, Seaborn

IBM Cognos Analytics (dashboard creation)

Skills Demonstrated

Data cleaning and preprocessing

Feature engineering

Exploratory data analysis

Data validation and quality assurance

Issue tracking and documentation

Business intelligence dashboard development

Collaborative teamwork

Notes & Limitations

Analysis is based on a single snapshot of retail transaction data.

External factors like promotions or seasonality were not included.


Contributors

Kamogelo Pilane – Data Wrangling, Validation & Documentation

Ashton Giraud – Exploratory Data Analysis & Business Insights

License

This project is for educational and portfolio purposes only.
