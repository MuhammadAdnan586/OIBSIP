# Iris Flower Classification

**Oasis Infobyte SIP | Data Science Track | Task 1**

## Objective
Classify iris flowers into Setosa, Versicolor or Virginica using sepal and petal measurements.

## Dataset
Iris dataset from `sklearn.datasets.load_iris()` (150 samples, 4 features, 3 balanced classes).

## What the notebook covers
- EDA: shape, dtypes, null check, descriptive statistics
- Visualisations: pairplot, box plots, correlation heatmap
- Feature selection discussion (petal features are the most discriminative)
- Stratified 80/20 train/test split
- 4 classifiers: Logistic Regression, KNN, Decision Tree, Random Forest
- Accuracy, confusion matrix, classification report for each model, plus 5-fold cross-validation
- Best model: Logistic Regression (ties with KNN in cross-validation)

## Results
| Model | Test accuracy | 5-fold CV |
|---|---|---|
| KNN | 1.000 | 0.973 |
| Logistic Regression | 0.967 | 0.973 |
| Decision Tree | 0.933 | 0.953 |
| Random Forest | 0.900 | 0.967 |

## How to run
```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
jupyter notebook iris_classification.ipynb
```

## Files
- `iris_classification.ipynb`: full analysis with outputs
- `README.md`: this file
