# AI capex credit watch — 2026-12-16

**TRIPWIRE FIRED: #7 (commitment unwind), new.**
- Oracle's FQ2 10-Q (12/15) shows RPO down to $638B from $664B.
- On the earnings call, management said contracts were removed under the Commerce Department's interim rule on remote access to advanced chips.
- $13.3B of customer prepayments will be refunded: $6.5B current plus $6.8B non-current.
- The cause is regulatory, not demand. Oracle says the value has already been re-contracted, but those new contracts are not in the $638B.

**TRIPWIRE STILL FIRED: #1 (neocloud credit stress).** The CRWV 9.25% 2030 notes yielded 15.27% on 12/11, vs 11.94% on 9/30 (the earliest logged value). That is +333bp over an 11-week window. The Oracle leg of #1 did not fire. #3 (Nvidia DSO) also remains fired, carried from the quarterly file.

## A1. Credit proxies (WoW vs 2026-12-09 log)

| Name | Metric | This week | Prior | WoW | Source |
|---|---|---|---|---|---|
| CRWV | 9.625% 2032 YTW (CUSIP 21873SAK4) | **15.66%** @ 78.022 (12/11) | 15.29% @ 79.136 (12/7) | **+37bp** | [Bond Terminal](https://bondterminal.com/issuers/coreweave-inc); my recalculation matches |
| CRWV | Other unsecured notes (12/11) | 9.25% 2030 15.27%; 9% 2031 15.98%; 9.75% 2031 16.20% | 14.79 / 15.60 / 15.73% | +48 / +38 / +47bp | Bond Terminal |
| CRWV | Spread vs UST (2032 notes) | ~1,091bp | ~1,043bp | +48bp | Bond Terminal G-spread. My check: 15.66% minus the interpolated 5y/7y UST of 4.75% ([FRED](https://fred.stlouisfed.org/series/DGS5)) |
| CRWV | 5y CDS | NA | NA | — | No attributed print this week |
| CRWV / NBIS | Short interest | NA | NA | — | The 11/28 settlement was not found in published sources, and the Nasdaq API was blocked this run. Last data is 11/13 (CRWV 87.5M sh, NBIS 54.7M sh), not carried forward |
| NBIS / IREN | YTW | NA (converts only) | NA | — | No EDGAR filings 12/8–12/15 |
| APLD | ComputeCo 4 8.500% 2031 | Closed 12/11 ($1.49B @ 95.607) | Priced 12/8 | — | [8-K 12/14](https://www.sec.gov/Archives/edgar/data/1144879/000149315226056589/form8-k.htm) |
| **ORCL** | **5Y CDS** | **NA** | 384.87bp (12/4) | — | Nothing verifiable dated 12/9–12/16. Latest attributed print is 384.87bp on 12/4 ([Markit via MarketScreener](https://www.marketscreener.com/news/oracle-s-5-year-credit-default-swaps-widen-to-a-new-peak-up-21-27-basis-points-at-384-87-according-ce7851d2dd81f522)). A post-earnings intraday print of 373.9bp on 12/15 (Bloomberg citing ICE, via a secondary source) could not be verified and is not used |
| **ORCL** | **Benchmark 6.000% 2055** (CUSIP 68389XDB8) | YTW **9.11%** @ 68.51 (12/14) | 9.48% @ 65.87 (12/7) | **−37bp** | [Bond Terminal](https://bondterminal.com/calculator/US68389XDB82); my recalculation matches |
| ORCL | Benchmark spread vs 30y UST | ~387bp | ~411bp | **−24bp** | My derivation: 9.11% minus 5.24% ([FRED DGS30](https://fred.stlouisfed.org/series/DGS30), 12/14) |
| ORCL | Ratings | S&P BBB- / Moody's Baa2 neg / Fitch BBB stable | same | no action | No agency action found after the 12/14 results |

**New issuance and signed deals:**
- **CRWV DDTL 4.5 is signed** (12/11; [8-K 12/14](https://www.sec.gov/Archives/edgar/data/1769628/000176962826000496/crwv-20261211.htm)).
  - Size and price: $4.347B delayed-draw term loan at **SOFR+300**.
  - Draws are available until 9/30/2027, and the loan matures 12/11/2032.
  - Borrower: a non-recourse subsidiary. The parent guarantees only "bad acts."
  - Covenants: DSCR of at least 1.15x, and an event of default tied to a material customer contract (Meta, per press reports).
  - It priced tighter than the SOFR+325 it was marketed at, so it is not wider than the prior raise.
- **APLD ComputeCo 4 notes closed** at full size ($1.49B). The coupon is +150bp vs ComputeCo 3, as noted last week.
- **Oracle $15.7B secured supplier facility** ([10-Q](https://www.sec.gov/Archives/edgar/data/1341439/000119312526497485/orcl-20261130.htm), Note 4). This is a **signed agreement, undrawn at 11/30.**
  - Fixed 5.50%, with draws available until 3/29/2029. Each tranche amortizes over 5 years.
  - It is secured by the financed equipment.
  - The supplier is unnamed. Semafor reports it is **Nvidia**, but neither company has confirmed that ([Unusual Whales/Semafor](https://unusualwhales.com/news/nvidia-15-7-billion-vendor-financing-oracle-semafor)).
  - The CFO puts contracted vendor financing at about $25B in total.

## A2. Structure changes
- **Oracle FQ2** ([10-Q 12/15](https://www.sec.gov/Archives/edgar/data/1341439/000119312526497485/orcl-20261130.htm); [call transcript](https://stockanalysis.com/stocks/orcl/transcripts/749603-q2-2027/)):
  - **Debt:** $134.9B.
  - **Cash flow:** TTM FCF −$43.2B; Q2 FCF −$24.4B; H1 capex $59.3B.
  - **Capex guidance:** FY27 held at $90–95B.
  - **Funding in the quarter:** $10B equity and $10B notes. Net customer prepayments were $11.9B in H1, and $13.3B of prepayments is now refundable (see #7).
  - **Project status:** The CEO called New Mexico (Project Jupiter) "trickier." No force majeure or lease deferral was disclosed.
- **Nvidia Q3 10-Q was filed 12/9, within the extension** ([10-Q](https://www.sec.gov/Archives/edgar/data/1045810/000104581026000101/nvda-20261025.htm)).
  - Figures confirmed: guarantees of $118.0B, neocloud agreements of $32B, and a $1.8B impairment.
  - **New risk-factor language:** neocloud partners "have experienced, and may continue to experience, **delays or changes in planned capital raising**." This wording was absent from the Q2 10-Q, and no counterparty is named.
  - The disclosure on indirect customers is no less granular than in Q2.
  - The $500B Apollo/BlackRock/Blackstone/Brookfield/GS/KKR platforms are still described as MOUs that "may not lead to definitive agreements."
- **Anthropic FWP terms:** The SpaceX.AI compute agreements (up to $120.5B) become cancellable by either party on 90 days' notice after non-cancellable periods that end in Jan and Mar 2027 ([SEC FWP](https://www.sec.gov/Archives/edgar/data/0002130357/000162828026073040/anthropicpbc-fwpxeeaprospea.htm)). This is a contract term. Nobody has exercised it.

## C. Tripwire check
| # | Status |
|---|---|
| 1 Neocloud & Oracle credit stress | **FIRED (continuing).** CRWV 2030 is +333bp vs 9/30 (11-week window) and +48bp WoW. **Oracle leg not fired.** The CDS is NA this week, so I used the benchmark bond spread: 387 vs 378 on 12/02 (+9bp over a 2-week window, vs a 75bp threshold). Oracle is still IG. The CRWV DDTL priced at SOFR+300, not wider than its prior raise |
| 2 Refinancing failure | **Not fired; watch.** The CRWV DDTL signed and the APLD notes closed at full size. Nvidia's 10-Q says unnamed neoclouds have seen "delays or changes in planned capital raising," but no specific failed or downsized raise has been identified |
| 3 NVDA DSO | **Fired (carried from 2026Q3).** The 10-Q confirms AR of $81.0B. No new quarter |
| 4 Revenue quality / disclosure | **Not fired; watch.** Disclosure granularity is unchanged. If Nvidia is confirmed as the lender on Oracle's $15.7B facility, that is vendor financing of a top customer |
| 5 Depreciation extension | Not fired. Oracle equipment is still 1–6 yrs. Nothing new from the Big 4 |
| 6 Capex guidance cut | Not fired. No MSFT/GOOGL/META/AMZN guidance events this week |
| 7 Commitment unwind | **FIRED (new).** Oracle removed contracts from RPO, and $13.3B of prepayments are refundable. The cause is the Commerce remote-access rule, and Oracle says the value was re-contracted |
| 8 Off-balance-sheet growth | **Not fired; watch.** The platforms are still MOUs. This fires if Nvidia is confirmed as lender on the $15.7B Oracle facility, since vendor credit would shift risk toward Nvidia |
| 9 NVDA impairment | No new event. The 10-Q confirms Q3's $1.8B |

**Data limits:**
- Direct FINRA TRACE was unreachable. Bond prices come from Bond Terminal, and I recalculated every yield myself.
- Auto mode blocked the Nasdaq short-interest API this run, so short interest is NA.
