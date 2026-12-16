# Daily Market Intelligence — 2026-12-16

- Generated: 2026-12-16 01:23 EST
- Purpose: educational market observation, not investment advice.
- Prices are daily adjusted OHLCV from the configured public data source.

## Watchlist overview

| Symbol | Last date | Close | Daily return | RSI (14) | RSI interpretation | SMA 20 | SMA 50 | Trend |
|---|---:|---:|---:|---:|---|---:|---:|---|
| AAPL | 2026-12-14 | 332.67 | -1.77% | 34.13 | Middle range (30-70) | 349.18 | 345.80 | Below both SMAs |
| MSFT | 2026-12-14 | 428.19 | -2.66% | 25.88 | Low RSI (<30) | 477.16 | 508.58 | Below both SMAs |
| QQQ | 2026-12-14 | 631.80 | -1.37% | 43.04 | Middle range (30-70) | 648.96 | 686.34 | Below both SMAs |
| RY.TO | 2026-12-14 | 257.42 | -1.88% | 29.82 | Low RSI (<30) | 267.86 | 276.34 | Below both SMAs |
| SHOP.TO | 2026-12-14 | 236.81 | 2.32% | 78.51 | High RSI (>70) | 203.19 | 217.98 | Above both SMAs |
| SPY | 2026-12-14 | 697.43 | -1.11% | 34.65 | Middle range (30-70) | 722.45 | 747.47 | Below both SMAs |
| VFV.TO | 2026-12-14 | 179.03 | -0.77% | 41.85 | Middle range (30-70) | 183.61 | 188.47 | Below both SMAs |
| XEQT.TO | 2026-12-14 | 43.03 | -0.78% | 48.35 | Middle range (30-70) | 43.78 | 44.73 | Below both SMAs |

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

- **AAPL:** accuracy 0.375; balanced accuracy 0.500; test samples 40; test positive-target rate 0.375.
- **MSFT:** accuracy 0.400; balanced accuracy 0.500; test samples 40; test positive-target rate 0.400.
- **QQQ:** accuracy 0.525; balanced accuracy 0.507; test samples 40; test positive-target rate 0.475.
- **RY.TO:** accuracy 0.537; balanced accuracy 0.440; test samples 41; test positive-target rate 0.390.
- **SHOP.TO:** accuracy 0.561; balanced accuracy 0.541; test samples 41; test positive-target rate 0.537.
- **SPY:** accuracy 0.425; balanced accuracy 0.432; test samples 40; test positive-target rate 0.475.
- **VFV.TO:** accuracy 0.463; balanced accuracy 0.458; test samples 41; test positive-target rate 0.488.
- **XEQT.TO:** accuracy 0.561; balanced accuracy 0.603; test samples 41; test positive-target rate 0.439.

Model metrics are historical holdout results, not a forecast guarantee or a buy/sell recommendation.

## Data retrieval issues

- None recorded.

## Notes

- Daily bars can be delayed or revised. Check timestamps and provider terms.
- Indicators summarize past prices and are not standalone decision rules.
- No transaction costs, taxes, slippage, or portfolio constraints are modeled.
