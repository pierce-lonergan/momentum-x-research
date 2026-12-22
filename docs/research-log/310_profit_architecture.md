# 310 — Profit Architecture: 23 Sleeves, Two Portfolios, One Opened Holdout

**Date:** 2026-12-21
**Status:** research complete. Track A engine built, tested and **off**. No order was placed. The core account was not touched.
- The account is an Alpaca **paper** account. "Real equity" below means the balance without a booking error, not real money.
- Private code: `e82e6d9` (committed before the holdout was opened), `1c49ce9` (engine), `a4c1e23`, `7a0a06a` (futures contracts), `c378fa4` (benchmark dates), `cf496fa`, `9749b70` and `74db8b2` (engine repairs, nightly checks).
- Pre-registration: `research/doc310/PREREG.md` in the private repo, frozen before the 2024–2026 data was read.

---

## 0. The answer

**No strategy here has a proven return edge over holding the core. One portfolio made similar returns with less risk over 20 years, and it is ready to test on paper.**

| question | answer |
|---|---|
| **Is the system profitable today?** | No. Since 07-06, when the comparison with 80/20 starts, it has lost 7.1% of the real equity (5.6% of the reported balance), against 1.1% in 80/20. About a third of that loss came from outside the core. The account is still above its $100,000 funding; all of that gain was made before 07-06. The stock bot adds nothing and should be stopped, after one preparation (§7). |
| **Track A (Alpaca, no margin)** | Passed the pre-registered rule: better CAGR, Sharpe and Calmar than 80/20 in all four windows. Holdout: 16.2% a year against 14.4%, Sharpe 0.90 against 0.77. |
| **Is that edge proven?** | **No.** On the locked data the difference is +0.9% a year, t = 0.68. A version with no skill passes the two locked windows 13–29% of the time. |
| **What to expect from Track A** | About the same return as 80/20 (7.2% against 7.1% a year, on the assumptions in §7), with volatility of 13% against 15% and smaller drawdowns. The lower risk barely showed in 2024–2026: volatility 12.8% against 12.9%, worst drawdown −14.4% against −15.1%. |
| **Track B (futures)** | Passed in fractional contracts. **In whole contracts at $142,575 it fails:** 13.3% a year in the holdout against 14.4% for 80/20. Other account sizes pass or fail by the luck of rounding (§6). No move to a futures broker is justified. |
| **Against 100% SPY** | SPY earned more than Track A in the holdout (16.9% against 16.2%) and over 2016–2026 (14.2% against 13.7%), with deeper drawdowns |
| **The 12.68% target** | 80/20 made 11.9% a year over 2016–2026, just below it (doc 306 had 12.74% up to 09-22; the autumn fall lowered it). Track A made 13.7% and SPY 14.2%. Nothing tested here is expected to reach 12.68% from today's prices unless stocks repeat the last decade. |

**Words used here**

- *Core*: 80% SPY (S&P 500 fund) and 20% BIL (T-bill fund). *Shadow 80/20*: the same mix, calculated from prices.
- *Gapper bot*: the LLM stock-trading bot, set to place no orders since September.
- *Sleeve*: one strategy inside a portfolio.
- *Holdout*: 2024–2026 data, locked until all settings were fixed. *Locked windows*: the holdout plus the years before 2016.
- *Sharpe*: yearly return above T-bills divided by volatility. *Calmar*: yearly return divided by the worst drawdown.
- *t*: distance from zero in standard errors; about 2 is the usual bar.
- *Deflated Sharpe*: the chance that a result beats the luckiest of 330 tries without skill; 0.95 is the usual bar.
- *95% CI*: from 2,000 resamples of 21-day blocks. *bps*: hundredths of a percent.

---

## 1. Live audit, 2026-12-21 (read-only)

