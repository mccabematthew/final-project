# Breast Cancer Classification Final Project

## Project Goal

The goal of this project is to build a classification model that predicts whether a breast tumor is malignant or benign using numeric diagnostic measurements.

## Dataset

This project uses the Breast Cancer Wisconsin dataset from `sklearn.datasets`. The dataset contains measurements computed from digitized images of breast mass cell nuclei.

Target variable:

- `0`: malignant
- `1`: benign

## Model Used

The final model is a logistic regression classifier. Logistic regression was selected because the response variable is binary and the model is easy to interpret.

## Project Workflow

The notebook includes:

1. Data wrangling with a reusable `wrangle` function
2. Exploratory data analysis
3. Outlier review
4. Train-test split
5. Baseline model
6. Logistic regression model
7. Model evaluation using accuracy, precision, recall, F1-score, and ROC AUC
8. Confusion matrix, ROC curve, and feature importance visualization

## Files

- `final_project_breast_cancer_classification.ipynb`: main project notebook
- `README.md`: project overview
- `requirements.txt`: Python packages used
- `.gitignore`: files to ignore in GitHub

## How to Run

Install the required packages:

```bash
pip install -r requirements.txt
```

Then open and run the notebook:

```bash
jupyter notebook final_project_breast_cancer_classification.ipynb
```