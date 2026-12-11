# Market Basics: Week1 Glossary
> A quick reference for the terms in the Week 1 task. You don't need any finance background this week, and Week 2 covers the market in depth.
---

## NSE and Nifty 50
The National Stock Exchange (NSE) is where shares are traded in India. The Nifty 50 is an index tracking 50 large companies, often used as a measure of the overall market.

## Tickers
Every stock has a short code. On `yfinance`, NSE stocks end in `.NS`, for example `RELIANCE.NS` and `TCS.NS`. and the Nifty 50 is `^NSEI`.

## OHLCV data
Each trading day is summarised by five numbers:
- **Open:** first traded price of the day
- **High/Low:** highest and lowest price of the day
- **Close:** last traded price of the day
- **Volume:** number of shares traded

## Returns
Daily return = (today's close - yesterday's close) / yesterday's close
(In pandas, you may use: `df["Close"].pct_change()` , but it can be done without this and is suggested to do without this on first go { try with basics } )

## Moving averages
The average of the last N closing prices (e.g. 20 days). It smooths out daily noise and shows the trend.

## Volatility
How much the returns jump around from day to day. It is usually measured as the standard deviation of returns. A higher value means a riskier, more unpredictable stock.

## Histogram of returns
A chart that counts how many days fell into each return range. Most days have small returns near zero, and a few days have large ones.

## Adjusted prices
`yfinance` returns prices adjusted for splits and dividends, so they can differ slightly from the prices shown on NSE's website.

## Market is just this????
uhmm wait for week2😉
