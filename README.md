# ML Pipelines and Cross-Validation

## Project Overview
This project demonstrates how to build a complete Machine Learning pipeline using Scikit-learn. It combines data preprocessing, feature scaling, categorical encoding, model training, and cross-validation while preventing data leakage.

## Dataset
- Dataset: Titanic Dataset
- Target Variable: Survived
- Numerical Features: Pclass, Age, SibSp, Parch, Fare
- Categorical Features: Sex, Embarked

## Technologies Used
- Python
- Google Colab
- Pandas
- NumPy
- Scikit-learn
- Matplotlib

## Implementation
1. Data loading and preprocessing
2. Train-test splitting
3. Missing value imputation
4. Numerical feature scaling using StandardScaler
5. Categorical encoding using OneHotEncoder
6. ColumnTransformer for preprocessing
7. Logistic Regression model
8. 5-Fold Stratified Cross-Validation
9. Model evaluation and visualization

## Data Leakage Prevention
All preprocessing steps are included inside the Scikit-learn Pipeline. Cross-validation is performed only on training data. The test dataset is kept separate and used only for final model evaluation.

## Evaluation Metrics
- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix
- Cross-Validation Accuracy

## How to Run
1. Open the notebook in Google Colab.
2. Run all cells sequentially.
3. View the cross-validation scores and final evaluation results.

## Outcome
Successfully implemented a leak-free Machine Learning pipeline with preprocessing and 5-fold cross-validation.
