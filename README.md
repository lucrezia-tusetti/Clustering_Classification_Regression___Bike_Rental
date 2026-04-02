# Clustering_Classification_Regression___Bike_Rental
K-means, h-clust, PAM, KNN, SVM, NN, RF, and XGB for predicting hourly bike demand

## 🚲 Introduction & Dataset

This work focuses on using advanced machine learning techniques to **predict** the hourly **demand for rental bicycles**.The research approaches the problem from two perspectives: using regression to predict exact rental numbers and classification to group demand into "Low," "Medium," and "High" categories

The dataset includes data collected over approximately one year in Seoul, South Korea. There are 8,760 observations in total, with no missing values recorded.

The data tracks 14 initial variables, including meteorological information (temperature, humidity, wind speed, visibility, solar radiation, rainfall, and snowfall) and temporal information (date, hour, season, and holiday status).

[dataset - Bike Sharing Seoul](https://www.kaggle.com/datasets/saurabhshahane/seoul-bike-sharing-demand-prediction)

## ⚙️ Machine Learning Methods

# 🟢 Clustering

The goal of this phase was to group similar observations to understand which variables most influence demand

- **K-means**: applied to numerical variables to identify groups based on weather conditions and time of day (k=2 and k=4)
- **Hierarchical Algorithm** (Bottom-Up): used with Ward's method to minimize within-cluster variance
- **Partitioning Around Medoids** (PAM): applied using Gower distance, which allowed for the inclusion of categorical variables, such as seasons, in the analysis

# 🟠 Regression

In this phase, several algorithms were implemented to predict the exact number of hourly rentals

- **K-Nearest Neighbors** (KNN): this was based on the average values of the 8 nearest neighbors using Manhattan distance
- **Support Vector Regression** (SVR): this was used with a radial kernel to handle the non-linear complexity of the data
- **Neural Network** (NN): a simple neural network was employed, featuring a single hidden layer
- **Random Forest** (RF): this is an ensemble method that averages the predictions of 454 decision trees
- **Extreme Gradient Boosting** (XGB): found to be the best-performing model, it builds trees sequentially to correct the errors made by previous ones