| item | finding |
|---|---|
| **Account** | $182,578 reported, minus the $40,004 CRCA phantom = **$142,575 real**. SPY 195, BIL 391, cash $4,134. The core is sized on the reported figure, so SPY is about 100% of the real equity and BIL another 25%: **it behaves like SPY, not like 80/20.** |
| **Core** | Bought 2026-09-29 at 10:05 by the Windows task: SPY 193 @ 764.878 (−0.29 bps against the mid), BIL 404 @ 91.64 (+0.55 bps). One rebalance since, on 11-30. |
| **Core tracking** | +0.006 points against the shadow 80/20 over 57 sessions if every distribution is counted; about −0.11 points after two BIL payments ($222) that the paper account never credited |
| **Missed runs** | The PC was off on 10-09, 11-12 and 11-18, so the rebalancer did not run. Nothing was due on those days. |
| **Since 09-29 (to 12-18)** | SPY −4.51%, 80/20 −3.45%, account −3.72% reported, **−4.72% on real equity**. The account figures leave out a $456 SPY dividend that is paid on 2027-01-29. |
| **Since 07-06 (to 12-18)** | Account −5.59% reported, **−7.05% on real equity** (−$10,760), against −1.08% for shadow 80/20. The part outside the core lost $3,611. |
| **Against the target** | Shadow 80/20, trailing 12 months to 12-18: +8.74%. The standing target is 12.68%. **Missed.** |
| **Gapper bot** | 0 orders since 09-28. Its LLM last answered on 2026-10-23 and has failed since 10-26, because the provider no longer serves the model. About 3,000 failing calls per session. |
| **Paper dividends** | Credited for 1 of 3 BIL payments. Benchmark accounting must keep adding them by hand. |
| **Data** | The Polygon plan was downgraded around 10-29: quotes, trades, options and prices older than two years are now refused. Forward option quotes were only ever collected on one day (07-28). `daily_2016/` lacks delisted names and must not be used for research. |
| **Fixed** | The shadow benchmark ledger had two faults. It stopped on 10-28, because the shorter price window erased old bars (+36 sessions restored). And since 12-07 the data vendor stamps daily bars differently, which moved ten rows back by one day and lost the 12-18 SPY dividend. Both are repaired and tested. |

### Subscriptions

| service | price | used by | recommendation |
|---|---|---|---|
| Polygon / Massive | $199/month for the old plan. The current plan could not be read, but its two-year limit matches the vendor's free plan | two nightly checks (the shadow benchmark and the dividend check). The historical warehouse is already on disk | check the billing page: it may already cost nothing. Keep the key; both checks already run under today's limits |
| Alpaca Algo Trader Plus | $99/month | live quotes for the core rebalancer and Track A | keep only while one of them runs. On $142,575 it costs 0.83% a year: almost all of Track A's measured edge, and more than the 0.3% expected from it. Free with a $100K funded Elite account. |
| Together (LLM) | per token | a bot that has had no working model for eight weeks | stop the bot, and this goes to zero |

The observe-mode bot itself has no value left: it scans a universe that documents 250–297 closed, and it has no working model. **But its launcher also runs three things worth keeping:** the shadow benchmark, the dividend check and the daily check of the core. `scripts/nightly_checks_task.ps1` now runs them without the bot. It was rehearsed once and is not yet scheduled.

---

## 2. Method

- **Splits:** train 2016–2021, validation 2022–2023, holdout 2024 to 2026-12-18. For ETF strategies, the years before 2016 served as a second locked window that contains 2008.
- **Lock:** the holdout could only be opened by code, once per family, with a log. All settings and pass rules were committed first. The risk weights came from training data and were checksummed just before the holdout was read.
- **One breach of the lock:** a rehearsal run printed the 2024–2026 Sharpe ratios of the crypto sleeves, which download their own data. All of them had already been excluded on train and validation. They support no claim here.
- **Neither locked window is truly new.** The pre-registration says so: earlier documents had already looked at SPY in 2024–2026, and the good results of trend following in 2008 are widely known.
- **Costs:** measured NBBO half-spread, 0.105 bps of fees and 1 bp of slippage per side, doubled before 2016. Alpaca margin at T-bill + 2.30%, futures at T-bill + 0.75%.
- **Trials:** 272 different settings: trend 36, pairs 16, volatility 36, stocks 48, flows and Fed 39, crypto 25, portfolios 72. The ledger counts the crypto settings twice (normal and double costs), which makes 297, or 330 with the 33 trials from before. The tables use the stricter 330; the review in §4 used 305.
- **Pass rule, fixed in advance:** beat static 80/20 on net Sharpe, Calmar **and** CAGR in all four windows.
- **Reviews:** two code-running skeptics before the opening and one after. An independent rebuild matched the pre-opening numbers with a daily correlation of 1.0000. The first two found four bugs. Three were fixed before the opening. The fourth, wrong dates in downloaded futures prices, was fixed in the code afterwards; the stored file is still wrong, but neither portfolio uses it.

---

## 3. Scoreboard

### 3.1 Every sleeve (Sharpe of the return above T-bills, after costs)

