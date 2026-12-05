# AAPL-Stock-Analytics
Historical Stock Analytics and Volatility Modeling of Apple Inc. (1980–2026)

## Project Overview

This project analyzes Apple's historical stock performance from December 1980 to September 2026.

The objective is to understand the evolution of Apple's returns, downside risk and volatility regimes, and evaluate whether historical market indicators can predict short-term future volatility.

## Research Questions

How has Apple's long-term stock performance evolved?

How have volatility and downside risk changed over time?

Can historical market indicators predict future short-term volatility?

## Methodology

Data Acquisition & Quality Audit: Loading and validating historical daily OHLCV data.

Feature Engineering: Calculating daily returns, moving averages, annualized volatility and drawdowns.

Exploratory Data Analysis: Comparing performance and risk across decades and market regimes.

Predictive Modeling: Forecasting forward five-day volatility using Ridge Regression and Random Forest.

Model Evaluation: Comparing out-of-sample predictions using R² and MAE.

## Tools & Technologies

Python

Pandas and NumPy

Matplotlib and Seaborn

Scikit-learn

Jupyter Notebook

## Key Findings

Apple generated a reported CAGR of 19.46% over the analyzed period.

The historical maximum drawdown reached -81.80%.

Annualized volatility declined significantly during the 2010s.

Historical volatility indicators provided useful information for forecasting future short-term volatility.

## Repository Contents

AAPL_Historical_Analytics_and_Volatility_Modeling.ipynb: Complete analysis and predictive modeling.

aapl_daily_clean.csv: Historical Apple stock dataset.

aapl_project_dashboard.png: Main project visualizations.

requirements.txt: Python dependencies.

## How to Run

Clone or download this repository.

Install the dependencies listed in requirements.txt.

Open the notebook using Jupyter Notebook or Google Colab.

Run all cells in order.

## Disclaimer

This project is for educational and analytical purposes only. It does not constitute investment advice.
