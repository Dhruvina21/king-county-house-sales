# King County House Sales - Price Prediction

## Project Overview
Data analysis and machine learning project to predict house sale prices 
in King County, USA (including Seattle) using homes sold between May 2014 and May 2015.

## Dataset
- **Source:** IBM Developer Skills Network / Kaggle
- **Size:** 21,613 records × 22 columns
- **Target Variable:** `price`

## Project Modules
| Module | Description |
|--------|-------------|
| Module 1 | Importing & Loading the Dataset |
| Module 2 | Data Wrangling & Handling Missing Values |
| Module 3 | Exploratory Data Analysis (EDA) |
| Module 4 | Model Development (Linear Regression) |
| Module 5 | Model Evaluation & Refinement (Ridge Regression) |

## Results Summary
| Model | R² Score |
|-------|----------|
| Linear Regression (sqft_living) | 0.4929 |
| Multi-variable Linear Regression | 0.6577 |
| Polynomial Pipeline | 0.7512 |
| Ridge Regression | 0.6479 |
| Polynomial + Ridge Regression | 0.7003 |

## Libraries Used
- Pandas, NumPy, Matplotlib, Seaborn
- Scikit-learn (LinearRegression, Ridge, Pipeline, PolynomialFeatures)

