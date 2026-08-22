# Energy-Consumption-Classification-Model
Classifying Household Energy Usage using Machine Learning

Welcome to the Energy Consumption Classification project! This analysis uses environmental data to act as a predictive tool, automatically classifying household appliance energy consumption into high or low usage tiers.

## 🧩 The Problem
Monitoring and predicting energy consumption is essential for optimizing household efficiency and reducing utility costs. This project aims to simplify that process by applying machine learning to understand how internal room temperatures, humidity, and external weather conditions drive appliance energy use.

## 💡 How It Works
To make this work, the project relies on several key data science concepts and models, explained simply below:

*   **Dataset Examination:** The analysis begins with a dataset of 19,735 samples, examining energy consumption in KW alongside temperature and relative humidity for eight different parts of the house[cite: 2]. It also factors in outside weather attributes like visibility, dewpoint, and windspeed[cite: 2].
*   **Exploratory Data Analysis (EDA):** The project analyzes feature distributions, identifying right-skewed variables like Appliances and Windspeed, and generates a correlation matrix to flag attributes with over 90% correlation[cite: 2].
*   **Target Variable Creation:** The continuous energy consumption data is converted into a binary classification target named `Appliance_Class`[cite: 3]. Samples are categorized as 0 (Low Consumption) or 1 (High Consumption) utilizing the median appliance usage[cite: 3].
*   **Feature Scaling and Transformation:** The data is scaled using `StandardScaler`[cite: 3]. Principal Component Analysis (PCA) is also utilized to condense the highly correlated features into principal components (PC1 through PC9)[cite: 3].
*   **Model Training and Comparison:** The dataset is split into an 80% training set and a 20% test set[cite: 3]. Four different classification models are trained and evaluated: Decision Tree, Naive Bayes, Support Vector Machine (SVM), and Artificial Neural Network (ANN)[cite: 3].

## 📊 Current Results
After comprehensive model comparison, the Artificial Neural Network (ANN) was identified as the overall best model[cite: 3]. It achieved an accuracy of 84.77% and an F1-Score of 0.8352 on the test set[cite: 3]. Furthermore, the ANN demonstrated strong predictive power with a ROC-AUC score of 0.9155[cite: 3]. For comparison, the SVM achieved 80.72% accuracy, the Decision Tree reached 79.02%, and Naive Bayes scored 68.63%[cite: 3].

