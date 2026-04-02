# Clustering_Classification_Regression___Bike_Rental
K-means, h-clust, PAM, KNN, SVM, NN, RF, and XGB for predicting hourly bike demand

## 🛠️ Keywords & Skills

**Skills Applied:**  
`Clustering` `Regressioin` `Classification` `Machine learning`
`K-means` `KNN` `SVR` `NN` `RF` `XGB`

**Main Libraries Used in R:**  
`randomForest` `xgboost` `class` `nnet` `neuralnet` `kknn` `Boruta` `caret`

## 🚲 Introduction & Dataset

This work focuses on using advanced machine learning techniques to **predict** the hourly **demand for rental bicycles**.The research approaches the problem from two perspectives: using regression to predict exact rental numbers and classification to group demand into "Low," "Medium," and "High" categories

The dataset includes data collected over approximately one year in Seoul, South Korea. There are 8,760 observations in total, with no missing values recorded.

The data tracks 14 initial variables, including meteorological information (temperature, humidity, wind speed, visibility, solar radiation, rainfall, and snowfall) and temporal information (date, hour, season, and holiday status).

[dataset - Bike Sharing Seoul](https://www.kaggle.com/datasets/saurabhshahane/seoul-bike-sharing-demand-prediction)

## ⚙️ Machine Learning Methods

### 🟢 Clustering

The goal of this phase was to group similar observations to understand which variables most influence demand

- **K-means**: applied to numerical variables to identify groups based on weather conditions and time of day (k=2 and k=4)
- **Hierarchical Algorithm** (Bottom-Up): used with Ward's method to minimize within-cluster variance
- **Partitioning Around Medoids** (PAM): applied using Gower distance, which allowed for the inclusion of categorical variables, such as seasons, in the analysis

### 🟠 Regression

In this phase, several algorithms were implemented to predict the exact number of hourly rentals

- **K-Nearest Neighbors** (KNN): this was based on the average values of the 8 nearest neighbors using Manhattan distance
- **Support Vector Regression** (SVR): this was used with a radial kernel to handle the non-linear complexity of the data
- **Neural Network** (NN): a simple neural network was employed, featuring a single hidden layer
- **Random Forest** (RF): this is an ensemble method that averages the predictions of 454 decision trees
- **Extreme Gradient Boosting** (XGB): found to be the best-performing model, it builds trees sequentially to correct the errors made by previous ones

### 🔵 Classification

The classification part of the study aimed to predict hourly bike demand by dividing it into three balanced categories: Low (under 300 rentals), Medium (300 to 1,000), and High (over 1,000). 

Key aspects of the classification process include:
- Initial Analysis: A **logistic regression** was first used to interpret the data, confirming that weather conditions and time-related factors are the primary drivers of rental demand
- Model Comparison: Five different machine learning algorithms were tested: **KNN**, **SVM**, **Neural Networks**, **Random Forest**, and **XGBoost**.
- Each model was tuned using Bayesian optimization to find the best settings


## 🏆 Results 

### 1. Factors Influencing Demand

The exploratory analysis and clustering revealed several key drivers:
- Time of day is the most critical factor: demand peaks sharply at 8:00 AM and 6:00 PM, which aligns with typical commuting hours for work
- Weather and Seasonality: demand drops significantly in winter and during heavy rain or snow
- Conversely, rentals peak between May and September, with the highest numbers recorded in June
- Weekends and Holidays: different trends are observed between weekdays and weekends, and demand is slightly lower on holidays

### 2. Regression Results 

Tree-based models proved to be much more effective than other statistical methods:
- XGBoost was the best-performing model overall, achieving a Mean Absolute Error (MAE) of approximately 84 bikes
- Random Forest took second place
- KNN and SVM showed lower performance
- The single-layer Neural Network was the worst for regression

### 3. Classification Results 

Dividing the demand into three categories (Low, Medium, High) simplified the forecasting process and yielded **robust results**:
- XGBoost was the top model, reaching an accuracy of nearly 90% (88.65% on the test set)
- All algorithms struggled more to correctly identify the intermediate demand category (between 300 and 1000 rentals), while they were very accurate at identifying extremely low or high demand




















