# AI capex credit watch — 2026-12-02

**TRIPWIRE FIRED: #1 (neocloud credit stress), still firing.** On 11/30 the CRWV 9.25% 2030 notes yielded 16.32%. The earliest logged value is 11.94% on 9/30, so that is +438bp in 9 weeks. The window is short of a quarter because no 9/2 row exists. #3 (Nvidia DSO) is also still fired, carried from the 2026Q3 quarterly data.

## A1. Credit proxies (WoW vs 2026-11-25 log)

| Name | Metric | This week | Prior | WoW | Source |
|---|---|---|---|---|---|
| CRWV | 9.625% 2032 YTW (CUSIP 21873SAK4) | **15.92%** @ 77.119 (11/30) | 15.48% @ 78.424 (11/23) | **+44bp** | [Bond Terminal](https://bondterminal.com/issuers/coreweave-inc); I recomputed it as 15.93% |
| CRWV | Other unsecured notes (11/30) | 9.25% 2030 16.32%; 9% 2031 16.44%; 9.75% 2031 16.44% (16.57% on 12/1) | 15.25 / 15.67 / 15.61% | +77 to +107bp | Bond Terminal; [CNBC 12/1](https://www.cnbc.com/2026/12/01/spacex-coreweave-ai-financing.html) |
| CRWV | Spread vs UST (2032 notes) | ~1,114bp | ~1,072bp | +42bp | My derivation, not a published spread: the 5y/7y UST on 11/30 was 4.76%/4.83%, interpolated to 4.78% ([FRED DGS5](https://fred.stlouisfed.org/series/DGS5), [DGS7](https://fred.stlouisfed.org/series/DGS7)) |
| CRWV | 5y CDS | NA | >1,200bp (11/24) | — | No attributed print this week |
| CRWV | Short interest | NA (no new settlement) | 87.47M sh, ~26.6% (11/13) | — | [Nasdaq](https://www.nasdaq.com/market-activity/stocks/crwv/short-interest). 11/13 is still the latest settlement and was already logged |
| NBIS | YTW / spread | NA (converts only) | NA | — | — |
| NBIS | Short interest | NA (no new settlement) | 54.72M sh, ~23.9% (11/13) | — | Nasdaq |
| IREN / APLD | YTW / short interest | NA / no new settlement | 115.19M / 66.52M sh (11/13) | — | Nasdaq |
| **ORCL** | **5Y CDS** | **356bp, as of 11/25** | not logged before | baseline | S&P Global Market Intelligence, as cited by [BigGo Finance 11/25](https://finance.biggo.com/news/327572f9-1422-43d5-98bb-b93416d5648b). A record 371bp at about the 11/30 close appears in [boerse-global/ad-hoc-news 12/1](https://www.ad-hoc-news.de/boerse/news/unternehmensnachrichten/oracle-s-stock-and-its-default-insurance-are-pricing-two-different-timetables/70572240) with no data provider named, so it is not used |
| **ORCL** | **Benchmark bond: 6.000% due 2055** (CUSIP 68389XDB8) | YTW **9.02%** @ 69.14 (11/25) | — | baseline | [Bond Terminal](https://bondterminal.com/calculator/US68389XDB82); I recomputed it as 9.02% |
| ORCL | Benchmark spread vs 30y UST | ~378bp | — | baseline | My derivation: 9.02% minus 5.24% ([FRED DGS30](https://fred.stlouisfed.org/series/DGS30), 11/25) |
| ORCL | Ratings | S&P BBB- stable / Moody's Baa2 negative / Fitch BBB stable | — | no action | Ratings line in the [Oracle FWP of 11/2](https://www.sec.gov/Archives/edgar/data/0001341439/000119312526443918/d87441dfwp.htm). S&P BBB- is one notch above high yield |

Direct FINRA TRACE was not reachable from this environment. The bond prices come from Bond Terminal, and I recomputed each yield from its price.

**New issuance and ratings**
- **CRWV:** It is marketing a **~$4.3B delayed-draw term loan** secured by GPUs tied to a Meta contract ([CNBC 12/1](https://www.cnbc.com/2026/12/01/spacex-coreweave-ai-financing.html)).
  - Terms: **SOFR+325** at 98.5–99, about 7.2–7.5% all-in.
  - Demand: "meaningfully oversubscribed," per a person familiar with the deal.
  - Rating: the CEO calls it "high investment grade," but no agency is named.
  - It is **not signed or closed**, and there is no 8-K. This is not a wider raise. Its pricing sits about 850bp inside CRWV's unsecured notes.
- **NBIS, IREN, APLD:** No new debt. EDGAR filings from 11/24 to 12/1:
  - NBIS: Form 144s only.
  - IREN: 8-K with AGM vote results.
  - APLD: 8-K with an investor deck, and a POSASR.
- **ORCL:** No new issuance since the **$10B notes of 11/2** (FWP):
  - 7.00% 2029 at T+240
  - 7.85% 2033 at T+305
  - 8.65% 2046 at T+335
  - These reportedly priced 145–175bp wider than the Feb-2026 deal (24/7 Wall St, via [The Inference](https://theinference.org/article/oracle-spent-its-20-billion-funding-cap-in-five-days-then-lost-tencent-and-microsoft)).
- **Ratings:** No rating action this week on CRWV, NBIS, IREN, APLD or ORCL.

## A2. Structure changes
- **SpaceX GPU-lease ABS (Saturn Funding Trust)** ([CNBC 12/1](https://www.cnbc.com/2026/12/01/spacex-coreweave-ai-financing.html); [KBRA, via Krugman Insights](https://www.krugmaninsights.com/deals/dcm/saturn-funding-trust-launches-usd29-6bn-rated-nvidia-vera-rubin-equipment-backed-secured-notes-for-spacex-lease-2026)):
  - An SPV run by an Apollo affiliate, with Apollo and GS as coordinators. It issues about $40.2B of securities within a ~$44B package to buy Nvidia Vera Rubin GPUs and lease them to SpaceX for about 5 years, on hell-or-high-water terms.
  - Ratings: Class A ($27.2B) KBRA preliminary A-, Moody's provisional A3. Class B ($2.4B) Moody's provisional Baa1.
  - Yields above 8% (Bloomberg, via Yahoo). Priced around 11/20.
  - The debt stays off SpaceX's balance sheet until the leases start in H1-2027. Nvidia is **not** a financing party.
  - This is a large off-balance-sheet GPU vehicle, but it is **not** part of Nvidia's $500B Apollo/BlackRock/Blackstone/Brookfield/GS/KKR platforms. Those still show no update and remain MOUs.
- **Oracle-tenant project finance:**
  - ING's ~$500M data-center loan auction included a $25M slice of Project Jupiter (NM). It reportedly **failed to clear on 11/19**.
  - HSBC reportedly sold about $300M of Jupiter debt in the mid-80s.
  - Both points rest on an [X post citing Bloomberg](https://x.com/shanaka86/status/2125571105511579924) and are **unverified**.
  - Oracle's September force majeure on Jupiter is still outstanding, and the air-permit deadline has been waived into a December hearing.
- **Unwind missed in earlier logs:** Oracle cancelled a **$7B, 5-year GPU rental to Tencent on 11/4** after US government concerns (FT, via The Deep Dive 11/5). This is a signed commitment cancelled. It is dated before this window, so it is logged now for completeness.
- **Nvidia credit:**
  - Moody's moved its outlook from positive to **stable** and affirmed Aa1 on 11/18 ([newsquawk](https://www.newsquawk.com/headlines/moodys-cuts-nvidia-nvda-outlook-to-stable-affirms-aa1-rating)). This was not in last week's log.
  - An S&P negative watch is claimed by [junkbondinvestor 11/29](https://www.junkbondinvestor.com/p/credit-weekly-record-ai-cds-read), but I could **not verify** it.
- **No update found** on Lambda/Anthropic ($34.9B, still terminable) or the Nvidia/OpenAI Ohio guarantee.

## C. Tripwire check
| # | Status |
|---|---|
| 1 Neocloud & Oracle credit stress | **FIRED (continuing).** The CRWV 2030 notes are +438bp vs the earliest logged value (9/30, a 9-week window). The CRWV $4.3B loan is not >200bp wider than the prior raise. The **Oracle leg cannot be evaluated from the log**: this is the first ORCL row, so it sets the baseline at 356bp CDS and a 378bp benchmark spread. For context only, the published prints were 288bp on 10/15 ([GuruFocus](https://finance.yahoo.com/markets/stocks/articles/oracles-default-insurance-hits-record-122137367.html)) and 356bp on 11/25. Oracle is still investment grade (BBB-/Baa2/BBB) |
| 2 Refinancing failure | Not fired. The CRWV loan is reportedly oversubscribed, though not yet closed. The ING bank loan-sale failure (unverified) was a bank selldown, not a neocloud raise |
| 3 NVDA DSO | **Fired (carried from 2026Q3):** 45→60→64. No new quarter |
| 4 Revenue quality | Not fired. No new data |
| 5 Depreciation extension | Not fired |
| 6 Capex guidance cut | Not fired. No MSFT/GOOGL/META/AMZN guidance change found |
| 7 Commitment unwind | No new event this week. The Oracle/Tencent $7B cancellation (11/4) is now logged late. Lambda $34.9B is still terminable, not terminated |
| 8 Off-balance-sheet growth | Not fired. The Saturn $44B is Apollo/GS but sits outside Nvidia's platforms, and Nvidia is not a financing party. The $500B platforms are unchanged as MOUs |
| 9 NVDA impairment | No new event |

**Log notes:**
- `ai-capex-credit-log.csv` has been migrated to the new 17-column schema. Rows before this one show the ORCL fields as "NA (not tracked before 2026-12-02)".
- The weekly rows for 9/30 to 10/28, which were scattered across earlier branches, are now merged into this log. They supply the earliest-value comparison.
- `ai-capex-quarterly.csv` gains `orcl_total_debt`, `orcl_fcf_ttm` and `orcl_rpo`. These are NA until the next quarterly run.
- The Oracle benchmark bond is now fixed at **68389XDB8 (6.000% 2055)**.
