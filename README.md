# 📊 Customer Sales Data Analysis Using Python

## 📌 Project Overview

The **Customer Sales Data Analysis** project focuses on understanding customer demographics, purchasing behaviour, sales patterns, and customer feedback using Python.

The project uses a customer sales dataset containing demographic details, customer registration dates, purchase information, and feedback scores.

Python libraries such as Pandas, NumPy, Matplotlib, and Seaborn are used to perform data cleaning, preprocessing, Exploratory Data Analysis (EDA), and data visualization.

The main objective is to identify customer purchasing patterns, understand valuable customer segments, and generate meaningful business insights that can help improve customer satisfaction and business performance.

## 🎯 Project Objectives

- Analyze customer demographics and distribution.
- Understand purchasing behaviour across different age groups.
- Identify customer spending patterns.
- Analyze customer feedback and satisfaction.
- Examine monthly customer signup trends.
- Identify relationships between numerical variables.
- Generate meaningful business insights and recommendations.

## 📂 Dataset Information

The project uses a Customer Sales Dataset containing customer-related information.

| Description | Details |
|---|---|
| Dataset Name | Customer Sales Dataset |
| Original Records | 10,200 |
| Records After Duplicate Removal | 10,185 |
| Original Columns | 12 |
| Domain | Sales & Customer Analytics |
| Analysis Tool | Python |

### Dataset Columns

- Customer_ID
- Name
- Gender
- Age
- City
- Signup_Date
- Last_Purchase_Date
- Purchase_Amount
- Feedback_Score
- Email
- Phone_Number
- Country

## 🧹 Data Cleaning and Preprocessing

Several data-cleaning and preprocessing techniques were performed to improve data quality and prepare the dataset for analysis.

### 1. Handling Missing Values
- Median imputation was used for Age, Purchase_Amount, and Feedback_Score.
- Mode imputation was used for Gender, City, and Country.
- Missing Customer_ID values were replaced with generated identifiers.
- Missing Last_Purchase_Date values were retained as missing values.

### 2. Removing Duplicates
- Identified 15 duplicate records.
- Removed duplicate rows to improve data accuracy.
- Verified that no complete duplicate rows remained.

### 3. Correcting Data Types
- Converted Signup_Date and Last_Purchase_Date into datetime format.
- Converted Age and Feedback_Score into integer format.
- Converted Customer_ID and Phone_Number into string format.

### 4. Handling Inconsistent Values
- Standardized Gender values such as M, m, MALE, F, and FEMALE.
- Standardized city names with inconsistent capitalization.
- Standardized country names and abbreviations.

### 5. Handling Invalid Dates
- Identified 935 records where Last_Purchase_Date was earlier than Signup_Date.
- Converted these invalid purchase dates into missing datetime values.

### 6. Outlier Detection
- Used the Interquartile Range (IQR) method.
- Identified 4 outliers in Purchase_Amount.
- Retained the outliers for further investigation rather than automatically deleting them.

### 7. Feature Engineering

Created additional columns to support analysis:

- **Age_Group:** Young, Middle-aged, and Seniors.
- **Signup_Year:** Extracted the year from Signup_Date.
- **Signup_Month:** Extracted the month from Signup_Date.
- **Purchase_Duration:** Calculated the duration between signup and last purchase.
- **Purchase_Category:** Categorized purchase amounts into Low, Medium, and High groups.

## 📊 Exploratory Data Analysis (EDA)

EDA was performed to identify patterns, trends, and relationships in the customer sales dataset.

The analysis includes:

### Univariate Analysis
1. Pie Chart – Gender Distribution
2. Histogram – Age Distribution
3. KDE Plot – Purchase Amount Distribution
4. Donut Chart – Purchase Category Distribution

### Bivariate Analysis
5. Box Plot – Purchase Amount by Age Group
6. Violin Plot – Feedback Score by Gender
7. Scatter Plot – Age vs Purchase Amount
8. Hexbin Plot – Customer Density by Age and Purchase Amount

### Time-Based Analysis
9. Line Chart – Monthly Customer Signup Trend

### Multivariate Analysis
10. Heatmap – Correlation Matrix
11. Pair Plot – Relationships Between Numerical Variables
12. ECDF Plot – Cumulative Purchase Amount Distribution

