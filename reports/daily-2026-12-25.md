# Daily Market Intelligence — 2026-12-25

- Generated: 2026-12-25 14:14 EST
- Purpose: educational market observation, not investment advice.
- Prices are daily adjusted OHLCV from the configured public data source.

## Watchlist overview

| Symbol | Last date | Close | Daily return | RSI (14) | RSI interpretation | SMA 20 | SMA 50 | Trend |
|---|---:|---:|---:|---:|---|---:|---:|---|
| AAPL | 2026-12-24 | 345.67 | 0.95% | 49.82 | Middle range (30-70) | 343.42 | 345.58 | Above both SMAs |
| MSFT | 2026-12-24 | 466.63 | 1.40% | 56.61 | Middle range (30-70) | 456.63 | 495.15 | Mixed / between SMAs |
| QQQ | 2026-12-24 | 680.84 | 0.53% | 60.15 | Middle range (30-70) | 656.12 | 671.76 | Above both SMAs |
| RY.TO | 2026-12-24 | 262.39 | 0.14% | 36.11 | Middle range (30-70) | 263.28 | 273.93 | Below both SMAs |
| SHOP.TO | 2026-12-24 | 257.88 | 0.67% | 83.45 | High RSI (>70) | 225.58 | 219.11 | Above both SMAs |
| SPY | 2026-12-24 | 740.23 | 0.79% | 56.62 | Middle range (30-70) | 720.70 | 736.45 | Above both SMAs |
| VFV.TO | 2026-12-24 | 189.40 | 0.61% | 59.98 | Middle range (30-70) | 184.43 | 186.65 | Above both SMAs |
| XEQT.TO | 2026-12-24 | 44.81 | 0.56% | 55.56 | Middle range (30-70) | 44.00 | 44.41 | Above both SMAs |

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

- **AAPL:** accuracy 0.463; balanced accuracy 0.542; test samples 41; test positive-target rate 0.415.
- **MSFT:** accuracy 0.463; balanced accuracy 0.500; test samples 41; test positive-target rate 0.463.
- **QQQ:** accuracy 0.561; balanced accuracy 0.568; test samples 41; test positive-target rate 0.512.
- **RY.TO:** accuracy 0.342; balanced accuracy 0.335; test samples 41; test positive-target rate 0.439.
- **SHOP.TO:** accuracy 0.610; balanced accuracy 0.529; test samples 41; test positive-target rate 0.585.
- **SPY:** accuracy 0.488; balanced accuracy 0.495; test samples 41; test positive-target rate 0.488.
- **VFV.TO:** accuracy 0.463; balanced accuracy 0.493; test samples 41; test positive-target rate 0.537.
- **XEQT.TO:** accuracy 0.561; balanced accuracy 0.571; test samples 41; test positive-target rate 0.488.

Model metrics are historical holdout results, not a forecast guarantee or a buy/sell recommendation.

## Data retrieval issues

- None recorded.

## Notes

- Daily bars can be delayed or revised. Check timestamps and provider terms.
- Indicators summarize past prices and are not standalone decision rules.
- No transaction costs, taxes, slippage, or portfolio constraints are modeled.
