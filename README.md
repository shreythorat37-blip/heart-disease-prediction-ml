# Heart Disease Prediction Using Machine Learning

## Project Overview
This project develops and compares machine learning classification models to predict the presence of heart disease using patient medical attributes.

The project explores supervised learning techniques, data preprocessing, exploratory data analysis, model optimization, and performance evaluation.

## Objectives
- Develop a binary classification system for heart disease prediction.
- Compare multiple machine learning algorithms.
- Perform exploratory data analysis and data visualization.
- Evaluate models using standard classification metrics.
- Identify the best-performing model.

## Technologies Used
- Python
- Google Colab
- Pandas and NumPy
- Matplotlib and Seaborn
- Scikit-learn
- Joblib

## Machine Learning Algorithms
1. Logistic Regression
2. Decision Tree Classifier
3. Random Forest Classifier
4. Artificial Neural Network (MLP)

## Methodology
1. Data collection and understanding
2. Data preprocessing and cleaning
3. Exploratory Data Analysis (EDA)
4. Feature encoding and scaling
5. Training and testing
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
Logistic Regression achieved the highest test accuracy of 85.25% and ROC-AUC of 89.39% among the evaluated models.

## Project Structure
- `Heart_Disease_Prediction_Major_Project.ipynb` – Complete implementation
- `heart.csv` – Dataset
- `README.md` – Project documentation
- `Heart_Disease_Project_Report_Template.docx` – Academic report template
- `results/` – Model evaluation and validation results

## Future Scope
- Evaluate models using larger and independent datasets.
- Explore additional machine learning and deep learning techniques.
- Develop an interactive demonstration interface.
- Perform further validation and fairness analysis.

- ## Project Visualizations

### 1. Target Distribution
![Target Distribution](graphs/Age Distribution by Target.png)

### 2. Correlation Heatmap
![Correlation Heatmap](graphs/correlation_heatmap.png)

### 3. Age Distribution
![Age Distribution](graphs/age_distribution.png)

### 4. Model Comparison
![Model Comparison](graphs/model_comparison.png)

### 5. Confusion Matrices
![Confusion Matrices](graphs/confusion_matrices.png)

### 6. ROC Curves
![ROC Curves](graphs/roc_curves.png)

## Disclaimer
This project is developed for academic and educational purposes only. It is not clinically validated and must not be used for medical diagnosis or treatment.
