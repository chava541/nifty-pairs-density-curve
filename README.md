# NIFTY Pairs Trading with a Density Curve

A backtest of the density curve method for pairs trading, as taught in Zerodha Varsity, on Indian stocks.

**Finding:** the strategy lost money on data that was not used to choose the pairs, even before trading costs.

![Cumulative profit in the test period](figures/cumulative_profit.png)

## Method

1. **Choose pairs** with the most correlated daily returns, using prices from December 2022 to December 2024 only.
2. **Measure the price ratio** of each pair against its 60-day average, and convert the distance into a density between 0 and 1.
3. **Open a trade** when the density is 0.003 to 0.025 (buy the ratio) or 0.975 to 0.997 (sell the ratio), with about INR 100,000 in each stock.
4. **Close the trade** when the ratio returns to its average, or after 45 trading days.
5. **Test** from January 2025 to December 2026. Orders are filled at the close one day after the signal, and each order costs 0.10%.

## Results

| Test period, 20 pairs | |
|---|---|
| Trades | 180 |
| Winning trades | 51.7% |
| Average holding period | 29 trading days |
| Profit before costs | INR -288,086 |
| Costs | INR 72,466 |
| Profit after costs | INR -360,552 |
| Sharpe ratio | -1.79 |
| Largest drawdown | INR 408,098 |

- 59% of trades closed because the ratio returned to its average, and earned about INR 2,900 each after costs.
- 33% reached the time limit without returning, and lost about INR 9,500 each.
- Only 4 of the 20 pairs made money.

High correlation shows that two stocks move together from day to day. It does not mean that the gap between their prices will close.

All trades are in [`results/trade_log.csv`](results/trade_log.csv), and results for each pair are in [`results/pair_summary.csv`](results/pair_summary.csv).

## Limitations

- There is only one test period of about two years.
- 12 of the 20 pairs are between government-owned banks, so their losses are related.
- The stock list is recent, so companies that failed or were delisted are mostly missing.
- Short positions need futures or stock borrowing, which may not be available for every stock. Lot sizes are ignored.
- The 0.10% cost is an assumption that covers brokerage, taxes and slippage.

## Run it

```bash
pip install -r requirements.txt
jupyter lab
```

Prices are downloaded one stock at a time from Yahoo Finance, so a full run takes a while. The download always covers the latest four years, so a new run will give different results.