## 🔍 Key Insights

The following insights were identified from the exploratory data analysis:

1. **Gender Distribution:** Female customers account for 4,584 records (45.01%), while male customers account for 4,581 records (44.98%). Around 10.01% of records have an unknown gender.

2. **Age Group Distribution:** Middle-aged customers represent the largest age group, with 4,589 records, followed by Young customers (3,140) and Seniors (2,456).

3. **Average Purchase Amount:** Senior customers have the highest average purchase amount (₹32,887.64), followed by Middle-aged customers (₹29,218.24) and Young customers (₹24,494.90).

4. **Customer Feedback:** Male customers have an average feedback score of 5.47, Female customers 5.42, and customers with unknown gender 5.28.

5. **Purchase Category:** Medium purchase category has the highest number of records (3,906), followed by High (3,554) and Low (2,725).

6. **Age and Purchase Relationship:** The correlation between Age and Purchase_Amount is 0.015, indicating a very weak linear relationship.

7. **Customer Signup Trend:** April 2023 recorded the highest number of customer signups (205), while October 2025 recorded the lowest (50).

8. **Purchase Amount Distribution:** The median purchase amount is ₹24,347, while the 75th percentile is ₹35,729.

## 💡 Business Recommendations

Based on the analysis, the following recommendations are suggested:

1. **Target Middle-Aged Customers:** Focus on middle-aged customers through personalized marketing campaigns and loyalty programmes, as they represent the largest customer segment.

2. **Retain Senior Customers:** Introduce exclusive offers and personalized product recommendations to retain senior customers, who have the highest average purchase amount.

3. **Improve Customer Satisfaction:** Monitor customer feedback and identify areas where product quality and customer service can be improved.

4. **Improve Customer Data Collection:** Encourage customers to provide complete and accurate demographic information to reduce unknown values.

5. **Investigate High Purchase Values:** Review unusually high purchase transactions to identify possible data-entry errors or genuine high-value purchases.

6. **Strengthen Customer Retention:** Maintain accurate customer purchase histories and use personalized offers to encourage repeat purchases.

7. **Improve Customer Acquisition:** Study successful customer signup periods and use those insights to plan future marketing campaigns.

## 🛠️ Tools and Technologies

- **Python** – Programming language
- **Pandas** – Data cleaning and manipulation
- **NumPy** – Numerical operations
- **Matplotlib** – Data visualization
- **Seaborn** – Statistical visualization
- **Jupyter Notebook** – Development environment
- **GitHub** – Project documentation and version control

## 📁 Project Structure

```text
Customer-Sales-Analysis/
│
├── README.md
├── Customer_Sales_Analysis.ipynb
├── dataset/
│   ├── original_customer_sales.csv
│   └── cleaned_customer_sales.csv
│
└── images/
    ├── gender_distribution.png
    ├── age_distribution.png
    ├── purchase_distribution.png
    ├── purchase_category.png
    ├── age_purchase_boxplot.png
    ├── feedback_gender.png
    ├── age_purchase_scatter.png
    ├── customer_density.png
    ├── monthly_signups.png
    ├── correlation_heatmap.png
    ├── pairplot.png
    └── purchase_ecdf.png
```

## ▶️ How to Run the Project

1. Clone or download this repository.
2. Install the required Python libraries:

```bash
pip install pandas numpy matplotlib seaborn jupyter
```

3. Open Jupyter Notebook:

```bash
jupyter notebook
```

4. Open `Customer_Sales_Analysis.ipynb`.
5. Run the cells sequentially to perform data cleaning, preprocessing, EDA, and visualization.

## 📝 Conclusion

This project demonstrates the complete data analytics process, starting from data cleaning and preprocessing to Exploratory Data Analysis and visualization using Python.

The analysis provides useful insights into customer demographics, purchasing behaviour, spending patterns, feedback scores, and signup trends.

The findings can help businesses understand their customers better, improve marketing strategies, enhance customer satisfaction, and make informed business decisions using data.

---

**Project Domain:** Sales & Customer Analytics  
**Project Type:** Data Analytics Capstone Project  
**Developed Using:** Python


