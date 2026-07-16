# Titanic Dataset – Data Cleaning & Exploratory Data Analysis (EDA)

## Project Overview

This project focuses on performing **Data Cleaning** and **Exploratory Data Analysis (EDA)** on the Titanic dataset to uncover meaningful patterns and factors that influenced passenger survival.

The workflow includes data preprocessing, handling missing values, removing inconsistencies, visualizing important trends, and extracting actionable insights from the dataset.

This project was completed as part of the **Prodigy InfoTech Data Science Internship**.

---

# Project Objective

The primary objective of this project is to transform raw Titanic passenger data into a clean and structured dataset, perform comprehensive exploratory analysis, and identify the relationships between passenger characteristics and survival outcomes.

---

# Dataset Information

**Dataset:** Titanic Passenger Dataset

The dataset contains demographic and travel-related information for passengers aboard the RMS Titanic, including:

* Passenger Class (Pclass)
* Passenger Name
* Gender
* Age
* Ticket Fare
* Embarkation Port
* Survival Status

---

# Tools and Technologies

* Python
* Google Colab
* Pandas
* NumPy
* Matplotlib
* Seaborn

---

# Project Workflow

## 1. Data Exploration

* Loaded the dataset using Pandas
* Examined dataset dimensions
* Reviewed feature names and data types
* Generated descriptive statistics

## 2. Data Preprocessing

* Identified missing values
* Replaced missing Age values using the median
* Filled missing Embarked values using the most frequent category
* Removed the Cabin column due to a high percentage of missing data
* Eliminated duplicate records
* Prepared the dataset for analysis

## 3. Exploratory Data Analysis (EDA)

Conducted visual and statistical analysis to understand passenger characteristics through:

* Survival Distribution
* Gender Distribution
* Passenger Class Distribution
* Age Distribution
* Fare Distribution
* Survival by Gender
* Survival by Passenger Class
* Survival by Embarkation Port
* Fare Outlier Detection
* Correlation Heatmap
* Pairwise Feature Relationships

---

# Key Findings

The exploratory analysis revealed several important observations:

* Female passengers had a considerably higher survival rate than male passengers.
* Passengers traveling in first class experienced the highest survival probability.
* The majority of passengers were between 20 and 40 years of age.
* Ticket fare values contained noticeable outliers.
* Passenger class showed a strong association with survival.
* Age exhibited a relatively weaker relationship with survival when compared to passenger class.

---

# Project Structure

```text
PRODIGY_DS_02/
│
├── data/
├── images/
├── PRODIGY_DS_02.ipynb
├── README.md
├── requirements.txt
└── LICENSE
```

---

# Skills Demonstrated

* Data Cleaning and Preprocessing
* Exploratory Data Analysis (EDA)
* Missing Value Treatment
* Data Visualization
* Statistical Exploration
* Correlation Analysis
* Python Programming
* Data Interpretation and Insight Generation

---

# Future Enhancements

Potential improvements for this project include:

* Building an Interactive Dashboard using Plotly
* Applying Feature Engineering techniques
* Developing Predictive Machine Learning Models
* Performing Advanced Statistical Analysis
* Creating Interactive Visualizations
* Comparing Multiple Classification Algorithms

---

# Author

**Janani VS**

B.Tech in Artificial Intelligence & Data Science

