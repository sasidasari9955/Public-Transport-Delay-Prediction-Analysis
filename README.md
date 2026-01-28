# Public Transport Delay Prediction Analysis 🚆

## Overview
This project implements an end-to-end machine learning pipeline to analyze and predict public transport departure delays. The goal is to uncover delay patterns, identify high-impact routes, and build a predictive model using historical transport data.

## Objectives
- Analyze historical public transport delay data
- Identify temporal and route-based delay patterns
- Predict departure delays using machine learning
- Evaluate model performance using regression metrics

## Dataset
The dataset consists of public transport departure records containing:
- Timestamps and date information
- Route and service identifiers
- Departure delay values (target variable)

*(Add dataset source or description here if applicable.)*

## Project Workflow
1. **Data Preprocessing**
   - Handling missing values
   - Datetime parsing and feature extraction
   - Feature scaling and data cleaning

2. **Exploratory Data Analysis (EDA)**
   - Delay distribution analysis
   - Route-wise delay comparison
   - Time-series analysis for daily trends
   - Identification of high-impact routes

3. **Feature Engineering**
   - Time-based features (day of week, hour)
   - Encoded categorical variables

4. **Model Training**
   - Random Forest Regressor
   - Model tuning for improved performance

5. **Model Evaluation**
   - Mean Absolute Error (MAE)
   - Root Mean Squared Error (RMSE)
   - R² Score

## Results
The Random Forest model effectively captures non-linear relationships in the data and demonstrates strong predictive performance. Time-based features and route identifiers were among the most influential factors in predicting delays.


## Visualizations
The project includes:
- Delay distribution plots
- Boxplots for route-level delay comparison
- Daily delay trend analysis
- Time-series visualizations

## Technologies Used
- **Language:** Python
- **Libraries:** Pandas, NumPy, scikit-learn, Matplotlib
- **Concepts:** Machine Learning, Regression, Exploratory Data Analysis, Time-Series Analysis
