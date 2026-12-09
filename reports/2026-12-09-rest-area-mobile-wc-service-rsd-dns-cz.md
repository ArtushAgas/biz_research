# Mobile-WC rental and rest-area WC service for ŘSD / MoD / regional buyers (CZ)
Date: 2026-12-09 | Category: local-physical (B2G service) | Screen 46 | **Score 39.5/100 (best reshaped asset-light variant 47)** | **Verdict: PASS** | Confidence: Medium-Low
Taken as the weekly deep dive (screen 46, below gate 55). Research summary, not legal advice.

## Idea
Join the ŘSD dynamic purchasing system (DNS/DPS) "Mobilní WC, provoz hygienického zázemí" (TED 302693-2026) and bid small regional call-offs for mobile-WC rental/servicing and cleaning of fixed rest-area WC buildings, using the owner's cleaning crew; disposal of septic content subcontracted or in-house.

## Verdict banner
PASS as briefed (39.5). Reshaped asset-light variant (fixed-WC cleaning lots + call-offs, disposal subcontracted, capex ~5k EUR) 47: still below Investigate. Go only if all four hold: DPS open to new suppliers without references; call-offs biweekly or less frequent; disposal partner confirmed; margin >= 20%.

## Resolved facts (TED API, 2026-12-09)
- 302693-2026 = contract notice (restricted, published 2026-05-04), DPS lot, CPV 90900000/90910000/50760000, est. 159M CZK ceiling [sourced: https://ted.europa.eu/en/notice/302693-2026]. Ceiling, not demand. Deadline field 2024-03-22 looks inherited; whether new suppliers can still join is UNVERIFIED (NEN).
- 808208-2026 = award notice of one call-off (2026-11-20), winner JOHNNY SERVIS, reported 62,100 CZK, 1 bid [sourced: https://ted.europa.eu/en/notice/808208-2026]. The scout's reading as the DNS itself was wrong.
- ŘSD call-offs sample (n=50 since 2024): median ~186k CZK, ~12M CZK/yr, 2-3 bids, winners 20-50% below estimate; JOHNNY SERVIS, Juta Agency, WC Servis won 49/50 [sourced: TED API queries, 2026-12-09].
- MoD framework up to 100M CZK incl. VAT 2025-2028, sole bidder JOHNNY SERVIS; requires hot-water trailer units with 6 m3 tank, so cabin-only fleets do not qualify [sourced: ekonomickydenik.cz; smlouvy.gov.cz].

## Score breakdown (score/10 -> weighted points; reshaped in brackets)
| Criterion | As briefed | Reshaped |
|---|---|---|
| Demand | 5 -> 10.0 | 4 -> 8.0 |
| Unit economics | 3 -> 6.0 | 4 -> 8.0 |
| Competition | 3 -> 4.5 | 3 -> 4.5 |
| Capital | 5 -> 5.0 | 8 -> 8.0 |
| Part-time | 5 -> 5.0 | 6 -> 6.0 |
| Regulatory | 3 -> 3.0 | 5 -> 5.0 |
| Supply | 3 -> 1.5 | 5 -> 2.5 |
| Scalability | 3 -> 1.5 | 3 -> 1.5 |
| Fit | 6 -> 3.0 | 7 -> 3.5 |
| **Total** | **39.5** | **47** |

## Unit economics (24.5 CZK/EUR [estimate])
- Revenue anchor ~2,160 CZK/cabin-month (JMK award 829,440 CZK / 32 WC / 12 months, ex VAT assumed) [sourced: TED 731013-2026]. Toi Toi event price 1,500-1,900 CZK/cabin/event [sourced: ceskyorientak.cz Toi Toi 2026 list].
- Cost per cabin-month [estimate]: weekly service ~2,390 (margin ~-11%), biweekly ~1,570 (margin ~+27%).
- Fleet variant: ~40 cabins + tanker ~82k EUR with no contract secured; payback 7+ years base case.
- Asset-light variant (capex ~5k EUR): low -3k EUR yr 1; base 3-4 call-offs, ~600k CZK revenue, ~+2k EUR (~170 EUR/month); high 8 call-offs, ~1.5M CZK, ~+12k EUR (~1,000 EUR/month). 25k CZK/month needs ~7-10 call-offs a year. Hours 10-15/week, mostly crew.

## Legal / regulatory (HIGH; MEDIUM if disposal fully subcontracted)
Septic content is waste 20 03 04 (Act 541/2020): carrier/collector/facility status open, fines up to 10M CZK; ADR for chemical-toilet waste unverified; ČOV acceptance unverified; DNS qualification (references, turnover, insurance) unverified. Recommended entity: the VAT-payer s.r.o. State customers, recoverable input VAT. Flag for lawyer/accountant verification.

## Public-contract lens
Secondary channel, real but low scale and price-only. NEN not verified (cloud run); TED and smlouvy.gov.cz read. No upward score effect.

## 30-day validation plan
1. Read NEN/ŘSD DPS documents: admission status, qualification, references, insurance.
2. Pull ~20 recent call-off specs: service frequency, number of WC, price.
3. 3 cabin-maker quotes, 2 septic hauler quotes incl. ČOV fees.
4. Short consult with a waste-law lawyer (carrier status, ADR, subcontracting).
Stop if DPS is closed, frequency is >= 2/week, or margin < 20%.

## Data gaps
NEN unverified; DPS admission and qualification; winning unit prices (redacted annexes); cabin wholesale and ČOV fees; private/event market size; Hykro/Event Solution/České mobilní toalety prices.

## Sources
TED 302693-2026, 808208-2026, 731013-2026, 759654-2025; ekonomickydenik.cz MoD article; smlouvy.gov.cz MoD annexes; hlidacstatu.cz/subjekt/47538856; ceskyorientak.cz Toi Toi 2026 price list; zakonyprolidi.cz 2020-541 and 2016-134; MŽP cesspool guidance; tipcars.com tanker; machineseeker listings.
