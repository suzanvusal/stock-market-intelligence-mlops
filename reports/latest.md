# Daily Market Intelligence — 2026-12-09

- Generated: 2026-12-09 22:58 EST
- Purpose: educational market observation, not investment advice.
- Prices are daily adjusted OHLCV from the configured public data source.

## Watchlist overview

| Symbol | Last date | Close | Daily return | RSI (14) | RSI interpretation | SMA 20 | SMA 50 | Trend |
|---|---:|---:|---:|---:|---|---:|---:|---|
| AAPL | 2026-12-09 | 352.27 | -0.50% | 49.81 | Middle range (30-70) | 351.87 | 345.47 | Above both SMAs |
| MSFT | 2026-12-09 | 457.89 | -3.98% | 31.61 | Middle range (30-70) | 489.92 | 513.19 | Below both SMAs |
| QQQ | 2026-12-09 | 653.69 | 0.61% | 48.50 | Middle range (30-70) | 656.64 | 692.87 | Below both SMAs |
| RY.TO | 2026-12-09 | 267.82 | -0.80% | 47.47 | Middle range (30-70) | 271.97 | 277.35 | Below both SMAs |
| SHOP.TO | 2026-12-09 | 220.12 | 2.35% | 68.94 | Middle range (30-70) | 200.76 | 217.17 | Above both SMAs |
| SPY | 2026-12-09 | 724.75 | 0.05% | 47.78 | Middle range (30-70) | 730.70 | 751.28 | Below both SMAs |
| VFV.TO | 2026-12-09 | 184.30 | 0.29% | 52.09 | Middle range (30-70) | 185.20 | 189.31 | Below both SMAs |
| XEQT.TO | 2026-12-09 | 44.42 | 0.58% | 59.24 | Middle range (30-70) | 44.09 | 44.88 | Mixed / between SMAs |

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

- **AAPL:** accuracy 0.415; balanced accuracy 0.472; test samples 41; test positive-target rate 0.439.
- **MSFT:** accuracy 0.439; balanced accuracy 0.500; test samples 41; test positive-target rate 0.439.
- **QQQ:** accuracy 0.512; balanced accuracy 0.487; test samples 41; test positive-target rate 0.439.
- **RY.TO:** accuracy 0.561; balanced accuracy 0.479; test samples 41; test positive-target rate 0.415.
- **SHOP.TO:** accuracy 0.512; balanced accuracy 0.505; test samples 41; test positive-target rate 0.512.
- **SPY:** accuracy 0.463; balanced accuracy 0.468; test samples 41; test positive-target rate 0.463.
- **VFV.TO:** accuracy 0.463; balanced accuracy 0.457; test samples 41; test positive-target rate 0.463.
- **XEQT.TO:** accuracy 0.610; balanced accuracy 0.629; test samples 41; test positive-target rate 0.463.

Model metrics are historical holdout results, not a forecast guarantee or a buy/sell recommendation.

## Data retrieval issues

- None recorded.

## Notes

- Daily bars can be delayed or revised. Check timestamps and provider terms.
- Indicators summarize past prices and are not standalone decision rules.
- No transaction costs, taxes, slippage, or portfolio constraints are modeled.
