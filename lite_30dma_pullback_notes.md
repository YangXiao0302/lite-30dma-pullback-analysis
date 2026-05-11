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

## LITX 2x long ETF map

LITX is the Tradr 2X Long LITE Daily ETF. It targets 200% of LITE's daily move, net of fees and expenses, through derivatives. Because it resets daily, its 30D SMA should be calculated from LITX's own price history rather than inferred from LITE.

Intraday LITX data checked on 2026-05-11 around 11:34 AM ET:

| Ticker | Open | Intraday low | Intraday high | Last checked | Prior close | Prior 30D SMA | Dynamic 30D SMA | Last vs. prior 30D SMA |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| LITX | 49.31 | 49.00 | 61.00 | 58.84 | 44.49 | 41.79 | 42.76 | +40.8% |

The $47 put strike sits:

- about 20.1% below the 58.84 intraday quote;
- about 4.1% below today's 49.00 intraday low;
- about 12.5% above the prior 30D SMA of 41.79.

So a $47 sell put is not a 30D-SMA entry. It is a high-IV bullish income trade that says: "I am willing to own LITX around the post-gap support zone if LITE does not fully reverse the Nasdaq-100 breakout."

My read on the $47 sell put:

- Better risk/reward if the premium gives a breakeven near or below 44-45, because that is closer to Friday's close and below the gap-open area.
- Acceptable only as a small defined-risk or cash-secured position, because 2x daily ETFs can gap hard if LITE reverses or CPI shocks growth/AI beta.
- I would avoid selling the $47 put if the premium is thin and the breakeven stays above 46, because that leaves little cushion versus a normal LITX retracement.
- If LITX pulls back toward 49-51 and holds while LITE stays above 1,000, selling the $47 put is more attractive than selling it after a vertical spike near 59-61.
- If LITX loses 49 and cannot reclaim it, wait; the next meaningful zones are 44-45 and then the 41-43 30D-SMA area.

## CPI expectation range for 2026-05-12

April CPI will be released before the open on Tuesday 2026-05-12 at 8:30 AM ET. My working definition of "in line with market expectations" is:

| CPI metric | Expected / acceptable range |
|---|---:|
| Headline CPI MoM | +0.5% to +0.6% |
| Headline CPI YoY | +3.6% to +3.8% |
| Core CPI MoM | +0.2% to +0.3%; preferably not +0.4% |
| Core CPI YoY | +2.6% to +2.8% |

For LITE/LITX, the key number is core CPI MoM. The market can probably tolerate a hot headline print if the driver is energy and core stays controlled. The more dangerous outcome is core CPI at +0.4% or higher, especially if Treasury yields jump and AI/high-beta growth sells off.

Trading read for the LITX $47 sell put:

- If headline is around 3.7% YoY and core CPI MoM is +0.2% to +0.3%, the CPI risk is likely "bad but acceptable." I would be willing to sell the $47 put if LITX holds 49-51 or LITE holds roughly 1,000 after the open.
- If headline is 3.8% but core is still +0.3%, wait for the first 15-30 minutes after the open. If yields fade and LITE reclaims/holds 1,000, the setup is still usable.
- If core CPI MoM is +0.4% or hotter, do not sell immediately into the first move. Wait for panic pricing, then reassess whether the premium gives a breakeven below 44-45.
- If CPI is cooler than expected, premium will compress, but the probability of profit improves. In that case, I would still prefer selling only if the breakeven remains near 45.3 or better.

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
- StockAnalysis LITX history and quote: https://stockanalysis.com/etf/litx/history/
- FinancialContent May 8 detailed quote: https://markets.financialcontent.com/talkmarkets/quote/detailedquote?Symbol=LITE
- Public.com LITE after-hours history: https://public.com/stocks/lite/after-hours
