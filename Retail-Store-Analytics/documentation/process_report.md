Process Report
Project: Retail Store Analytics

Collaborators: Kamogelo Pilane & Ashton Giraud

Objective

To prepare and analyze retail sales data to generate reliable business insights on product performance, revenue generation, and purchasing behavior.

Workflow Overview
Step 1: Data Understanding

Inspected the raw dataset using df.head(), df.info(), and df.describe().

Identified key analytical fields including transaction ID, item, category, price, and quantity.

Step 2: Data Wrangling (Part 1)

Responsible: Kamogelo Pilane

Actions performed:

Handled missing values using fillna() and domain-driven imputation.

Corrected data types with pd.to_numeric(errors='coerce').

Aligned the index by setting transaction ID as the DataFrame index (set_index()).

Engineered new features, such as revenue calculation (price_per_unit × quantity).

Challenge and Resolution:
The dataset contained missing values in critical fields, particularly the total price spent. Instead of filling missing values with simple averages, we applied business logic to impute these values accurately. When total price was missing, it was computed by multiplying the unit price by quantity—both fields were consistently present—thereby maintaining the integrity of the dataset.

# Impute missing total_price by multiplying price_per_unit and quantity
df['total_price'] = df['total_price'].fillna(df['price_per_unit'] * df['quantity'])


Outcome:
This approach ensured a more accurate and meaningful imputation, leading to a clean, validated, and analysis-ready dataset.

Step 3: Exploratory Data Analysis (Part 2)

Responsible: Ashton Giraud

Actions performed:

Aggregated sales data using groupby() to summarize revenue and quantities.

Analyzed distributions and visualized key metrics to detect skewness and outliers.

Documented findings to interpret trends and product performance from a business perspective.

Outcome:
Clear insights into sales trends, product category performance, and customer purchasing behavior.

Collaboration & Handover

The cleaned dataset was shared between collaborators to maintain consistency.

Data assumptions, transformations, and imputation logic were fully documented.

Peer reviews were conducted throughout to ensure quality and alignment.

Conclusion

The structured and collaborative workflow maintained data integrity and analytical clarity. By combining rigorous data wrangling with thoughtful exploratory analysis, the project delivered reliable, actionable insights that can support retail decision-making.