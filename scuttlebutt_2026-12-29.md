# Scuttlebutt & Signal Brief: 2026-12-29 (Tuesday)

**Window:** 24 hours, Mon Dec 28 ~16:30 ET to Tue Dec 29 ~16:30 ET.
**Tags:** **[IN]** = dated inside the window. **[EDGE]** = broke Dec 26–28 before the window opened, included because it is driving today's tape. **[CONTEXT]** = older, needed to read today's news.
**Sourcing:** "Opened" = I read the page via a fetch-and-summarize tool. "Search summary" = seen only in search results. No quotes are reproduced from pages I did not open.

## What actually matters today

- **NAND pricing has turned; DRAM is slowing.** TrendForce (Dec 29) forecasts 1Q27 NAND contract prices **down 3–8% QoQ**, against the 0–5% decline it forecast in November. Conventional DRAM is still **up 3–8%**. Enterprise SSD is only flat, versus the +23–28% it forecast for 4Q26. Clearly negative for SNDK, mixed for MU.
- **The Pentagon removed CXMT from its Chinese military companies list.** MU closed down 4.5% at $712.35. The basis is procedural, relisting is possible, and the removal adds no capacity. **YMTC was not removed**, despite some coverage saying so.
- **No greenfield commissioning found, so no exit trigger tripped, but the dates are close.** SK hynix's Yongin cleanroom is due February 2027. Micron's Idaho ID1 has had its first tool move-in, with first wafers due mid-2027. YMTC's Wuhan Fab 3 is reported to come online in 2027.
- **Two policy dates this week.** US approvals for Samsung's and SK hynix's China fabs **expire Dec 31**, with no 2027 renewal reported. The Export Controls Modernization Act becomes law around **Jan 1**. China has threatened countermeasures but announced none that I found.
- **Alphabet filed a material-cybersecurity 8-K:** code for two Gemini 4 models was stolen Dec 24–25. Whether model weights were taken is undisclosed. GOOGL closed down 1.6%.

**AI capex:** no new hyperscaler capex guidance found in the window.

## Closing prices, Dec 29
| MU | SNDK | NVDA | GOOGL | MRVL | BE | DELL | GCT |
|---|---|---|---|---|---|---|---|
| $712.35 (-4.5%) | $86.52 (-1.4%) | $140.11 (-1.2%) | $285.55 (-1.6%) | $159.62 (-1.4%) | $208.51 (-2.6%) | $357.18 (-0.1%) | $64.30 (+1.8%) |

Source: StockAnalysis ticker pages (opened). **SNDK split 8-for-1 on Nov 19–20**, so divide the pre-split targets in the Sep 28 brief by 8 (e.g. $2,400 = $300).

## Cross-cutting: memory pricing and capacity (MU, SNDK)

