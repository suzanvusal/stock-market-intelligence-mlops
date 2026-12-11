# Daily Market Intelligence — 2026-12-11

- Generated: 2026-12-11 01:27 EST
- Purpose: educational market observation, not investment advice.
- Prices are daily adjusted OHLCV from the configured public data source.

## Watchlist overview

| Symbol | Last date | Close | Daily return | RSI (14) | RSI interpretation | SMA 20 | SMA 50 | Trend |
|---|---:|---:|---:|---:|---|---:|---:|---|
| AAPL | 2026-12-10 | 341.43 | -3.08% | 43.07 | Middle range (30-70) | 351.17 | 345.65 | Below both SMAs |
| MSFT | 2026-12-10 | 441.60 | -3.56% | 29.99 | Low RSI (<30) | 486.00 | 511.78 | Below both SMAs |
| QQQ | 2026-12-10 | 632.60 | -3.23% | 46.90 | Middle range (30-70) | 653.75 | 690.73 | Below both SMAs |
| RY.TO | 2026-12-10 | 261.39 | -2.40% | 47.43 | Middle range (30-70) | 270.57 | 277.01 | Below both SMAs |
| SHOP.TO | 2026-12-10 | 210.91 | -4.18% | 71.62 | High RSI (>70) | 200.84 | 217.17 | Mixed / between SMAs |
| SPY | 2026-12-10 | 703.50 | -2.93% | 45.24 | Middle range (30-70) | 727.88 | 750.09 | Below both SMAs |
| VFV.TO | 2026-12-10 | 180.39 | -2.12% | 56.94 | Middle range (30-70) | 184.62 | 189.05 | Below both SMAs |
| XEQT.TO | 2026-12-10 | 43.44 | -2.21% | 62.59 | Middle range (30-70) | 43.98 | 44.83 | Below both SMAs |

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

- **AAPL:** accuracy 0.415; balanced accuracy 0.500; test samples 41; test positive-target rate 0.415.
- **MSFT:** accuracy 0.415; balanced accuracy 0.500; test samples 41; test positive-target rate 0.415.
- **QQQ:** accuracy 0.537; balanced accuracy 0.502; test samples 41; test positive-target rate 0.439.
- **RY.TO:** accuracy 0.561; balanced accuracy 0.479; test samples 41; test positive-target rate 0.415.
- **SHOP.TO:** accuracy 0.537; balanced accuracy 0.531; test samples 41; test positive-target rate 0.512.
- **SPY:** accuracy 0.439; balanced accuracy 0.445; test samples 41; test positive-target rate 0.463.
- **VFV.TO:** accuracy 0.463; balanced accuracy 0.453; test samples 41; test positive-target rate 0.463.
- **XEQT.TO:** accuracy 0.561; balanced accuracy 0.580; test samples 41; test positive-target rate 0.463.

Model metrics are historical holdout results, not a forecast guarantee or a buy/sell recommendation.

## Data retrieval issues

- None recorded.

## Notes

- Daily bars can be delayed or revised. Check timestamps and provider terms.
- Indicators summarize past prices and are not standalone decision rules.
- No transaction costs, taxes, slippage, or portfolio constraints are modeled.
