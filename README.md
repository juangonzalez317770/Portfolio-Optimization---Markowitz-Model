# Portfolio Optimization - Markowitz Model

## Project Overview
This project implements a portfolio optimization model based on Modern Portfolio Theory (Markowitz framework).

The objective is to identify optimal asset allocations that either:
- Maximize return for a given level of risk
- Minimize risk for a given level of return

---

## Objectives
- Build and simulate multiple portfolios
- Analyze risk-return trade-offs
- Identify optimal portfolios using Sharpe Ratio
- Visualize the efficient frontier

---

## Assets Used (As Example)
- Apple (AAPL)
- Microsoft (MSFT)
- Google (GOOGL)
- Amazon (AMZN)
- S&P 500 ETF (SPY)

Data source: Yahoo Finance

---

## Methodology

### Step 1: Data Collection
- Historical daily prices (2020–2025). Timeframe can be established

### Step 2: Returns Calculation
- Logarithmic returns

### Step 3: Metrics
- Expected return (annualized)
- Covariance matrix
- Portfolio volatility

### Step 4: Monte Carlo Simulation
- 5,000 random portfolios generated
- Random weights assigned

### Step 5: Portfolio Evaluation
- Expected return
- Volatility
- Sharpe Ratio (adjusted for risk-free rate)

---

## Results

### Optimal Portfolios

**Max Sharpe Portfolio**
- Highest risk-adjusted return

**Minimum Variance Portfolio**
- Lowest risk

**Equal Weight Portfolio**
- Benchmark comparison

---

## Visualization

The Efficient Frontier shows:
- Each point = A portfolio
- X-axis: Risk (Volatility)
- Y-axis: Return
- Highlighted:
  - Maximum Sharpe Portfolio
  - Minimum Risk Portfolio
  - Equal Weight Portfolio

---

## Key Insights

- Diversification reduces portfolio risk
- Optimal portfolios outperform equal weighting
- Sharpe Ratio helps identify best risk-return trade-off

---

## How to Run

```python
!pip install yfinance
