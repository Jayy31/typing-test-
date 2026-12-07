# Chart-first flow (draft for owner review, not built)

Status: design only. Nothing here is implemented. Owner decisions so far are marked **[decided]**.

## Goal
The price chart decides whether there is a trade. News, results, sector, market trend, FII/DII and option
positioning make it stronger, weaker, or stop it. The current news-first flow keeps running as its own book.

Unchanged core rules: buy calls/puts only, NSE F&O stock options only, monthly expiry (current, or next
under 8 trading days), paper trading only, no lagging indicators (RSI, MACD, moving-average crossovers).
Daily data only (5-year bhavcopy history); intraday is out of scope for now **[decided]**.

## 1. Focus list **[decided: editable, suggested start of 50]**
- Any size; the system analyses whatever is on it (15 stocks -> 15).
- Owner adds/removes on the dashboard or Telegram (`/add SYMBOL`, `/remove SYMBOL`). F&O stocks only.
- Every change is logged with its date; a stock's results count only from the day it was added.
- Removing a stock does not close an open trade; it exits normally.
- Data for all F&O stocks keeps being collected, so adding is instant.
- Quarterly suggestion (not automatic): stocks whose options became illiquid or too costly per lot.

## 2. Chart reading (code, every evening after close, no AI)
Per stock, from daily candles, with exact definitions (all values in config):
- Structure: swing highs/lows (pivot of N days each side), higher-highs/higher-lows, break of structure,
  trend vs range.
- Levels: support/resistance zones from past swings and high-volume days; breakouts, breakdowns,
  pullbacks to a level, failed breakouts.
- Volume vs the stock's own 20-day normal; delivery %.
- Volatility regime: ATR percentile, contraction/expansion.
- Relative strength vs Nifty and vs its sector index.

## 3. Setups (code)
A small number of defined patterns, each with entry zone, invalidation level (structure, e.g. below the
last swing low), target zones (next levels) and holding period (2-15 days, tested):
- Pullback to support in an uptrend -> call (mirror -> put)
- Range breakout on volume with volatility expanding -> call (breakdown -> put)
- Failed breakout -> opposite direction

## 4. History check **[decided: three books, no hard "never"]**
- The setup is tested across all focus stocks together (hundreds of examples), after costs.
- Each stock's own record adjusts the result by sample size, n/(n+k), toward sector and all-stock results.
  A stock with few examples is not blocked.
- Outcomes:
  | Result | Book |
  |---|---|
  | Proven (works across stocks after costs, passes luck tests) | main |
  | Unproven (few examples or borderline) | test |
  | Clearly failed (enough examples, loses) | recorded only, re-checked |
- A stock is held back alone only with enough examples and clearly worse results.
- Recent performance per setup is watched; decay is flagged (5-year history may not match today).

## 5. Confirmation factors (raise/lower score)
Market regime and Nifty trend, sector strength, FII/DII flow, OI build-up and positioning, news
(supporting news strengthens, contradicting news weakens or blocks), results/events inside the holding
period (avoided or treated as a separate trade type).

## 6. AI review (top few per day only)
Gets the computed facts and the news; writes bull and bear case, checks for anything that breaks the idea,
may veto or flag. It never invents levels or probabilities. Cannot be backtested (it may know the past),
so it is judged forward only.

## 7. Option choice
Existing simulator picks strike/expiry by EV after costs. The predicted move comes from the setup's
measured history, so calibration is possible from backtests on day one (instead of the 50% shrink).

## 8. Entry and exits
- Signals prepared in the evening; entry next day after the first 15 minutes only if price is still
  inside the entry zone (not gapped past target or invalidation).
- Exits: stock breaks invalidation level; target zones; time stop at the holding period; existing premium
  SL/T1/T2/T3 kept as a safety net.

## 9. Stock profile ("mind map") per focus stock
Built once from 5 years, updated nightly: character (trend vs range, normal move size, gap behaviour),
setups that worked/failed with sample counts, levels that held, reaction to results and expiry,
sensitivity to Nifty/sector/crude/USDINR/FII flow, option liquidity and IV behaviour, links from the
knowledge graph. Every pattern shows its number of examples; weak ones lean on sector/all-stock results.

## 10. Outputs **[decided: morning brief]**
- Morning brief section: stocks with active setups (setup, entry zone, invalidation, targets, book,
  supporting/contradicting factors).
- `/analyse SYMBOL` on demand (focus list only): chart reading, profile, active setup, news, AI bull/bear
  case (about one AI call).

## 11. Books compared
chart-only, news-only (current system), chart + news. Results decide which earns.

## Suggested starting list (50)
Liquidity and lot cost to be checked on the server before use.
- Banks (7): HDFCBANK ICICIBANK SBIN AXISBANK KOTAKBANK INDUSINDBK BANKBARODA
- NBFC/Insurance (5): BAJFINANCE SHRIRAMFIN CHOLAFIN PFC HDFCLIFE
- IT (5): INFY TCS HCLTECH TECHM LTIM
- Oil & Gas (4): RELIANCE ONGC BPCL GAIL
- Power (3): NTPC POWERGRID TATAPOWER
- Auto (5): MARUTI TATAMOTORS M&M BAJAJ-AUTO EICHERMOT
- FMCG (3): HINDUNILVR ITC TATACONSUM
- Pharma/Health (4): SUNPHARMA DRREDDY CIPLA APOLLOHOSP
- Metals (4): TATASTEEL JSWSTEEL HINDALCO VEDL
- Capital goods/Defence (4): LT BEL HAL SIEMENS
- Cement (1): ULTRACEMCO
- Realty (1): DLF
- Telecom (1): BHARTIARTL
- Consumer/Retail (2): TITAN TRENT
- Infra/Conglomerate (1): ADANIENT

## 12. Sizing **[decided: risk-based]**
- Each trade risks at most `MAX_LOSS_PER_TRADE_INR` (config, suggested default Rs 15,000) at the
  premium stop (-50%): lots = floor(max loss / (premium x lot size x 0.5)), whole lots only, capped at 3.
- If even 1 lot exceeds the limit, the trade still takes 1 lot (paper) and is flagged `over_risk`, so
  results can be reported with and without those trades.
- Lot cost and rupee risk are stored on every trade; results reported in % and Rs, by lot-cost band.

## 13. Same stock in several books **[decided: allowed]**
- A chart trade and a news trade may be open on the same stock at the same time; one trade per stock
  per book still applies.
- Combined exposure per stock is shown in the portfolio view; trades are never merged.

## Open questions
- Exact setup definitions and parameter ranges (to keep the number of variants small).
- The max-loss figure (default Rs 15,000 suggested).
