# Daily Market Intelligence — 2026-12-04

- Generated: 2026-12-04 16:24 EST
- Purpose: educational market observation, not investment advice.
- Prices are daily adjusted OHLCV from the configured public data source.

## Watchlist overview

| Symbol | Last date | Close | Daily return | RSI (14) | RSI interpretation | SMA 20 | SMA 50 | Trend |
|---|---:|---:|---:|---:|---|---:|---:|---|
| AAPL | 2026-12-04 | 345.87 | -0.28% | 38.03 | Middle range (30-70) | 351.12 | 344.52 | Mixed / between SMAs |
| MSFT | 2026-12-04 | 450.00 | -3.66% | 16.32 | Low RSI (<30) | 500.55 | 515.95 | Below both SMAs |
| QQQ | 2026-12-04 | 654.41 | -2.64% | 43.62 | Middle range (30-70) | 659.77 | 698.30 | Below both SMAs |
| RY.TO | 2026-12-04 | 269.48 | 0.73% | 31.16 | Middle range (30-70) | 274.97 | 278.20 | Below both SMAs |
| SHOP.TO | 2026-12-04 | 201.59 | 0.29% | 44.20 | Middle range (30-70) | 200.30 | 216.58 | Mixed / between SMAs |
| SPY | 2026-12-04 | 728.08 | -1.50% | 40.38 | Middle range (30-70) | 734.08 | 753.89 | Below both SMAs |
| VFV.TO | 2026-12-04 | 184.28 | -1.84% | 44.39 | Middle range (30-70) | 186.21 | 189.89 | Below both SMAs |
| XEQT.TO | 2026-12-04 | 44.25 | -1.14% | 45.72 | Middle range (30-70) | 44.28 | 44.97 | Below both SMAs |

### How to read the indicators

- **Above both SMAs:** the latest close is above both its 20-day and 50-day averages. This describes recent price positioning, not a guaranteed future direction.
- **Below both SMAs:** the latest close is below both averages.
- **Mixed / between SMAs:** the close is not above both or below both.
- **RSI below 30:** conventionally considered a low RSI reading. It does not guarantee a rebound.
- **RSI above 70:** conventionally considered a high RSI reading. It does not guarantee a reversal.
- **RSI 30-70:** the middle range under these simple thresholds.
- **Daily return:** the percentage price change for the latest bar; it can be negative even when the close is above both averages.

These labels describe historical data and are not standalone buy/sell signals.

## Baseline model experiment

- **AAPL:** accuracy 0.463; balanced accuracy 0.467; test samples 41; test positive-target rate 0.439.
- **MSFT:** accuracy 0.463; balanced accuracy 0.467; test samples 41; test positive-target rate 0.439.
- **QQQ:** accuracy 0.537; balanced accuracy 0.501; test samples 41; test positive-target rate 0.415.
- **RY.TO:** accuracy 0.561; balanced accuracy 0.500; test samples 41; test positive-target rate 0.439.
- **SHOP.TO:** accuracy 0.537; balanced accuracy 0.539; test samples 41; test positive-target rate 0.488.
- **SPY:** accuracy 0.463; balanced accuracy 0.461; test samples 41; test positive-target rate 0.439.
- **VFV.TO:** accuracy 0.439; balanced accuracy 0.434; test samples 41; test positive-target rate 0.439.
- **XEQT.TO:** accuracy 0.610; balanced accuracy 0.634; test samples 41; test positive-target rate 0.439.

Model metrics are historical holdout results, not a forecast guarantee or a buy/sell recommendation.

## Data retrieval issues

- None recorded.

## Notes

- Daily bars can be delayed or revised. Check timestamps and provider terms.
- Indicators summarize past prices and are not standalone decision rules.
- No transaction costs, taxes, slippage, or portfolio constraints are modeled.
