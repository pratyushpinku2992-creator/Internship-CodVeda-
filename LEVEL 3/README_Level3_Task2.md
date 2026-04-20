# Level 3 - Task 2: Support Vector Machine (SVM) for Classification

## Overview
This project implements Support Vector Machine (SVM) classifiers using different kernels to classify the Iris dataset. The notebook compares linear and RBF kernel performance, visualizes decision boundaries, and evaluates models using multiple metrics.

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
1. Open `Level3_Task2.ipynb` in Jupyter Notebook.
2. Run the cells sequentially to:
   - Load and preprocess the dataset
   - Train SVM classifiers with linear and RBF kernels
   - Evaluate and compare model performance
   - Visualize decision boundaries for both kernels
   - Generate performance metrics including accuracy, precision, recall, and AUC

## Key Features
- SVM Implementation: Linear and RBF kernel models
- Data preprocessing: Feature scaling with StandardScaler
- Model comparison: Side-by-side evaluation of different kernels
- Visualization: Decision boundary plots for classifier interpretation
- Comprehensive evaluation: Accuracy, precision, recall, confusion matrix, and ROC-AUC metrics

## Results
- Model comparisons between linear and RBF kernels
- Decision boundary visualizations
- Performance metrics and classification reports

## Troubleshooting
- Ensure `iris.csv` is in the same directory as the notebook.
- If dependencies fail to install, try updating pip: `pip install --upgrade pip`
- For visualization issues, ensure matplotlib is properly configured.