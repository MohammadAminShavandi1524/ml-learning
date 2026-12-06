# Used Car Price Prediction

## Project Overview

A machine learning project for predicting used car prices
and classifying vehicles into three price categories.

## Dataset

Download the original dataset from the following link:

[Download Used Cars Dataset](https://zenodo.org/records/10457828/files/Used%20Cars%20Dataset.zip?download=1)

Extract the ZIP file and place `vehicles.csv` in the
root directory of the project.

## Dataset Statistics

| Description                |   Value |
| -------------------------- | ------: |
| Original Samples           | 426,880 |
| Cleaned Samples            | 381,338 |
| Removed Samples            |  45,542 |
| Retained Data              |  89.33% |
| Original Selected Features |       8 |
| Encoded Features           |      83 |
| Training Samples           | 305,904 |
| Testing Samples            |  75,434 |

## Installation

Create a virtual environment:

```bash
python -m venv .venv
```

Activate the environment on Windows:

```powershell
.venv\Scripts\Activate.ps1
```

Install the required libraries:

```bash
pip install pandas numpy matplotlib seaborn scipy scikit-learn joblib jupyter ipykernel
```

## Execution Order

Run the following Jupyter notebooks in order:

1. `data_cleaning.ipynb`
2. `data_analysis.ipynb`
3. `data_preprocessing.ipynb`
4. `linear_regression.ipynb`
5. `polynomial_regression.ipynb`
6. `ridge_regression.ipynb`
7. `lasso_regression.ipynb`
8. `decision_tree_regression.ipynb`
9. `random_forest_regression.ipynb`
10. `regression_comparison.ipynb`
11. `classification.ipynb`
12. `final_summary.ipynb`

All generated datasets, preprocessing files, and trained
models are recreated during notebook execution.

## Regression Results

| Model         | Test R2 | Test MAE | Test RMSE |
| ------------- | ------: | -------: | --------: |
| Random Forest |  0.6908 |  4782.05 |   7087.36 |
| Decision Tree |  0.6394 |  5149.57 |   7653.85 |
| Ridge         |  0.5454 |  6206.08 |   8594.22 |
| Linear        |  0.5448 |  6207.36 |   8599.70 |
| Lasso         |  0.5407 |  6240.13 |   8638.37 |
| Polynomial    |  0.4463 |  5083.34 |   9484.36 |

Random Forest achieved the best regression performance
among the evaluated models.

## Classification Results

Model: Decision Tree Classifier

| Metric          |  Value |
| --------------- | -----: |
| Train Accuracy  | 79.06% |
| Test Accuracy   | 73.90% |
| Macro Precision | 0.7402 |
| Macro Recall    | 0.7423 |
| Macro F1-Score  | 0.7410 |

### Price Categories

- Low: $10,000 or less
- Medium: Above $10,000 and up to $25,000
- High: Above $25,000

## Project Limitations

- Prices represent advertised prices, not final sale prices.
- Model hyperparameters were not optimized.
- IQR filtering was performed before the train/test split.
- Classification price thresholds were manually defined.
- Models were compared using the same test dataset.
- Missing VIN values may prevent complete duplicate grouping.

## Conclusion

The project covers data cleaning, feature selection,
variance analysis, preprocessing, regression,
classification, model evaluation, and confusion matrix
analysis.

Large datasets, generated preprocessing files, and trained
models are excluded from Git using `.gitignore`.