1. **TrendForce 1Q27 contract price forecast.** Dec 29 **[IN]** | *Supply chain* | [TrendForce](https://www.trendforce.com/presscenter/news/20261229-13376.html) (opened)

   | Category | 1Q27 QoQ |
   |---|---|
   | Conventional DRAM | +3–8% |
   | Server DRAM | Up; some customers capped by long-term agreements |
   | PC and graphics DRAM | Marginal increase |
   | Consumer DRAM | Roughly flat |
   | NAND overall | -3–8% |
   | Enterprise SSD | Flat, the only NAND category holding |
   | Client SSD, eMMC/UFS | Down |
   | NAND wafers | Steepest NAND decline |

   TrendForce says US limits on remote compute access cut server buying by Chinese cloud firms and overseas neoclouds. It lowered RDIMM procurement forecasts and 2027 enterprise SSD demand. DRAM suppliers plan to redirect China allocations to North America **or hold them in inventory**, which is worth tracking.

2. **Samsung and SK hynix to convert NAND lines rather than add capacity in 2027.** Dec 29 **[IN]** | *Supply chain* | [BigGo Finance](https://finance.biggo.com/news/02562aa4-002a-4582-b2ce-2288c6062f0b) (opened; unnamed sources, purchase orders not yet issued)
   Samsung: V9 at Xi'an X2, then Pyeongtaek P2/P3, about 70–80K wafers/month in total. SK hynix: V10 at Cheongju M15, about 20K wafers/month. This limits new wafer capacity, but conversions still raise bit output. The same report puts YMTC at 160–170K wafers/month, passing 200K in 2027 with **Wuhan Fab 3**. It also cites Omdia forecasting 2027 HBM prices up 50–90%.

3. **China fab approvals expire Dec 31.** Published Dec 28, 21:22 ET **[IN]** | *Regulatory* | [Tech Times](https://www.techtimes.com/articles/333086/20261228/trump-wont-sign-chip-export-law-samsung-sk-hynix-china-fab-licenses-expire-day-before-it-starts.htm) (opened)
   Covers Samsung Xi'an (NAND) and SK hynix Wuxi (DRAM) and Dalian (NAND). No 2027 approval had been publicly reported as of Monday afternoon. TrendForce estimates cited there put China at 30–35% of Samsung's NAND output and 40–45% of SK hynix's in 2025. My read: a lapse would tighten NAND supply and help SNDK/MU. Last year's licenses arrived on Dec 30, so a late renewal is plausible.

4. **SK hynix starts HBM4E mass production early.** Announced Dec 26 **[EDGE]** | *Competitive* | [StockAnalysis](https://stockanalysis.com/news/sk-hynix-hbm4e-mass-production/) (opened)
   8-high 32GB stacks, ahead of Samsung's reported March 2027 start. An Omdia analyst says output looks aimed at samples, not volume. A competitive marker for MU's HBM position, **not** a fab commissioning.

### Greenfield tracker (thesis exit trigger): NOT TRIPPED
| Site | Latest status found |
|---|---|
| SK hynix Yongin Y1 | Cleanroom opening and phased tool deliveries from **Feb 2027** (search summary) |
| Micron Idaho ID1 | First tool move-in done; first wafers **mid-2027** ([Micron FQ1 deck](https://s25.q4cdn.com/621799436/files/doc_financials/2027/q1/Q1-27-Earnings-Deck.pdf), search summary) |
| Micron Idaho ID2 / New York | Cleanroom late 2028 / first wafers 2030 (search summary) |
| Samsung P5 | Sources conflict: tool move-in review for Q2 2027, full-scale HBM output in 2028 (search summary) |
| Kioxia/SanDisk Kitakami Fab 2 | Already in production **[CONTEXT]** ([Yahoo, Dec 10](https://finance.yahoo.com/markets/stocks/articles/more-competition-mu-sndk-skhy-091358125.html)) |
| YMTC Wuhan Fab 3 | Reported online in 2027; four further Wuhan fabs reportedly planned |

**Decision to make now:** whether "commissioning" means tool move-in, cleanroom opening, first wafer or volume output. ID1 has already passed the first of these.

## Micron (MU)

1. **Pentagon removes CXMT from the Section 1260H list.** Filed Dec 28, published Dec 29 **[IN]** | *Regulatory / Competitive* | [Tech Times](https://www.techtimes.com/articles/333087/20261228/pentagon-drops-chinese-chipmaker-cxmt-military-list-federal-chip-ban-still-names-it.htm), [Motley Fool](https://fool.com/investing/2026/12/29/the-pentagon-just-took-micron-s-biggest-chinese-rival-off-its-military-list-here-s-what-worries-me-more-about-micron-stock) (both opened)
   The notice relies on the D.C. Circuit's due-process ruling in Hesai's case, not a finding on CXMT's military ties. The listing never barred private US firms from buying CXMT chips. A separate federal procurement ban still starts in December 2027. Counterpoint sees CXMT capacity rising from about 320K to 420K wafers/month in 2027, an estimate made before the new export controls.
2. **Price-target cuts are being recirculated, not new.** *Analyst actions* **[CONTEXT]** Today's [FX Leaders](https://www.fxleaders.com/news/2026/12/29/wall-street-cuts-microns-price-targets-as-chinese-memory-rival-gains-ground/) piece (opened) bundles mid-December calls:

   | Bank | Prior | New | Rating | Thesis | Date |
   |---|---|---|---|---|---|
   | Morgan Stanley (Moore) | $1,080 | $1,000 | Overweight | Weak consumer demand; data center still the driver | [Dec 18](https://www.tikr.com/blog/micron-is-down-37-from-its-june-high-morgan-stanley-still-sees-1000) |
   | Wells Fargo (Quatrochi) | $1,400 | $860 | Cut to Equal Weight | Rising supply, limited catalysts | Dec 17 (search summary) |
   | BNP Paribas (Ackerman) | $1,700 | $775 | Cut to Neutral | Supply/demand balance by mid-2027, a year earlier than before | Nov 24 (search summary) |

   FX Leaders also lists cuts from Argus, TD Cowen and Freedom Broker (Buy ratings kept) without figures; I could not establish their dates.
3. **Form 144: MaryAnn Wright, 5,000 shares, about $3.9M.** Filed Dec 29, 15:54 ET **[IN]** | *Insider* | [Stock Titan](https://www.stocktitan.net/sec-filings/MU/) (opened)
   Described as an amendment to sales first reported for Dec 21–23. The page labels Wright a "10% stockholder", which is implausible for this size; Wright is a Micron director as far as I know (not verified today). Small and likely routine.

## SanDisk (SNDK)

1. **The TrendForce NAND forecast above is the key item.** **[IN]** Enterprise SSD holding flat is the main offset; consumer and wafer exposure is where prices are falling. My read: long-term agreements are the thing to test on the next call.
2. **No company announcement, 8-K or new bank target change found in the window.** **[CONTEXT]** Latest found: Wells Fargo to $100 from $163, Equal Weight, on fiscal 2028 margin doubts ([TIKR, Dec 17](https://www.tikr.com/blog/wells-fargo-just-cut-its-sandisk-target-from-163-to-100), opened).

## Alphabet (GOOGL)

1. **8-K, Item 1.05: Gemini code stolen.** Filed Dec 29, about 09:24 ET **[IN]** | *Corporate / Legal* | [CNBC](https://www.cnbc.com/2026/12/29/google-says-attacker-stole-code-of-gemini-ai-models-in-cyber-breach.html) (opened), [8-K](https://www.sec.gov/Archives/edgar/data/0001652044/000165204426000091/goog-20261224.htm) (filing confirmed on EDGAR; text not opened)
   An attacker used a vulnerability involving an employee credential to copy code for Gemini 4 Hydrogen and Gemini 4 Carbon from a cloud test environment. Google reports no model tampering, insider involvement or access to customer, user or training data, and no sign that unreleased models were reached. The volume taken and whether it included weights are not disclosed.
2. **Pichai among tech CEOs called to a House AI hearing on Feb 9.** Dec 29 **[IN]** | *Regulatory* | [StockAnalysis feed](https://stockanalysis.com/stocks/googl/) (headline only). Low near-term materiality.

## Nvidia (NVDA)

1. **Export Controls Modernization Act to become law unsigned.** Trump's post Dec 27 **[EDGE]** | *Regulatory* | [CNBC](https://www.cnbc.com/2026/12/27/trump-chip-export-control-bill.html) (opened)
   Bars Blackwell sales to China, requires location verification on exported chips, raises penalties and requires notice to Congress on certain China approvals. China was about 9% of revenue last fiscal year ([Investing.com](https://uk.investing.com/news/stock-market-news/why-is-nvidia-stock-sliding-today-93CH-5052760)). Nvidia had already reportedly halted four China-compliant chips in mid-December.
2. **Singapore charges former customer Megaspeed.** Dec 28 **[EDGE]** | *Legal* | [CNBC](https://www.cnbc.com/2026/12/28/singapore-megaspeed-charges-nvidia-servers.html) (opened)
   Two counts over 576 H800 servers worth $161.84M: 512 Dell and 64 Asus. Megaspeed has denied diversion allegations in a separate US case. The NYT ran a further Megaspeed investigation around Dec 29 (headline only).
3. **Musk disputes special Nvidia pricing for SpaceX.** Dec 29 **[IN]** | *Demand* | [Tesla North](https://teslanorth.com/2026/12/29/musk-spacex-nvidia-same-price-vera-rubin-starmind/) (opened)
   He did not address the NYT's claims about rebates and faster delivery. The reported figure of about **$250B of SpaceX chip spending in 2027** is not a confirmed order. If right, it is a large customer-concentration issue.
4. **Two Form 4s, both gifts, not sales.** Filed Dec 28, after the close **[IN]** | *Insider* | [Stock Titan](https://www.stocktitan.net/sec-filings/NVDA/) (opened)
   Huang's trust gave 933,000 shares to his foundation and a donor-advised fund (Dec 22). Director Dawn Hudson gifted 35,000 (Dec 23). No signal.

## Marvell (MRVL)

1. **Lumentum deal is exposed to Chinese retaliation.** Dec 28 **[EDGE]** | *M&A / Regulatory* | [Yahoo Finance](https://finance.yahoo.com/markets/stocks/articles/marvell-falls-1-trump-lets-155123844.html) (opened)
   The roughly $115B all-stock deal still needs China's approval. Marvell would owe $3.2B if it is blocked, and its holders vote Feb 9. No new regulatory decision found. (The NIST post-quantum certification resurfacing today dates from Dec 22.)

## Bloom Energy (BE)

1. **Mizuho's Jordan Klein names BE top 2027 long.** Note dated Dec 24; recirculated Dec 28–29 **[EDGE]** | *Analyst actions* | [TipRanks](https://www.tipranks.com/news/mizuho-names-bloom-energy-be-its-top-stock-pick-for-2027-amid-early-nvidia-apple-and-micron-warning) (opened)
   Thesis: data center power demand and the largest upside potential. This is a sector-specialist pick; no target or rating change was given. Klein also expects **NVDA and MU to lag early in 2027**.
2. **SpaceX 4.3 GW fuel-cell plan remains unconfirmed.** **[CONTEXT]** It rests on a Texas air-permit filing reported Nov 30; no contract or permit decision found.

## No material developments
- **Dell (DELL):** no company news. The only new datapoint is that 512 of the servers in the Singapore case are Dell-made; Dell is not reported as charged.
- **GigaCloud (GCT):** no company news or short report found. Upcoming: Section 232 tariffs on upholstered furniture are scheduled to rise from 25% to 30%, and on cabinets and vanities from 25% to 50%, on **Jan 1** ([Livingston](https://www.livingstonintl.com/section-232-duties-delayed-on-upholstered-furniture-kitchen-cabinets-and-vanities-2/)). I found no further delay, but coverage of late-December changes was thin.

## Watch next
- **Dec 31:** Samsung/SK hynix China fab approvals
- **Jan 1:** export law and furniture tariffs take effect
- **Jan 10:** China's pause on wider rare-earth controls expires (search summary)
- **Late January:** hyperscaler Q4 reports and 2027 capex; SK hynix likely Jan 28
- **February:** Yongin cleanroom opening; Marvell vote Feb 9

## Coverage gaps
- EDGAR's filing index was checked for all eight names. Since Dec 24 it showed only the GOOGL 8-K, two NVDA Form 4s and the MU Form 144. SEC document pages blocked automated access, so filing contents come from secondary sources. 13D/13G filings made by outside holders may not be fully captured.
- Two Invezz articles on MU and SNDK were blocked. DigiTimes and SemiAnalysis were not searched directly.
- The stored prompt has notes for MSFT, META and VST, but they are not on the watchlist, so they were not covered.
