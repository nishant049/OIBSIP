# Fraud Detection Project

This project uses the credit card fraud dataset from the `data` folder and builds a simple fraud detection workflow in a Jupyter notebook.

## Files

- `notebooks/ShubhGoel_7.ipynb` - main notebook with data loading, EDA, plots, and a basic logistic regression model
- Dataset Source:
https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud
- `images/` - saved plots from the notebook

## What the notebook does

- loads and checks the dataset
- shows the class imbalance
- plots transaction amount patterns
- trains a simple Logistic Regression model
- prints accuracy, ROC AUC, and classification report
- saves plots into the `images` folder

## How to run

1. Open the notebook in Jupyter.
2. Run the cells from top to bottom.
3. Check the `images` folder for saved plots.

## Notes

- The code is written in a simple style so it is easy to understand.
- The dataset is highly imbalanced, so the notebook uses `class_weight='balanced'` in the model.
