# NIFTY Pairs Trading with a Density Curve

A backtest of the density curve method for pairs trading, as taught in Zerodha Varsity, on Indian stocks.

**Finding:** the saved results do not show a profitable strategy. The average trade earned about 0.01% before costs, which is less than realistic trading costs.

## Method

1. Find pairs of stocks with highly correlated returns.
2. Compare each pair's price ratio with its 60-bar average, and convert the distance into a density between 0 and 1.
3. Buy the ratio when the density is 0.003 to 0.025, and sell it when the density is 0.975 to 0.997.
4. Trade about INR 100,000 in each stock.

## Saved results

| | |
|---|---|
| Period | November 2025 to June 2026, hourly prices |
| Pairs | 150 |
| Trades | 10,964 |
| Winning trades | 52.6% |
| Profit before costs | INR 238,493 |
| Average profit per trade | INR 22 on about INR 200,000 traded |

Results for each pair are in [`results/pair_summary.csv`](results/pair_summary.csv).

## Known issues

- **The exit rule is reversed.** Trades should close when the ratio returns to its average, but the code closes them while it is still on the entry side. 99.8% of trades therefore lasted one bar, and the main idea was never tested.
- **The code and the saved results differ.** The results come from an earlier run on hourly prices. The code now uses four years of daily prices and 20 pairs.
- Pairs are chosen with the same data used to test them.
- There are no trading costs, and trades use the same closing price as the signal.

## Run it

```bash
pip install -r requirements.txt
jupyter lab
```

Prices are downloaded one stock at a time from Yahoo Finance, so a full run takes a while.
