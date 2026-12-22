# 311 — Free Public Plumbing Data, Tested Once; Running Costs to Zero

**Date:** 2026-12-21
**Status:** research complete. No order was placed and no setting was switched on. The account is an Alpaca **paper** account.
- Private code: `20c74c4` (registration and test code, committed before any return was computed), `fdd45c6` (settings, quotes, emergency sale, corrected rerun).
- Pre-registration: `research/doc311/PREREG.md` in the private repo, sha256 `150e3c805defd503a6dcb1bdc53f80435de1c1c5f70a2daa6fa2c4a925e9cfa4`. Test code `test311.py`: `ec3534aec5864f3ff54ce7b0757104b8167d836e017a51f1e67f8a5c06a1a6fb`.

---

## 0. The answer

| question | answer |
|---|---|
| **Do free public plumbing feeds give a tradable edge?** | **No edge big enough to rely on.** 32 configurations on three feeds (SEC fails to deliver in ETFs, clusters of insider purchases, FINRA off-exchange volume). None passed, neither in the registered run nor after I corrected errors in it. The best train result has t = 1.06; the bar was 2.0. |
| **Was the 2024–2026 holdout opened?** | No. The rule was to open it only for a test that passed on the open years. The 2024–2026 plumbing files were never downloaded. One smaller slip is listed under "Errors" below: the cost table also averaged in bid-ask quotes from 2024 on. |
| **What came closest?** | Clusters of two insiders in the 500 largest stocks, held 60 sessions: +7.0% a year after costs, with t = 1.2. In the top 1000 the same rule gives +3.3% and t = 0.5. A real effect of this size and pure luck look the same in 7.5 years. |
| **Does that prove there is no edge?** | No. The insider test is too noisy: it would miss a true edge below about 17% a year more often than not. The result closes the search because nothing found is strong enough to fund, not because zero was proven. |
| **Can the $99 a month for Alpaca data be cancelled?** | Yes, after one setting is changed. Core and Track A can now run on Alpaca's free quotes. That saves $1,188 a year, 0.83% of $142,575. |
| **What remains** | The 80/20 core, and Track A ready for a second paper account. Running cost: $0 a month once the Alpaca plan is cancelled. |

**Words used here**

- *Fails to deliver*: shares sold but not handed over on the settlement day. The SEC publishes them twice a month, weeks later.
- *Insider cluster*: two or three different officers or directors of one company buying its stock in the open market within 30 days.
- *Off-exchange volume*: trades done away from the exchanges and reported to FINRA.
- *Train / validation / holdout*: 2016-07 to 2021 (choose), 2022–2023 (confirm), 2024–2026 (locked).
- *t*: distance from zero in standard errors. *bps*: hundredths of a percent. *IEX*: one US exchange, whose quotes Alpaca gives away.
- *SIP*: the combined quotes of all US exchanges, in Alpaca's paid plan.

---

## 1. The three tests

The books of stocks and funds are hedged against the market; the timing versions switch SPY itself. All trade at the close and pay the measured half-spread of each stock or fund plus fees on every dollar traded. A value is used only after the day it became public:

| feed | history | used from |
|---|---|---|
| SEC fails to deliver, 51 unlevered ETFs | 2015-11 to 2023-12, 196 files | month end + 5 days (first half of the month) or + 20 days (second half), or the SEC server's own file date if that is later; then the next session's close |
| SEC insider data sets (Form 4) | 2015-10 to 2023-12, 33 quarters | close of the session after the filing date |
| FINRA daily short volume, Nasdaq and NYSE reporting facilities | 2016 to 2023, 6,896 files, none missing | close of the session after the trade date |

**A limit that matters.** FINRA's weekly dark-pool data does not go back to 2016, and its combined daily file starts in August 2018. So the test compares the two reporting facilities directly. These files do not say which trades came from retail investors. The test is about *venues*, not about retail against institutions.

### Results of the registered run, 2016-07 to 2023

One configuration per test, the one with the best train t, was judged against the gates.

| test | configs | the judged one | train | validation | pooled t (bar 2.96) | verdict |
|---|---|---|---|---|---|---|
| **A** ETF fails | 8 | time SPY by fails across equity ETFs | +0.84% a year, t 0.75 | −3.35%, t −1.44 | −0.26 | **fail** |
| **B1** insider clusters | 8 | 2 insiders, 60 sessions, top 1000 stocks | +4.09%, t 0.53 | +7.13%, t 0.69 | 0.78 | **fail** |
| **B2** FINRA volume | 16 | time SPY by the market's short share | +1.68%, t 1.06 | −4.24%, t −0.99 | 0.06 | **fail** |

Over all 32, the largest t **before** costs is 1.25 in absolute value. Pure chance would be expected to give about 2.1. There is less here than luck would usually produce.

### Errors in that run, and the corrected rerun

