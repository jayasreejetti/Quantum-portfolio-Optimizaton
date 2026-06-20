# Portfolio Optimization using Modern Portfolio Theory (MPT)

## Overview

This project implements Portfolio Optimization using Modern Portfolio Theory (MPT) to identify optimal asset allocations that maximize returns while minimizing risk.

The notebook generates thousands of random portfolios, calculates their expected returns, volatility, and Sharpe Ratios, and visualizes the Efficient Frontier.

## Features

- Historical stock price analysis
- Daily returns calculation
- Portfolio return computation
- Portfolio risk (volatility) calculation
- Sharpe Ratio optimization
- Monte Carlo simulation of random portfolios
- Efficient Frontier visualization
- Identification of optimal portfolio



### Efficient Frontier

The Efficient Frontier represents portfolios that provide:

- Maximum return for a given level of risk
- Minimum risk for a given level of return

### Sharpe Ratio

Measures risk-adjusted return.

Formula:

Sharpe Ratio = (Portfolio Return - Risk Free Rate) / Portfolio Volatility

Higher Sharpe Ratio indicates better risk-adjusted performance.

## Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- yFinance
- SciPy

## Project Workflow

1. Download historical stock prices
2. Calculate daily returns
3. Compute covariance matrix
4. Generate random portfolio weights
5. Calculate:
   - Expected Return
   - Portfolio Volatility
   - Sharpe Ratio
6. Plot Efficient Frontier
7. Highlight optimal portfolio

## Visualization

The generated Efficient Frontier plot contains:

- X-axis → Risk (Volatility)
- Y-axis → Expected Return
- Color Scale → Sharpe Ratio
- Red Point → Optimal Portfolio

## Sample Output

- Portfolio Return
- Portfolio Risk
- Sharpe Ratio
- Efficient Frontier Plot


