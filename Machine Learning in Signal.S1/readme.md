# Session 1 – Machine Learning: Diabetes Prediction

## Project Overview

The objective of this exercise is to apply the fundamental steps of a Machine Learning workflow using Python and the Diabetes dataset.

The task focuses on data exploration, feature selection, model development, performance evaluation, and result interpretation.

## Task Requirements

### Task 1 – Data Loading and Exploration
- Load the Diabetes dataset.
- Convert the dataset into a structured DataFrame.
- Explore its dimensions, columns, data types, and basic information.
- Display the first few rows of the dataset.
- Examine the dataset description.

### Task 2 – Exploratory Data Analysis (EDA)
- Explore the distribution of the target variable.
- Create scatter plots to investigate relationships between selected features and the target.
- Calculate correlations between input features and the target variable.
- Visualize and identify the features with stronger correlations.

### Task 3 – Data Splitting
- Separate input features (X) from the target variable (y).
- Divide the dataset into training and testing sets.
- Use an 80/20 split.
- Set a random state to ensure reproducibility.
- Examine the dimensions and basic statistics of both sets.

### Task 4 – Feature Selection and Model Development
Build and compare three Linear Regression models:

- **Model 1:** Use only the feature with the highest correlation with the target.
- **Model 2:** Use all available input features.
- **Model 3:** Use the three features with the highest absolute correlations with the target.

Train each model using the training dataset.

### Task 5 – Model Evaluation
Evaluate all three models using:

- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)
- R-squared (R²)
- Explained Variance

Compare training and testing performance to assess model accuracy and generalization.

Identify which model performs better on the testing dataset.

### Task 6 – Prediction Visualization
- Generate predictions using the trained models.
- Compare actual values with predicted values.
- Create Actual vs. Predicted plots for all three models.
- Visualize the absolute correlations between features and the target.

## Bonus Tasks

### Bonus 1 – Residual Analysis
- Calculate residuals for the selected model.
- Create a residual plot.
- Examine the distribution and patterns of prediction errors.
- Identify the five observations with the largest absolute prediction errors.

### Bonus 2 – Additional Feature Selection
- Apply an absolute correlation threshold of 0.30.
- Select features that meet the threshold.
- Train an additional Linear Regression model.
- Evaluate and compare its performance with the previous models.

## Expected Deliverables

The exercise requires a complete implementation of the requested Machine Learning workflow, including:

- Data exploration and visualization.
- Feature selection.
- Training multiple Linear Regression models.
- Model evaluation and comparison.
- Prediction and residual analysis.
- Completion of the bonus tasks.

**Scope:** This README describes the exercise requirements only. Code implementations, outputs, visualizations, and the final report are provided separately.
