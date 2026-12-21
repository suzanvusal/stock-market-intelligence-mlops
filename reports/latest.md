# Daily Market Intelligence — 2026-12-21

- Generated: 2026-12-21 16:31 EST
- Purpose: educational market observation, not investment advice.
- Prices are daily adjusted OHLCV from the configured public data source.

## Watchlist overview

| Symbol | Last date | Close | Daily return | RSI (14) | RSI interpretation | SMA 20 | SMA 50 | Trend |
|---|---:|---:|---:|---:|---|---:|---:|---|
| AAPL | 2026-12-21 | 342.01 | 1.26% | 41.86 | Middle range (30-70) | 344.87 | 345.48 | Below both SMAs |
| MSFT | 2026-12-21 | 458.76 | 1.46% | 44.26 | Middle range (30-70) | 461.27 | 499.73 | Below both SMAs |
| QQQ | 2026-12-21 | 677.99 | 0.01% | 52.82 | Middle range (30-70) | 651.82 | 676.67 | Above both SMAs |
| RY.TO | 2026-12-21 | 259.02 | 0.38% | 39.87 | Middle range (30-70) | 264.45 | 274.79 | Below both SMAs |
| SHOP.TO | 2026-12-21 | 249.51 | 4.39% | 80.11 | High RSI (>70) | 215.86 | 218.76 | Above both SMAs |
| SPY | 2026-12-21 | 731.48 | 0.56% | 47.58 | Middle range (30-70) | 718.07 | 738.74 | Mixed / between SMAs |
| VFV.TO | 2026-12-21 | 187.59 | 0.18% | 49.94 | Middle range (30-70) | 183.56 | 187.10 | Above both SMAs |
| XEQT.TO | 2026-12-21 | 44.31 | 0.39% | 48.30 | Middle range (30-70) | 43.81 | 44.49 | Mixed / between SMAs |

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
- **MSFT:** accuracy 0.439; balanced accuracy 0.494; test samples 41; test positive-target rate 0.439.
- **QQQ:** accuracy 0.610; balanced accuracy 0.618; test samples 41; test positive-target rate 0.512.
- **RY.TO:** accuracy 0.439; balanced accuracy 0.403; test samples 41; test positive-target rate 0.439.
- **SHOP.TO:** accuracy 0.537; balanced accuracy 0.500; test samples 41; test positive-target rate 0.537.
- **SPY:** accuracy 0.488; balanced accuracy 0.494; test samples 41; test positive-target rate 0.488.
- **VFV.TO:** accuracy 0.488; balanced accuracy 0.523; test samples 41; test positive-target rate 0.537.
- **XEQT.TO:** accuracy 0.585; balanced accuracy 0.595; test samples 41; test positive-target rate 0.488.

Model metrics are historical holdout results, not a forecast guarantee or a buy/sell recommendation.

## Data retrieval issues

- None recorded.

## Notes

- Daily bars can be delayed or revised. Check timestamps and provider terms.
- Indicators summarize past prices and are not standalone decision rules.
- No transaction costs, taxes, slippage, or portfolio constraints are modeled.
