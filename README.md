
#  House Price Prediction - Week 5 Assignment

##  Objective
The goal of this assignment is to predict house prices using advanced regression techniques by applying data preprocessing, feature engineering, and machine learning models. The dataset is taken from the [Kaggle House Prices Competition](https://www.kaggle.com/competitions/house-prices-advanced-regression-techniques/data).

---

##  Dataset Description
The dataset consists of residential home sale prices in Ames, Iowa. The data includes 79 explanatory variables describing (almost) every aspect of residential homes.

- **Train.csv**: Contains the training data with the target variable `SalePrice`.
- **Test.csv**: Test data without `SalePrice` (used for final predictions).
- **Data Dictionary**: Available on Kaggle, providing details on each feature.

---
##  Data Preprocessing
Steps included:
- Handling missing values
- Encoding categorical variables
- Outlier detection and removal
- Feature transformation (e.g., log transformation of skewed variables)
- Scaling numerical features

---

## Feature Engineering
- Created new features based on domain understanding (e.g., total area)
- Combined similar categories for better model performance
- Transformed temporal variables into meaningful numerical forms (e.g., age of the house)

---

##  Models Applied

**Linear and Regularized Regression Techniques:**
- ✅ Simple Linear Regression  
- ✅ Multiple Linear Regression  
- ✅ Polynomial Regression  
- ✅ Ridge Regression  
- ✅ Lasso Regression  
- ✅ ElasticNet Regression  

**Other Models Explored:**
- ✅ Decision Trees  
- ✅ Random Forests  
- ✅ Support Vector Machines  
- ✅ k-Nearest Neighbors  
- ✅ Naive Bayes  
- ✅ Logistic Regression *(used for classification insights, if applicable)*

---

##  Evaluation Metrics
- Root Mean Squared Error (RMSE)
- R² Score
- Cross-Validation Scores for model robustness

---

## Final Notes
- Ridge and Lasso provided robust results due to regularization.
- Feature engineering significantly improved model accuracy.
- Pipeline can be extended for hyperparameter tuning and ensemble methods.

---

## Technologies Used
- Python (Pandas, NumPy, Scikit-learn, Seaborn, Matplotlib)
- Jupyter Notebook
- Kaggle Dataset

---