Two independent reviewers rebuilt eight of the configurations from the raw files with their own code. They reproduced the registered numbers, and they found errors in how I had built the data. I corrected these and ran the same 32 configurations again. Nothing was chosen or tuned in the rerun.

| error in my code | whom it favoured |
|---|---|
| Trading costs mixed quotes from 10:30 to 15:45. The registration said 15:45 only, which is about 0.8 bps per side cheaper for stocks. | against the edge |
| The same cost table included quotes from 2024 on. The lock covers returns and signals, and none of those were read, but the quotes should not have been in it either. | nobody, measurably |
| The "top 1000" list held only stocks that reached rank 600 at some time up to 2026. That uses the future. | for the edge |
| 51 insider events from before the start of the data were dated to its first day, and 39 more fell before July 2016. | for the edge |
| A filter for bad prices also removed real crash days, and the last loss of two failed banks was missing. | for the edge |
| About 20 spin-offs and one reused ticker were booked as losses or gains. | against the edge |
| Three SEC files of late 2020 were dated by a re-upload; one file of 2023 was used out of order. Some filings that name two share classes were not matched. | small, both ways |

| test | best on train after the corrections | train | validation | pooled, a year | pooled t (bar 2.96) | verdict |
|---|---|---|---|---|---|---|
| **A** | the same | t 0.75 | t −1.44 | −0.3% | −0.26 | **fail** |
| **B1** | 2 insiders, 60 sessions, top **500** | +4.7%, t 0.72 | +13.5%, t 1.15 | +7.0% | 1.23 | **fail** (train and pooled) |
| **B1**, the one judged above | 2 insiders, 60 sessions, top 1000 | +2.8%, t 0.35 | +4.6%, t 0.47 | +3.3% | 0.51 | **fail** |
| **B2** | the same | t 1.06 | t −0.99 | +0.1% | 0.06 | **fail** |

After the corrections the largest t of any configuration is 1.28 before costs and 1.24 after them. No result comes near a bar. The errors changed the size of the insider numbers, not the answer.

The four stock tests of doc 310 read the same price table, for the 250 largest stocks only. The top-1000 error cannot touch them; the missed spin-offs can. All four were rejected there, and I have not rerun them.

### Could the test have seen an edge?

I planted known gains in the data and ran the same test again:

| test | a true gain of | gives a pooled t of | so the test sees |
|---|---|---|---|
| A, fails | 25 bps / 50 bps per spike | 1.8 / 3.1 | gains of about 50 bps per spike |
| B1, insiders | 200 / 400 bps per event | 2.5 / 3.9 (from a base of 1.1) | only large gains |
| B2, FINRA | 20 / 40 bps per 20 sessions | 1.8 / 5.3 | gains of about 30 bps per rebalance |

The fails and FINRA tests were sharp enough: an edge worth trading would have shown. The insider test was not. Its positions swing by 16% to 19% a year, so over 7.5 years only a true edge of about 17% a year would reach the bar in half of all cases. These runs used the registered data, before the corrections.

### The insider result in detail (corrected data, description only)

| 60 sessions, per event after costs | train | validation |
|---|---|---|
| top 500: against SPY / against the average stock of the universe | +2.2 / +1.4 points (382 events) | +2.8 / +2.8 points (127 events) |
| top 1000: against SPY / against the average stock of the universe | +1.5 / +0.5 points (799 events) | +0.9 / +1.0 points (253 events) |

- The averages come from a few large winners. The median event is about zero: between −0.4 and +0.3 points in all four cells.
- One reviewer also removed market, size and sector exposure in several ways. The largest pooled t under any of them was 1.72.
- In the registered run, adding the top-1000 version to 80/20 at 20% of capital moved the Sharpe ratio from 0.683 to 0.689 and deepened the worst fall from −27.6% to −31.5%. Its corrected return is lower.

This agrees with the published work, which finds the effect mainly in small companies. Those are outside the universe that can be traded cheaply here.

### Do fails ripple into volatility?

No. After a spike in fails, a fund's volatility over the next ten sessions is 1.4% *lower* than its own recent past predicts (t −1.2).

---

## 2. What this closes, and what it does not

Closed as a search: price and volume signals in liquid US stocks and funds (docs 250–310), and now the three free plumbing feeds. The count of tried configurations is **362** (330 + 32). The trial registry stays at 33: nothing was promoted.

Not shown to be impossible:

- insider purchases in small companies, where trading costs are the problem;
- weekly dark-pool data by venue, which has too little history;
- insider purchases in large companies: the test could only have confirmed a very large edge (about 17% a year).

None of these is a reason to continue. The next idea would need a reason to work that these tests did not cover, and better data than is free.

---

## 3. Running costs

### Which call needs which plan

