# Daily Market Intelligence — 2026-12-16

- Generated: 2026-12-16 16:34 EST
- Purpose: educational market observation, not investment advice.
- Prices are daily adjusted OHLCV from the configured public data source.

## Watchlist overview

| Symbol | Last date | Close | Daily return | RSI (14) | RSI interpretation | SMA 20 | SMA 50 | Trend |
|---|---:|---:|---:|---:|---|---:|---:|---|
| AAPL | 2026-12-16 | 326.57 | -0.34% | 21.72 | Low RSI (<30) | 346.66 | 345.57 | Below both SMAs |
| MSFT | 2026-12-16 | 422.29 | 0.00% | 23.87 | Low RSI (<30) | 468.27 | 504.42 | Below both SMAs |
| QQQ | 2026-12-16 | 638.94 | 1.98% | 51.81 | Middle range (30-70) | 646.30 | 681.33 | Below both SMAs |
| RY.TO | 2026-12-16 | 257.11 | 0.42% | 31.81 | Middle range (30-70) | 265.85 | 275.54 | Below both SMAs |
| SHOP.TO | 2026-12-16 | 243.73 | 0.31% | 79.07 | High RSI (>70) | 207.39 | 218.47 | Above both SMAs |
| SPY | 2026-12-16 | 696.15 | 1.10% | 38.81 | Middle range (30-70) | 718.06 | 744.09 | Below both SMAs |
| VFV.TO | 2026-12-16 | 179.25 | 1.47% | 41.10 | Middle range (30-70) | 182.79 | 187.72 | Below both SMAs |
| XEQT.TO | 2026-12-16 | 42.94 | 0.86% | 44.10 | Middle range (30-70) | 43.64 | 44.60 | Below both SMAs |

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

- **AAPL:** accuracy 0.366; balanced accuracy 0.500; test samples 41; test positive-target rate 0.366.
- **MSFT:** accuracy 0.390; balanced accuracy 0.500; test samples 41; test positive-target rate 0.390.
- **QQQ:** accuracy 0.537; balanced accuracy 0.511; test samples 41; test positive-target rate 0.463.
- **RY.TO:** accuracy 0.537; balanced accuracy 0.440; test samples 41; test positive-target rate 0.390.
- **SHOP.TO:** accuracy 0.537; balanced accuracy 0.500; test samples 41; test positive-target rate 0.537.
- **SPY:** accuracy 0.439; balanced accuracy 0.452; test samples 41; test positive-target rate 0.463.
- **VFV.TO:** accuracy 0.512; balanced accuracy 0.505; test samples 41; test positive-target rate 0.488.
- **XEQT.TO:** accuracy 0.561; balanced accuracy 0.603; test samples 41; test positive-target rate 0.439.

Model metrics are historical holdout results, not a forecast guarantee or a buy/sell recommendation.

## Data retrieval issues

- None recorded.

## Notes

- Daily bars can be delayed or revised. Check timestamps and provider terms.
- Indicators summarize past prices and are not standalone decision rules.
- No transaction costs, taxes, slippage, or portfolio constraints are modeled.
