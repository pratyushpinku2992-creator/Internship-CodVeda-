# Level 2 - Task 2: Decision Tree Classifier

## Overview
This project implements a Decision Tree Classifier to predict flower species using the Iris dataset. The notebook demonstrates data preprocessing, model training, visualization, pruning to prevent overfitting, and evaluation metrics.

## Dataset
- **File**: `iris.csv`
- **Description**: The Iris dataset contains measurements of sepal length, sepal width, petal length, and petal width for three species of iris flowers (Setosa, Versicolor, Virginica).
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
1. Open `Task2.ipynb` in Jupyter Notebook.
2. Run the cells sequentially to:
   - Load and preprocess the dataset
   - Train the decision tree model
   - Visualize the tree structure
   - Prune the tree for better generalization
   - Evaluate model performance with accuracy and F1-score

## Key Features
- Data preprocessing: Handling missing values and encoding categorical targets
- Model training: Decision Tree Classifier with and without pruning
- Visualization: Tree plots before and after pruning
- Evaluation: Accuracy, F1-score, confusion matrix, and classification report

## Results
- **Before Pruning**: Full tree visualization and metrics
- **After Pruning**: Simplified tree (max_depth=3) with improved generalization

## Troubleshooting
- Ensure `iris.csv` is in the same directory as the notebook.
- If dependencies fail to install, try updating pip: `pip install --upgrade pip`
- For visualization issues, ensure matplotlib is properly configured.