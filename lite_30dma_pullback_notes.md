# LITE 30-day moving-average pullback notes

Date checked: 2026-05-11

Method: 30-day simple moving average based on daily closes from StockAnalysis daily OHLC data. For intraday pullback checks, I compare each day's low with the prior day's 30-day SMA because that is the level a trader can know before the session starts.

## Recent 30-day MA pullbacks

| Pullback date | Low | Close | Prior 30D SMA | Low vs. 30D SMA | Close vs. 30D SMA | +1 trading day | +3 trading days | +5 trading days |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 2026-03-06 | 548.24 | 558.44 | 552.19 | -0.7% | +1.1% | +14.7% | +20.3% | +11.5% |
| 2026-03-16 | 607.27 | 624.84 | 606.14 | +0.2% | +3.1% | +4.0% | +23.6% | +16.7% |
| 2026-03-30 | 642.37 | 654.79 | 675.65 | -4.9% | -3.1% | +7.3% | +26.3% | +24.6% |
| 2026-04-28 | 780.48 | 791.37 | 796.83 | -2.0% | -0.7% | +8.5% | +20.0% | +25.7% |
| 2026-05-07 | 854.62 | 892.58 | 844.58 | +1.2% | +5.7% | +1.3% | n/a | n/a |
| 2026-05-08 | 866.00 | 903.80 | 848.42 | +2.1% | +6.5% | n/a | n/a | n/a |
| 2026-05-11 intraday | 950.25 | 1,054.50 last | 855.59 | +11.1% | +23.2% | n/a | n/a | n/a |

The 2026-05-11 row is not a 30D SMA pullback. It is included because Monday opened after the Nasdaq-100 inclusion announcement and quickly moved far above the 30D SMA. Nasdaq showed LITE at 1,054.495 at 11:32 AM ET, with an intraday high/low range of 950.25-1,072.70. StockAnalysis showed the open at about 949.72.

## Current technical map for Monday 2026-05-11

- Friday 2026-05-08 close: 903.80.
- Monday 2026-05-11 open: about 949.72.
- Monday intraday quote checked: 1,054.495 at 11:32 AM ET.
- Monday intraday range checked: 950.25-1,072.70.
- Known 30D SMA into Monday: about 855.6.
- Dynamic Monday 30D SMA, if price stays above 1,000, should drift toward roughly 860-865 by the close.
- Near resistance: 1,072-1,075, then psychological 1,100.
- Near support: 1,020-1,025, then 1,000, then 950-966 gap-open zone, then 900-904, then 855-865 30D SMA zone.

## Trading interpretation

The last several 30D SMA pullbacks all produced strong short-term rebounds, but the current case is no longer a 30D-line add setup. Monday's Nasdaq-100 inclusion gap moved the stock more than 20% above the 30D SMA intraday. That means the optimal add is not "buy blindly after the gap"; it is to wait for either a controlled pullback toward the breakout zone or a clean high-volume consolidation above 1,000.

Best process:

1. If it holds above 1,020-1,025 after the morning spike, the stock remains in a strong momentum breakout.
2. If it pulls back toward 1,000 and volume dries up, that is the first controlled add zone.
3. If it pulls back toward 950-966 and buyers defend, that is the cleaner gap-zone add.
4. If it loses 950 with heavy volume, avoid adding until it reclaims the gap-open area.
5. The old 30D SMA zone near 855-865 is now a deep failure/retest zone, not the active first add point.

## Sources

- StockAnalysis LITE history: https://stockanalysis.com/stocks/lite/history/
- StockAnalysis LITE May 8 quote and after-hours: https://stockanalysis.com/stocks/lite/
- Nasdaq LITE real-time quote: https://api.nasdaq.com/api/quote/LITE/info?assetclass=stocks
- FinancialContent May 8 detailed quote: https://markets.financialcontent.com/talkmarkets/quote/detailedquote?Symbol=LITE
- Public.com LITE after-hours history: https://public.com/stocks/lite/after-hours
