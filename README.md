# Retail-sales-forecasting
## Overview
This project focuses on sales forecasting using Walmart's historical sales data. 
The main goal is to develop machine learning models capable of predicting the Weekly Sales variable and compare which of the two studied is best at predicting values.
The structure followed is that of data analysis projects, ranging from data understanding/cleaning to model evaluation

## Objectives
- Moving from raw data to data that can be used by machine learning models through analysis and cleaning
- Analyze the variables present in the datasets
- Understand if there are correlations between the variables and the weekly sales
- Develop two machine learning models: Linear regression and decision tree
- Compare the two models and find the one that best fits the weekend sales forecast

## Project Structure

```text
Retail-sales-forecasting/
│
├── Data/
├── Data_cleaned/
├── Data_processed/
│
├── Images/
│   ├── Real vs Predicted sales.png
│   ├── Scatter Plots.png
│   └── Weekly Sales over time.png
│
├── Notebooks/
│   ├── 01_Data_understanding.ipynb
│   ├── 02_Data_cleaning.ipynb
│   ├── 03_exploratory_data_analysis.ipynb
│   ├── 04_Features_engineering.ipynb
│   └── 05_Model_development_and_evaluation.ipynb
│
└── README.md
```

## Methodology
the project follows these steps:
1) Data understanding: first exploration of datasets
2) Data cleaning: analysis and replacement of missing values, duplicate search, data sorting, outlier analysis,
3) Exploratory data analysis: distribution of weekly sales, search for seasonality in sales, correlation analysis between sales and some independent variables
4) Features engineering: categorical variables encoding, target and features separation, creation of training and test variables
5) Model development and evaluation: Development of two models: linear regression and decision tree, evaluation of the model and identification of which fits best, comparison graphs

## Technologies & libraries
- Python
- jupyter notebook
- Pandas
- Numpy
- Matplotlib
- Seaborn
- Scikit-learn

## Installation
- git clone https://github.com/fioluca/Retail-sales-forecasting.git
- cd Retail-sales-forecasting
- pip install -r requirements.txt
- jupyter notebook

## Results
The two created linear regression and decision tree models were evaluated using three metrics: mean absolute error (MAE), root mean square error (RMSE), and R² score.
The Decision Tree Regressor achieved the best performance between the two models.

Compared to linear regression, it has:

Lower MAE (2,561.37 versus 8,032.87).
RMSE lower (6,372.15 versus 12,161.65).
Highest R² score (0.9158 vs. 0.6932).
The Decision Tree Regressor provided more accurate predictions and performed better than Linear Regression on this dataset.

In the first graph below you can see the comparison between the sales predicted by the two models and the real ones. The model that best fits the real sales line is the decision tree 
In the scatter plot we see its points closest to the diagonal and therefore synonymous with a more accurate prediction 
The third graph shows the seasonality of sales 

![Real vs Predicted Sales](Images/Real%20vs%20Predicted%20sales.png)

![Scatter Plots](Images/Scatter%20Plots.png)

![Weekly Sales over time](Images/Weekly%20Sales%20over%20time.png)

## Notes on Data
X_train and X_test files were not loaded due to size 

## Author
Luca Fioraso
