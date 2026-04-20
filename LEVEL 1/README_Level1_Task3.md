# Level 1 - Task 3: K-Nearest Neighbors (KNN) Classifier

## Overview
This project implements a K-Nearest Neighbors (KNN) classifier for classification tasks using the Iris dataset. The notebook covers model training, evaluation with various metrics, and performance comparison across different values of K.

## Dataset
- **File**: `iris.csv`
- **Description**: The Iris dataset contains measurements of sepal length, sepal width, petal length, and petal width for three species of iris flowers (Setosa, Versicolor, Virginica).
- **Source**: Included in the `LEVEL 1` folder.

## Prerequisites
- Python 3.x
- Jupyter Notebook or JupyterLab

## Installation
1. Navigate to the `LEVEL 1` directory.
2. Install the required dependencies:
   ```
   pip install -r requirements.txt
   ```

## Usage
1. Open `Task3.ipynb` in Jupyter Notebook.
2. Run the cells sequentially to:
   - Load and preprocess the dataset
   - Train the KNN classifier
   - Evaluate model performance with accuracy, confusion matrix, precision, and recall
   - Compare results for different K values

## Key Features
- KNN implementation: Classification with varying K values
- Model evaluation: Comprehensive metrics including confusion matrix and classification report
- Hyperparameter tuning: Testing different K values for optimal performance
- Data preprocessing: Scaling features for better KNN performance

## Results
- Accuracy scores for different K values
- Confusion matrix and detailed classification report
- Comparison of model performance across K parameters

## Troubleshooting
- Ensure `iris.csv` is in the same directory as the notebook.
- If dependencies fail to install, try updating pip: `pip install --upgrade pip`
- For visualization issues, ensure matplotlib is properly configured.