| family | sleeve | train | val | **holdout** | before 2016 | holdout 95% CI | corr. SPY 16–26 | worst drawdown 16–26 | verdict |
|---|---|---|---|---|---|---|---|---|---|
| *Benchmark* | *80/20 SPY/BIL* | *0.92* | *−0.01* | ***0.77*** | *0.40* | *−0.1 to 1.9* | *1.00* | *−28%* | |
| *Benchmark* | *100% SPY* | *0.92* | *−0.00* | ***0.77*** | *0.40* | *−0.1 to 1.9* | *1.00* | *−34%* | |
| Trend | T1 long/short trend on 9 ETFs | 0.60 | 0.44 | **0.58** | 0.78 | −0.3 to 1.5 | 0.12 | −18% | used in Track B |
| Trend | T2 long/flat trend on 9 ETFs | 0.89 | 0.29 | **0.77** | 0.72 | −0.1 to 1.7 | 0.30 | −15% | used in Track A |
| Trend | T3 volatility-targeted SPY | 1.02 | 0.07 | **0.53** | 0.62 | −0.4 to 1.6 | 0.91 | −17% | beta |
| Pairs | P1 dual-class share pairs | 0.71 | 0.03 | **−0.46** | n/a | −1.7 to 0.8 | 0.05 | −1% | reject |
| Pairs | P1b twin ETFs | −2.29 | −5.27 | **−2.67** | n/a | −3.4 to −2.0 | 0.11 | −1% | reject |
| Volatility | V1 short VIX futures fund in contango | 0.76 | 0.57 | **−0.36** | n/a | −1.3 to 0.8 | 0.60 | −59% | beta |
| Volatility | V2 long VIX fund on inversion | 0.42 | n/a | **−0.81** | n/a | n/a | −0.43 | −68% | reject |
| Volatility | V3 SPY cut back on VIX-curve stress | 1.34 | −0.22 | **0.82** | 0.72 | −0.2 to 1.9 | 0.81 | −25% | reject |
| Stocks | X1 intraday residual reversal, 5 days | −0.09 | −0.25 | **0.04** | n/a | −0.9 to 0.9 | 0.20 | −32% | reject |
| Stocks | X2 sector ETF leads its stocks | −2.51 | −1.64 | **−3.88** | n/a | −4.9 to −2.9 | 0.02 | −26% | reject |
| Stocks | X3 drift after overnight shocks | 0.60 | −0.33 | **0.67** | n/a | −0.6 to 1.8 | −0.07 | −15% | reject |
| Stocks | X4 buying exhausted sell-offs | −0.85 | 0.44 | **0.55** | n/a | −0.4 to 1.5 | 0.11 | −57% | reject |
| Flows | W1a month-end 60/40 rebalancing | 0.74 | −0.13 | **0.22** | 0.77 | −0.7 to 1.3 | 0.03 | −6% | reject |
| Flows | W1b threshold 60/40 rebalancing | 0.59 | 1.59 | **0.06** | n/a | −1.3 to 0.9 | 0.05 | −7% | used in Track B |
| Flows | W2a IEF, last 3 sessions of the month | 1.34 | 0.69 | **0.80** | 1.04 | −0.3 to 1.9 | 0.01 | −3% | used in both |
| Flows | Treasury auction cycle | 0.47 | −0.84 | **0.43** | 0.26 | −0.6 to 1.4 | −0.07 | −20% | reject |
| Flows | W2b SPY at the turn of the month | 0.85 | 0.61 | **0.43** | 0.67 | −0.6 to 1.6 | 0.54 | −16% | beta |
| Wildcard | W2c SPY before Fed meetings | 0.46 | 0.62 | **−0.51** | 0.74 | −1.6 to 0.7 | 0.21 | −9% | weak, dropped |
| Wildcard | even weeks of the Fed cycle | 0.31 | 0.52 | **0.43** | 0.43 | −0.9 to 1.9 | 0.62 | −23% | reject |
| Flows | overnight SPY (control only) | 0.80 | −0.77 | **0.94** | n/a | −0.2 to 2.3 | 0.66 | −31% | control |
| Wildcard | W3 BTC and ETH trend | 1.80 | 0.17 | **0.38** | n/a | −1.0 to 1.6 | 0.13 | −42% | fragile |
| Wildcard | BTC perpetual-futures carry | 4.10 | −1.29 | **−0.86** | n/a | −2.5 to 1.2 | 0.00 | −4% | reject |
| Wildcard | CME bitcoin basis | 0.71 | −1.03 | **−0.21** | n/a | −0.8 to 0.3 | −0.03 | −5% | reject |

**No sleeve's holdout interval lies above zero, and that includes the ones used in the portfolios.**

"Before 2016" is 2006-06-22 to 2015, except V3, which starts in September 2009. The holdout ends on 2026-12-18; for the pairs, stock, W1b and overnight rows it ends on 2026-10-28, where the minute data stops. "Beta" means a correlation to SPY of at least 0.3 and no significant return beyond it (t below 2) in train and validation; a row that also broke another rule is marked "reject". V1 shows the real fund (SVXY), the worse of its two versions, as the pre-registration requires. Verdicts were fixed on train and validation, before the holdout. Deflated Sharpe over 2016–2026 is above 0.95 for one row only, the perpetual-futures carry, and that row lost money in validation and in the holdout. The bitcoin trend's 2015 figure is omitted: it covers part of one year and was seen early (§2).

