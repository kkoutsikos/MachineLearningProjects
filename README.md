Machine Learning Projects (ECE NTUA 2024-25)

This repository contains two individual laboratory projects developed for the Machine Learning course at the School of Electrical and Computer Engineering (ECE), National Technical University of Athens (NTUA), for the academic year 2024-2025.

Author: Konstantinos Koutsikos
📂 Repository Structure
1. Rainfall Prediction (Binary Classification)

    File: ML24_labproject1_03400255_KoutsikosKonstantinos.ipynb

    Description: This project builds a robust machine learning pipeline to predict whether it will rain the next day in Australia based on daily weather observations. The focus is on handling real-world data issues and optimizing preprocessing steps.

    Key Highlights:

        Dataset: Rain in Australia (Features: Location, Temperature, Wind, Humidity, Pressure, etc.).

        Preprocessing Pipeline:

            Imputation: Handling missing numerical (SimpleImputer, KNNImputer) and categorical data.

            Encoding: Transforming categorical variables using OneHotEncoder.

            Scaling: Normalization and Standardization (MinMaxScaler, StandardScaler).

        Feature Selection: Dimensionality reduction using SelectKBest (Chi-squared test).

        Goal: Predict the target variable RainTomorrow.

2. Breast Cancer Diagnosis (Ensemble & Unsupervised Learning)

    File: ML24_labproject2_03400255_KoutsikosKonstantinos.ipynb

    Description: This project applies advanced Ensemble Learning methods for classification and Unsupervised Learning techniques for pattern discovery to classify breast cancer tumors (Malignant vs. Benign).

    Key Highlights:

        Dataset: Breast Cancer Wisconsin (Diagnostic).

        Supervised Learning (Ensemble Methods):

            Implementation of Gradient Boosting, AdaBoost, and XGBoost.

            Hyperparameter tuning via GridSearchCV.

            Model interpretability and feature importance analysis using SHAP values.

        Unsupervised Learning:

            Dimensionality Reduction: Principal Component Analysis (PCA) to visualize high-dimensional data in 2D.

            Clustering: Grouping patients without labels using K-Means and Hierarchical Agglomerative Clustering (HAC).

            Evaluation: Mapping cluster IDs to ground truth labels to evaluate clustering accuracy.

🛠️ Technologies & Libraries

The projects are implemented in Python using the following ecosystem:

    Data Manipulation: pandas, numpy

    Visualization: matplotlib, seaborn

    Machine Learning: scikit-learn

    Boosting: xgboost

    Explainability: shap
