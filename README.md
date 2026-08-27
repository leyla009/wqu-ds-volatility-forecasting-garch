# Financial Volatility Forecasting in India: GARCH Models

[![Status](https://img.shields.io/badge/Status-Completed-brightgreen.svg)](#)
[![Track](https://img.shields.io/badge/Track-WQU%20Applied%20Data%20Science-blue.svg)](#)

## Overview
Quantitative risk analysis and time series modeling of asset return volatility in Indian stock indices (NIFTY 50). Implements ARMA-GARCH pipelines to model volatility clustering and estimate Value-at-Risk (VaR).

## Quantitative Finance Formulation

### 1. Log Returns Specification
Daily logarithmic asset price returns $r_t$:

$$r_t = \ln\left(\frac{P_t}{P_{t-1}}\right)$$

### 2. GARCH(1,1) Conditional Variance Model
Models conditional variance $\sigma_t^2$ as a function of past squared residuals and past variances:

$$r_t = \mu + \epsilon_t, \quad \epsilon_t = \sigma_t z_t, \quad z_t \sim \mathcal{N}(0, 1)$$

$$\sigma_t^2 = \omega + \alpha \epsilon_{t-1}^2 + \beta \sigma_{t-1}^2$$

where parameter constraints require $\omega > 0$, $\alpha \ge 0$, $\beta \ge 0$, and stationarity condition $\alpha + \beta < 1$.

### 3. Value-at-Risk (VaR)
Parametric 95% 1-day Value-at-Risk computation:

$$\text{VaR}_{0.95} = - (\mu + z_{0.05} \sigma_t)$$

## Tech Stack
- `arch`: ARCH and GARCH model estimation.
- `statsmodels`: Autocorrelation (ACF/PACF) and stationary tests.
