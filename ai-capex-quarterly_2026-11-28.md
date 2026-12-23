# AI capex quarterly filings forensics — 2026-11-28 (Q3 CY26 / Q3 FY27)

**TRIPWIRES FIRED (quarterly data, re-verified from primary filings): #3 Nvidia DSO, #8 Nvidia guarantees, #9 Nvidia impairment. #1 is still fired from the 11/25 weekly run; bond prices were not re-pulled this run.**
- **#3:** DSO by AR ÷ revenue × 91 is 45.4 → 59.6 → 63.7 days, two consecutive rises, and +19.5% YoY (53.3).
- **#8:** A new $9.5B "power and systems credit support" guarantee category takes maximum exposure to $118.0B, up from $108.5B.
- **#9:** Nvidia impaired $1.8B of non-marketable equity in Q3.
- **Nothing newly fired this run.** Tripwires 2, 5 and 6 did not fire. 4 and 7 are on watch; see Section C.

Sources are SEC EDGAR unless marked *secondary*. "Signed" and "MOU/announced" are kept separate.

---

## B1. Nvidia revenue quality (Q3 FY27, quarter ended 2026-10-25)

**The Q3 10-Q has not been filed.** The CFO commentary says "We plan to file our 10-Q in the coming weeks." Nvidia published an unaudited supplemental exhibit (Ex. 99.3) in its place. The statutory deadline is about 2026-12-04, 40 days after quarter-end.
- This came at the same time as an independent board-committee investigation and a new National Security & Export Control Committee ([8-K / PR 11/23](https://www.sec.gov/Archives/edgar/data/1045810/000104581026000090/nov23pressrelease.htm)).
- In Q2, the 10-Q was filed on earnings day (8/26). Several footnotes below therefore come from Ex. 99.2/99.3, not a 10-Q.

**DSO (AR ÷ quarterly revenue × 91)**

| Quarter | AR ($M) | Revenue ($M) | DSO |
|---|---|---|---|
| Q3 FY26 (Oct-25) | 33,391 | 57,006 | 53.3 |
| Q4 FY26 (Jan-26) | 38,466 | 68,127* | 51.4 |
| Q1 FY27 (Apr-26) | 40,710 | 81,615 | 45.4 |
| Q2 FY27 (Jul-26) | 63,059 | 96,221 | 59.6 |
| **Q3 FY27 (Oct-26)** | **81,033** | **115,844** | **63.7** |

- Sources: Q3 FY27 from [Ex. 99.3](https://www.sec.gov/Archives/edgar/data/1045810/000104581026000088/supplementalfinancialinfor.htm); earlier quarters from XBRL companyfacts (10-Q/10-K). *Q4 FY26 = FY26 $215,938M − 9M $147,811M.
- **Direction: up two consecutive quarters; +19.5% YoY.**
- Nvidia's explanation: "Rubin launch shipment linearity and **extended payment terms on large, multi-quarter agreements with certain investment-grade customers**" ([CFO commentary](https://www.sec.gov/Archives/edgar/data/1045810/000104581026000088/q3fy27cfocommentary.htm)).
- AR grew by $18.1B in the quarter, against $48.3B of operating cash flow.

**Customer concentration** (Ex. 99.3; [Q2 10-Q](https://www.sec.gov/Archives/edgar/data/1045810/000104581026000075/nvda-20260726.htm))
- **Revenue, Q3:** three direct customers at 14%, 11% and 11% (36%). In Q2, one direct customer was at 16%. For 9M, four customers were at 13/12/12/11%. **The count of >10% direct customers rose from 1 to 3 QoQ.**
- **Accounts receivable:** two customers at 18% and 17% (35%). Q2 had five at 22/14/13/11/10% (70%); January had three at 25/18/13%.
- **Indirect customers:** the Q2 10-Q said one "AI research and deployment company contributed a meaningful amount" of revenue. **That sentence is not in the Q3 interim supplemental.** Whether it returns depends on the 10-Q.

**Supply and purchase commitments** (CFO commentary)
- Supply and capacity: $390B, up from $279B in Q2 and $119B in Q1. Nvidia says the increase is "primarily multi-year memory".
- Commitments table total: $518B. That includes cloud services $28B, DC leases not commenced $74B (they commence Q4 FY27–FY33; Nvidia "may assign" them), equity investments $20B and capex $6B.
- Contingent "neocloud agreements": $32B vs $36B in Q2. These become payable only if the neoclouds secure financing and deploy capacity.

**Guarantees and contingencies** (CFO commentary, maximum gross exposure)

| | Q2 FY27 | Q3 FY27 |
|---|---|---|
| Neocloud land/power/shell (5–7y terms; $712M escrow at Q2) | $3.5B | $3.5B |
| SB Energy / OpenAI PORTS campus (signed Aug-26, phased from FY29, plus an option on about 3.8GW more) | $105.0B | $105.0B |
| **Power & systems credit support (new; counterparties not named)** | — | **$9.5B** |
| **Total** | $108.5B | **$118.0B** |

- No payments have been made under any guarantee.
- The $500B+ financing platforms are still **MOUs** ("may not lead to definitive agreements," Q2 10-Q). The Q2 10-Q also says Nvidia may provide "limited residual-value support" at its option.

**Inventory**

| Quarter | Inventory ($M) | Inventory days (COGS×91) | Inventory provision |
|---|---|---|---|
| Q3 FY26 | 19,784 | 118.8 | $378M |
| Q1 FY27 | 25,797 | 114.7 | ~$0.8B |
| Q2 FY27 | 31,575 | 119.3 | $784M |
| **Q3 FY27** | **39,724** | **123.9** | **$680M** |

- The Q3 FY27 mix is raw materials $15.8B, WIP $17.8B and finished goods $6.2B. Raw materials are up 4x since January.
- Sources: Ex. 99.3 and XBRL.

**Self-funded hyperscaler vs vendor-financed split: cannot be cleanly estimated.**
- The closest disclosure is the new market-platform split (CFO commentary).

| Platform | Q3 FY26 | Q2 FY27 | Q3 FY27 |
|---|---|---|---|
| Hyperscale | 61.6% | 50.6% | **51.9%** ($60.1B) |
| AI Clouds, Industrial & Enterprise | 28.2% | 41.9% | **41.0%** ($47.5B) |
| Edge | — | — | remainder |

- The non-hyperscale bucket mixes neoclouds and labs with enterprise and industrial, so it is an **upper bound** on vendor-financed-adjacent demand, not a measure of it.
- Direct customers are mostly ODMs and OEMs, so the end-buyer's funding source is not disclosed.
- **The opacity is itself the finding.** Flat QoQ, +13pts YoY.

## B2. Nvidia equity book

**13F-HR for 2026-09-30, filed 11/16** ([filing](https://www.sec.gov/Archives/edgar/data/1045810/000104581026000084/)). Totals: Q1 $18.4B → Q2 $63.4B → Q3 $48.3B, across 8 positions.

| Position | Q3 value | Q3 shares | QoQ shares |
|---|---|---|---|
| SpaceX | $19.68B | 130.47M | **+7.71M** |
| Intel | $19.37B | 161.08M | **−53.69M (−25%)** |
| CoreWeave | $4.11B | 47.21M | 0 |
| Coherent | $2.24B | 7.79M | 0 |
| Synopsys | $1.89B | 4.35M | −0.47M (−10%) |
| Nokia (ADR) | $0.74B | 72.86M | **−93.53M (−56%)** |
| Nebius | $0.28B | 1.19M | 0 |
| Generate Biomedicines | $0.01B | 0.83M | 0 |

- The Nebius line excludes 21.07M pre-funded warrants ($2.0B, March 2026, [NBIS 6-K](https://www.sec.gov/Archives/edgar/data/1513845/000110465926126238/nbis-ex99d2.htm)).
- **13D/13G filings:** none new since 7/20/2026. Existing filings: NBIS 13G at 9.3% (event 7/13/26) and CRWV 13G/A at 11.5% (event 1/23/26).
- The SpaceX position (130M shares) would need a 13G if above 5%, but there is no filing yet. Ownership % is NA; a passive pre-IPO holder may file after year-end.
- **Signed but not in the 13F:** about a $10.0B Anthropic Class N purchase at $83 (424B4 11/19, concurrent placement).

**Strategic investment carrying values** (Ex. 99.3)
- Non-marketable securities on the balance sheet: **$65.5B**. That compares with $22.3B in January; privately held equity was $47.9B at Q2.
- The privately held equity roll-forward runs from $47.9B to **$61.65B**. It added $15.4B, gained $0.8B unrealized, reclassified $0.6B, and recorded **impairments and unrealized losses of $1.85B**.
- Cumulative: gross unrealized gains $9.9B, losses and impairments $2.2B.
- Marketable equity: $44.2B current plus $4.7B long-term (locked up to Dec-2027). $21.0B is subject to short-term lock-ups.
- **Q3 impairment of $1.8B is fired (#9).**

## B3. Neocloud balance sheet health

| | **CoreWeave Q3-26** | **Nebius Q3-26** |
|---|---|---|
| Revenue | $3,661M (+168% YoY) | $980.8M (+571% YoY) |
| Net loss | −$709M | −$37.5M (continuing ops) |
| Operating cash flow (qtr) | +$1,975M (9M $5,638M − H1 $3,663M) | **−$273.0M** (9M +$4,231M, driven by $7.8B of customer prepayments into deferred revenue) |
| Total debt principal | **$47,505M** (Q2 $35,551M; Q4-25 $21,615M) | **$16,478M** (8 converts plus term loan; carrying $14,163M). Plus a **$3.5B Citi 364-day secured facility signed 10/22 at SOFR+275, stepping up to +350**; draw status NA |
| Debt vs equity raised since IPO | Debt gross $38.1B (Q2-25 to Q3-26) vs equity $4.47B (IPO $1.49B + private placements $2.98B) = **8.5x gross / 6.1x net of $10.7B repayments**. The Q4 ATM (up to 35M shares) is not yet reported | No IPO (relisted Oct-24). Since Jan-25: debt $15.0B (converts $14.25B + term loan $0.77B) vs equity $7.06B (Sep-25 offering $1.15B, ATM $3.91B, NVDA pre-funded $2.0B) = **2.1x** |
| Interest expense ÷ revenue | **23.1%** ($846M net) | **11.5%** ($112.5M gross; net of capitalized interest) |
| Maturities, next 4Q | **$10.57B** current debt at 9/30 (recourse $9.18B, non-recourse $1.39B) | $159.5M current. **+ up to $3.5B Citi bridge, due about Oct-27, if drawn** |
| Maturities, next 8Q / 12Q | Calendar buckets only: $13.4B by end-27 (5Q), $18.9B by end-28 (9Q), $23.6B by end-29 (13Q). Exact 8Q/12Q is NA | About $0.35B term-loan amortization by 8Q. By 12Q: + June-29 converts $105M. First large convert is Feb-30 ($3.8B) |
| Contracted vs active power | Contracted >4.6GW vs active >1.7GW (**~37% energized**). YE target >1.85GW | Contracted >4GW, 5GW YE target (*secondary*). **Active MW: NA**, not found in the filings |
| Backlog | $132.5B backlog / $132.3B RPO (Q2 $103.7B); 36% in 24 months | RPO $38.7B; 40% in 24 months |
| Concentration | Q3 revenue: 30% and 24% from top two. AR: 33/18/14/12% across four customers. RPO concentration NA | Q3 revenue: three customers at 33%, 22% and 15% (**70%**) |

- **CoreWeave sources:** [10-Q](https://www.sec.gov/Archives/edgar/data/1769628/000176962826000465/crwv-20260930.htm); [Q3 PR](https://www.sec.gov/Archives/edgar/data/1769628/000176962826000461/coreweave3q26earningspress.htm); XBRL companyfacts.
- **Nebius sources:** [Q3 PR 6-K](https://www.sec.gov/Archives/edgar/data/1513845/000110465926126008/tm2629571d1_ex99-1.htm); [financial statements 6-K](https://www.sec.gov/Archives/edgar/data/1513845/000110465926126238/nbis-ex99d2.htm); [MD&A](https://www.sec.gov/Archives/edgar/data/1513845/000110465926126238/nbis-ex99d1.htm).
- **CoreWeave's covenants** were in compliance at 9/30, and the 10-Q notes ongoing material-weakness remediation.
- **Nebius cut its 2026 revenue guidance** to the low end of $3.0–3.4B, and its ARR target slips from December to February.
  - Cause: third-party New Jersey capacity contracted to **Microsoft** slips, with more than half delivered by YE26 and the rest in **Q2 2027**. The contracts remain in place.
  - Capex: 2026 is raised to about $27B; 2027 is $40–45B.
  - Source: 11/12, via [StockAnalysis](https://stockanalysis.com/news/nebius-q3-2026-earnings/) (*secondary*).

## B4. Hyperscaler capex discipline

**Capex guidance (Q3 round, all held or raised, none cut)**
- **META:** 2026 range $135–145B, narrowed from $130–145B, so the floor was raised ([8-K Ex. 99.1, 10/21](https://www.sec.gov/Archives/edgar/data/1326801/000162828026066700/)).
- **AMZN:** "continue to expect" about $220B ([8-K Ex. 99.1, 10/29](https://www.sec.gov/Archives/edgar/data/1018724/000101872426000038/)).
- **GOOGL:** $195–205B unchanged, with 2027 "significantly" higher (call; *secondary*).
- **MSFT:** CY26 about $175B, unchanged from the prior call (call; *secondary*).
- No later change was found through 11/28.

**Server/GPU useful lives.** The Q3 10-Qs (MSFT 10/28, GOOGL 10/29, META 10/22, AMZN 10/30) disclose **no change** for any of the four.

| Company | Current assumption | Last change | Source |
|---|---|---|---|
| MSFT | Servers & network 2–6 years | 4→6 in 2022; buildings 15→25y from FY27 | FY26 10-K |
| GOOGL | About 6 years | — | FY25 10-K |
| META | 5–5.5 years | Extended Jan-2025 | FY25 10-K |
| AMZN | 6 years, with a subset shortened 6→5 in Jan-2025 | Shortened Jan-2025 | FY25 10-K |

**Combined free cash flow** (OCF − cash capex, $B; XBRL)

| Quarter | MSFT | GOOGL | META | AMZN | **Total** | Combined cash capex |
|---|---|---|---|---|---|---|
| Q3-25 | 25.7 | 24.5 | 11.2 | 0.4 | **61.8** | — |
| Q4-25 | 5.9 | 24.6 | 14.8 | 14.9 | **60.2** | — |
| Q1-26 | 15.8 | 10.1 | 13.2 | −18.2 | **20.9** | — |
| Q2-26 | 19.6 | −5.9 | 1.7 | −8.8 | **6.6** | — |
| Q3-26 | 18.6 | −9.1 | −1.2 | −34.8 | **−26.5** | $202.0B |

- **Combined FCF went negative in Q3-26 for the first time in this series.**
- AMZN uses the "purchases of property and equipment" tag; finance-lease principal is excluded throughout.

## C. Tripwire check (thresholds unchanged)

| # | Status |
|---|---|
| 1 Neocloud credit stress | **FIRED (carried from the 11/25 weekly)**. Not re-priced this run |
| 2 Refinancing failure | Not fired. No pulled or downsized raise found. The CRWV $4B IG loan was still unsigned at 11/25. The NBIS Citi facility is signed and its maturity falls inside 12 months |
| 3 NVDA DSO | **FIRED**: 45.4 → 59.6 → 63.7, +19.5% YoY |
| 4 Revenue quality | Not fired. **Watch:** the 10-Q is not yet filed. The interim supplemental drops the indirect-customer ("AI research and deployment company") sentence. The non-hyperscale share is flat QoQ (41.0% vs 41.9%) but +13pts YoY. Re-test when the 10-Q lands (due about 12/4) |
| 5 Depreciation extension | Not fired. No change in any Q3 10-Q |
| 6 Capex guidance cut | Not fired |
| 7 Commitment unwind | No new event. **Watch:** the NBIS/Microsoft New Jersey capacity slips to Q2-27. This is a supply-side delay with the contract intact, not a buyer cancellation. Earlier items (IREN/MSFT deferral; NVDA neocloud agreements −$4B) were logged 11/18 |
| 8 Off-balance-sheet growth | **FIRED (Q3 data)**: +$9.5B new guarantee category, total $118.0B. The financing platforms are still MOUs |
| 9 Impairment | **FIRED (Q3 data)**: $1.8B |

**Gaps:**
- Nvidia's Q3 10-Q is not filed, so its full footnotes are NA.
- Nebius active MW is NA.
- CoreWeave 8Q/12Q maturities are approximated from calendar-year buckets.
- Bond YTW was not re-pulled this run.
