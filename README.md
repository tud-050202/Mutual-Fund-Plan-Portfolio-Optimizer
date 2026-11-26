# Mutual-Fund-Plan-Portfolio-Optimizer
# 📈 Mutual Fund Plan & Portfolio Optimizer

![Python](https://img.shields.io/badge/Python-3.10%2B-blue?logo=python)
![Streamlit](https://img.shields.io/badge/Streamlit-Interactive%20App-FF4B4B?logo=streamlit)
![Google Colab](https://img.shields.io/badge/Google%20Colab-Notebook-F9AB00?logo=googlecolab)
![Plotly](https://img.shields.io/badge/Plotly-Visualizations-3F4F75?logo=plotly)

## Abstract

Retail investors frequently construct mutual fund portfolios by chasing past top performers, leading to hidden sector concentration and severe drawdowns during market corrections. **Mutual Fund Plan & Portfolio Optimizer** is an end-to-end quantitative Python application that bridges Modern Portfolio Theory (MPT), risk-adjusted asset screening, tail-risk stress testing, and stochastic wealth forecasting into an interactive decision-support dashboard.

Using **348 trading days** of historical closing prices across **49 Nifty 50 constituents** (Jan 2024 – May 2025), the pipeline automates data cleaning, screens top performers via **Sharpe** and **Sortino** ratios, and solves constrained **SLSQP optimizations** (2% floor, 25% cap per constituent) across four investor profiles: **Aggressive (Max Sharpe)**, **Conservative (Min Volatility)**, **Risk-Parity (Equal Risk Contribution)**, and **Balanced (Equal Weight)**. Beyond static allocation, the tool evaluates **CAPM Beta/Alpha**, **Up/Down Market Capture**, **95%/99% Historical VaR & CVaR**, **Historical Monthly SIP XIRR**, **Quarterly Rebalancing drift**, and **1,000-path Geometric Brownian Motion Monte Carlo simulations**—empowering investors to tailor asset allocations to their exact capital, horizon, fee structure, and drawdown tolerance.

---

## Key Features

* **Automated Screening & Feature Engineering:** Computes annualized return, volatility, Sharpe ratio, Sortino ratio, maximum drawdown, and net-of-fee returns (accounting for annual expense-ratio drag).
* **Multi-Strategy Portfolio Optimization:** Constructs constrained optimal portfolios across four risk profiles and benchmarks them against an equal-weight Nifty 50 index.
* **True Risk Contribution & Diversification Diagnostics:** Contrasts dollar capital weights against marginal volatility contributions alongside a pairwise return correlation heatmap.
* **Benchmark-Relative & Tail-Risk Analytics:** Evaluates CAPM Beta ($\beta$), Jensen's Alpha ($\alpha$), Information Ratio, Up/Down Market Capture, 63-day rolling beat rates, Historical VaR/CVaR, and worst single-day stress replays.
* **SIP Backtesting & Monte Carlo Forecasting:** Calculates exact historical monthly SIP **XIRR**, compares Buy-and-Hold vs. Quarterly Rebalancing, and projects multi-year Lump Sum + SIP trajectories with an optional **15% CAGR realistic return cap**.

---

## Key Empirical Highlights (Nifty 50 Dataset)

| Strategy / Benchmark | Total Return | Ann. Return | Ann. Volatility | Sharpe Ratio | Max Drawdown |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Aggressive (Max Sharpe)** | 67.80% | 38.93% | 16.20% | 2.00 | -9.41% |
| **Conservative (Min Volatility)** | 52.67% | 31.83% | 14.73% | 1.72 | -8.83% |
| **Balanced (Equal-Weight Top 10)** | 54.28% | 33.00% | 17.23% | 1.54 | -12.37% |
| **Nifty 50 Equal-Weight Benchmark** | 17.90% | 13.05% | 14.77% | 0.44 | -16.74% |

* **Downside Resilience:** The Max Sharpe portfolio achieved a **0.91 CAPM Beta**, **107.2% Up-Market Capture**, **75.3% Down-Market Capture**, and outperformed the benchmark in **99.3%** of rolling 63-day quarters.
* **SIP Wealth Creation:** A historical **₹10,000/month SIP** (₹1,70,000 total invested) grew to **₹2,16,171** (**36.72% XIRR** vs. **7.95% XIRR** for the benchmark).

---

## Repository Structure & Quick Start

```text
├── mutual_fund_plan_app.py                  # Interactive Streamlit web dashboard
├── Mutual_Fund_Plan_Optimizer_Colab.ipynb   # Google Colab notebook with #@param controls
├── nifty50_closing_prices.csv               # Historical Nifty 50 closing price dataset
└── README.md                                # Project overview & documentation
