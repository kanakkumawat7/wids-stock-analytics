# Week 2: Market Basics + Applying Them in Code

> **Goal:** understand how the Indian stock market works using Zerodha Varsity, then apply each idea in code on real NSE data. This week connects the Python from Week 1 to finance.

> **Time commitment:** about 10 hours spread across the week (roughly half reading, half coding).

---

## Setup
Keep using the same Google Colab notebook setup as Week 1. Start a new notebook and run this in the first cell (you need to repeat it every time a new session starts):

```python
!pip install yfinance mplfinance
```

---

## Resources

### Part A: How the market works (Varsity Module 1)
Read these chapters of [Module 1: Introduction to Stock Markets](https://zerodha.com/varsity/module/introduction-to-stock-markets/):

| # | Chapter | What you will learn |
|---|---------|---------------------|
| 1 | [The Need to Invest](https://zerodha.com/varsity/chapter/the-need-to-invest/) | Why people invest, and what returns to expect |
| 3 | [Market Intermediaries](https://zerodha.com/varsity/chapter/financial-intermediaries/) | Who is involved in buying and selling shares |
| 6 | [The Stock Markets](https://zerodha.com/varsity/chapter/the-stock-markets/) | How trading works and how returns are calculated |
| 7 | [Stock Market Index](https://zerodha.com/varsity/chapter/the-stock-markets-index/) | What Nifty 50 and Sensex are |
| 8 | [Commonly Used Jargons](https://zerodha.com/varsity/chapter/commonly-used-jargons/) | Common market vocabulary |
| 11 | [Corporate Actions](https://zerodha.com/varsity/chapter/five-corporate-actions-and-its-impact-on-stock-prices/) | Splits, dividends, and why prices get "adjusted" |
| 12 | [Key Events and Their Impact](https://zerodha.com/varsity/chapter/key-events-and-their-impact-on-markets/) | What moves markets |

### Part B: Reading charts and indicators (Varsity Module 2)
Read these chapters of [Module 2: Technical Analysis](https://zerodha.com/varsity/module/technical-analysis/):

| # | Chapter | What you will learn |
|---|---------|---------------------|
| 1 | [Background](https://zerodha.com/varsity/chapter/background/) | What technical analysis is |
| 2 | [Introducing Technical Analysis](https://zerodha.com/varsity/chapter/introducing-technical-analysis/) | The assumptions behind it |
| 3 | [The Chart Types](https://zerodha.com/varsity/chapter/chart-types/) | Line, bar and candlestick charts |
| 4 | [Getting Started with Candlesticks](https://zerodha.com/varsity/chapter/getting-started-candlesticks/) | How to read a single candle |
| 5-7 | Single Candlestick Patterns ([Part 1](https://zerodha.com/varsity/chapter/single-candlestick-patterns-part-1/), [Part 2](https://zerodha.com/varsity/chapter/single-candlestick-patterns-part-2/), [Part 3](https://zerodha.com/varsity/chapter/single-candlestick-patterns-part-3/)) | Marubozu, Doji, Hammer (optional, skim only) |
| 12 | [Volumes](https://zerodha.com/varsity/chapter/volumes/) | What trading volume tells you |
| 13 | [Moving Averages](https://zerodha.com/varsity/chapter/moving-averages/) | Moving averages and the crossover idea |
| 14 | [Indicators (Part 1)](https://zerodha.com/varsity/chapter/indicators-part-1/) | RSI |
| 15 | [Indicators (Part 2)](https://zerodha.com/varsity/chapter/indicators-part-2/) | MACD and Bollinger Bands |

> **Important:** indicators like RSI and MACD are formulas applied to past prices, and traders use them as signals. There is no proof that they reliably predict the future. In this project you will study how they work and look at them critically, not use them as trading advice.

### Extra reading (optional)
The rest of Modules 1 and 2, plus Varsity's modules on Fundamental Analysis, Risk Management and Trading Systems. Browse them all at [zerodha.com/varsity/modules](https://zerodha.com/varsity/modules/).


---

## Suggested schedule
| Day | Reading | Coding |
|-----|---------|--------|
| 1 | Module 1: chapters 1, 3, 6 | |
| 2 | Module 1: chapters 7, 8, 11, 12 | Download the data (task step 1) |
| 3 | Module 2: chapters 1-3, candlesticks, volume | Candlestick chart, risk table (steps 2-3) |
| 4 | Module 2: moving averages, RSI | Cumulative returns, correlation, crossover (steps 4-6) |
| 5 | Module 2: MACD, Bollinger Bands | RSI and MACD (step 7) |
| 6-7 | | Finish the task and write the reflection (step 8) |

---

## Task: Understand three stocks and the market
Choose **3 NSE stocks** from different sectors (e.g. `RELIANCE.NS`, `TCS.NS`, `INFY.NS`, `HDFCBANK.NS`) and use the **Nifty 50** (`^NSEI`) as the market benchmark. Use data from 2021 onwards.

In a notebook:
1. **Download** the data for all four into one DataFrame of closing prices. Use the same download snippet as Week 1.
2. **Candlestick chart:** plot the last 60 days of one stock as candlesticks with volume (use `mplfinance`).
3. **Risk and return table:** for each of the four, compute the total return, mean daily return, annualised volatility and maximum drawdown.
4. **Cumulative returns:** plot all four on one chart, starting from 1, and compare the stocks with the Nifty 50.
5. **Correlation:** compute the correlation matrix of daily returns and show it as a heatmap.
6. **Moving average crossover:** for one stock, plot the price with its 20-day and 50-day moving averages, and mark the days when the 20-day average crosses above and below the 50-day average.
7. **RSI and MACD:** for one stock, compute the 14-day RSI and the MACD, and plot them under the price chart.
8. **Reflection** (a text cell, short answers):
   - Which stock was the riskiest, and how do you know?
   - Did the stocks beat the Nifty 50 over this period?
   - Which stocks move most closely together, and what does that mean for someone who holds both?
   - Pick one indicator. Explain it in your own words and say whether its signals looked useful on the chart.
   - Define 5 terms from Varsity in your own words (for example: index, volume, volatility, drawdown, adjusted price).

**Stretch:** add Bollinger Bands, or count how many of the crossover signals were followed by a price rise over the next 20 days.

### Hints
- **Annualised volatility** = standard deviation of daily returns × √252 (there are about 252 trading days in a year).
- **Maximum drawdown:** for each day, compute the price divided by the highest price so far, minus 1. The most negative value is the maximum drawdown.
- **Cumulative return:** start from 1 and multiply by (1 + daily return) each day (`cumprod()` in pandas).
- **Exponential moving average (EMA):** `series.ewm(span=N, adjust=False).mean()`.
- **MACD** = 12-day EMA − 26-day EMA. The **signal line** is the 9-day EMA of the MACD.
- **RSI:** the average gain divided by the average loss over 14 days, converted to a scale of 0-100. Varsity explains the formula. Your values may differ slightly from charting websites, and that is fine as long as you can explain your method.
- **Crossover trap:** drop the empty (NaN) rows of the moving averages before looking for crossovers, or you will get a false signal on the first day.

---

## Submission
- Your notebook, named `week2_<yourname>.ipynb`, that runs from top to bottom
- Submit via [Week2_submission](https://docs.google.com/forms/d/e/1FAIpQLSfY8Y3QsTn1glm2dljIjRhhbVuw5s-I1cX1QabqTKl7Q5--6A/viewform?usp=sharing&ouid=113314671044430616031)

## What we look for
- The notebook runs without errors
- Plots are clearly labelled, with titles, axis labels and legends
- You can explain each indicator and risk measure in your own words
