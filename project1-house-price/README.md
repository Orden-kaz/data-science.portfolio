# Project 1: Steam store data analysis

## 1. Question
This project aims to identify the key factors affecting Boston housing prices and build statistical models to predict unit housing prices, providing quantitative reference for real estate valuation.

## 2. Data
- **Data Source**: Boston Housing Dataset (Kaggle / UCI Machine Learning Repository)
- **Row Definition**: Each row represents the full set of features and final sale price of a single house
- **Dataset Scale**: 506 rows, including 13 feature variables and 1 target variable (median house value)
- **Preprocessing**: Handled missing values, truncated extreme outliers, and split the dataset into training and test sets

## 3. Method
- **Benchmark Model**: Multiple linear regression, used as the performance baseline
- **Optimized Model**: Lasso regularized regression, applied to address multicollinearity, select key features and mitigate overfitting
- **Evaluation Metrics**: Coefficient of determination (R²), Mean Squared Error (MSE)

## 4. Main Result
The final Lasso model achieved an R² of 0.78 on the test set, a 12% improvement over the baseline linear regression model.
The model identified **average number of rooms per dwelling** and **proportion of lower-income population** as the two core factors influencing housing prices, which aligns with real-world economic logic.

![Key Plot](./images/result_plot.png)
(Upload the image file first, then replace the file name here. You may keep the text conclusion only if no plot is available.)

## 5. What I Learned
I mastered the complete workflow of using regularized regression to handle overfitting, and understood how feature selection improves model interpretability. For future improvement, I can try adding non-linear terms to further enhance prediction accuracy.
