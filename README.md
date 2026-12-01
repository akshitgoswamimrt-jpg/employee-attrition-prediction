# Employee Attrition Prediction

## Project Overview

Employee attrition is a major challenge for organizations. Frequent employee departures can increase recruitment costs, affect productivity, and disrupt business operations.

This project uses **Machine Learning classification techniques** to analyze employee data and predict whether an employee is likely to leave an organization.

The objective is to identify potential employee attrition and provide insights that can support data-driven HR decisions.

## Project Objectives

- Analyze employee data to identify attrition patterns.
- Perform Exploratory Data Analysis (EDA).
- Clean and preprocess the dataset.
- Perform feature selection.
- Build and compare Logistic Regression models.
- Handle class imbalance using SMOTE.
- Optimize the classification threshold.
- Generate final employee attrition predictions.

## Technologies & Libraries

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Imbalanced-learn
- Jupyter Notebook

## Dataset Information

The project uses two datasets:

| Dataset | Records | Features |
|---|---:|---:|
| Training Dataset | 1,176 | 16 |
| Testing Dataset | 294 | 15 |

The training dataset contains the target variable `attrition`, while the testing dataset is used to generate final predictions.

## Project Workflow

1. Data Loading and Inspection
2. Data Cleaning
3. Exploratory Data Analysis (EDA)
4. Data Preprocessing
5. Categorical Encoding
6. Feature Scaling
7. Feature Selection
8. Logistic Regression Model Development
9. Model Comparison
10. Class Imbalance Handling using SMOTE
11. Classification Threshold Optimization
12. Final Predictions

## Model Development & Evaluation

Three Logistic Regression models were developed and compared using different feature sets.

| Model | Accuracy | Precision | Recall | F1-Score | ROC-AUC |
|---|---:|---:|---:|---:|---:|
| Model A | 86.86% | 68.42% | 34.21% | 45.61% | 0.7872 |
| Model B | 86.44% | 66.67% | 31.58% | 42.86% | 0.7920 |
| Model C | 85.17% | 61.54% | 21.05% | 31.37% | 0.7963 |

## Model Optimization

Class imbalance was addressed using SMOTE on the training data.

Threshold tuning was performed to improve the balance between precision and recall.

The selected classification threshold was **0.65**, which achieved:

- Accuracy: 80.9%
- Precision (Attrition): 43.1%
- Recall (Attrition): 57.9%
- F1-Score (Attrition): 49.4%

These are validation results, not test-set performance.

## Final Predictions

The optimized model generated predictions for all 294 records in the testing dataset.

**Prediction Summary:**

- No Attrition: 237 employees
- Attrition: 57 employees
- Total Predictions: 294

The final prediction file includes:

- Employee_ID
- Predicted_Attrition
- Attrition_Status
- Attrition_Probability
- Decision_Threshold

Note: The test dataset does not contain actual attrition labels. Therefore, test accuracy could not be calculated.

## Repository Structure

```text
Employee-Attrition-Prediction/
│
├── Dataset/
│   ├── train.csv
│   └── test.csv
│
├── Employee_Attrition_Prediction_Case_Study.ipynb
│
├── Employee_Attrition_Final_Predictions.csv
│
└── README.md
```

## Key Learnings

- Practical implementation of an end-to-end Machine Learning workflow.
- Data preprocessing and feature engineering.
- Feature selection and model comparison.
- Handling imbalanced classification datasets.
- Understanding precision, recall, F1-score and ROC-AUC.
- Classification threshold optimization.
- Generating predictions for unseen data.

## Future Improvements

- Experiment with additional classification algorithms.
- Explore hyperparameter optimization.
- Evaluate model performance when actual test labels become available.
- Develop an interactive employee attrition prediction dashboard.

## About the Author

**Akshit Goswami**

🎓 **Education:** BS in Data Science & Artificial Intelligence — IIT Madras  
📍 **Location:** India  
💼 **Career Goal:** Aspiring Data Scientist  

### Areas of Interest
- Data Science
- Artificial Intelligence
- Machine Learning (AI/ML)
- Data Analytics

### Technical Skills
- **Programming:** Python, SQL
- **Data Analysis:** Pandas, NumPy
- **Data Visualization:** Matplotlib
- **Other:** Exploratory Data Analysis (EDA), Data Visualization

### Connect With Me

- **GitHub:** [akshitgoswamimrt-jpg](https://github.com/akshitgoswamimrt-jpg)
- **LinkedIn:** [Akshit Goswami](https://www.linkedin.com/in/akshitgoswami-iitm/)
- **Kaggle:** [goswamiakshit](https://www.kaggle.com/goswamiakshit)
  



---
*This project was developed as part of my practical Machine Learning learning journey.*