Three ideas came from a paper on adversarial market microstructure that was supplied with the assignment. Buying exhausted sell-offs (X4) lost money in training: the exhaustion rule made it about 10 bps worse per trade. The Fed cycle (W2c) was weak, was dropped before the opening, and then lost money in the holdout. The absorption ratio was tested as an input to V3; alone it did worse than plain SPY in training. Its other ideas need order-queue data or speed this setup does not have, and were rejected in the pre-registration.

### 3.2 The combined portfolios

**Track A** (Alpaca, no margin, no shorts): 30% SSO, long/flat trend on nine ETFs, IEF for the last three sessions of each month, the rest in T-bills.
**Track B** (futures account): 60% S&P 500, long/short trend, the same month-end trade, and a threshold-rebalancing trade; gross exposure capped at 3.0x.

SSO moves twice as much as the S&P 500 each day, so 30% in SSO is 60% stock exposure. The nine ETFs are SPY, EFA, EEM (stocks: US, developed, emerging), IEF, TLT (Treasuries), GLD (gold), DBC (commodities), UUP (US dollar) and HYG (high-yield bonds).

**Train, 2016–2021**

| portfolio | CAGR | vol | Sharpe | Sortino | Calmar | max drawdown | Sharpe 95% CI | corr. SPY | worst leave-one-year-out Sharpe | CAGR without 5 best days | deflated Sharpe |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 80/20 SPY/BIL | 14.0% | 14.3% | 0.92 | 1.27 | 0.51 | −27.5% | 0.15 to 1.86 | 1.00 | 0.78 | 9.0% | 0.26 |
| 100% SPY | 17.3% | 18.0% | 0.92 | 1.27 | 0.51 | −33.7% | 0.16 to 1.86 | 1.00 | 0.78 | 10.8% | 0.26 |
| Track A | 16.0% | 12.3% | 1.20 | 1.65 | 0.73 | −21.9% | 0.41 to 2.09 | 0.94 | 1.03 | 12.4% | 0.50 |
| Track B, fractional contracts | 19.3% | 13.4% | 1.31 | 1.95 | 1.24 | −15.6% | 0.71 to 2.07 | 0.87 | 1.15 | 13.4% | 0.61 |
| Track B, whole contracts at $142,575 | 19.7% | 13.9% | 1.30 | 1.94 | 1.11 | −17.7% | 0.67 to 2.11 | 0.86 | 1.14 | 13.4% | 0.60 |

**Validation, 2022–2023**

| portfolio | CAGR | vol | Sharpe | Sortino | Calmar | max drawdown | Sharpe 95% CI | corr. SPY | worst leave-one-year-out Sharpe | CAGR without 5 best days | deflated Sharpe |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 80/20 SPY/BIL | 2.2% | 15.6% | −0.01 | −0.02 | 0.11 | −19.8% | −1.26 to 1.29 | 1.00 | −0.81 | −4.8% | 0.00 |
| 100% SPY | 1.6% | 19.5% | −0.00 | −0.01 | 0.07 | −24.5% | −1.25 to 1.30 | 1.00 | −0.79 | −7.0% | 0.00 |
| Track A | 3.7% | 12.5% | 0.06 | 0.09 | 0.33 | −11.2% | −1.19 to 1.37 | 0.90 | −0.38 | −1.9% | 0.00 |
| Track B, fractional contracts | 13.3% | 13.1% | 0.75 | 1.15 | 1.19 | −11.2% | −0.42 to 1.98 | 0.78 | 0.75 | 4.8% | 0.03 |
| Track B, whole contracts at $142,575 | 12.2% | 13.0% | 0.68 | 1.03 | 1.06 | −11.5% | −0.45 to 1.88 | 0.77 | 0.64 | 3.8% | 0.02 |

**Holdout, 2024 to 2026-12-18**

