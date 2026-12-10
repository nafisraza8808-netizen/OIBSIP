# Cafe Sales Data Cleaning and Preprocessing

## 1. Project Overview

This project focuses on cleaning and preparing a cafe sales dataset containing missing, invalid, and inconsistent values.

The objective is to improve data quality and create a reliable dataset suitable for further analysis and business reporting.

## 2. Project Objectives

- Inspect and understand the raw dataset.
- Identify missing and invalid values.
- Handle ERROR and UNKNOWN entries.
- Correct data types.
- Impute missing numerical and categorical values.
- Recover missing sales amounts wherever possible.
- Identify and correct inconsistent records.
- Export the cleaned dataset as a CSV file.

## 3. Dataset Information

**Dataset:** Dirty Cafe Sales Dataset

- Total Records: 10,000
- Total Columns: 8
- Duplicate Rows: 0

### Dataset Columns
- Transaction ID
- Item
- Quantity
- Price Per Unit
- Total Spent
- Payment Method
- Location
- Transaction Date

## 4. Tools and Technologies

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn

## 5. Data Cleaning Process

### Data Inspection
- Loaded and inspected the raw dataset.
- Checked missing values and invalid entries.
- Examined column data types.
- Checked duplicate records.

### Data Preprocessing
- Replaced ERROR and UNKNOWN placeholders.
- Converted numerical and date columns into appropriate data types.
- Filled missing Quantity and Price Per Unit values using median imputation.
- Recovered missing Total Spent values using Quantity × Price Per Unit wherever possible.
- Corrected inconsistent Total Spent values.
- Handled missing categorical values using appropriate methods.
- Retained unavailable transaction dates rather than inventing dates.

## 6. Key Results

- Total Records: 10,000
- Total Columns: 8
- Inconsistent Total Spent Records Corrected: 733
- Remaining Missing Values: 460 (Transaction Date only)
- Duplicate Rows: 0

## 7. Data Visualization

The project includes:

- Missing Values Before vs After Cleaning
- Quantity Distribution
- Payment Method Distribution

## 8. Output

The final cleaned dataset is exported as:

`Oasis_Infobyte_Task3_Cleaned_Data.csv`

## 9. Conclusion

This project demonstrates practical data cleaning and preprocessing techniques using Python.

The cleaned dataset has improved consistency and reliability, making it more suitable for further exploratory data analysis and business reporting.

## 10. Author

**Mohammad Nafees**

Data Analytics Intern

**Organization:** Oasis Infobyte

**Track:** Data Analytics
