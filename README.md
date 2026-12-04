# Customer Sales Data Analysis Using Python

## 1. Project Overview

The Customer Sales Data Analysis project focuses on analyzing customer demographics, purchasing behaviour, sales performance, and customer feedback using Python.

The main purpose of this project is to identify customer purchasing patterns, understand customer preferences, and generate meaningful business insights through data analysis and visualization.

## 2. Dataset Description

The project uses a Customer Sales Dataset containing customer details, registration information, purchase amounts, and feedback scores.

- **Dataset Name:** Messy Customer Sales Dataset
- **Total Records:** 10,200
- **Total Columns:** 12
- **File Format:** CSV
- **Domain:** Sales and Customer Analytics

### Dataset Features

1. Customer_ID
2. Name
3. Gender
4. Age
5. City
6. Signup_Date
7. Last_Purchase_Date
8. Purchase_Amount
9. Feedback_Score
10. Email
11. Phone_Number
12. Country

## 3. Project Objectives

- Analyze customer demographics based on age, gender, city, and country.
- Understand customer purchasing behaviour.
- Identify high-value customers based on purchase amounts.
- Analyze sales performance across different cities.
- Understand customer feedback and satisfaction.
- Identify patterns and trends in customer data.
- Generate useful business insights through visualization.

## 4. Tools and Technologies Used

- **Python:** Main programming language.
- **Jupyter Notebook:** Development and analysis environment.
- **Pandas:** Data cleaning and manipulation.
- **NumPy:** Numerical operations.
- **Matplotlib:** Data visualization.
- **Seaborn:** Statistical visualization.

## 5. Data Cleaning and Pre-processing

The following data cleaning and preprocessing steps are performed:

1. **Data Loading:** Imported the dataset using Pandas.
2. **Initial Data Inspection:** Checked dataset shape, column names, data types, and statistical summaries.
3. **Missing Value Handling:** Identified missing values and handled them using median and mode imputation where appropriate.
4. **Duplicate Removal:** Identified and removed duplicate records.
5. **Data Type Correction:** Converted date columns into datetime format and corrected numerical and categorical data types.
6. **Inconsistent Value Handling:** Standardized inconsistent values in Gender, City, and Country columns.
7. **Invalid Date Handling:** Identified invalid purchase dates and handled them appropriately.
8. **Outlier Detection:** Used the Interquartile Range (IQR) method to identify unusual purchase amounts.
9. **Feature Engineering:** Created new columns from existing data.
10. **Data Filtering and Aggregation:** Filtered customer records and calculated sales summaries.

### Derived Columns Created

- **Age_Group:** Categorized customers into Young, Middle-aged, and Seniors.
  - Young: 18–35 years
  - Middle-aged: 36–55 years
  - Seniors: 56 years and above
- **Signup_Year:** Extracted the registration year.
- **Signup_Month:** Extracted the registration month.
- **Purchase_Duration:** Calculated the number of days between signup and last purchase.
- **Purchase_Category:** Classified purchase amounts into Low, Medium, and High categories.
## Exploratory Data Analysis (EDA)

Exploratory Data Analysis was performed to understand customer demographics, purchasing behaviour, feedback patterns, and customer signup trends.

Python libraries such as Pandas, Matplotlib, and Seaborn were used to analyse the dataset and create different visualizations.

### 1. Customer Gender Distribution
- Analysed the distribution of customers based on gender.
- Identified the percentage of male and female customers.
- Used a pie chart to visualize the gender distribution.

### 2. Customer Age Distribution
- Examined the age distribution of customers.
- Identified the most common customer age range.
- Used a histogram to understand the distribution.

### 3. Purchase Amount Distribution
- Analysed customer purchase amounts.
- Examined common spending ranges and the distribution of purchase values.
- Used a KDE plot to visualize the spending pattern.

### 4. Purchase Category Distribution
- Divided purchase amounts into Low, Medium, and High categories.
- Analysed the proportion of records in each category.
- Used a donut chart for visualization.

### 5. Purchase Amount by Age Group
- Compared purchase amounts across different age groups.
- Examined median spending and possible outliers.
- Used a box plot for comparison.

### 6. Feedback Score by Gender
- Compared customer feedback scores across gender groups.
- Examined differences in feedback distributions.
- Used a violin plot for visualization.

### 7. Age vs Purchase Amount
- Analysed the relationship between customer age and purchase amount.
- Examined whether age is associated with spending behaviour.
- Used a scatter plot for visualization.

### 8. Customer Density Analysis
- Examined the concentration of customers across age and purchase amount ranges.
- Used a hexbin plot to identify areas with higher record density.

### 9. Monthly Customer Signup Trend
- Analysed customer registrations over different months.
- Identified changes in signup activity over time.
- Used a line chart for visualization.

### 10. Correlation Analysis
- Examined relationships between numerical variables such as Age, Purchase Amount, and Feedback Score.
- Used a correlation matrix and heatmap.

### 11. Pairwise Relationship Analysis
- Analysed relationships between multiple numerical variables.
- Used a pair plot to identify patterns and possible relationships.

### 12. Cumulative Purchase Amount Distribution
- Examined the cumulative distribution of customer purchase amounts.
- Used an ECDF plot to understand customer spending patterns.

### EDA Summary

EDA helped understand customer demographics, spending behaviour, feedback distribution, and signup patterns. The visualizations provided an overview of customer characteristics and relationships between important numerical variables.