| portfolio | CAGR | vol | Sharpe | Sortino | Calmar | max drawdown | Sharpe 95% CI | corr. SPY | worst leave-one-year-out Sharpe | CAGR without 5 best days | deflated Sharpe |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 80/20 SPY/BIL | 14.4% | 12.9% | 0.77 | 1.11 | 0.95 | −15.1% | −0.10 to 1.85 | 1.00 | 0.54 | 7.3% | 0.05 |
| 100% SPY | 16.9% | 16.3% | 0.77 | 1.13 | 0.90 | −18.8% | −0.09 to 1.85 | 1.00 | 0.55 | 7.8% | 0.05 |
| Track A | 16.2% | 12.8% | 0.90 | 1.29 | 1.12 | −14.4% | −0.00 to 1.95 | 0.94 | 0.71 | 10.1% | 0.08 |
| Track B, fractional contracts | 15.7% | 13.9% | 0.81 | 1.23 | 1.22 | −12.9% | 0.08 to 1.67 | 0.88 | 0.61 | 7.6% | 0.06 |
| Track B, whole contracts at $142,575 | 13.3% | 13.5% | 0.67 | 1.00 | 1.05 | −12.7% | −0.07 to 1.54 | 0.88 | 0.48 | 5.9% | 0.04 |

**Second locked window, 2006-06-22 to 2015**

| portfolio | CAGR | vol | Sharpe | Sortino | Calmar | max drawdown | Sharpe 95% CI | corr. SPY | worst leave-one-year-out Sharpe | CAGR without 5 best days | deflated Sharpe |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 80/20 SPY/BIL | 6.3% | 16.6% | 0.40 | 0.56 | 0.14 | −46.7% | −0.14 to 0.98 | 1.00 | 0.27 | 2.6% | 0.04 |
| 100% SPY | 7.5% | 21.0% | 0.40 | 0.57 | 0.14 | −55.2% | −0.12 to 0.99 | 1.00 | 0.28 | 2.6% | 0.05 |
| Track A | 7.6% | 13.4% | 0.54 | 0.75 | 0.20 | −37.0% | −0.01 to 1.15 | 0.91 | 0.40 | 5.2% | 0.11 |
| Track B, fractional contracts | 11.5% | 13.7% | 0.79 | 1.12 | 0.34 | −33.9% | 0.22 to 1.42 | 0.84 | 0.69 | 8.6% | 0.32 |
| Track B, whole contracts at $142,575 | 9.9% | 13.3% | 0.70 | 0.99 | 0.30 | −32.6% | 0.12 to 1.36 | 0.81 | 0.59 | 7.1% | 0.23 |

**2016 to 2026-12-18**

| portfolio | CAGR | vol | Sharpe | Sortino | Calmar | max drawdown | Sharpe 95% CI | corr. SPY | worst leave-one-year-out Sharpe | CAGR without 5 best days | deflated Sharpe |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 80/20 SPY/BIL | 11.9% | 14.2% | 0.70 | 0.97 | 0.43 | −27.5% | 0.13 to 1.33 | 1.00 | 0.60 | 8.8% | 0.27 |
| 100% SPY | 14.2% | 17.8% | 0.70 | 0.98 | 0.42 | −33.7% | 0.14 to 1.34 | 1.00 | 0.61 | 10.2% | 0.27 |
| Track A | 13.7% | 12.4% | 0.91 | 1.27 | 0.63 | −21.9% | 0.34 to 1.53 | 0.93 | 0.79 | 11.3% | 0.53 |
| Track B, fractional contracts | 17.2% | 13.5% | 1.07 | 1.61 | 1.10 | −15.6% | 0.62 to 1.59 | 0.85 | 0.97 | 13.3% | 0.73 |
| Track B, whole contracts at $142,575 | 16.6% | 13.6% | 1.02 | 1.53 | 0.94 | −17.7% | 0.57 to 1.56 | 0.85 | 0.92 | 12.6% | 0.68 |

### 3.3 What the detail says

- **Track A depends on two years.** Without 2008, it trails 80/20 on return in 2006–2015 (11.2% against 11.7%). Without 2025, it loses the holdout on all three measures. Between November 2008 and March 2020 it made no net progress against 80/20.
- **Most of the 2006–2015 gain is diversification, not timing.** Holding the same funds in fixed weights gives 85% of the extra return. In the holdout it was the other way round: fixed weights lost to 80/20 (12.3% against 14.4%), so the timing did help there.
- **The month-end Treasury effect shows up on locked data, but it did not help Track A there.** Alone, it averaged +21 bps per event before costs over 150 locked events (t = 3.8). Most of that is from 2006–2015: in 2024–2026 it was +15 bps (35 events, t = 1.5), and 2026 so far is −5 bps. Inside Track A it pushes out other holdings, because the account may not exceed 100%. Trend alone did as well or better: 8.0% against 7.6% in 2006–2015, and 16.2% in both cases in the holdout. The configuration stays as frozen; changing it now would be choosing on the holdout.
- **W1b is dead.** Its holdout Sharpe is 0.06. Most of its training result was March 2020.
- **Trading one session late hurts.** Track A then fails training by a hair (0.02 points of return) and fails validation. It still passes both locked windows.
- **Double costs:** Track A still beats 80/20 in the holdout (15.6%, Sharpe 0.85). Track B does not.
- **Dropped before the opening, correctly:** the Fed-meeting trade (holdout Sharpe −0.51) and short volatility (−0.31, with a 59% drawdown).

