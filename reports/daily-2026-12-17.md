# Daily Market Intelligence — 2026-12-17

- Generated: 2026-12-17 13:14 EST
- Purpose: educational market observation, not investment advice.
- Prices are daily adjusted OHLCV from the configured public data source.

## Watchlist overview

| Symbol | Last date | Close | Daily return | RSI (14) | RSI interpretation | SMA 20 | SMA 50 | Trend |
|---|---:|---:|---:|---:|---|---:|---:|---|
| AAPL | 2026-12-17 | 329.68 | 0.95% | 21.95 | Low RSI (<30) | 345.52 | 345.43 | Below both SMAs |
| MSFT | 2026-12-17 | 441.10 | 4.45% | 32.19 | Middle range (30-70) | 464.96 | 502.67 | Below both SMAs |
| QQQ | 2026-12-17 | 664.58 | 4.01% | 54.61 | Middle range (30-70) | 646.56 | 679.47 | Mixed / between SMAs |
| RY.TO | 2026-12-17 | 259.02 | 0.74% | 36.45 | Middle range (30-70) | 265.33 | 275.30 | Below both SMAs |
| SHOP.TO | 2026-12-17 | 239.75 | -1.63% | 72.76 | High RSI (>70) | 209.91 | 218.54 | Above both SMAs |
| SPY | 2026-12-17 | 717.06 | 3.00% | 44.43 | Middle range (30-70) | 717.41 | 742.89 | Below both SMAs |
| VFV.TO | 2026-12-17 | 184.40 | 2.87% | 48.05 | Middle range (30-70) | 182.86 | 187.46 | Mixed / between SMAs |
| XEQT.TO | 2026-12-17 | 43.76 | 1.90% | 47.77 | Middle range (30-70) | 43.67 | 44.55 | Mixed / between SMAs |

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

- **AAPL:** accuracy 0.390; balanced accuracy 0.489; test samples 41; test positive-target rate 0.390.
- **MSFT:** accuracy 0.415; balanced accuracy 0.500; test samples 41; test positive-target rate 0.415.
- **QQQ:** accuracy 0.537; balanced accuracy 0.526; test samples 41; test positive-target rate 0.488.
- **RY.TO:** accuracy 0.512; balanced accuracy 0.420; test samples 41; test positive-target rate 0.390.
- **SHOP.TO:** accuracy 0.512; balanced accuracy 0.500; test samples 41; test positive-target rate 0.512.
- **SPY:** accuracy 0.463; balanced accuracy 0.478; test samples 41; test positive-target rate 0.463.
- **VFV.TO:** accuracy 0.463; balanced accuracy 0.457; test samples 41; test positive-target rate 0.488.
- **XEQT.TO:** accuracy 0.585; balanced accuracy 0.630; test samples 41; test positive-target rate 0.439.

Model metrics are historical holdout results, not a forecast guarantee or a buy/sell recommendation.

## Data retrieval issues

- None recorded.

## Notes

- Daily bars can be delayed or revised. Check timestamps and provider terms.
- Indicators summarize past prices and are not standalone decision rules.
- No transaction costs, taxes, slippage, or portfolio constraints are modeled.
