# RCA_Act1
# Electricity Consumption Prediction using Multiple Linear Regression

**CIE 2 – Activity 1** 
**Student Name:** AD3115
**Student Roll Number:** AD3115

## 📌 Project Overview

This project focuses on predicting household appliance energy consumption using **Multiple Linear Regression**.

The model uses different environmental and household parameters, such as temperature, humidity, lighting, wind speed, and atmospheric pressure, to estimate appliance energy consumption.

The project is implemented using Python and Machine Learning libraries.

## 🎯 Aim

To develop a Multiple Linear Regression model that predicts household appliance energy consumption using multiple input features.

## 📊 Dataset Information

**Dataset Name:** Appliances Energy Prediction

**Dataset Source:** UCI Machine Learning Repository

**Dataset Link:** https://archive.ics.uci.edu/dataset/374/appliances-energy-prediction

- Total Observations: 19,735
- Recording Interval: 10 minutes
- Input Features: 25
- Target Variable: `Appliances`
- Target Unit: Watt-hours (Wh)

## 🛠️ Technologies and Libraries Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- UCI ML Repository (`ucimlrepo`)

## ⚙️ Project Workflow

1. Import the required Python libraries.
2. Load the Appliances Energy Prediction dataset.
3. Select input features and target variable.
4. Check dataset shape and missing values.
5. Perform Exploratory Data Analysis (EDA).
6. Visualize feature distributions using histograms.
7. Generate a correlation heatmap.
8. Split the dataset into training and testing sets.
9. Train the Multiple Linear Regression model.
10. Predict appliance energy consumption.
11. Evaluate model performance.
12. Display the regression equation.
13. Visualize actual vs. predicted values.
14. Perform residual analysis.
15. Predict energy consumption for a new example.

## 📈 Model Training

The dataset is divided into:

- Training Data: 80%
- Testing Data: 20%
- Random State: 42

The Multiple Linear Regression algorithm is used to train the model.

## 📋 Model Evaluation

The model is evaluated using the following performance metrics:

| Evaluation Metric | Result |
|---|---:|
| MAE | 52.54 Wh |
| MSE | 8312.20 |
| RMSE | 91.17 Wh |
| R² Score | 0.1694 |

## 📉 Visualizations

The project includes:

- Feature Distribution Histograms
- Correlation Heatmap
- Target Variable Distribution
- Actual vs. Predicted Plot
- Residual Plot

## 🔍 Sample Prediction

A new household condition is created using median training feature values, with selected temperature and humidity values modified.

**Predicted Appliance Energy Consumption: 59.28 Wh**

## 🏁 Conclusion

In this activity, a Multiple Linear Regression model was developed to predict household appliance energy consumption using 25 input features.

The model was trained and tested using the UCI Appliances Energy Prediction dataset. Its performance was evaluated using MAE, MSE, RMSE, and R² score.

This activity helped in understanding Multiple Linear Regression, data preprocessing, model training, prediction, and performance evaluation.

## 👨‍💻 GitHub Profile

**GitHub:** https://github.com/complexiota

## 📚 Dataset Reference

Candanedo, L. (2017). *Appliances Energy Prediction*. UCI Machine Learning Repository.

https://doi.org/10.24432/C5VC8G
