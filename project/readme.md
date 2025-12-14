# Momentum Trading with GBM

## Project Overview
This project implements a momentum-based trading strategy for the S&P 500 index. It uses a Geometric Brownian Motion (GBM) model to simulate and forecast stock prices, calculates Expected Shortfall (ES) for risk management, and executes trades based on these signals.

## Features
- **Data Loading**: Reads historical price data from a SQLite database (`SP500.db`).
- **GBM Modeling**: Calibrates a Geometric Brownian Motion model to historical data.
- **Forecasting**: Simulates future price trajectories to forecast prices 10 days ahead.
- **Risk Management**: Calculates Expected Shortfall (ES) and Confidence Intervals.
- **Signal Generation**: Generates trading signals based on forecasts and risk metrics.
- **Backtesting**: Runs a backtest from 2020-06-01 to 2021-05-31 to evaluate strategy performance.
- **Analysis**: Visualizes the total wealth over time.

## Structure
- `Project_Learner.ipynb`: The main Jupyter Notebook containing the project code and instructions.
- `SP500.db`: SQLite database containing historical S&P 500 data (generated or expected to be present).
- `SP500.csv`: Source data for the database.
- `requirements.txt`: Python dependencies.

## Usage
1. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
2. Open the notebook:
   ```bash
   jupyter notebook Project_Learner.ipynb
   ```
3. Follow the instructions in the notebook to complete the implementation within the `GBM` class and helper functions.
