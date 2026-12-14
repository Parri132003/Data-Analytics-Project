# Data-Analytics-Project
A professional portfolio of data analytics projects focused on data exploration, preprocessing, statistical analysis, and visualization using Python, SQL, Excel, Pandas, and NumPy to generate meaningful insights and support data-driven decision-making.
# Medical Insurance Cost Analysis – EDA, Data Cleaning & Visualization

## Project Overview
This project focuses on analyzing the Medical Cost Personal Dataset to understand the factors influencing medical insurance charges. It involves Exploratory Data Analysis (EDA), data cleaning, statistical analysis, outlier detection, and data visualization using Python.

The main objective is to identify patterns and relationships between customer attributes such as age, BMI, smoking status, region, and medical insurance charges.

## Dataset
- **Dataset:** Medical Cost Personal Dataset
- **Source:** [Kaggle – Medical Cost Personal Dataset](https://www.kaggle.com/datasets/mirichoi0218/insurance)
- **Records:** 1,337 rows in the cleaned dataset
- **Columns:** 8

### Dataset Features
- Age
- Sex
- BMI
- Children
- Smoker
- Region
- Charges
- Age Group

## Objectives
- Understand the dataset using Exploratory Data Analysis.
- Identify missing values and inconsistent data.
- Perform data cleaning and preprocessing.
- Apply statistical analysis to numerical columns.
- Detect and handle duplicate records.
- Identify and treat outliers using the IQR method.
- Create meaningful data visualizations.
- Generate automated EDA reports using Sweetviz.

## Technologies & Libraries Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Sweetviz
- Jupyter Notebook / Google Colab

## Project Workflow

### 1. Exploratory Data Analysis
- Dataset overview
- Shape and column information
- Data types identification
- Categorical and numerical analysis
- Filtering and grouping records

### 2. Statistical Analysis
- Mean, median, minimum and maximum
- Standard deviation
- Quartile analysis
- Customer group comparisons

### 3. Data Cleaning
- Missing value identification
- Median and mode imputation
- KNN imputation comparison
- Categorical value standardization

### 4. Duplicate & Outlier Detection
- Duplicate record identification and removal
- Outlier detection using the IQR method
- Outlier treatment using capping
- Before-and-after statistical comparison

### 5. Data Visualization
The following visualizations were created:
- Histogram – Insurance Charges Distribution
- Box Plot – Charges by Smoking Status
- Bar Chart – Average Charges by Region
- Scatter Plot – BMI vs Insurance Charges
- Heatmap – Correlation Between Numerical Features

### 6. Automated EDA
Generated two interactive HTML reports using Sweetviz:
- Medical_Insurance_EDA_Report.html
- Medical_Insurance_Charges_Report.html

## Key Findings
1. Smoking status is an important factor associated with medical insurance charges.
2. Smokers generally have higher insurance charges than non-smokers.
3. Age has a positive relationship with insurance charges.
4. BMI shows a relatively weak relationship with insurance charges.
5. Average insurance charges vary across different regions.

## Project Files
- `DA_project.ipynb` – Python notebook containing project analysis and solutions.
- `cleanedfile.csv` – Cleaned dataset.
- `Medical_Insurance_EDA_Report.html` – Automated EDA report.
- `Medical_Insurance_Charges_Report.html` – EDA report with charges as the target feature.

## Conclusion
This project helped me gain practical experience in data analysis, data cleaning, statistical techniques, outlier handling, and data visualization using Python.

The analysis highlights the relationship between customer characteristics and medical insurance charges. It also improved my understanding of real-world dataset analysis and exploratory data analysis techniques.

---
**Project Domain:** Data Analytics  
**Project Type:** Exploratory Data Analysis (EDA)  
**Developed Using:** Python
