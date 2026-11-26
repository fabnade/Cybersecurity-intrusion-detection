# Cybersecurity Intrusion Detection

A machine learning project that classifies network sessions as **normal** or **attack**.

## Dataset
[Cybersecurity Intrusion Detection Dataset](https://www.kaggle.com/datasets/dnkumars/cybersecurity-intrusion-detection-dataset) from Kaggle. The CSV is not included in this repository.

## Workflow
1. Data cleaning: missing values and duplicates
2. Correlation and outlier analysis
3. Stratified 80/20 train-test split
4. Preprocessing pipeline: imputation, scaling and one-hot encoding
5. Training: Logistic Regression (baseline) and Random Forest
6. Evaluation: accuracy, precision, recall, F1, ROC AUC, confusion matrix and feature importance

## How to run
1. Download `cybersecurity_intrusion_data.csv` from Kaggle into the project folder.
2. Install the libraries: `pip install -r requirements.txt`
3. Open the notebook: `jupyter notebook intrusion_detection.ipynb`
4. Run all cells.

## Author
Abhashya Shukla
