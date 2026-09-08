# AI-ML-DCS-404-Python
This repository contains my Artificial Intelligence and Machine Learning practical work and projects completed as part of the DCS 404 course. It includes data analysis, regression, classification, tree-based algorithms, Naive Bayes, and machine learning prediction tasks using Python.

## Featured Project: Data Center Electricity Consumption Prediction
Predicted daily electricity consumption of data centres using machine learning. The project analysed facility characteristics, identified the key factors influencing electricity demand, and compared regression models to determine the most accurate approach.

Models & Results

Three regression models were evaluated: Linear Regression achieved an R² score of 0.6151, Ridge Regression achieved 0.6151, and Random Forest Regressor achieved the highest performance with an R² score of 0.9940. Hyperparameter tuning using GridSearchCV with 5-fold cross-validation identified 100 estimators and a maximum depth of 15 as the best parameters. The model achieved a cross-validation R² of 0.9938, closely matching the test score and indicating strong generalisation.

 The project focuses on predicting electricity consumption in a data center using different machine learning models and comparing their performance.

**Workflow**

EDA → Data Preprocessing → Model Training → Hyperparameter Tuning → Cross-Validation → Model Evaluation

Best Model

**Random Forest Regressor**

n_estimators = 100
max_depth = 15
5-fold Cross-Validation R² = 0.9938
Test R² = 0.9940

## **Other AI/ML Work**

Along with the Data Centre Electricity Consumption Prediction project, this repository includes practical AI/ML tasks covering regression, classification, Naive Bayes, decision trees, data preprocessing, prediction, and model evaluation. The work includes projects such as Corn Yield Prediction, Population Prediction, Tree-Based Algorithms, Naive Bayes Classification, and analysis of datasets including bank transactions, heart disease, IMDB movie ratings, and corn data. These exercises provided hands-on experience with different machine learning algorithms, datasets, and Python-based data analysis techniques.