---

## 4. Hostile review after the opening

A separate reviewer rebuilt both tracks from raw files without using the project's code, then tried to destroy the result.

**What held up**
- Rebuild: daily correlation 1.0000 (Track A) and 0.99998 (Track B). Every window matches to rounding.
- Data: Yahoo and Alpaca prices never differ by more than 4.6 bps on any holdout day.
- Order of events: code committed 18:30:13, configurations frozen 18:30:16, holdout read afterwards. All hashes match.
- Random timing: with all signals randomised, 0 of 10,000 runs pass the rule, for either track. With only the trend signal randomised, 0.9% pass for Track A and 26% for Track B: Track B's pass owes little to its trend signal.

**What did not**

| test | Track A | Track B (fractional) |
|---|---|---|
| Excess over 80/20, locked windows | +0.9%/yr, t 0.68, CI −1.7 to +3.6 | +3.1%/yr, t 1.67, CI −0.7 to +6.7 |
| Same, at equal volatility | +2.1%/yr, t 1.76 | +3.8%/yr, t 2.16 |
| Alpha after six market factors | +0.8%/yr, t 0.76 | +2.7%/yr, t 1.73 |
| Pass rate of the two locked windows with no skill | 13–29% | 5–32% |
| Pass rate with the measured skill | 49–54% | 50–76% |
| Deflated Sharpe of the excess, locked windows | 0.01 | 0.07 |

Track B's row starts in April 2004, Track A's in June 2006.

**Flaws in my own audit trail**
- The commit is only local, and it came three seconds before the opening. The risk weights were computed and checksummed in the same run, just before the data was read. There is no outside timestamp.
- Section 10 of the pre-registration is labelled 18:35 but was committed at 18:30. The label is wrong; the text did not change.
- The pre-registration says it was written before any backtest. Git can only prove that it was committed before the holdout was read.
- The trial ledger was written after the opening, from the grid files. It now holds 297 configurations.
- The years before 2016 were locked for the code, not for our knowledge. That trend following did well in 2008 is famous.

---

## 5. Track A: the engine

- **Files (private repo):** `src/sleeves/track_a.py` (signals, no network), `scripts/track_a_engine.py`, `scripts/track_a_task.ps1`, `tests/unit/test_track_a.py`, `docs/TRACK_A.md`.
- **Own account.** It trades a second Alpaca paper account with its own key names. The gapper bot sells anything that is not SPY or BIL, and extra SPY trades would break the core's holdings check, so sharing the core account was not an option.
- **Off by default.** It needs `MOMENTUM_TRACK_A_ENABLED=1`, the second account's keys, no halt file, and a time between 15:30 ET and five minutes before the close.
- **Same signals.** Daily weights equal the frozen research weights to 5e-8 on all 5,156 days. With Alpaca's own price history the holdout path differs by 0.05% a year.
- **Same results in whole shares.** Replaying the engine's own order planner (it buys on the first session, so the figures start one session later than in §3.2 and are slightly higher):

| account | 2016–2026 | holdout |
|---|---|---|
| backtest | 13.80% | 16.50% |
| $142,575 | 13.80% | 16.40% |
| $25,000 | 13.76% | 16.17% |
| $10,000 | 13.67% | 15.58% |

- **Three independent reviews with a fault-injecting fake broker.** The first found two serious bugs: if sales did not fill, the engine spent their proceeds anyway and could reach 156% exposure; and one failed request after the month-end purchase made the next run sell the whole position. The second found that the repair itself was fragile: if the broker showed a fill one second late, the purchases after the sales were never sent. The third found no way to lose money, but showed that the second run of a day did not wait for the leftovers of a crashed first run, and that an alert which could not be sent was never repeated. All findings are fixed.
- **Stress runs of the final version:** 279 random worlds with failed requests, partial fills, crashes and late data. No overspending, no short, no exposure above 100%, no failure without an alert, and every world recovered without help.
- **Not measured:** how long Alpaca really takes to show a fill. The engine waits up to 30 seconds. The first order day will tell.
- **Tests:** 127 pass, and all 80 deliberate bugs were caught. The core rebalancer's own 285 tests still pass.
- **Missed days:** a missed or incomplete day is caught up on the next run. A missed month-end purchase is skipped for that month. That rule came from 2016–2023, where 68% of the effect fell on the first of the three days. **The locked data does not support it:** there the first day added nothing (−0.4 bps) and the last two added 21.6 bps. The rule stays because the plan is frozen.
- **Capacity:** about $2.6 million if 95% of trades must stay under 1% of a day's volume. DBC and UUP are the limit.

