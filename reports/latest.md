# Daily Market Intelligence — 2026-12-18

- Generated: 2026-12-18 13:00 EST
- Purpose: educational market observation, not investment advice.
- Prices are daily adjusted OHLCV from the configured public data source.

## Watchlist overview

| Symbol | Last date | Close | Daily return | RSI (14) | RSI interpretation | SMA 20 | SMA 50 | Trend |
|---|---:|---:|---:|---:|---|---:|---:|---|
| AAPL | 2026-12-18 | 337.57 | 2.69% | 35.01 | Middle range (30-70) | 344.89 | 345.36 | Below both SMAs |
| MSFT | 2026-12-18 | 448.58 | 2.14% | 36.88 | Middle range (30-70) | 462.38 | 501.17 | Below both SMAs |
| QQQ | 2026-12-18 | 674.92 | 1.13% | 55.57 | Middle range (30-70) | 648.19 | 678.07 | Mixed / between SMAs |
| RY.TO | 2026-12-18 | 259.21 | 0.60% | 35.27 | Middle range (30-70) | 265.07 | 275.07 | Below both SMAs |
| SHOP.TO | 2026-12-18 | 240.80 | 0.26% | 80.13 | High RSI (>70) | 213.12 | 218.68 | Above both SMAs |
| SPY | 2026-12-18 | 726.10 | 0.97% | 46.77 | Middle range (30-70) | 718.02 | 741.97 | Mixed / between SMAs |
| VFV.TO | 2026-12-18 | 186.82 | 1.18% | 51.16 | Middle range (30-70) | 183.40 | 187.29 | Mixed / between SMAs |
| XEQT.TO | 2026-12-18 | 44.15 | 0.80% | 49.41 | Middle range (30-70) | 43.78 | 44.52 | Mixed / between SMAs |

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
- **QQQ:** accuracy 0.610; balanced accuracy 0.601; test samples 41; test positive-target rate 0.488.
- **RY.TO:** accuracy 0.512; balanced accuracy 0.438; test samples 41; test positive-target rate 0.415.
- **SHOP.TO:** accuracy 0.537; balanced accuracy 0.500; test samples 41; test positive-target rate 0.537.
- **SPY:** accuracy 0.488; balanced accuracy 0.505; test samples 41; test positive-target rate 0.463.
- **VFV.TO:** accuracy 0.463; balanced accuracy 0.471; test samples 41; test positive-target rate 0.512.
- **XEQT.TO:** accuracy 0.585; balanced accuracy 0.614; test samples 41; test positive-target rate 0.463.

Model metrics are historical holdout results, not a forecast guarantee or a buy/sell recommendation.

## Data retrieval issues

- None recorded.

## Notes

- Daily bars can be delayed or revised. Check timestamps and provider terms.
- Indicators summarize past prices and are not standalone decision rules.
- No transaction costs, taxes, slippage, or portfolio constraints are modeled.
