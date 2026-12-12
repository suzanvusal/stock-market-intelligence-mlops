# Daily Market Intelligence — 2026-12-12

- Generated: 2026-12-12 01:24 EST
- Purpose: educational market observation, not investment advice.
- Prices are daily adjusted OHLCV from the configured public data source.

## Watchlist overview

| Symbol | Last date | Close | Daily return | RSI (14) | RSI interpretation | SMA 20 | SMA 50 | Trend |
|---|---:|---:|---:|---:|---|---:|---:|---|
| AAPL | 2026-12-11 | 338.65 | -0.81% | 46.26 | Middle range (30-70) | 350.36 | 345.82 | Below both SMAs |
| MSFT | 2026-12-11 | 439.91 | -0.38% | 32.79 | Middle range (30-70) | 481.89 | 510.34 | Below both SMAs |
| QQQ | 2026-12-11 | 640.57 | 1.26% | 59.34 | Middle range (30-70) | 651.37 | 688.70 | Below both SMAs |
| RY.TO | 2026-12-11 | 262.36 | 0.37% | 34.74 | Middle range (30-70) | 269.27 | 276.74 | Below both SMAs |
| SHOP.TO | 2026-12-11 | 231.45 | 9.74% | 73.22 | High RSI (>70) | 201.92 | 217.56 | Above both SMAs |
| SPY | 2026-12-11 | 705.29 | 0.25% | 57.33 | Middle range (30-70) | 725.29 | 748.92 | Below both SMAs |
| VFV.TO | 2026-12-11 | 180.42 | 0.02% | 39.83 | Middle range (30-70) | 184.07 | 188.80 | Below both SMAs |
| XEQT.TO | 2026-12-11 | 43.37 | -0.16% | 47.56 | Middle range (30-70) | 43.87 | 44.79 | Below both SMAs |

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

- **AAPL:** accuracy 0.390; balanced accuracy 0.500; test samples 41; test positive-target rate 0.390.
- **MSFT:** accuracy 0.415; balanced accuracy 0.500; test samples 41; test positive-target rate 0.415.
- **QQQ:** accuracy 0.537; balanced accuracy 0.514; test samples 41; test positive-target rate 0.463.
- **RY.TO:** accuracy 0.561; balanced accuracy 0.479; test samples 41; test positive-target rate 0.415.
- **SHOP.TO:** accuracy 0.488; balanced accuracy 0.479; test samples 41; test positive-target rate 0.512.
- **SPY:** accuracy 0.439; balanced accuracy 0.442; test samples 41; test positive-target rate 0.488.
- **VFV.TO:** accuracy 0.463; balanced accuracy 0.460; test samples 41; test positive-target rate 0.488.
- **XEQT.TO:** accuracy 0.585; balanced accuracy 0.624; test samples 41; test positive-target rate 0.439.

Model metrics are historical holdout results, not a forecast guarantee or a buy/sell recommendation.

## Data retrieval issues

- None recorded.

## Notes

- Daily bars can be delayed or revised. Check timestamps and provider terms.
- Indicators summarize past prices and are not standalone decision rules.
- No transaction costs, taxes, slippage, or portfolio constraints are modeled.
