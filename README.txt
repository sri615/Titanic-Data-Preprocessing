# Titanic Data Cleaning and Preprocessing

## Overview

This project demonstrates data cleaning and preprocessing techniques using the Titanic dataset in Google Colab. The objective was to prepare the dataset for further analysis by handling missing values, normalizing numerical features, and exporting a cleaned version of the dataset.

## Dataset

The dataset contains passenger information from the Titanic disaster, including demographic details, ticket information, fare, and survival status.

### Dataset Features

* PassengerId
* Survived
* Pclass
* Name
* Sex
* Age
* SibSp
* Parch
* Ticket
* Fare
* Cabin
* Embarked

## Tasks Performed

### 1. Dataset Loading

The dataset was uploaded and loaded into a Pandas DataFrame using Google Colab.

### 2. Data Exploration

The following checks were performed:

* Dataset information (`info()`)
* Column names
* Data types
* Missing value analysis

### 3. Handling Missing Values

Missing values were identified in the following columns:

| Column   | Missing Values |
| -------- | -------------- |
| Age      | 177            |
| Cabin    | 687            |
| Embarked | 2              |

Actions taken:

* Missing values in **Age** were filled using the median value.
* Missing values in **Embarked** were filled using the mode value.
* The **Cabin** column was removed due to the large number of missing entries.

### 4. Data Normalization

Min-Max Scaling was applied to the numerical features:

* Age
* Fare

This transformed the values into a range between 0 and 1.

### 5. Outlier Analysis

The Interquartile Range (IQR) method was used to calculate:

* First Quartile (Q1)
* Third Quartile (Q3)
* Interquartile Range (IQR)
* Lower Bound
* Upper Bound

These values help identify potential outliers in the Age column.

### 6. Exporting the Cleaned Dataset

The cleaned dataset was exported as:

`titanic_cleaned.csv`

## Technologies Used

* Python
* Pandas
* Scikit-learn
* Google Colab

## Output

* `titanic_cleaned.csv` – Cleaned Titanic dataset
* `titanic.ipynb` – Google Colab notebook containing preprocessing steps

## Conclusion

The Titanic dataset was successfully cleaned and preprocessed by handling missing values, removing the Cabin column, normalizing numerical features, and preparing the dataset for further analysis and machine learning applications.
