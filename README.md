# Predicting Student Academic Performance Using Machine Learning

## Project Overview

This academic project was developed for CDS 303 at George Mason University to investigate how study habits, previous grades, attendance, and lifestyle factors can predict student academic performance using machine learning.

## Objectives

- Predict final exam scores using regression models.
- Predict final letter grades using classification models.
- Identify the most influential predictors of academic performance.
- Compare the performance of different machine learning algorithms.

## Technologies Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## Dataset

The Student Performance and Study Habits Dataset, sourced from Kaggle and published by Harshada Patil, contains 1,000 student records and 12 attributes.

## Methodology

- Data cleaning and preprocessing
- Exploratory data analysis
- Missing value imputation
- One-hot encoding
- Stratified 80/20 training and testing split
- Five-fold cross-validation
- Decision Tree regression and classification
- Random Forest regression and classification
- Model evaluation and feature importance analysis

## Key Findings

- Random Forest outperformed Decision Tree and baseline models.
- The Random Forest regression model achieved a mean absolute error of 5.08 exam-score points.
- The Random Forest classification model achieved 62% accuracy.
- Study time, previous grades, and attendance were the strongest predictors of exam performance.
- Rare letter grades were more difficult to classify.

## Repository Contents

| File | Description |
| --- | --- |
| student_performance_prediction.ipynb | Complete Python machine learning implementation |
| student_performance_dataset.csv | Student performance dataset |
| README.md | Project documentation |

## How to Run the Project

1. Download the repository.
2. Install the required Python libraries:

   pip install jupyter pandas numpy matplotlib seaborn scikit-learn

3. Open the Jupyter Notebook.
4. Ensure the CSV file is in the same directory as the notebook.
5. Run all notebook cells.

## Limitations

The findings demonstrate predictive associations rather than causal relationships. Further research is necessary to evaluate model fairness and generalizability.

## Academic Affiliation

George Mason University

Department of Computational and Data Sciences

CDS 303 | Fall 2026
