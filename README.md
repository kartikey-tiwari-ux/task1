# Task 1: Data Cleaning and Preprocessing

##  Objective
Clean `sales_data.csv` by handling missing values, duplicates, inconsistent formats, and incorrect data types using Python (Pandas).

##  Steps Performed

- Checked for **missing values** (`.isnull().sum()`): None found
- Removed **duplicate rows** (`.drop_duplicates()`)
- Standardized **text formatting** (trimmed + title case)
- Converted **dates** to `dd-mm-yyyy` format
- Renamed columns to **snake_case**
- Fixed **data types**:
  - Integers: `product_id`, `quantity_sold`
  - Floats: `sales_amount`, `unit_cost`, `unit_price`, `discount`

##  Output
- Cleaned file: `cleaned_sales_data.csv`
- Ready for analysis or visualization

##  Tools Used
- Python
- Pandas

##  Concepts Practiced
- Missing value detection
- Duplicate removal
- Date formatting
- Text & column standardization
- Data type correction

