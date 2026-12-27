# Portfolio analysis and Monte Carlo simulation

A Python script that analyzes a small stock portfolio, simulates 10,000 possible one-year price paths, and uses them to price a call option.

## What it does

- Calculates each position's value, profit or loss, return and weight
- Measures daily volatility from past prices
- Simulates 10,000 one-year price paths
- Prices a call option from the simulated final prices
- Draws three charts: price paths, final prices, and profit by stock

![200 simulated one-year price paths](images/price_paths.png)

![Distribution of final prices](images/final_prices.png)

## Example output

The CSV files hold small made-up sample data.

```
Your total value is 4010
Your biggest position is AAPL with a value of 1800
Your total pnl is 210
Mean : 105.06
Median : 91.49
5th percentile : 38.85
95th percentile : 217.90
Estimated call option price: $22.70
```

## Run it

```
pip install pandas numpy matplotlib
python codeful.py
```

| File | Contents |
|---|---|
| `holdings.csv` | ticker, shares, cost basis |
| `current_prices.csv` | ticker, price |
| `prices.csv` | date, close |

## Limits

- Volatility comes from only 5 sample prices, so the simulated range is far wider than a real stock index
- Daily returns are assumed to follow a normal distribution, which real markets don't

For learning only, not financial advice.
