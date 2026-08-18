# Onion Market Price Predictor (AI-07)

## Project Overview
This project builds a Simple Linear Regression model to predict 
onion market prices in Mumbai using historical price data 
from 2020 to 2024.

## Dataset
- Source: Kaggle
- File: onion_price_dataset_mumbai.csv
- Records: 1,072 (after cleaning)
- Period: January 2020 to January 2024

## Tools and Libraries
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## How to Run
1. Install dependencies:
   pip install pandas numpy matplotlib seaborn scikit-learn
2. Open onion_price_predictor.ipynb in Jupyter Notebook
3. Run all cells from top to bottom

## Model Performance
- R² Score: 0.9779
- MAE: 102.84
- RMSE: 145.54

## Key Finding
Max.Price is the strongest predictor of Model.Price 
with a correlation of 0.989