| program | what it asks for | needs the paid plan? |
|---|---|---|
| Core rebalancer | latest quote of SPY and BIL | with `sip`: **yes**. With `iex`: no |
| Core rebalancer | clock, calendar, account, positions, orders | no |
| Track A | latest quotes of 11 funds | with `sip`: **yes**. With `iex`: no |
| Track A | daily bars from all exchanges, up to yesterday | no (the free plan allows them once they are 15 minutes old) |
| Shadow benchmark, distribution check | Polygon daily closes, dividends and splits | no (Polygon's free plan is enough) |
| Nightly core-day check | own logs, Alpaca account data | no |

So exactly one kind of request needs the $99 plan: real-time quotes from all exchanges. Both programs can now take them from IEX instead, with the setting `MOMENTUM_QUOTE_FEED=iex`.

### Is the free feed safe for these trades?

I compared both feeds at 120 moments between July and December 2026, at the times the programs trade:

| fund | finding on IEX | what the programs do |
|---|---|---|
| SPY | never wider than 2.5 bps | same limit as before (5 bps, 60 seconds) |
| BIL | older than 60 seconds in 26% of cases (at most 754), but never more than 0.55 bps off the true price | may be up to 20 minutes old, only together with a fresh SPY quote |
| GLD | wider than 10 bps in 27% of cases, up to 309 bps | the quote is narrowed around the last IEX trade if that is under two minutes old; that trade was at most 4.6 bps off |
| UUP, DBC, HYG | sometimes one to five minutes old | may be 15, 5 and 5 minutes old |

- One exchange can never show a better price than all exchanges together, so an order at the IEX price still fills at the market. In the sample, no limit would have failed to fill.
- With the free feed the programs refuse a trade more easily than before. A rebalance never trades on a quote that breaks a limit.
- The emergency sale of the core is the exception. On the free feed it needs only a fresh bid, tries for up to a minute, sells whatever has one, and reports the rest as not sold.
- I could not test on an account without the paid plan. If the free plan behaved differently from its documentation, the programs would refuse to trade and say so.

### Keep, downgrade or cancel

| service | verdict | why |
|---|---|---|
| **Alpaca Algo Trader Plus, $99 a month** | **Cancel**, after the setting is on and one check during market hours is clean | only the quotes above used it |
| **Alpaca trading account and free data plan** | **Keep** ($0) | executes and checks everything |
| **Polygon / Massive** | **Keep the free plan**; downgrade if the billing page still shows a paid one | two nightly checks need daily closes and dividends |
| **Together AI** | **Cancel**, or leave it without credit | core and Track A use no language model; one leftover watchlist task still does |

On $142,575 the Alpaca fee is 0.83% a year. The saving is certain, but it is a saving of real money, not a return: the account it is measured against is a paper account.

Sources: [Alpaca market data plans](https://docs.alpaca.markets/us/docs/about-market-data-api), [Alpaca market data FAQ](https://docs.alpaca.markets/us/docs/market-data-faq).

---

## 4. The core at its true size

The paper balance contains $40,003.59 that never existed (doc 307). The core was sized on it, so SPY is about 100% of the real equity instead of 80%.

`CORE_PHANTOM_EQUITY_OFFSET_USD` takes that sum off before sizing. Default 0, nothing changes until it is set. Read-only check on 2026-12-21:

| | off | on (40003.59) |
|---|---|---|
| equity used | $182,438 | $142,434 |
| core as a share of it | 97.7% | 125.2% |
| next run would | do nothing | **sell 43 SPY and 86 BIL**, $39,296, cost about $2 |
| afterwards | — | core at 97.6%, SPY 80.0% of it; the phantom money lies in cash |

The holdings check against the broker is unchanged in both cases (SPY 195, BIL 391, exact).

Two guards follow from where the phantom money ends up:

- If a later run does not see the setting, it refuses instead of buying the shares back.
- Every run compares the cash that no core trade explains with the account at the first build. If more than a quarter of the offset has disappeared, the broker has probably corrected the balance. The run then refuses with an alarm instead of subtracting the money twice.

The first version of the second guard compared the cash balance with the offset. A reviewer showed that it could miss a correction and sell $39,500 of real holdings, so I replaced it. Two gaps remain: a correction that the broker books as a position instead of cash, and one hidden by a deposit of similar size.

---

## 5. What runs from here

| time (ET) | program | trades? |
|---|---|---|
| 15:15, weekdays | core rebalancer | at month end, or when the mix drifts by 5 points |
| 15:40 and 15:48, weekdays | Track A, once installed on its own paper account | yes, there only |
| 16:30, weekdays | distribution check, shadow benchmark, core-day check | no |

Track A has its own keys, account, ledger, lock, halt file and task. It refuses to run on the core's key. The next month-end purchase is on Monday 2026-12-28 at the close. `--latency` then reports how long the broker took to accept, fill and show each order, which no backtest can tell.

What to expect is unchanged from doc 310: about the return of 80/20 with somewhat less risk. Its advantage is not proven.
