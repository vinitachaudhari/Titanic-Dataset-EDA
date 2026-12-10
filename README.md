# 🚢 Titanic Dataset - Exploratory Data Analysis (EDA)

## 📌 Project Overview

This project focuses on performing **Exploratory Data Analysis (EDA)** on the Titanic dataset using Python.

The main objective is to explore passenger information, understand data patterns, identify missing values, handle duplicates and outliers, perform categorical encoding, and visualize relationships between different features.

This project helps understand the factors associated with passenger survival on the Titanic.

## 🎯 Objectives

- Understand the structure and characteristics of the Titanic dataset.
- Perform data cleaning and preprocessing.
- Identify and handle missing values.
- Detect and remove duplicate records.
- Identify and handle outliers using the IQR method.
- Perform categorical data encoding.
- Analyze relationships between numerical variables.
- Create meaningful data visualizations.

## 📂 Dataset Information

The project uses the Titanic Train Dataset.

**Original Dataset Details:**
- Total Records: 891
- Total Columns: 12

**Dataset Features:**

| Column | Description |
|---|---|
| PassengerId | Unique passenger ID |
| Survived | Survival status (0 = No, 1 = Yes) |
| Pclass | Passenger class |
| Name | Passenger name |
| Gender | Passenger gender |
| Age | Passenger age |
| SibSp | Number of siblings/spouses aboard |
| Parch | Number of parents/children aboard |
| Ticket | Ticket number |
| Fare | Ticket fare |
| Cabin | Cabin number |
| Embarked | Port of embarkation |

## 🛠️ Technologies and Libraries Used

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn (LabelEncoder)

## ⚙️ Project Workflow

### 1. Data Loading and Understanding
- Imported the required Python libraries.
- Loaded the Titanic dataset using Pandas.
- Checked the first and last five records.
- Examined dataset shape and statistical descriptions.
- Checked unique values in each column.

### 2. Data Cleaning and Preprocessing
- Removed unnecessary columns such as PassengerId, Name, and Ticket.
- Identified missing values.
- Dropped the Cabin column due to a large number of missing values.
- Filled missing Age values using the median.
- Filled missing Embarked values using the mode.
- Identified and removed duplicate records.
- Checked negative values in Age and Fare columns.

### 3. Outlier Detection and Removal
- Separated numerical and categorical columns.
- Calculated Q1, Q3, and IQR.
- Identified outliers using the IQR method.
- Visualized outliers using box plots.
- Removed identified outlier records.

### 4. Data Visualization

Created different visualizations to understand the dataset:

- Age Distribution
- Fare Distribution
- Passenger Count by Gender
- Passenger Count by Passenger Class
- Passenger Count by Embarked Port
- Passenger Count by Survival Status
- Gender vs Survival
- Passenger Class vs Survival
- Box Plots for Outlier Detection

### 5. Categorical Encoding

Explored three different encoding techniques:

- Manual Encoding
- Label Encoding
- One-Hot Encoding

Applied encoding to categorical columns such as Gender and Embarked.

### 6. Correlation Analysis

- Calculated the correlation matrix.
- Analyzed relationships between numerical variables.
- Created a correlation heatmap using Seaborn.

## 📊 Data Cleaning Results

| Stage | Rows | Columns |
|---|---:|---:|
| Original Dataset | 891 | 12 |
| After Removing Unnecessary Columns | 891 | 9 |
| After Removing Duplicate Records | 775 | 8 |
| After Outlier Removal | 601 | 8 |

## 🔍 Key Observations

- The original dataset contained 891 passenger records and 12 columns.
- Age contained 177 missing values.
- Cabin contained 687 missing values.
- Embarked contained 2 missing values.
- Missing Age values were replaced with the median.
- Missing Embarked values were replaced with the mode.
- A total of 116 duplicate records were identified and removed.
- After outlier removal, the dataset contained 601 records and 8 columns.
- Gender and passenger class were explored in relation to survival.

## 💻 Project Notebook

The complete Python implementation, including data cleaning, preprocessing, visualizations, encoding techniques, and correlation analysis, is available in the Jupyter Notebook uploaded to this repository.

## 📌 Conclusion

This project provided practical experience in performing Exploratory Data Analysis using Python.

Through this analysis, I learned how to explore datasets, handle missing values, remove duplicate records, detect outliers, perform categorical encoding, and visualize relationships between variables.

The project helped develop a better understanding of data analysis and preprocessing techniques using Python.

---

**Project Category:** Data Analytics  
**Project Type:** Exploratory Data Analysis (EDA)  
**Dataset:** Titanic Train Dataset  
**Programming Language:** Python  
**Platform:** Google Colab
