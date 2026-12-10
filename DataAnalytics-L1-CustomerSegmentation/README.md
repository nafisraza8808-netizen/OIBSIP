# Customer Segmentation Using RFM Analysis and K-Means Clustering

## 1. Project Overview

This project focuses on customer segmentation using historical retail transaction data. The objective is to identify different groups of customers based on their purchasing behavior and spending patterns.

RFM Analysis and K-Means Clustering are used to understand customer value and support data-driven marketing strategies.

## 2. Project Objectives

- Analyze customer purchasing behavior.
- Calculate Recency, Frequency, and Monetary values.
- Prepare and clean transaction data.
- Standardize customer-level features.
- Apply K-Means clustering.
- Identify meaningful customer segments.
- Visualize and interpret customer groups.

## 3. Dataset Information

The project uses the Online Retail dataset.

- Original Records: 541,909
- Original Columns: 8
- Cleaned Records: 392,692
- Unique Customers: 4,338
- Total Revenue: £8,887,208.89
- Dataset Period: December 2010 – December 2011

## 4. Tools and Technologies

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## 5. Methodology

### Data Loading and Cleaning
- Loaded the Online Retail dataset.
- Inspected data types and missing values.
- Removed invalid and duplicate records.
- Prepared transaction data for customer analysis.

### RFM Analysis
Calculated three important customer metrics:

- Recency: How recently a customer made a purchase.
- Frequency: How frequently a customer made purchases.
- Monetary: How much a customer spent.

### Data Standardization
Used StandardScaler to standardize RFM features before clustering.

### K-Means Clustering
- Applied K-Means clustering.
- Selected four customer clusters.
- Used random_state=42 and n_init=10.
- Analyzed the resulting customer groups.

## 6. Customer Segments

The analysis identified four customer groups:

- Regular Customers
- At-Risk Customers
- Champions / VIP
- Loyal High-Value Customers

## 7. Key Results

- Total Customers Analyzed: 4,338
- Total Revenue: £8,887,208.89
- Number of Clusters: 4

## 8. Data Visualization

The project includes:

- Customer Distribution by Segment
- Frequency vs Monetary Scatter Plot

These visualizations help understand customer distribution and purchasing behavior.

## 9. Business Insights

- Customer segmentation helps identify valuable customer groups.
- At-risk customers can be targeted with retention campaigns.
- Champions and high-value customers can receive loyalty benefits.
- Customer behavior analysis can improve marketing decisions.

## 10. Project Files

- `Oasis_Infobyte_Task2_Customer_Segmentation.ipynb` – Complete analysis and clustering.
- `Online Retail.xlsx` – Original dataset.

## 11. Conclusion

This project demonstrates how RFM analysis and K-Means clustering can be used to segment customers based on purchasing behavior.

The results can help businesses improve customer retention, marketing strategies, and customer relationship management.

## 12. Author

**Mohammad Nafees**

Data Analytics Intern

**Organization:** Oasis Infobyte

**Track:** Data Analytics
