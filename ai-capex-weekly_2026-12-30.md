# AI capex credit watch — 2026-12-30

**TRIPWIRE FIRED: #6 (capex guidance cut), new to this log.** Microsoft lowered its calendar-2026 capex guidance from about $175B (July) to about $170B on its October 28 call, citing third-party capacity delays. It is two months old: earlier runs recorded the guidance as "unchanged", which was wrong.

**TRIPWIRES STILL FIRED:** #1 (CoreWeave 2030 notes +205bp in 13 weeks, though −58bp this week), #2 (Nscale), #7 (Oracle contracts removed from RPO) and #3 (Nvidia DSO, carried from 2026Q3).

## A1. Credit proxies (WoW vs the 2026-12-23 log)

| Name | Metric | Now | Prior | WoW | Source |
|---|---|---|---|---|---|
| CRWV | 9.625% 2032 YTW | **14.92%** @ 80.481 (12/28) | 15.38% (12/18) | **−46bp** | [Bond Terminal](https://bondterminal.com/issuers/coreweave-inc) |
| CRWV | 2032 spread over Treasuries | 1,003bp | 1,055bp | −52bp | Bond Terminal G-spread; checked against [Treasury.gov](https://home.treasury.gov/resource-center/data-chart-center/interest-rates/TextView?type=daily_treasury_yield_curve&field_tdr_date_value_month=202612) |
| NBIS | YTW / spread | NA (converts only) | NA | — | No published YTW |
| IREN | YTW / spread | NA (converts only) | NA | — | No published YTW |
| APLD | YTW / spread | NA | NA | — | No secondary price obtained |
| ORCL | 5Y CDS | **NA** | NA | — | No attributed print dated 12/23–12/30. Latest attributed: 376bp on 12/15 (see 12/23 report) |
| ORCL | 6.000% 2055 (CUSIP 68389XDB8) YTW | **9.17%** @ 68.05 (12/28) | 9.05% (12/21) | **+12bp** | [Bond Terminal](https://bondterminal.com/calculator/US68389XDB82) |
| ORCL | Benchmark spread over 30y Treasury | **~373bp** | ~364bp | **+9bp** | Derived: 9.17% − 5.44% (Treasury.gov, 12/28) |

- **Other CoreWeave notes (12/28):** 9.25% 2030 13.99% (−58bp), 9% 2031 15.05% (−44bp), 9.75% 2031 15.16% (−51bp).
- **Yield check:** I recalculated every yield above from its price; all match within 1bp.
- **CDS prints not used:** a CoreWeave 5y level of about 1,104bp on 12/22 ([irates.today](https://irates.today/name/coreweave.html)) was seen only in a search summary, because the page refused access. Reports of Oracle "above 420bp in December" give no date for the reading.
- **New debt or converts:** none found from the four neoclouds. SEC filing lists for 12/15–12/29 show only insider and Form 144 filings for CoreWeave and Nebius, and nothing for IREN or Applied Digital.
- **Ratings:** no action found. Oracle is S&P BBB- / Moody's Baa2 negative / Fitch BBB. S&P is one notch above high yield.

**Short interest, FINRA settlement 2026-12-15** ([FINRA](https://www.finra.org/finra-data/browse-catalog/equity-short-interest/data)). Percentages use shares outstanding from the latest SEC filing, not float.

| Name | Shares short | Change vs 11/30 | % of shares outstanding | Prior % | Days to cover | Denominator |
|---|---|---|---|---|---|---|
| CRWV | 101.50M | +4.0% | 21.8% (Class A) | 20.9% | 2.10 | 465.8M, 10-Q cover, 10/30 |
| NBIS | 57.55M | +3.4% | 22.2% (Class A) | 21.4% | 2.55 | 259.6M, 6-K, 9/30 |
| IREN | 131.98M | +2.2% | 31.1% | 30.4% | 1.85 | 424.4M, 10-Q cover, 10/30 |
| APLD | 71.27M | −0.9% | 23.6% | 23.8% | 2.56 | 302.4M, 10-Q cover, 10/6 |

The share counts are two to three months old. IREN has been selling stock under an at-the-market program, so its percentage may be overstated.

## A2. Structure changes

- **Microsoft capex (10/28, late catch).**
  - July: "approximately $175 billion", after an accounting change moved some leases out of capex; underlying plans were unchanged ([Q4 FY26 call](https://www.microsoft.com/en-us/investor/events/fy-2026/earnings-fy-2026-q4)).
  - October: "approximately $170 billion due to the 3P capacity delays" ([Q1 FY27 call](https://www.microsoft.com/en-us/investor/events/fy-2027/earnings-fy-2027-q1)). The delayed deliveries moved into January–June 2027, so Microsoft describes a deferral of about $5B, not a cancellation.
- **TeraWulf (signed and closed 12/28).** The $5.25B of 10.25% secured notes due 2031 closed at full size, at 97.5. TeraWulf does not guarantee the notes, but it does guarantee completion of the buildings ([8-K](https://www.sec.gov/Archives/edgar/data/1083301/000162828026081321/wulf-20261228.htm)).
- **Anthropic $17B chip debt (talks only; 12/17 report, new to this log).** Nvidia would "essentially backstop 25% of the deal" by supporting the chips' future value, per one unnamed source ([Semafor](https://www.semafor.com/article/12/17/2026/anthropics-17b-chip-deal-takes-shape)). Blackstone, Apollo and Goldman lead. The report does not say who takes first loss.
- **Nscale.** I found no report that financing has closed. Anthropic has reportedly set a February deadline, after which it could end the $45B contract ([FT, via secondary coverage](https://en.coinotag.com/nscale-slows-west-virginia-data-center-anthropic-contract-risk-february)). It has not terminated.
- **Delivery and funding watch.**
  - **Nebius:** Cantor downgraded it on 12/21, flagging delay risk at the Vineland site that serves Microsoft. Nebius has not changed its delivery dates ([ad-hoc-news](https://www.ad-hoc-news.de/boerse/news/unternehmensnachrichten/nebius-trades-lower-as-export-curbs-compound-analyst-caution-on-data-center-rollout/70696533)).
  - **IREN:** it still needs about $6B of its $15B fiscal-2027 funding by 6/30/2027 ([Motley Fool, 12/28](https://www.fool.com/investing/2026/12/28/will-iren-ever-return-to-its-all-time-high/)).

## C. Tripwire check

| # | Status |
|---|---|
| 1 Neocloud & Oracle credit | **FIRED (continuing).** CRWV 2030 notes 13.99% vs 11.94% on 9/30, +205bp over the full 13 weeks. The 9/30 figure is an early-September mid-yield from a different source (cbonds). **Oracle leg not fired:** no CDS print, so the bond spread was used: 373bp vs 378bp on 12/02 (−5bp, 4-week window). Oracle is still investment grade |
| 2 Refinancing failure | **FIRED (continuing).** Nscale's IPO is delayed to 2027 and no project financing close was found. No new failed raise found |
| 3 Nvidia DSO | **Fired (carried from 2026Q3).** 64 days, two straight rises; no new quarter |
| 4 Revenue quality | **Not fired; watch.** No new disclosure. Nvidia's reported payment terms and Oracle lender role remain unconfirmed |
| 5 Depreciation extension | Not fired. Microsoft's July change (15 to 25 years) covers data center and office buildings, not GPUs or servers |
| 6 Capex guidance cut | **FIRED (new to log; event 10/28).** Microsoft calendar 2026, about $175B to about $170B, on delayed third-party capacity. No cut found at GOOGL, META or AMZN |
| 7 Commitment unwind | **Fired (continuing).** Oracle's RPO removal. No new cancellation found this week. Watch Nscale/Anthropic in February |
| 8 Off-balance-sheet growth | **Not fired; watch.** A signed Anthropic deal with the reported 25% Nvidia backstop would bear directly on this |
| 9 Nvidia impairment | No new event since Q3's $1.8B |

## Data limits
- Bond prices come from Bond Terminal, not FINRA TRACE. I did not retry TRACE this week; earlier runs could not reach its bond pages.
- Searches returned very little dated 12/24–12/29, so a late-December event could be missing.
- The FT report on Nscale's deadline was read through secondary coverage only.
- No December update was found on Oracle's Project Jupiter force majeure notice.
