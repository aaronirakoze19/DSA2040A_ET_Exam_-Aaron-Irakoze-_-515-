# DSA2040A_ET_Exam_-Aaron-Irakoze-_-515-
To evaluate your mastery of data extraction and transformation by handling a realistically sized dataset (8 000 – 10 000 rows)
The ETL exam project involved extracting, transforming, and preparing retail transaction data for analysis. In the Extract phase, two datasets were used — a main Kaggle dataset (raw_data.csv) and an incremental dataset (incremental_data.xlsx) containing the latest records. Both were loaded using pandas, inspected with .head(), .info(), and .describe(), and evaluated for quality issues such as missing values, duplicates, and inconsistent data types. After inspection, the datasets were merged to create a single combined dataset for further processing. In the Transform phase, several transformations were applied across multiple categories. Cleaning transformations removed duplicate rows and handled missing values to ensure data integrity. Standardization steps included renaming columns to a consistent format, correcting data types, and converting date columns to proper datetime objects. Structural and enrichment transformations were also implemented by adding a derived column (total_cost = quantity * unit_price) and extracting date-based features such as year, month, and weekday. A sales categorization column (sales_bracket) was created to classify transactions into ranges based on total cost. The final cleaned and standardized datasets were saved as transformed_full.csv and transformed_incremental.csv, ready for loading into a database or visualization tool, to conclude the project demonstrates the complete pipeline from raw data extraction to clean outputs.


Data source = "https://www.kaggle.com/datasets/sahilprajapati143/retail-analysis-large-dataset/code?datasetId=5213392&sortBy=dateRun&tab=profile&excludeNonAccessedDatasources=false"

(This imoprted data set from kaggle shows the records of online retail transactions, including details such as 'InvoiceNo', 'StockCode', 'Description', 'Quantity', InvoiceDate', 'UnitPrice', 'CustomerID`, and `Country`.  
  It represents sales data from a UK-based online store and is commonly used for ETL, data cleaning, and customer analytics tasks.  



Extract phase anmd transformation:
Imported two datasets:-
- `raw_data.csv' – main Kaggle dataset containing full historical transactions.
- `incremental_data.xlsx' – new records representing the latest month.
- Loaded both datasets using *Pandas*.
- Displayed '.head()', '.info()', and '.describe()` for initial inspection.
- Identified key data quality issues:
- Missing values in customer IDs, dates, and prices.
- Duplicate rows in the raw dataset.
- Inconsistent data types (IDs as floats, dates as strings).
- Merged both datasets using `pd.concat()' to prepare for transformation.

  Tools used:

  pandas - data manipulation and cleaning
  jupyter noteook- interactive environment for coding documentation basically input to recive output
  numpy- this library heelps create numeric operations
  pathlib - mangaes file paths(e.g raw_data.csv, incremental_data.xlsx etc.)


  Steps to Run the Project

-Open open the project folder in Jupyter and VS studio Code.

-Ensure the following files are present:
   - "raw_data.csv"
   - "incremental_data.xlsx"
- Run the notebooks in order:
   - "etl_extract.ipynb"
   - "etl_transform.ipynb"
- Check outputs inside the '/transformed/' folder:
   - "transformed_full.csv"
   - "transformed_incremental.csv"
