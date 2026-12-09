# AI capex credit watch — 2026-12-09

**TRIPWIRE FIRED: #1 (neocloud credit stress), still firing.** On 12/7 the CRWV 9.25% 2030 notes yielded 14.79%, vs 11.94% at the earliest logged value (9/30). That is +285bp in 10 weeks. The window is short of a quarter. The Oracle leg of #1 did not fire. #3 (Nvidia DSO) is also still fired, carried from the 2026Q3 quarterly data.

## A1. Credit proxies (WoW vs 2026-12-02 log)

| Name | Metric | This week | Prior | WoW | Source |
|---|---|---|---|---|---|
| CRWV | 9.625% 2032 YTW (CUSIP 21873SAK4) | **15.29%** @ 79.136 (12/7) | 15.92% @ 77.119 (11/30) | **−63bp** | [Bond Terminal](https://bondterminal.com/issuers/coreweave-inc); I recomputed it as 15.38% |
| CRWV | Other unsecured notes (12/7) | 9.25% 2030 14.79%; 9% 2031 15.60%; 9.75% 2031 15.73% | 16.32 / 16.44 / 16.44% | −153 / −84 / −71bp | Bond Terminal |
| CRWV | Spread vs UST (2032 notes) | ~1,043bp | ~1,114bp | −71bp | Bond Terminal G-spread. Matches my check: 15.29% minus 4.86% (interpolated from the 5y/7y UST on 12/7, [FRED DGS5](https://fred.stlouisfed.org/series/DGS5)/[DGS7](https://fred.stlouisfed.org/series/DGS7)) |
| CRWV | 5y CDS | NA | NA | — | No attributed print this week |
| CRWV | Short interest | NA (no new settlement) | NA (11/13 last: 87.47M sh, DTC 1.15) | — | Nasdaq and FINRA APIs checked 12/9. The 11/28 settlement is not yet published |
| NBIS | YTW / spread | NA (converts only) | NA | — | — |
| NBIS | Short interest | NA (no new settlement) | NA (11/13 last: 54.72M sh, DTC 1.72) | — | Nasdaq / FINRA |
| IREN | YTW / short interest | NA (converts only) / no new settlement | NA | — | Nasdaq |
| APLD | New secured notes (see below) | ~9.6–9.7% at issue (my calc) | — | n/a | [8-K 12/8](https://www.sec.gov/Archives/edgar/data/0001144879/000149315226055870/form8-k.htm) |
| **ORCL** | **5Y CDS** | **384.87bp, as of 12/4** | 356bp (11/25) | **+29bp** | Markit data, per a syndicated wire report ([Kotak Neo](https://www.kotakneo.com/news/global-markets/oracles-five-year-cds-widens-to-a-record-high-of-384-87-bps-as-2031-bond-yield-hits-8-47-percent-on-openai-concerns/), [duke.fm](https://duke.fm/2026/12/04/oracles-five-year-cds-widens-to-new-peak-bond-yield-hits-record-high/), [Crypto Briefing](https://cryptobriefing.com/oracle-credit-default-swaps-record-high/)) |
| **ORCL** | **Benchmark 6.000% 2055** (CUSIP 68389XDB8) | YTW **9.48%** @ 65.87 (12/7) | 9.02% @ 69.14 (11/25) | **+46bp** | [Bond Terminal](https://bondterminal.com/calculator/US68389XDB82); I recomputed it as 9.49% |
| ORCL | Benchmark spread vs 30y UST | ~411bp | ~378bp | **+33bp** | My derivation: 9.48% minus 5.37% ([FRED DGS30](https://fred.stlouisfed.org/series/DGS30), 12/7) |
| ORCL | Ratings | S&P BBB- / Moody's Baa2 neg / Fitch BBB stable | same | no action | No action found. Most sources give S&P's outlook as stable, but one says negative, so it is unresolved. FQ2 results are due mid-Dec (12/14 per secondary sources) |

**Oracle CDS prints I did not use:**
- **>400bp on 12/7.** Attributed to the FT by [tldrdailynews](https://tldrdailynews.com/news/business/business/oracle-credit-spreads-breach-400-basis-points-amid-ai-debt-concerns-rv4tsqyfvb), but I could not find the FT article.
- **420bp close on 12/8.** From [GlobalEye24](https://globaleye24.com/news/oracle-credit-default-swaps-hit-record-420bp-4526), citing an @zerohedge post with no data provider named.
- If these prints are accurate, the CDS is about +64bp since 11/25. That would be over the #1 threshold (+50bp) in a quarter. Neither print meets the sourcing rule, so it is not logged.

**New issuance:**
- **CRWV $3.0B equity + warrants (priced 12/7; equity, not debt).** Sources: [424B2 preliminary](https://www.sec.gov/Archives/edgar/data/1769628/000162828026077540/coreweave-prelimprosupp.htm), [Quartz](https://qz.com/jane-street-coreweave-3-billion-stock-warrants-120726).
  - What was sold: 7M shares plus 43M pre-funded warrants at **$60**, which is +25% over the $47.94 close on 12/4. Each comes with one 5-year detachable warrant at a **$95** strike (50M in total, worth up to $4.75B more if exercised).
  - Buyer: Jane Street is the sole buyer.
  - Net proceeds: about $2.96B, for general corporate purposes.
  - Closing: expected 12/9.
  - Because this is equity, there is no coupon comparison.
- **CRWV DDTL 4.5 (~$4.3B, backed by a Meta contract):**
  - The 424B2 of 12/7 says it is **still "in the process"** and subject to definitive documents, so it is **not signed**.
  - It was marketed at SOFR+325. It was reportedly tightened to SOFR+300 on more than $10B of demand (secondary sources: [Yahoo](https://finance.yahoo.com/markets/stocks/articles/coreweave-4-3b-loan-offering-215828305.html)).
  - That pricing is not wider than CRWV's prior raise.
- **APLD ComputeCo 4: $1.49B 8.500% senior secured notes due 2031, priced at 95.607.** Sources: 8-K of 12/8; launch 8-K of 12/7.
  - Closing: expected around 12/11.
  - Yield: my calc is about 9.6–9.7%.
  - Vs the prior ComputeCo 3 deal (7.000% secured 2031, Jun-26): **+150bp on the coupon**, and about +260bp on yield if that deal priced at par. I did not verify its issue price.
  - Use of proceeds: repays the 11/20 bridge (SOFR+300) and funds the 150MW Delta Forge 1 building leased to Meta.
  - Tripwire #1's 200bp test covers CRWV/NBIS only, so this is **noted, not fired**.
- **NBIS, IREN, ORCL:** No new debt. EDGAR filings 12/1–12/8: NBIS Forms 4/144/13G only; IREN an 8-K with AGM vote results.
- **Ratings:** No rating action on CRWV, NBIS, IREN or APLD.

## A2. Structure changes
- **Nvidia filed an NT 10-Q** for the quarter ended 10/25 ([12b-25, 12/4](https://www.sec.gov/Archives/edgar/data/1045810/000104581026000095/q3fy27nt10-q.htm)).
  - It identified **material weaknesses in ICFR**: the "tone at the top," and senior management not reporting relationships.
    - Huang: a former Megaspeed executive.
    - Former EVP Puri: a former Super Micro sales leader.
  - Withdrawn conclusions: the FY26 10-K ICFR conclusion and PwC's ICFR opinion "should no longer be relied upon." The Q1/Q2 FY27 disclosure-controls conclusions are also withdrawn.
  - It is **re-evaluating Taiwan shipments of controlled products** and its disclosures following Congressional hearings.
  - No restatement.
  - The 10-Q is due within the extension, by about 12/9, and had not been filed when EDGAR was checked this run. The stock fell 7% ([Yahoo](https://finance.yahoo.com/markets/stocks/articles/nvidia-sinks-7-delayed-10-143400075.html)).
  - This 10-Q carries the guarantee, commitment and customer-concentration detail used for tripwires 3, 4, 8 and 9.
- **OpenAI demand signal:** About $50B of annualized revenue at end-November, roughly 20% below its internal Q4 target (WSJ via [Invezz 12/4](https://invezz.com/news/2026/12/04/openais-revenue-miss-exposes-a-750-billion-leap-of-faith/)). This report coincided with the Oracle CDS record. **No commitment cut, deferral or renegotiation has been reported.**
- **Nvidia $500B financing platforms** (Apollo, BlackRock, Blackstone, Brookfield, GS, KKR): no first deal found. **They remain MOUs.**
- **Unwind missed in earlier logs:** On 11/12, Nebius disclosed that roughly half of the up-to-$19.4B Microsoft Vineland (NJ) capacity has slipped to Q2-2027. The contract lets Microsoft terminate affected service after a grace period ([TechCrunch 11/12](https://techcrunch.com/2026/11/12/nebius-tests-the-neocloud-playbook-with-40-billion-in-planned-spending/); secondary). This is a deferral, but it falls outside this week, so it is logged now.
- **No update found** on Lambda/Anthropic ($34.9B, still terminable), Project Jupiter force majeure, or the Nvidia/OpenAI Ohio guarantee.

## C. Tripwire check
| # | Status |
|---|---|
| 1 Neocloud & Oracle credit stress | **FIRED (continuing).** The CRWV 2030 notes are +285bp vs the earliest logged value (9/30, a 10-week window), though −153bp WoW. **Oracle leg not fired:** the CDS is +29bp (384.87 vs 356, 1-week window, threshold 50), the benchmark spread is +33bp (threshold 75), and Oracle is still IG. Unattributed CDS prints of 400–420bp would bring the CDS close to or over the 50bp line |
| 2 Refinancing failure | Not fired. The CRWV equity is placed, and the DDTL is oversubscribed but unsigned. The APLD notes priced, at full size |
| 3 NVDA DSO | **Fired (carried from 2026Q3).** No new quarter |
| 4 Revenue quality / disclosure | **Not fired; watch.** The 10-Q is late, with material weaknesses, but no reduction in granularity yet. Re-check when it is filed |
| 5 Depreciation extension | Not fired. No change found |
| 6 Capex guidance cut | Not fired. No MSFT/GOOGL/META/AMZN guidance change found |
| 7 Commitment unwind | No new event this week. The Nebius/MSFT Vineland deferral (11/12) is logged late |
| 8 Off-balance-sheet growth | Not fired. The platforms are still MOUs |
| 9 NVDA impairment | No new event |

**Data limits:**
- Direct FINRA TRACE was unreachable. Bond prices come from Bond Terminal, and I recomputed each yield from its price.
- The 11/28 short-interest settlement was not yet published at run time.
