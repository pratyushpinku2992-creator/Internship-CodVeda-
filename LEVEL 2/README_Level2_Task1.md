# Level 2 - Task 1: Logistic Regression for Binary Classification

## Overview
This project implements a Logistic Regression model for binary classification to predict customer churn using the churn-bigml-20.csv dataset. The notebook covers data loading, preprocessing, model training, coefficient interpretation, and evaluation with various metrics including ROC curve.

## Dataset
- **File**: `churn-bigml-20.csv`
- **Description**: The dataset contains customer information for a telecom company, including features like account length, area code, and usage patterns, with a target variable indicating whether the customer churned.
- **Source**: Included in the `LEVEL 2` folder.

## Prerequisites
- Python 3.x
- Jupyter Notebook or JupyterLab

## Installation
1. Navigate to the `LEVEL 2` directory.
2. Install the required dependencies:
   ```
   pip install -r requirements.txt
   ```

## Usage
1. Open `Task1.ipynb` in Jupyter Notebook.
2. Run the cells sequentially to:
   - Load and inspect the dataset
   - Handle missing values and encode categorical variables
   - Train the logistic regression model
   - Interpret model coefficients and odds ratios
   - Evaluate performance with accuracy, precision, recall, confusion matrix, and ROC curve

## Key Features
- Data preprocessing: Missing value handling, categorical encoding, feature scaling
- Model training: Logistic Regression with standard scaling
- Interpretation: Coefficient analysis and odds ratios
- Evaluation: Comprehensive metrics including ROC-AUC score

## Results
- Model accuracy, precision, recall, and AUC score
- Confusion matrix and classification report
- ROC curve visualization

## Troubleshooting
- Ensure `churn-bigml-20.csv` is in the same directory as the notebook.
- If dependencies fail to install, try updating pip: `pip install --upgrade pip`
- For visualization issues, ensure matplotlib is properly configured.