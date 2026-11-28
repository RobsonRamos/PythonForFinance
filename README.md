<div align="center">

# 💹 Python for Finance

**From NumPy basics to portfolio optimization, CAPM and algorithmic trading: my Jupyter notebooks for quantitative finance in Python.**

[![Python](https://img.shields.io/badge/Python-3-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebooks-F37626?logo=jupyter&logoColor=white)](https://jupyter.org/)
[![pandas](https://img.shields.io/badge/pandas-150458?logo=pandas&logoColor=white)](https://pandas.pydata.org/)
[![NumPy](https://img.shields.io/badge/NumPy-013243?logo=numpy&logoColor=white)](https://numpy.org/)
[![Matplotlib](https://img.shields.io/badge/Matplotlib-11557c)](https://matplotlib.org/)
[![statsmodels](https://img.shields.io/badge/statsmodels-4051B5)](https://www.statsmodels.org/)

</div>

---

## 🔎 Overview

This repository holds my notebooks, exercises and projects from the course **[Python for Financial Analysis and Algorithmic Trading](https://www.udemy.com/course/python-for-finance-and-trading-algorithms/)** by Pierian Data. It goes from the scientific Python stack to **time series forecasting**, **modern portfolio theory** and **backtesting trading strategies**.

| | |
|---|---|
| **Field of study** | Quantitative finance · Financial data analysis · Time series econometrics · Algorithmic trading |
| **Tools** | Python · NumPy · pandas · Matplotlib · statsmodels · pandas-datareader · Quandl · Quantopian / zipline · pyfolio |
| **Format** | 50+ Jupyter notebooks with exercises and solutions |

---

## 🧠 Why it's challenging

Quantitative finance sits where **programming, statistics and financial theory** meet:

- **Financial time series are hard.** They are non-stationary, noisy and full of trends and seasonality. Models such as **EWMA**, **ETS decomposition** and **(S)ARIMA** have to be chosen and validated with care.
- **Theory to code.** Turning the **Sharpe ratio**, **Markowitz efficient frontier** and **CAPM** into working code requires both the math and the numerical tools (Monte Carlo simulation and optimization).
- **Realistic backtesting.** Trading algorithms need pipelines, leverage control, hedging and performance attribution (**pyfolio**), not just a signal.

---

## 🗺 Learning path

```mermaid
flowchart LR
    A[🐍 Python<br/>crash course] --> B[🔢 NumPy]
    B --> C[🐼 pandas]
    C --> D[📊 Visualization]
    D --> E[⏱️ Time series<br/>with pandas]
    E --> F[🌐 Data sources]
    F --> G[🚗 Capstone:<br/>stock market analysis]
    G --> H[📈 Time series<br/>analysis]
    H --> I[💼 Finance<br/>fundamentals]
    I --> J[🤖 Algorithmic<br/>trading]
```

| # | Module | Highlights |
|---|---|---|
| 01 | [Python Crash Course](01-Python-Crash-Course) | Core syntax, data structures, functions |
| 02 | [NumPy](02-NumPy) | Arrays, indexing, vectorized operations |
| 03 | [General Pandas](03-%20General%20Pandas) | Series, DataFrames, missing data, group-by, merges, I/O |
| 04 | [Visualization](04-Visualization-Matplotlib-Pandas) | Matplotlib, pandas plotting, time series charts |
| 05 | [Pandas with Time Series](05-Pandas-with-Time-Series) | DatetimeIndex, resampling, shifting, rolling and expanding windows |
| 06 | [Data Sources](06-Data-Sources) | `pandas-datareader`, Quandl |
| 07 | [**Capstone: Stock Market Analysis**](07-Stock-Market-Analysis-Capstone-Project) | Tesla vs. Ford vs. GM: volume, returns, volatility, correlation |
| 08 | [Time Series Analysis](08-Time-Series-Analysis) | statsmodels, **EWMA**, **ETS decomposition**, **ARIMA / SARIMA** |
| 09 | [Python Finance Fundamentals](09-Python-Finance-Fundamentals) | **Sharpe ratio**, **portfolio optimization** (Monte Carlo + efficient frontier), **CAPM** |
| 10 | [Quantopian Platform](10-Quantopian-Platform) | Research environment, first trading algorithm, pipelines |
| 11 | [Advanced Quantopian Topics](11-Advanced-Quantopian-Topics) | Leverage, hedging, **pyfolio** analysis, sentiment-based strategy, futures |

---

## 🚀 Getting started

```bash
git clone https://github.com/RobsonRamos/PythonForFinance.git
cd PythonForFinance

# Create the environment (Windows)
conda env create -f environment.yml
# ...or on macOS / Linux
conda env create -f macos_linux_environment.yml

conda activate pyfinance
jupyter notebook
```

> ℹ️ Quantopian has shut down since the course was recorded. Modules 10–11 are kept for reference. Their concepts can be reproduced with open-source alternatives such as [zipline-reloaded](https://github.com/stefan-jansen/zipline-reloaded).

---

## 🔗 Related projects

These notebooks led to some of my own applied projects:

- [**DerivativesSimulator**](https://github.com/RobsonRamos/DerivativesSimulator): option pricing with Black-Scholes, Black-76 and EWMA volatility.
- [**SensitivityAnalysis**](https://github.com/RobsonRamos/SensitivityAnalysis): regression-based stress test of a gold miner's P/E against gold and copper prices.
- [**CVMFundData**](https://github.com/RobsonRamos/CVMFundData): ETL and API for daily data on every Brazilian investment fund.

---

## 🙏 Credits

Course material © [Pierian Data](https://www.pieriandata.com/). This repository holds my personal study notes and exercise solutions.

---

<div align="center">

Made with ☕ by [Robson Ramos](https://github.com/RobsonRamos) · Leave a ⭐ if you find it useful

</div>
