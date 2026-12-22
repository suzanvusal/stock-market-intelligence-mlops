# Daily Market Intelligence — 2026-12-22

- Generated: 2026-12-22 14:50 EST
- Purpose: educational market observation, not investment advice.
- Prices are daily adjusted OHLCV from the configured public data source.

## Watchlist overview

| Symbol | Last date | Close | Daily return | RSI (14) | RSI interpretation | SMA 20 | SMA 50 | Trend |
|---|---:|---:|---:|---:|---|---:|---:|---|
| AAPL | 2026-12-22 | 341.75 | -0.08% | 41.85 | Middle range (30-70) | 344.50 | 345.50 | Below both SMAs |
| MSFT | 2026-12-22 | 457.39 | -0.30% | 43.43 | Middle range (30-70) | 459.52 | 498.08 | Below both SMAs |
| QQQ | 2026-12-22 | 667.63 | -1.53% | 50.85 | Middle range (30-70) | 651.63 | 673.97 | Mixed / between SMAs |
| RY.TO | 2026-12-22 | 259.69 | 0.26% | 33.36 | Middle range (30-70) | 263.95 | 274.47 | Below both SMAs |
| SHOP.TO | 2026-12-22 | 249.67 | 0.06% | 79.72 | High RSI (>70) | 218.90 | 218.73 | Above both SMAs |
| SPY | 2026-12-22 | 727.39 | -0.56% | 45.90 | Middle range (30-70) | 718.44 | 737.78 | Mixed / between SMAs |
| VFV.TO | 2026-12-22 | 186.22 | -0.73% | 48.24 | Middle range (30-70) | 183.76 | 186.89 | Mixed / between SMAs |
| XEQT.TO | 2026-12-22 | 44.13 | -0.41% | 45.45 | Middle range (30-70) | 43.86 | 44.45 | Mixed / between SMAs |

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

- **AAPL:** accuracy 0.463; balanced accuracy 0.560; test samples 41; test positive-target rate 0.390.
- **MSFT:** accuracy 0.415; balanced accuracy 0.500; test samples 41; test positive-target rate 0.415.
- **QQQ:** accuracy 0.512; balanced accuracy 0.520; test samples 41; test positive-target rate 0.512.
- **RY.TO:** accuracy 0.415; balanced accuracy 0.382; test samples 41; test positive-target rate 0.439.
- **SHOP.TO:** accuracy 0.561; balanced accuracy 0.512; test samples 41; test positive-target rate 0.561.
- **SPY:** accuracy 0.463; balanced accuracy 0.470; test samples 41; test positive-target rate 0.488.
- **VFV.TO:** accuracy 0.439; balanced accuracy 0.448; test samples 41; test positive-target rate 0.512.
- **XEQT.TO:** accuracy 0.561; balanced accuracy 0.591; test samples 41; test positive-target rate 0.463.

Model metrics are historical holdout results, not a forecast guarantee or a buy/sell recommendation.

## Data retrieval issues

- None recorded.

## Notes

- Daily bars can be delayed or revised. Check timestamps and provider terms.
- Indicators summarize past prices and are not standalone decision rules.
- No transaction costs, taxes, slippage, or portfolio constraints are modeled.
