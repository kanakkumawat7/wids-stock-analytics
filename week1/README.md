# Week 1: Python Foundations for Data Analysis

> Goal: learn the Python tools we will use for the rest of the project (Python, NumPy, pandas and matplotlib), and use them to explore real NSE stock data.
> No finance knowledge is needed this week.
---
> Time commitment: the usual ~8 hours spread across the week.
---

## Setup
We recommend **Google Colab**, which runs in your browser with nothing to install.

1. Go to [colab.research.google.com](https://colab.research.google.com) and sign in with a Google account.
2. Click **New notebook**.
3. In the first cell, run `!pip install yfinance` (you need to repeat this every time a new session starts).

If you prefer your own laptop? Install Python and Jupyter, then run `pip install -r requirements.txt` and `jupyter notebook`.

---
## Resources
### Part A: Python basics
| # | Resource | Type |
|---|----------|------|
| 1 | [Kaggle: Intro to Programming](https://www.kaggle.com/learn/intro-to-programming) | Course |
| 2 | [Kaggle: Python](https://www.kaggle.com/learn/python) | Course |
| 3 | [Python basics](https://www.youtube.com/watch?v=kqtD5dpn9C8) | Video |

### Part B: NumPy, pandas and matplotlib
| # | Resource | Type |
|---|----------|------|
| 1 | [Intro to NumPy, pandas and Matplotlib](https://www.kaggle.com/code/chats351/introduction-to-numpy-pandas-and-matplotlib) | Notebook |
| 2 | [Kaggle: Pandas](https://www.kaggle.com/learn/pandas) | Course |
| 3 | [Kaggle: Data Visualization](https://www.kaggle.com/learn/data-visualization) | Course |
| 4 | [NumPy Tutorial](https://www.youtube.com/watch?v=zI5ducyfyNc) | Video |
| 5 | [Data Visualisation Tutorial](https://www.youtube.com/watch?v=MiiANxRHSv4) | Video |
| 6 | [Pandas basics](https://www.youtube.com/watch?v=EXIgjIBu4EU&t=1215s) | Video |

> You don't need to memorise syntax. A basic understanding is enough, and you can always look things up in the docs:
> [Python](https://docs.python.org/) · [NumPy](https://numpy.org/doc/) · [Matplotlib](https://matplotlib.org/stable/index.html) · [pandas](https://pandas.pydata.org/docs/)

## Suggested schedule
| Day | Topic |
|-----|-------|
| 1 | Setup + Python basics |
| 2 | Python basics (lists, loops, strings, dictionaries) |
| 3 | NumPy |
| 4 | pandas, part 1 |
| 5 | pandas, part 2 |
| 6 | matplotlib |
| 7 | Main task |

Already comfortable with Python? You can skip days 1-2.

---
## Task: Explore one stock
Use this snippet to download the data:

```python
import yfinance as yf
import pandas as pd

df = yf.download("RELIANCE.NS", start="2021-01-01", auto_adjust=True, progress=False)
if isinstance(df.columns, pd.MultiIndex):   # newer yfinance versions
    df.columns = df.columns.get_level_values(0)
```

**Close** is the day's last price. A **return** is the percentage change from the previous day.
Stuck on a term? See the [glossary](./market-basics.md).

Then, in a notebook:
1. **Inspect** the data with `head()`, `tail()`, `info()` and `describe()`, and count missing values. Write one line on what each column means.
2. Compute **daily returns** (`pct_change()`).
3. Compute **20-day and 50-day moving averages** of `Close`.
4. Compute **20-day rolling volatility** (the rolling standard deviation of returns).
5. Find the **best and worst day**: the dates and the returns.
6. Make **four plots**, each with a title, axis labels and a legend:
   - Close price with both moving averages
   - Histogram of daily returns
   - 20-day rolling volatility
   - Trading volume
7. **Repeat for a second stock** (e.g. `TCS.NS`) by putting the steps into a function, then plot both closing prices on one chart. Normalise first (divide each series by its first value), since the price scales are very different.
8. Write **4-5 lines** in a text cell: what stood out in the plots?

---


### Submission
- Your notebook, named `week1_<yourname>.ipynb`, that runs from top to bottom
- Submit via [`Week1_submission`](https://docs.google.com/forms/d/e/1FAIpQLScOuYxvc64PUPLC33sb66ICPfXEhLIDChwRWJSZ8S23fZVRAw/viewform?usp=publish-editor)

### What we look for
- The notebook runs without errors
- Plots are clearly labelled
- You can explain what each part of your code does
- Your write-up mentions something you actually saw in the data
