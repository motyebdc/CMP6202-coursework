# CMP6202 – Email Spam Classification

## Overview

This project uses machine learning to classify emails as spam or legitimate using the Spambase dataset. It includes data preprocessing, SMOTE, model comparison, hyperparameter tuning and Random Forest evaluation.

## Requirements

- Google Colab (recommended) or Jupyter Notebook
- `spambase.csv` with the required column headers
- Python libraries: pandas, numpy, matplotlib, seaborn, scikit-learn and imbalanced-learn

## How to run

1. Download `CMP6202_Code.ipynb` and open it in [Google Colab](https://colab.research.google.com/).
2. Upload `spambase.csv` to a folder called `Dataset` in your Google Drive.
3. Connect Google Drive using the existing notebook cell.
4. Check that `DATA_PATH` points to the dataset folder:
   ```python
   DATA_PATH = "/content/drive/MyDrive/Dataset/"
   ```
5. Install any missing libraries if required:
   ```python
   %pip install pandas numpy matplotlib seaborn scikit-learn imbalanced-learn
   ```
6. Select **Runtime > Run all** to execute the notebook.

## Results

The notebook displays model comparisons, accuracy, precision, recall, F1-score, confusion matrix and ROC curve.
