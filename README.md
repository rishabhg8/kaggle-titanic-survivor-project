# Titanic Survival Prediction

## Project Overview

This project implements machine learning models to predict passenger survival on the Titanic. Using passenger data such as age, class, fare, and cabin information, we build several classification models to predict whether a passenger survived the Titanic disaster.

## Data Preprocessing Steps

1. Data Cleaning
   - Removed less relevant features (Name, Ticket)
   - Handled missing values:
     - Age: Filled with mean
     - Fare: Filled with mean
     - Cabin: Filled with 'X000'
     - Embarked: Filled with 'X'

2. Feature Engineering
   - Cabin feature split into:
     - Cabin letter (deck level)
     - Cabin number
   - Created new features:
     - Pclass_bin_Fare: Fare divided by Passenger Class
     - Pclass_bin_sex: Passenger Class adjusted by gender

3. Categorical Encoding
   - One-hot encoding for:
     - Cabin letter
     - Embarked port
     - Sex
   - Removed redundant dummy columns
   - Converted cabin numbers to numeric values

## Models Implemented

Four classification models were tested:

1. Logistic Regression
2. XGBoost Classifier
3. Random Forest Classifier (Best performing)
4. Decision Tree Classifier

## Features Used

- Passenger Class (Pclass)
- Age
- Sex (encoded)
- Number of Siblings/Spouses (SibSp)
- Number of Parents/Children (Parch)
- Fare
- Embarked Port (encoded)
- Cabin Information (split and encoded)
- Engineered Features:
  - Pclass_bin_Fare
  - Pclass_bin_sex

## Files

- `project.ipynb`: Main notebook containing all analysis and modeling code
- `train.csv`: Training dataset (not included in repo)
- `test.csv`: Test dataset (not included in repo)
- `output.csv`: Final predictions file (not included in repo)

## Libraries Used

- pandas: Data manipulation and analysis
- numpy: Numerical operations
- matplotlib: Data visualization
- scikit-learn: Machine learning tools (LogisticRegression, RandomForest, DecisionTree)
- xgboost: XGBoost implementation

## How to Run

1. Clone the repository
2. Download the Titanic dataset from Kaggle
3. Place the train.csv and test.csv files in the project directory
4. Run the notebook cells sequentially
5. Final predictions will be saved in output.csv

## Model Evaluation

The models were evaluated using accuracy score on a 20% test split of the training data. The Random Forest Classifier was selected as the final model based on its superior performance.