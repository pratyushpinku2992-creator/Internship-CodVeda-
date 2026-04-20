# Level 3 - Task 1: Random Forest Classifier

## Overview
This project implements a Random Forest classifier on the Iris dataset with comprehensive hyperparameter tuning, cross-validation, and feature importance analysis. The notebook demonstrates ensemble learning techniques and model optimization strategies.

## Dataset
- **File**: `iris.csv`
- **Description**: The Iris dataset contains measurements of sepal length, sepal width, petal length, and petal width for three species of iris flowers (Setosa, Versicolor, Virginica).
- **Source**: Included in the `LEVEL 3` folder.

## Prerequisites
- Python 3.x
- Jupyter Notebook or JupyterLab

## Installation
1. Navigate to the `LEVEL 3` directory.
2. Install the required dependencies:
   ```
   pip install -r requirements.txt
   ```

## Usage
1. Open `Level3_Task1.ipynb` in Jupyter Notebook.
2. Run the cells sequentially to:
   - Load and preprocess the dataset
   - Train Random Forest classifier with default parameters
   - Perform hyperparameter tuning (n_estimators and max_depth)
   - Execute cross-validation for robust evaluation
   - Evaluate model performance with accuracy, precision, recall, and F1-score
   - Analyze feature importance to understand model decisions

## Key Features
- Random Forest Implementation: Ensemble learning with multiple decision trees
- Hyperparameter Tuning: Optimization of n_estimators and max_depth
- Cross-validation: K-fold validation for reliable performance estimates
- Feature Importance: Visualization of which features contribute most to predictions
- Comprehensive evaluation: Accuracy, F1-score, precision, recall, and confusion matrix

## Results
- Optimal hyperparameter values
- Cross-validation scores
- Feature importance rankings
- Model performance metrics and classification reports

## Troubleshooting
- Ensure `iris.csv` is in the same directory as the notebook.
- If dependencies fail to install, try updating pip: `pip install --upgrade pip`
- For visualization issues, ensure matplotlib is properly configured.