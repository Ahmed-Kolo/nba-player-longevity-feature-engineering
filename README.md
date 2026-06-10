NBA Player Longevity Prediction: Feature Engineering and Data Preparation

Project Overview

This project focuses on preparing NBA player performance data for machine learning by applying feature engineering techniques. The objective is to create a clean and informative dataset that can be used to predict whether an NBA player will remain active in the league for at least five years.

Dataset

The dataset contains NBA player performance statistics and a target variable named "target_5yrs", which indicates whether a player stayed in the NBA for five years or more.

Project Objectives

- Define the target variable ("target_5yrs") as the dependent variable.
- Remove non-predictive features that may introduce noise or data leakage.
- Analyze relationships among variables using correlation analysis.
- Create new performance metrics through feature engineering.
- Handle missing values to ensure data quality.
- Produce a machine-learning-ready dataset.

Feature Engineering Workflow

1. Target Variable Definition

The "target_5yrs" column was identified and preserved as the prediction target.

2. Feature Selection

Non-predictive columns such as player names and index columns were removed because they do not contribute meaningful information for predicting player longevity.

3. Feature Engineering

The following derived metrics were created:

- Points Per Minute (PPM): Measures scoring efficiency relative to playing time.
- Assist-to-Turnover Ratio (ATR): Measures playmaking effectiveness and ball control.

These engineered features provide additional insights into player performance.

4. Missing Value Treatment

Missing values were handled using median imputation to maintain data consistency while minimizing the impact of outliers.

5. Correlation Analysis

A correlation matrix was generated to identify highly correlated features. Redundant variables with strong correlations were removed to reduce multicollinearity and improve model interpretability.

Results

The final dataset:

- Contains cleaned and relevant features.
- Includes engineered performance metrics.
- Has reduced redundancy among predictors.
- Is suitable for machine learning model development.

Tools Used

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn

Author

Ahmed Abdullahi Kolo
