# Task 1 – Data Cleaning and Preprocessing
**Dataset:** National_Stock_Exchange_of_India_Ltd.csv  
**Objective:** Clean and preprocess the dataset by removing missing values, duplicates, and fixing formatting issues.

---

## ✔ 1. Initial Dataset Overview
- **Original shape:** 50 rows × 13 columns  
- Missing values in several columns  
- Inconsistent column naming conventions  
- Mixed data types  
- Duplicate rows: **0**

---

## ✔ 2. Cleaning Steps Performed

### 🔹 Step 1 — Standardized Column Names
- Converted to lowercase  
- Replaced spaces with underscores  
- Trimmed whitespace  

### 🔹 Step 2 — Date Parsing
Converted date-like columns to `datetime` format.

### 🔹 Step 3 — Duplicate Removal
Checked and removed duplicates using Pandas.

### 🔹 Step 4 — Missing Value Treatment
**Numeric Columns:** filled with median  
**Categorical Columns:** filled with mode  

### 🔹 Step 5 — Text Standardization
Trimmed whitespace and ensured clean string formatting.

---

## ✔ 3. Final Dataset Summary
- **Final shape:** 50 rows × 13 columns  
- All missing values handled  
- No duplicate rows  
- Column names cleaned  
- Dates standardized  

---

## ✔ 4. Output Files
- `cleaned_nse.csv`  
- `finance_task1_notebook.ipynb`  
- `README_task1.md`

---

## ✔ 5. Tools Used
- Python  
- Pandas  
- Jupyter Notebook  

---

## ✔ 6. Learning Outcomes
- Handling missing values  
- Standardizing data  
- Removing duplicates  
- Date formatting  
- Preparing dataset for analysis  
