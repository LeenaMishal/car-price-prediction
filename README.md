# Car Price Prediction

A machine learning regression project that predicts used car selling prices based on different car specifications such as manufacturing year, fuel type, transmission type, kilometers driven, and present showroom price.

The project demonstrates the full machine learning workflow starting from data preprocessing and exploratory data analysis (EDA) to model training, evaluation, and visualization.

---

## Project Overview

The main objective of this project is to build a regression model capable of estimating the selling price of used cars using real-world data.

The dataset contains information about used cars including:
- Manufacturing year
- Present showroom price
- Kilometers driven
- Fuel type
- Seller type
- Transmission type
- Number of previous owners

The target variable is:
- `Selling_Price`

---

## Dataset Information

The dataset contains:
- 301 rows
- 9 columns
- Numerical and categorical features

### Input Features
- `Year`
- `Present_Price`
- `Kms_Driven`
- `Fuel_Type`
- `Seller_Type`
- `Transmission`
- `Owner`

### Target Variable
- `Selling_Price`

---

## Data Preprocessing

Several preprocessing steps were applied before training the model:

### Data Cleaning
- Checked for missing values
- Removed duplicate rows
- Dropped the `Car_Name` column because it was not useful for prediction

### Feature Engineering and Encoding
Categorical variables were converted into numerical format using Label Encoding:
- Fuel_Type
- Seller_Type
- Transmission

### Currency Conversion
- Selling prices and present prices were converted into SAR for better interpretation

### Outlier Detection
- Boxplots were used to identify outliers
- The IQR method was applied to remove extreme values

### Data Splitting
The dataset was split into:
- 80% training data
- 20% testing data

### Feature Scaling
StandardScaler was applied to normalize numerical features with different magnitudes.

---

## Exploratory Data Analysis (EDA)

Several visualizations and statistical analyses were performed to better understand the dataset.

### Key Findings
- Selling prices showed a right-skewed distribution
- Present price had a strong positive relationship with selling price
- Cars with higher kilometers driven tended to have lower selling prices
- Older cars generally had lower selling prices

### Visualizations
The project includes:
- Histograms
- Scatter plots
- Distribution comparison plots
- Boxplots for outlier detection

---

## Machine Learning Model

### Model Used
- Linear Regression

The model was trained using scaled training data to learn the relationship between car features and selling prices.

---

## Model Evaluation

The model performance was evaluated using several regression metrics:

### Evaluation Metrics
- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)
- R-squared Score (R²)

### Results
- MAE ≈ 4948
- R² Score ≈ 0.83

The model achieved good predictive performance and was able to explain approximately 83% of the variance in the dataset.

---

## Performance Visualization

Several plots were used to compare:
- Actual vs predicted prices
- Distribution of predicted and actual values

The visualizations showed that the model performs reasonably well for most cars but tends to under-predict expensive cars.

---

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Jupyter Notebook

---

## Files Included

- `Car_Price_Prediction.ipynb` → Main notebook containing the project code
- `car_prediction_data.csv` → Dataset used in the project
- `ML Assignment 1.pdf` → Full project report

---

## Project Goal

This project highlights the importance of:
- Data preprocessing
- Exploratory data analysis
- Feature scaling
- Regression modeling
- Model evaluation

in building effective machine learning solutions using real-world datasets.

---

## Future Improvements

The model performance can be improved in the future by experimenting with:
- Random Forest Regression
- Polynomial Regression
- XGBoost
- Hyperparameter tuning

---