### Activation (one command after the keys exist)

1. In the Alpaca dashboard, open a new paper account with at least $25,000 and generate its keys.
2. Put `TRACK_A_ALPACA_API_KEY`, `TRACK_A_ALPACA_SECRET_KEY` and `MOMENTUM_TRACK_A_ENABLED=1` in `~/momentum-x-secrets.env`. Add the same three lines to `.env`: the engine reads that file, and only the bot's launcher copies the first one over it, each morning.
3. Check, read-only, between 15:30 and 15:55 ET: `python scripts\track_a_engine.py`
4. Schedule: `powershell -ExecutionPolicy Bypass -File scripts\track_a_task.ps1 -Install`

The PC must be on and logged in at 15:40 ET; a second try at 15:48 finishes what the first run could not. Rollback is one line: `New-Item data\TRACK_A_HALT`. It stops new orders, cancels resting ones within about a minute, and keeps the positions.

**Limits built in:** no margin and no shorts; limit orders at the bid or ask, cancelled after 60 seconds; a run stops on a wide or stale quote, a price jump above 20%, or any holding it did not book itself. **Alerts on Discord:** every order day, every refusal that needs a person, any incomplete day, and a fall of 20% from the high or of 15% against 80/20.

---

## 6. Track B: what a futures account would change

`research/doc310/trackb_contracts.py` simulates Track B in whole micro contracts, with fees, ticks, rolls, basis and margin. With rounding switched off it reproduces the research series exactly.

| account | holdout CAGR | holdout Sharpe | 2016–2026 CAGR | 2016–2026 Sharpe |
|---|---|---|---|---|
| $100,000 | 13.4% | 0.65 | 17.5% | 1.06 |
| **$142,575** | **13.3%** | **0.67** | 16.6% | 1.02 |
| $250,000 | 14.7% | 0.74 | 16.6% | 1.05 |
| $300,000 | 16.3% | 0.84 | 17.6% | 1.09 |
| $400,000 | 16.2% | 0.83 | 17.1% | 1.07 |
| $500,000 | 15.1% | 0.77 | 17.0% | 1.06 |
| $1,000,000 | 15.5% | 0.79 | 16.8% | 1.05 |
| fractional | 15.7% | 0.81 | 17.2% | 1.07 |
| *80/20* | *14.4%* | *0.77* | *11.9%* | *0.70* |

The strong 2016–2026 figures come mostly from the training years.

**The result jumps with account size, because rounding is partly luck.** Of 29 sizes tested, whole contracts fail the rule at $50,000 and $60,000, pass at $70,000 to $90,000, fail at $100,000 to $200,000, pass at $240,000, fail at $250,000 to $280,000, pass from $300,000 to $440,000, fail from $460,000 to $600,000, and pass at $650,000 and above. Every failure is in the holdout. Choosing a size on that basis would be choosing on the holdout.

**What rounding does to this account.** One micro gold contract is about $36,000. At $142,575 the gold position rounds to zero on 92% of days and crude oil on 81%. Gold explains most of the gap: it earned 2.1% a year in the fractional holdout and 0.7% in whole contracts. Most of the fractional return came from the S&P 500 (9.0% a year), then 7–10 year Treasuries (2.9%).

### Side by side at $142,575

| | Track A, Alpaca | Track B, futures broker | 80/20, Alpaca | 100% SPY, Alpaca |
|---|---|---|---|---|
| Net CAGR 2016–2026 | 13.7% | 16.6% | 11.9% | 14.2% |
| Net CAGR, holdout | 16.2% | 13.3% | 14.4% | 16.9% |
| Volatility 2016–2026 | 12.4% | 13.6% | 14.2% | 17.8% |
| Worst drawdown since 2006 | −37% | −33% | −47% | −55% |
| Running cost per month, already in the returns | $149 | $362 | $12 | $11 |
| Minimum account | about $25,000 | $130,000 to stay within 2% a year of the fractional model, $200,000 with futures-against-ETF differences (it still loses to 80/20 at both sizes), $450,000+ for the gold and oil positions | any | any |
| Capacity | about $2.6 million | not measured | far above this account | far above this account |
| Margin used | none | 6% of equity on average, 12% at most (futures); 19% and 41% with the ETF legs | none | none |
| Tax treatment (fact, not advice) | mostly short-term gains; BIL interest is ordinary income; K-1 forms for DBC and UUP | futures 60% long-term / 40% short-term; interest is ordinary income | mostly long-term if held; BIL interest is ordinary income | long-term if held |

### If the move is ever made

**A person must do these steps:**

