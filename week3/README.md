# Week 3: Time Series and ARIMA

**Goal:** understand why stock prices are hard to model, learn the basic ideas behind ARIMA (stationarity, autocorrelation, order selection), and fit an ARIMA model to real NSE data.

**Time commitment:** about 8-9 hours spread across the week (roughly half learning, half coding).

---

## Setup
Use the same Google Colab setup as before. In the first cell of a new notebook, run:

```python
!pip install yfinance statsmodels
```

---

## Resources

### Part A: Time series concepts
Start with the video, then do the reading.

| # | Resource | Type | What you will learn |
|---|----------|------|---------------------|
| 1 | [What Is Arima Model In Time Series](https://www.youtube.com/watch?v=4Fiz3dQM_i8) | Video | What ARIMA is, in simple terms |
| 2 | [Notes on nonseasonal ARIMA models (Robert Nau, Duke)](https://people.duke.edu/~rnau/Notes_on_nonseasonal_ARIMA_models--Robert_Nau.pdf) | Reading | A readable written overview of ARIMA(p,d,q) |
| 3 | [Forecasting: Principles and Practice, Chapter 9 (ARIMA models)](https://otexts.com/fpp3/arima.html) | Reading (optional) | Deeper theory: stationarity and differencing, AR and MA models, ARIMA, and order selection. The code in the book is R, so ignore it. |

### Part B: Building ARIMA models
| # | Resource | Type | What you will learn |
|---|----------|------|---------------------|
| 1 | [How to build ARIMA models](https://www.youtube.com/watch?v=-aCF0_wfVwY) | Video | How to choose and build an ARIMA model step by step |
| 2 | [statsmodels: ARIMA tutorial](https://www.statsmodels.org/stable/examples/notebooks/generated/autoregressive_integrated_moving_average.html) | Tutorial | A full worked example in Python: ADF test, ACF/PACF plots, fitting and forecasting |

> **Important:** don't expect a model that predicts the market. Stock returns are very close to random, and a big part of this week is seeing for yourself how little structure there is.

---

## Suggested schedule
| Day | Topic |
|-----|-------|
| 1 | Watch the concept video. Read the Nau notes (and FPP3 on stationarity and differencing if you want more depth) |
| 2 | Watch "How to build ARIMA models". Code: returns and the ADF test (task steps 1-2) |
| 3 | Learn AR and MA models, ACF and PACF. Code: ACF/PACF plots (step 3) |
| 4 | Learn order selection (AIC/BIC). Code: train/test split and fitting models (steps 4-5) |
| 5 | Follow the statsmodels tutorial. Code: residual check and forecast (steps 6-7) |
| 6-7 | Finish the task (step 8) |

---

## Task: Fit an ARIMA model to a stock
Pick **one NSE stock** (or the Nifty 50, `^NSEI`) and use daily data from 2021 onwards.

In a notebook:
1. **Returns:** download the closing prices and compute **daily percentage returns multiplied by 100** (percent units help the model fit).
2. **Stationarity:** run the ADF test on the **prices** and on the **returns**, and print both p-values.
3. **ACF and PACF:** plot both for the returns, with about 30 lags.
4. **Time-based split:** use the first 80% of the data for training and the last 20% for testing. Print the split date.
5. **Order selection:** on the **training data only**, fit `ARIMA(p, 0, q)` for every `p` and `q` from 0 to 2. Build a table of the AIC and BIC of each model, and choose one.
6. **Residuals:** for your chosen model, plot the ACF of the residuals and run a Ljung-Box test.
7. **Forecast:** forecast the whole test period with your model and plot the first 60 test days against the actual returns. Also print the one-day-ahead forecast.
8. **Reflection** (text cell, short answers):
   - Is the price series stationary? Is the return series? What did the p-values say?
   - Did the ACF and PACF show any strong pattern in the returns?
   - Which `(p, q)` did you choose, and why? Was it much better than ARIMA(0,0,0) (a constant average)?
   - What does your forecast look like, and why? Would you trust it?

**Stretch:** plot the ACF of the **squared** returns. It usually shows a clear pattern. What does that tell you about volatility?

### Hints
- **Imports:** `from statsmodels.tsa.stattools import adfuller`, `from statsmodels.graphics.tsaplots import plot_acf, plot_pacf`, `from statsmodels.tsa.arima.model import ARIMA`, `from statsmodels.stats.diagnostic import acorr_ljungbox`.
- `adfuller(series)[1]` is the p-value. A small p-value (below 0.05) suggests the series is stationary.
- Fit and read a model with `result = ARIMA(train, order=(p, 0, q)).fit()`, then use `result.aic`, `result.bic`, `result.summary()`, `result.resid` and `result.forecast(steps=n)`.
- **Choosing a model:** lower AIC/BIC is better, but if two models differ by less than about 2, the simpler one is the better choice.
- Use `d = 0` because returns are already differenced prices.
- Run `dropna()` on the returns before using them. Ignore warnings about date frequency.
- The first model fit may print convergence warnings. Percent returns usually avoid most of them.

---

## Submission
- Your notebook, named `week3_<yourname>.ipynb`, that runs from top to bottom
- Submit via [Week3_submission](https://docs.google.com/forms/d/e/1FAIpQLSfj1WmaGlc09FuKBmGcd13znKh_0J8Tu1XhDdhXW-pR558qcg/viewform?usp=sharing&ouid=113314671044430616031) by 3rd Jan 2027

## What we look for
- The notebook runs without errors, and the model is fitted on training data only
- Plots are clearly labelled
- You can explain stationarity, ACF/PACF and AIC in your own words
