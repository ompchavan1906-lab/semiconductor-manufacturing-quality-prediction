# Semiconductor Manufacturing Quality Prediction

## Data Science Capstone Project

This project focuses on analyzing semiconductor manufacturing sensor data and developing machine learning models to predict manufacturing quality outcomes.

The objective is to identify patterns in sensor measurements, handle missing data and class imbalance, and classify production observations as Pass or Fail.

## Project Overview

Semiconductor manufacturing involves complex production processes where sensor measurements help monitor equipment and process conditions. Variations in these measurements may be associated with manufacturing quality.

This project applies data analysis and machine learning techniques to explore sensor data and predict quality outcomes.

## Dataset

- Total observations: 1,567
- Total columns: 592
- Numeric sensor features: 590
- Target column: `Pass/Fail`
- Pass label: `-1`
- Fail label: `1`

The dataset contains a significant class imbalance, with Pass observations representing approximately 93.36% and Fail observations approximately 6.64%.

The original dataset file `signal-data.xlsx` is not included in this repository.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Imbalanced-learn
- Google Colab

## Project Workflow

1. Data loading and inspection
2. Exploratory Data Analysis (EDA)
3. Missing value analysis
4. Data cleaning and preprocessing
5. Target distribution analysis
6. Feature analysis and correlation
7. Principal Component Analysis (PCA)
8. Train-test split
9. Handling class imbalance using SMOTE
10. Feature scaling
11. Machine learning model development
12. Cross-validation and hyperparameter tuning
13. Model evaluation
14. Model saving and verification

## Machine Learning Models

The project evaluates the following supervised machine learning algorithms:

- Logistic Regression
- Random Forest
- Support Vector Machine (SVM)

## Model Evaluation

The models are evaluated using:

- Accuracy
- Precision
- Recall
- F1-score
- ROC-AUC
- Confusion Matrix
- Classification Report

Because the dataset is imbalanced, accuracy alone is not sufficient to evaluate model performance. Recall and F1-score for the Fail class are especially important.

## Final Model

The notebook selects Support Vector Machine (SVM) as the final model.

Reported test results:

| Metric | Score |
|---|---:|
| Accuracy | 93.63% |
| Precision | 100.00% |
| Recall | 4.76% |
| F1-score | 9.09% |
| ROC-AUC | 66.24% |

Although the model achieves high accuracy, its recall for the Fail class is low. This indicates that the current model misses many failed manufacturing observations.

Further improvements are required before the model can be considered suitable for real-world manufacturing quality prediction.

## Project Files

- `Semiconductor_Manufacturing_Analysis.ipynb` — Google Colab notebook containing the project workflow and analysis.

## Future Improvements

- Improve detection of the minority Fail class
- Reduce data leakage during preprocessing and cross-validation
- Optimize model performance using appropriate evaluation metrics
- Explore additional feature selection techniques
- Develop a user-friendly prediction interface

## Disclaimer

This project is developed for academic and learning purposes. The model has not been validated for real-world industrial deployment.

## Author

Om Prakash Chavan

B.Tech Computer Science and Engineering
