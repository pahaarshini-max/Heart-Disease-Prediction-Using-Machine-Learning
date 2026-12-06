# Heart Disease Prediction Using Machine Learning

## Project Overview
This project uses machine learning classification algorithms to predict the presence or absence of heart disease based on clinical patient data.

## Objectives
- Analyse clinical data related to heart disease.
- Perform data cleaning and preprocessing.
- Visualise important patterns and relationships.
- Build and compare machine learning models.
- Identify the best-performing model.

## Dataset
- Total records: 180
- Clinical features: 13
- Target variable: `heart_disease_present`
  - 0 – No heart disease
  - 1 – Heart disease present

## Machine Learning Algorithms
1. Logistic Regression
2. K-Nearest Neighbors (KNN)
3. Support Vector Machine (SVM)
4. Decision Tree
5. Random Forest
6. Gradient Boosting

## Model Evaluation
Models are evaluated using:
- Accuracy
- Precision
- Recall
- F1-score
- ROC-AUC

## Best Model
The original Gradient Boosting model achieved:

- Accuracy: 91.67%
- Precision: 84.21%
- Recall: 100%
- F1-score: 91.43%
- ROC-AUC: 95.31%

These are preliminary results from a small test dataset and should not be interpreted as clinical validation.

## Technologies Used
- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Joblib

## Project Files
- `Heart_Disease_Prediction.ipynb` – Project implementation
- `values.csv` – Clinical feature data
- `labels.csv` – Target labels
- `requirements.txt` – Required Python libraries

## Conclusion
The project demonstrates how machine learning algorithms can be applied to clinical data for heart disease classification.

## Disclaimer
This project is intended for educational purposes only and must not be used as a substitute for professional medical diagnosis.
