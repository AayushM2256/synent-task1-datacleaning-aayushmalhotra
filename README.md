# Synent Task 1: Data Cleaning & Preprocessing

## Problem Statement
The objective of this task is to clean and prepare raw data for analysis by handling missing values, removing duplicates, converting data types, and standardizing column names.

## Dataset Details
* **Source:** Kaggle
* **Dataset:** Titanic Dataset
* **Description:** Contains passenger demographics and survival data from the RMS Titanic.
* **Original Features:** 12 columns including PassengerId, Survived, Pclass, Name, Sex, Age, SibSp, Parch, Ticket, Fare, Cabin, and Embarked.

## Approach
1. **Standardized Column Names:** Converted all column names to lowercase for uniformity.
2. **Handled Missing Values:** Imputed missing `age` values with the median, filled missing `embarked` values with the mode, and dropped the `cabin` column due to excessive missing data.
3. **Removed Duplicates:** Dropped duplicate rows to ensure data integrity.
4. **Converted Data Types:** Downcasted `fare` to float32 and `survived`/`pclass` to int8 to optimize memory usage.

## Results
The raw dataset was successfully cleaned and optimized. The final dataset is structured, memory-efficient, and ready for Exploratory Data Analysis (EDA) or Machine Learning modeling.