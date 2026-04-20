# Level 1 - Task 1: Data Preprocessing for Machine Learning

## Overview
This project focuses on data preprocessing techniques for machine learning using the Sentiment Dataset. The notebook demonstrates handling missing values, text cleaning, categorical encoding, TF-IDF vectorization, and dataset splitting for training and testing.

## Dataset
- **File**: `Sentiment dataset.csv`
- **Description**: A dataset containing text data for sentiment analysis, with categorical labels.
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
1. Open `Task1.ipynb` in Jupyter Notebook.
2. Run the cells sequentially to:
   - Load and inspect the dataset
   - Handle missing values
   - Clean and preprocess text data
   - Encode categorical variables
   - Convert text to numerical features using TF-IDF
   - Split the dataset into training and testing sets

## Key Features
- Text preprocessing: Cleaning, lowercasing, removing special characters
- Feature engineering: TF-IDF vectorization for text data
- Categorical encoding: Label encoding for target variables
- Data splitting: Train-test split for model evaluation

## Results
- Preprocessed dataset ready for machine learning models
- Numerical features from text data
- Encoded labels for classification tasks

## Troubleshooting
- Ensure `Sentiment dataset.csv` is in the same directory as the notebook.
- If dependencies fail to install, try updating pip: `pip install --upgrade pip`
- For text processing issues, verify the dataset format and encoding.