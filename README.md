1. Libraries and Data Import

Imports standard data science libraries: numpy, pandas, sklearn, and xgboost.

Reads a dataset (train.csv) containing credit-related information such as age, number of loans, payments, income, and debt.

2. Data Cleaning and Preprocessing

Handles missing values and inconsistent data:

Fills missing numeric data with 0 or cleans string fields to extract numeric values (e.g., "Age", "Num_of_Loan", "Num_of_Delayed_Payment").

Removes unwanted characters (like $, _, commas) from numeric columns (Annual_Income, Outstanding_Debt, etc.).

Converts cleaned columns to appropriate data types (int/float).

Deals with categorical variables using OrdinalEncoder and LabelEncoder.

Splits the dataset into training and testing sets using train_test_split.

3. Model Training

Trains multiple machine learning models:

Logistic Regression

Random Forest (Classifier and Regressor)

XGBoost (Classifier and Regressor)

Some models predict categorical credit ratings (classification), while others predict numeric scores (regression).

4. Evaluation

Evaluates model performance using:

Accuracy score

Classification report (precision, recall, F1-score)

Mean squared error (MSE) for regression models.

Compares models to determine which performs best on the dataset.

5. Output / Results

Identifies the model with the best accuracy or lowest error for use in predicting future credit scores.