1. Choose the version: whole contracts with ETF legs, or futures only. They are different books.
2. Choose a broker that offers CME, CBOT, COMEX and NYMEX micro contracts. If the EFA, EEM and HYG legs stay, it must also offer ETF margin and shorting. Alpaca has no futures today.
3. Open the account and enter the identity, income and experience details.
4. Request futures, margin, short-selling and API permission; read and sign the risk and market-data agreements.
5. Get the open points confirmed in writing: exchange fees and tick value of the micro Treasury contracts, the broker's own margin, interest on cash, whether T-bills count as collateral, and borrow for the ETF legs.
6. Subscribe to non-professional CME top-of-book data (exchange list price $4.65 a month).
7. Fund the account. Selling the Alpaca holdings first realises gains or losses.

**Engineering work:**

8. Write a broker connection with contract lookup, whole-contract sizing, a roll calendar and position checks.
9. Replace the data feed: the threshold-rebalancing trade needs SPY and IEF prices at 15:45 ET every day.
10. Run in the broker's paper environment through at least one month end and one roll, and compare with the simulation.

**A person again:**

11. Approve the first live orders and the limits: contracts per leg, 3.0x gross exposure, margin alert level.
12. Set aside the tax forms: Form 6781 for futures, 1099-B for ETF legs, K-1 for DBC or UUP.

**What would justify it:** evidence from new data that the edge is real, and an account so large that rounding no longer decides the result (about $650,000 in this test). Today neither exists.

---

## 7. Bottom line

| | Track A | 80/20 core | 100% SPY |
|---|---|---|---|
| **Expected net return per year** | 7.2% | 7.1% | 7.3% |
| **The same after $99 a month for live data** | 6.4% | 6.3% | 7.3% (needs no live data) |
| **Volatility** | 12.9% | 15.3% | 19.4% |
| **Worst drawdown in history (since 2006)** | −37% | −47% | −55% |
| **Likely worst drawdown over 10 years (median, 1-in-20)** | −24%, −43% | −29%, −51% | −37%, −62% |
| **Correlation to SPY** | 0.92 | 1.00 | 1.00 |
| **Running cost per month at $142,575, already in the returns** | $149 (trading $62, fund fees $62, financing inside SSO $25) | $12 (fund fees) | $11 (fund fees) |
| **Chance of trailing 80/20 over 5 years** | 51% | | |
| **Return against 80/20 over 5 years, 10th to 90th percentile** | −3.0 to +3.1 points a year | | |

The forward figures assume T-bills at 4.45%, with stocks 4.5 points, gold and long Treasuries 1 point and 7–10 year Treasuries 0.75 points above them. Those are assumptions, not findings, and they decide the order: without the extra return on gold and Treasuries, Track A comes out about 0.1 points **below** 80/20. The measured edge is cut to about 0.3% a year because it is so uncertain. Taxes are not included, and Track A would pay more of them.

**Monthly operating cost.** Alpaca data at $99 is the only paid subscription still needed, and only while the rebalancer or Track A runs. The LLM bill goes to zero with the bot. Polygon can stay on its free plan.

### What Pierce needs to do

1. **Stop the gapper bot, in this order.** It has had no working model for eight weeks and trades nothing.
   - First schedule the nightly checks on their own: `powershell -ExecutionPolicy Bypass -File scripts\nightly_checks_task.ps1 -Install`
   - Then switch off the bot: `Disable-ScheduledTask -TaskName MomentumX-PaperTrading`
   - And its watchdog, which would otherwise report every hour that the bot is not running: `Disable-ScheduledTask -TaskName MomentumX-Watchdog`
   - The core rebalancer is not affected; it loads its own settings. To undo: the same commands with `Enable-ScheduledTask`.
2. **Check the Polygon billing page, but keep the key.** The limits seen today match the free plan. If a paid plan is still running, it can go down to the free one; two nightly checks need the key and already work within those limits.
3. **Keep the core, and decide on its size.** Nothing here justifies replacing it. But it is sized on $182,578, which includes the $40,004 booking error. Sizing it on $142,575 would make it the 80/20 it is meant to be.
4. **Optional: start the Track A paper trial** (§5). The next month-end purchase is due on Monday 2026-12-28. Its purpose is to test execution and drawdowns. It cannot prove the edge: at this size of difference, that would take more than 100 years of data.

**Stop rules for the trial, fixed today:** paper returns, after adding back distributions the paper account did not credit, drift more than 0.5% a year from the replayed model after three months; it loses as much as 80/20 when SPY falls 20%; it falls 15% behind 80/20 from its best relative level; or the next 24 month-end trades average below −6 bps.

This is research on a paper account. It is not investment advice, and no order was placed for it.
