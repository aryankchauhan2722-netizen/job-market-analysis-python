# Job Market Analysis – AI & Data Science Jobs

**An Academic Data Science & Machine Learning Project**

# AI & Data Science Job Market Analysis

## 🚀 Live Project

[![Open in NBViewer](https://img.shields.io/badge/Open%20in-NBViewer-orange?logo=jupyter)](https://nbviewer.org/github/aryankchauhan2722-netizen/job-market-analysis-python/blob/main/Ai_Data_Science_job_analysis.ipynb)

[![Launch Binder](https://mybinder.org/badge_logo.svg)](https://mybinder.org/v2/gh/aryankchauhan2722-netizen/job-market-analysis-python/main?urlpath=lab/tree/Ai_Data_Science_job_analysis.ipynb)


## Project Overview

This project focuses on analyzing the AI and Data Science job market using Python and Machine Learning techniques. It explores salary trends, experience levels, job roles, employment types, remote work patterns, and company characteristics.

The analysis uses **9,260 records and 17 columns** to extract meaningful insights and build predictive machine learning models.

## Project Objectives

- Analyze AI and Data Science job market trends.
- Understand salary variations across experience levels and job roles.
- Explore remote, hybrid, and onsite work patterns.
- Identify relationships between job-related features.
- Predict salaries using Linear Regression.
- Classify jobs into high-salary and low-salary categories using Logistic Regression.

## Technologies & Tools

| Category | Technologies |
|---|---|
| Programming | Python |
| Development Environment | Jupyter Notebook |
| Data Manipulation | Pandas, NumPy |
| Data Visualization | Matplotlib, Seaborn |
| Machine Learning | Scikit-learn |
| Models | Linear Regression, Logistic Regression |

## Dataset Information

- **Total Records:** 9,260
- **Total Columns:** 17
- **Domain:** AI and Data Science Job Market
- **Dataset Format:** CSV

The dataset contains information related to salaries, experience levels, job roles, work types, industry, and company size.

**Dataset Source:** Kaggle  
Original dataset link: To be added.

## Project Workflow

### 1. Data Cleaning & Preprocessing

- Identified missing values in the dataset.
- Filled missing salary values using the median.
- Filled missing industry and company size values using the mode.
- Checked potential outliers using the Interquartile Range (IQR) method.
- Prepared the dataset for further analysis.

### 2. Exploratory Data Analysis (EDA)

Performed exploratory analysis using Pandas, Matplotlib, and Seaborn.

Analysis included:
- Salary distribution analysis.
- Experience-level comparisons.
- Job role analysis.
- Company size comparisons.
- Remote, hybrid, and onsite work analysis.
- Correlation heatmaps and box plots.

**Key Observation:** A strong positive correlation of approximately 0.98 was observed between experience and minimum salary in the analyzed dataset.

### 3. Machine Learning – Linear Regression

Developed a Linear Regression model to predict job salaries.

**Model Configuration:**
- Algorithm: Linear Regression
- Train-Test Split: 80:20

**Performance:**
- R² Score: 0.95
- Mean Absolute Error (MAE): Approximately $4,917

### 4. Machine Learning – Logistic Regression

Developed a Logistic Regression model to classify jobs into high-salary and low-salary categories.

**Model Performance:**
- Algorithm: Logistic Regression
- Classification Accuracy: 84%

## Model Performance Summary

| Model | Evaluation Metric | Result |
|---|---|---:|
| Linear Regression | R² Score | 0.95 |
| Linear Regression | MAE | ~$4,917 |
| Logistic Regression | Accuracy | 84% |

## Key Skills Demonstrated

- Python Programming
- Data Cleaning & Preprocessing
- Exploratory Data Analysis (EDA)
- Data Visualization
- Statistical Analysis
- Correlation Analysis
- Feature Analysis
- Linear Regression
- Logistic Regression
- Machine Learning Model Evaluation

## Project Structure

```text
job-market-analysis-python/
│
├── AI_Data_Science_job_analysis.ipynb
├── AI_Data_science_future_analysis.csv
└── README.md
```

## Conclusion

This project demonstrates the practical application of Python, Data Analytics, and Machine Learning in understanding AI and Data Science job market trends.

Through data preprocessing, exploratory analysis, visualization, and predictive modeling, the project provides insights into salary patterns and employment trends while showcasing practical data science skills.

---

**Project Type:** Academic Project  
**Domain:** Data Science & Data Analytics  
**Tools:** Python, Jupyter Notebook, Scikit-learn
