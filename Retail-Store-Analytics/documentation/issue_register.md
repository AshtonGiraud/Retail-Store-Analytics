**# Issue Register**



**## Project: Retail Store Analytics**



**\*\*Notebooks Referenced:\*\***



**\* `retail\_store\_data\_wrangling.ipynb`**

**\* `Retail\_sales\_EDA.ipynb`**



**---**



**## Purpose**



**This issue register documents \*\*issues directly observed in executed notebook cells\*\*, including data quality problems, transformation requirements, and analytical considerations. Each issue is traceable to a notebook step and references the \*\*exact pandas functions used to resolve it\*\*.**



**---**



**## Issue Register (Traceable to Notebook Cells)**



**| Issue ID | Notebook       | Cell / Step                 | Issue Description                                          | Impact                             | Resolution (Code-Level)                                 | Owner           | Status   |**

**| -------- | -------------- | --------------------------- | ---------------------------------------------------------- | ---------------------------------- | ------------------------------------------------------- | --------------- | -------- |**

**| IR-01    | Data Wrangling | Cell: Missing Values Check  | Null values detected in categorical columns such as `item` | GroupBy operations would drop rows | `df\['item'] = df\['item'].fillna('Unknown')`             | Kamogelo Pilane | Resolved |**

**| IR-02    | Data Wrangling | Cell: Data Type Validation  | `price\_per\_unit` and `quantity` not guaranteed numeric     | Incorrect revenue calculations     | `pd.to\_numeric(df\['price\_per\_unit'], errors='coerce')`  | Kamogelo Pilane | Resolved |**

**| IR-03    | Data Wrangling | Cell: Index Assignment      | Transaction ID not set as index                            | Record traceability reduced        | `df.set\_index('Transaction ID', inplace=True)`          | Kamogelo Pilane | Resolved |**

**| IR-04    | Data Wrangling | Cell: Feature Engineering   | Revenue not present in raw dataset                         | Limited sales analysis             | `df\['revenue'] = df\['price\_per\_unit'] \* df\['quantity']` | Kamogelo Pilane | Resolved |**

**| IR-05    | EDA            | Cell: Distribution Analysis | Revenue distribution heavily right-skewed                  | Mean misleading                    | Used `df\['revenue'].median()` and histograms            | Ashton Giraud   | Resolved |**

**| IR-06    | EDA            | Cell: Outlier Inspection    | Extreme revenue values observed                            | Trend distortion risk              | Outliers documented; no removal applied                 | Ashton Giraud   | Resolved |**



**---**



**## Review Outcome**



**All issues were resolved within the notebooks and validated through re-execution of affected cells. No outstanding issues remain.**



