# Daily Market Intelligence — 2026-12-07

- Generated: 2026-12-07 21:49 EST
- Purpose: educational market observation, not investment advice.
- Prices are daily adjusted OHLCV from the configured public data source.

## Watchlist overview

| Symbol | Last date | Close | Daily return | RSI (14) | RSI interpretation | SMA 20 | SMA 50 | Trend |
|---|---:|---:|---:|---:|---|---:|---:|---|
| AAPL | 2026-12-07 | 349.46 | 1.04% | 46.19 | Middle range (30-70) | 351.48 | 344.69 | Mixed / between SMAs |
| MSFT | 2026-12-07 | 458.57 | 1.90% | 23.65 | Low RSI (<30) | 497.00 | 514.82 | Below both SMAs |
| QQQ | 2026-12-07 | 644.16 | -1.57% | 45.42 | Middle range (30-70) | 659.17 | 696.29 | Below both SMAs |
| RY.TO | 2026-12-07 | 268.07 | -0.52% | 33.74 | Middle range (30-70) | 273.96 | 277.89 | Below both SMAs |
| SHOP.TO | 2026-12-07 | 209.63 | 3.99% | 54.04 | Middle range (30-70) | 200.04 | 216.75 | Mixed / between SMAs |
| SPY | 2026-12-07 | 721.14 | -0.95% | 42.72 | Middle range (30-70) | 733.38 | 752.89 | Below both SMAs |
| VFV.TO | 2026-12-07 | 182.80 | -0.80% | 45.10 | Middle range (30-70) | 185.89 | 189.66 | Below both SMAs |
| XEQT.TO | 2026-12-07 | 44.02 | -0.52% | 47.66 | Middle range (30-70) | 44.22 | 44.93 | Below both SMAs |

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

- **AAPL:** accuracy 0.488; balanced accuracy 0.501; test samples 41; test positive-target rate 0.439.
- **MSFT:** accuracy 0.463; balanced accuracy 0.468; test samples 41; test positive-target rate 0.463.
- **QQQ:** accuracy 0.512; balanced accuracy 0.480; test samples 41; test positive-target rate 0.415.
- **RY.TO:** accuracy 0.537; balanced accuracy 0.478; test samples 41; test positive-target rate 0.439.
- **SHOP.TO:** accuracy 0.585; balanced accuracy 0.583; test samples 41; test positive-target rate 0.512.
- **SPY:** accuracy 0.439; balanced accuracy 0.440; test samples 41; test positive-target rate 0.439.
- **VFV.TO:** accuracy 0.463; balanced accuracy 0.455; test samples 41; test positive-target rate 0.439.
- **XEQT.TO:** accuracy 0.561; balanced accuracy 0.585; test samples 41; test positive-target rate 0.439.

Model metrics are historical holdout results, not a forecast guarantee or a buy/sell recommendation.

## Data retrieval issues

- None recorded.

## Notes

- Daily bars can be delayed or revised. Check timestamps and provider terms.
- Indicators summarize past prices and are not standalone decision rules.
- No transaction costs, taxes, slippage, or portfolio constraints are modeled.
