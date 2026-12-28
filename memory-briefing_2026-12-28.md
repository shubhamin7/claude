# Memory market briefing: week of 2026-12-28

**Bottom line:** The exit trigger has not fired, but the thesis weakened this week. TrendForce cut its 2027 demand forecasts and now expects a mild NAND oversupply, and DDR5 spot has fallen below the last published contract price.

## Prices: this week vs last week (WoW) and vs 4 weeks ago (MoM)

| Series | This week | Last week (12-21 row) | WoW | 4 wks ago (11-30 row) | MoM | Source |
|---|---|---|---|---|---|---|
| DDR5 16Gb contract | NA | NA | n/a | NA | n/a | December not published yet |
| DDR5 16Gb (2Gx8) spot | $49.167 (12-24) | $51.333 (12-18) | **−4.22%** | $60.333 (11-27) | **−18.51%** | [TrendForce](https://www.trendforce.com/price) |
| DDR4 contract | NA | NA | n/a | NA | n/a | December not published yet |
| NAND 512Gb TLC contract | NA | NA | n/a | NA | n/a | No free price found |
| NAND 512Gb TLC wafer spot | $9.236 (12-21) | $9.375 (12-14) | **−1.48%** | $13.786 | **−33.00%** | [TrendForce 12-23][tf-spot] |
| *Ref:* DDR4 8Gb 3200 spot | $38.10 (12-24) | $39.00 | −2.31% | $42.714 | −10.80% | [TrendForce](https://www.trendforce.com/price) |
| *Ref:* CFM DRAM index | 4448 (12-22) | 4448 | 0.00% | 4483 | −0.78% | [CFM][cfm] |
| *Ref:* CFM NAND index | 2435 (12-22) | 2459 | −0.98% | 2672 | −8.87% | [CFM][cfm] |
| *Ref:* CFM DDR5 SODIMM 16GB | $235 | $235 | 0.00% | $245 | −4.08% | [CFM][cfm] |
| *Ref:* DDR5 RDIMM 32GB spot | $1,235 (12-21) | $1,320 (12-14) | −6.44% | not logged | n/a | [SEDaily 12-22][sed-ddr5] |

Prior-period figures come from `memory-price-log.csv`.

**No contract price was published this week for any tracked SKU**, so those columns are NA. The last published figures, for November, are:

| SKU | November contract | Change vs October | Source |
|---|---|---|---|
| DDR5 16Gb | $51 | +2.0% (from $50) | TrendForce via [Newspim][newspim] and [SEDaily][sed-ddr5] |
| DDR4 8Gb | $28.00 | +1.8% | [Edaily][edaily] |
| 128Gb MLC NAND (not the tracked 512Gb TLC) | $28.20 | −8.0% | [Edaily][edaily] |

**Correction to earlier briefings:** they said no contract prices were available for free after 30 September. Some are, with a lag. The old log rows have not been changed.

## Key supply/demand developments

- **TrendForce cut its 2027 DRAM and NAND demand forecasts (12-21).** It cites US export rules squeezing cloud-provider cash flow, Chinese order cuts and weak consumer demand. DRAM undersupply eases, NAND moves to mild oversupply, and NAND contract prices fall step by step from 1H27. ([TrendForce][tf-2027]) It also lowered 2027 AI server shipment growth to 28–29%. ([TrendForce 12-23][tf-ai])
- **1Q27 contract momentum is slowing (12-23).** PC and server DRAM rise only slightly. NAND falls in every category except enterprise SSD, which is flat, and wafers fall most. ([TrendForce][tf-1q27])
- **DDR5 spot is about 3.6% below November's $51 contract price.** At the end of October it was $61.50 against a $50 contract. NAND wafers show early signs of bottoming, but on weak volume. ([Newspim][newspim], [TrendForce][tf-spot])
- **Long-term contracts are the main counterweight.** Samsung and SK hynix have reportedly extended maximum terms from five to seven years. Samsung has up to 70% of capacity committed through 2030, and SK hynix more than 50% for 2027–28. The seven-year terms rest on industry sources, and contracts renew annually. ([SEDaily 12-23][sed-lta]) Omdia still forecasts 2027 DRAM average prices up 40.9%. ([SEDaily][sed-ddr5])
- **HBM remains sold out for 2027.** ([TrendForce bulletin 12-23][tf-bull]) SK hynix began HBM4E mass production on 12-27, per press reports. ([Wccftech][hbm4e]) TrendForce expects Samsung to lead 2027 HBM revenue at 40%, against 32% for SK hynix and 23% for Micron. ([TrendForce 12-24][tf-hbm]) No new wafer-allocation figure was found this week.

**Date to watch, 12-31:** US equipment licences for Samsung's Xi'an and SK hynix's Wuxi and Dalian fabs expire, and 2027 renewals were unconfirmed as of 12-22. A lapse could restrict supply. ([Korea Times][kt])

## Exit trigger (greenfield DRAM/NAND fab commissioning): **NO**

No new groundbreaking, commissioning or credible rumor was found for 12-21 to 12-28.

- **False alarm:** a 30 November report said SK hynix would start a DRAM fab in Ohio in December. The company [denied it in a 1 December filing](https://theinference.org/article/sk-hynix-denies-pursuing-a-2026-ohio-dram-fab-in-sec-filing).
- **February 2027, DRAM:** SK hynix's first Yongin cleanroom is due to open. ([Korea Herald 12-21](https://www.koreaherald.com/article/10976134)) This is the nearest event that could meet your trigger.
- **February 2027, NAND:** SK hynix's M17 fab in Cheongju is due to [break ground](https://convergedigest.com/sk-hynix-38-billion-ai-memory-fabs-yongin-cheongju/), with operations in [1H 2029][tf-capex].
- **Mid-2027, DRAM:** Samsung is considering moving P5 tool installation up to May–June 2027; not final. ([NeoTeo 12-08](https://www.neoteo.com/en/samsung-and-sk-hynix-equipment-orders-what-the-korean-fab-reports-show))

## Thesis check

This week's data **weakens** the thesis, mainly for NAND. The two supply pillars still hold: HBM is sold out and absorbing wafers, and no greenfield NAND output from a major player is scheduled before 2H28 (Micron's Singapore fab, under construction since [January 2026](https://www.blocksandfiles.com/flash/2026/08/28/sandisk-and-kioxia-have-yen-for-new-nand-fabs/5293245); the 2H28 date is from the 12-14 log row). But TrendForce now expects NAND oversupply in 2027 anyway, because demand is falling short while suppliers keep adding capacity. The absence of new NAND fabs is therefore no longer enough to keep NAND tight, and your fab-commissioning trigger would not catch a downturn that starts with demand. DRAM is stronger: contract prices are still forecast to rise in 1Q27, and long-term contracts cover much of the output. Even so, spot below contract removes a source of upward pressure on contract prices. December fixed prices, due around month-end, and the 1Q27 settlements are the next real test. A flat or lower DDR5 contract price would mean the weakness has spread beyond spot.

[tf-spot]: https://www.trendforce.com/news/2026/12/23/insights-memory-spot-price-update-dram-selling-pressure-mounts-as-ddr5-2gx8-prices-slide-16-since-early-december
[cfm]: https://www.chinaflashmarket.com/price/ddroem
[sed-ddr5]: https://en.sedaily.com/business/2026/12/22/ddr5-spot-prices-slide-17-percent-in-two-months-falling
[newspim]: https://www.newspim.com/news/view/20261221000541
[edaily]: https://en.edaily.co.kr/news/eda202612015613/
[tf-2027]: https://www.trendforce.com/research/download/RP261218KL
[tf-ai]: https://www.trendforce.com/presscenter/news/20261223-13370.html
[tf-1q27]: https://www.trendforce.com/research/download/RP261223FW
[tf-bull]: https://www.trendforce.com/research/download/RP261223GF
[tf-hbm]: https://www.trendforce.com/presscenter/news/20261224-13372.html
[hbm4e]: https://wccftech.com/sk-hynix-hbm4e-memory-enters-mass-production-8-hi-16-gbps
[sed-lta]: https://en.sedaily.com/business/2026/12/23/samsung-sk-hynix-extend-memory-supply-contracts-to-seven
[kt]: https://www.koreatimes.co.kr/business/tech-science/20261222/samsung-sk-hynix-face-tougher-fight-to-sustain-china-operations
[tf-capex]: https://www.trendforce.com/news/2026/12/14/news-korean-giants-turn-cautious-on-nand-capex-samsung-reportedly-sees-limited-wafer-expansion-for-18-24-months
