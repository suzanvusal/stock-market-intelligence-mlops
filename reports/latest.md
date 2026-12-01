# Daily Market Intelligence — 2026-11-30

- Generated: 2026-11-30 22:38 EST
- Purpose: educational market observation, not investment advice.
- Prices are daily adjusted OHLCV from the configured public data source.

## Watchlist overview

| Symbol | Last date | Close | Daily return | RSI (14) | RSI interpretation | SMA 20 | SMA 50 | Trend |
|---|---:|---:|---:|---:|---|---:|---:|---|
| AAPL | 2026-11-30 | 354.00 | -1.27% | 53.85 | Middle range (30-70) | 349.52 | 343.64 | Above both SMAs |
| MSFT | 2026-11-30 | 487.20 | -1.15% | 20.22 | Low RSI (<30) | 512.88 | 518.45 | Below both SMAs |
| QQQ | 2026-11-30 | 658.15 | 1.10% | 44.45 | Middle range (30-70) | 661.90 | 704.47 | Below both SMAs |
| RY.TO | 2026-11-30 | 268.74 | 0.29% | 26.33 | Low RSI (<30) | 278.88 | 279.47 | Below both SMAs |
| SHOP.TO | 2026-11-30 | 196.02 | -3.39% | 42.87 | Middle range (30-70) | 201.18 | 216.58 | Below both SMAs |
| SPY | 2026-11-30 | 732.92 | 0.63% | 42.78 | Middle range (30-70) | 737.14 | 756.63 | Below both SMAs |
| VFV.TO | 2026-11-30 | 186.20 | 0.44% | 45.72 | Middle range (30-70) | 186.17 | 190.41 | Mixed / between SMAs |
| XEQT.TO | 2026-11-30 | 44.21 | 0.52% | 43.00 | Middle range (30-70) | 44.30 | 45.08 | Below both SMAs |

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

- **AAPL:** accuracy 0.463; balanced accuracy 0.473; test samples 41; test positive-target rate 0.512.
- **MSFT:** accuracy 0.488; balanced accuracy 0.500; test samples 41; test positive-target rate 0.512.
- **QQQ:** accuracy 0.512; balanced accuracy 0.481; test samples 41; test positive-target rate 0.439.
- **RY.TO:** accuracy 0.537; balanced accuracy 0.478; test samples 41; test positive-target rate 0.439.
- **SHOP.TO:** accuracy 0.488; balanced accuracy 0.489; test samples 41; test positive-target rate 0.512.
- **SPY:** accuracy 0.439; balanced accuracy 0.431; test samples 41; test positive-target rate 0.463.
- **VFV.TO:** accuracy 0.439; balanced accuracy 0.436; test samples 41; test positive-target rate 0.488.
- **XEQT.TO:** accuracy 0.561; balanced accuracy 0.574; test samples 41; test positive-target rate 0.415.

Model metrics are historical holdout results, not a forecast guarantee or a buy/sell recommendation.

## Data retrieval issues

- None recorded.

## Notes

- Daily bars can be delayed or revised. Check timestamps and provider terms.
- Indicators summarize past prices and are not standalone decision rules.
- No transaction costs, taxes, slippage, or portfolio constraints are modeled.
