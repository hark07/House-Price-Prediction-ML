# House Price Prediction using Machine Learning

## Project Overview

This project predicts house prices using Machine Learning regression algorithms.

The project performs data preprocessing, exploratory data analysis, feature engineering, categorical encoding, model training, and model evaluation.

## Dataset

The dataset contains housing-related features such as:

- MSSubClass
- MSZoning
- LotArea
- LotConfig
- BldgType
- OverallCond
- YearBuilt
- YearRemodAdd
- Exterior1st
- BsmtFinSF2
- TotalBsmtSF
- SalePrice

Target Variable:

SalePrice

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab

## Machine Learning Algorithms

- Linear Regression
- Support Vector Regression
- Random Forest Regressor

## Project Workflow

1. Data Loading
2. Data Understanding
3. Data Preprocessing
4. Exploratory Data Analysis
5. Data Cleaning
6. Feature Engineering
7. One-Hot Encoding
8. Train-Test Split
9. Model Training
10. Model Evaluation
11. Model Comparison

## Model Evaluation

Mean Absolute Percentage Error (MAPE) was used to evaluate model performance.

| Model | MAPE |
|---|---:|
| SVR | 18.71% |
| Random Forest | 18.60% |
| Linear Regression | 18.74% |

Random Forest Regressor achieved the lowest MAPE of 18.60% among the three tested models.

## How to Run

Clone the repository:

git clone YOUR_GITHUB_REPOSITORY_URL

Install dependencies:

pip install -r requirements.txt

Run the project:

python house_price_prediction.py

## Project Structure

House-Price-Prediction-ML/

├── README.md

├── house_price_prediction.py

├── HousePricePrediction.xlsx

├── requirements.txt

├── correlation_heatmap.png

└── .gitignore

## Author

Hark Dhami
