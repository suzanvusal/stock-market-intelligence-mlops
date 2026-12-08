# Daily Market Intelligence — 2026-12-08

- Generated: 2026-12-08 18:57 EST
- Purpose: educational market observation, not investment advice.
- Prices are daily adjusted OHLCV from the configured public data source.

## Watchlist overview

| Symbol | Last date | Close | Daily return | RSI (14) | RSI interpretation | SMA 20 | SMA 50 | Trend |
|---|---:|---:|---:|---:|---|---:|---:|---|
| AAPL | 2026-12-08 | 354.05 | 1.31% | 52.26 | Middle range (30-70) | 351.67 | 345.01 | Above both SMAs |
| MSFT | 2026-12-08 | 476.88 | 3.99% | 37.92 | Middle range (30-70) | 493.63 | 514.19 | Below both SMAs |
| QQQ | 2026-12-08 | 649.73 | 0.86% | 48.13 | Middle range (30-70) | 657.69 | 694.55 | Below both SMAs |
| RY.TO | 2026-12-08 | 269.97 | 0.71% | 46.52 | Middle range (30-70) | 273.08 | 277.62 | Below both SMAs |
| SHOP.TO | 2026-12-08 | 215.07 | 2.60% | 58.82 | Middle range (30-70) | 200.38 | 216.97 | Mixed / between SMAs |
| SPY | 2026-12-08 | 724.36 | 0.45% | 46.76 | Middle range (30-70) | 731.96 | 752.06 | Below both SMAs |
| VFV.TO | 2026-12-08 | 183.77 | 0.53% | 46.53 | Middle range (30-70) | 185.62 | 189.48 | Below both SMAs |
| XEQT.TO | 2026-12-08 | 44.17 | 0.33% | 51.17 | Middle range (30-70) | 44.16 | 44.90 | Mixed / between SMAs |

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

- **AAPL:** accuracy 0.463; balanced accuracy 0.464; test samples 41; test positive-target rate 0.463.
- **MSFT:** accuracy 0.512; balanced accuracy 0.545; test samples 41; test positive-target rate 0.463.
- **QQQ:** accuracy 0.488; balanced accuracy 0.460; test samples 41; test positive-target rate 0.415.
- **RY.TO:** accuracy 0.537; balanced accuracy 0.478; test samples 41; test positive-target rate 0.439.
- **SHOP.TO:** accuracy 0.537; balanced accuracy 0.532; test samples 41; test positive-target rate 0.512.
- **SPY:** accuracy 0.463; balanced accuracy 0.467; test samples 41; test positive-target rate 0.439.
- **VFV.TO:** accuracy 0.439; balanced accuracy 0.427; test samples 41; test positive-target rate 0.439.
- **XEQT.TO:** accuracy 0.561; balanced accuracy 0.597; test samples 41; test positive-target rate 0.439.

Model metrics are historical holdout results, not a forecast guarantee or a buy/sell recommendation.

## Data retrieval issues

- None recorded.

## Notes

- Daily bars can be delayed or revised. Check timestamps and provider terms.
- Indicators summarize past prices and are not standalone decision rules.
- No transaction costs, taxes, slippage, or portfolio constraints are modeled.
