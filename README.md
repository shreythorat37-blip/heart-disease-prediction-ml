# Heart Disease Prediction Using Machine Learning

## Project Overview

This project explores machine learning techniques for predicting the presence of heart disease using patient-related attributes.

It covers data preprocessing, exploratory data analysis, model development, hyperparameter tuning, and performance evaluation using multiple classification algorithms.

## Objectives

- Analyze and preprocess the heart disease dataset.
- Perform exploratory data analysis and visualization.
- Develop and compare multiple machine learning classification models.
- Evaluate models using standard classification metrics.
- Identify the best-performing model based on test results.

## Technologies Used

- Python
- Google Colab
- Pandas and NumPy
- Matplotlib and Seaborn
- Scikit-learn
- Joblib

## Machine Learning Models

1. Logistic Regression
2. Decision Tree Classifier
3. Random Forest Classifier
4. Feedforward Neural Network (MLP)

## Methodology

1. Dataset loading and understanding
2. Data cleaning and preprocessing
3. Exploratory Data Analysis (EDA)
4. Feature encoding and scaling
5. Model training and testing
6. Cross-validation and hyperparameter tuning
7. Model evaluation and comparison
8. Feature importance analysis

## Model Performance

| Model | Accuracy | Precision | Recall | F1-score | ROC-AUC |
|---|---:|---:|---:|---:|---:|
| Logistic Regression | 85.25% | 83.33% | 90.91% | 86.96% | 89.39% |
| Random Forest | 77.05% | 74.36% | 87.88% | 80.56% | 88.64% |
| Neural Network | 77.05% | 78.79% | 78.79% | 78.79% | 86.69% |
| Decision Tree | 70.49% | 69.23% | 81.82% | 75.00% | 74.30% |

## Best Performing Model

Logistic Regression achieved the best overall test performance among the evaluated models, with:

- Accuracy: 85.25%
- Precision: 83.33%
- Recall: 90.91%
- F1-score: 86.96%
- ROC-AUC: 89.39%

## Project Structure

- `Heart_Disease_Prediction_Major_Project.ipynb` – Complete project implementation
- `heart.csv` – Dataset used for model development
- `Heart_Disease_Prediction_Internship_Project_Report.docx` – Project report
- `test_model_comparison.csv` – Test-set model performance
- `hyperparameter_search_results.csv` – Hyperparameter tuning results
- `cross_validation_stability.csv` – Cross-validation results
- `graphs/` – Project visualizations
- `README.md` – Project documentation

## Future Improvements

- Evaluate models on larger and more diverse datasets.
- Explore additional machine learning algorithms.
- Improve model performance through further optimization.
- Develop an interactive demonstration interface.
- Perform additional validation and fairness analysis.

## Disclaimer

This project is intended for educational and portfolio purposes only. It is not clinically validated and must not be used for medical diagnosis or treatment.

## Author

**Shrey Thorat**

GitHub: [shreythorat37-blip](https://github.com/shreythorat37-blip)
