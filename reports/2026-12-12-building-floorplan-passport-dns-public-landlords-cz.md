# Decision report: Building floor-plan and passport service for public landlords (JMK DNS "pokročilý pasport budov")
Date: 2026-12-12 | Category: b2b-services (B2G) | Screen score 57 | Final score 53.5 (reshaped private/SVJ variant 59) | Verdict: PASS (variant borderline, Low confidence) | Confidence: Medium
Capital: subcontract route about 30-60k CZK (1.2-2.5k EUR); own-hardware route about 5-7k EUR; working capital 20-50k CZK per call-off. Hours/week: 8-12 (spiky) on subcontract route. FX 1 EUR = 24.3 CZK [estimate].
Legal items are a research summary, not legal advice.

## Why in 5 lines
1. Demand is real and verified on TED: JMK DNS (ceiling 15M CZK) has 18 awards, about 9.49M CZK, median about 502k CZK per call-off; Zlínský kraj and Hodonín buy the same service.
2. Price-led market, about 5 repeat SME winners (Visual Systems about 8 of 18). Criteria price 70% + days on site 30%; 2-6 bids per call-off.
3. Margin unresolved: supply analyst assumes about 55 CZK/m2 (67% gross margin); competition analyst implies 10-30 CZK/m2 for large campuses (about 10% margin). Areas per call-off unknown.
4. A newcomer without references probably cannot qualify alone (ZZVZ §79); entry is as subcontractor. Owner has no geodesy/CAD skills; AZI/trade-licence scope open. Buyers are in Brno.
5. Pie shrinking: about 5.5M CZK left in the JMK DNS (to 2027-12-31); realistic 1-2 wins in 2027.

## Score breakdown
| Criterion | Wt | Score | Weighted |
|---|---|---|---|
| Demand and market size | 20 | 6 | 12.0 |
| Unit economics and margin | 20 | 5 | 10.0 |
| Competition and barriers | 15 | 5 | 7.5 |
| Capital required | 10 | 8 | 8.0 |
| Part-time feasibility | 10 | 4 | 4.0 |
| Regulatory burden | 10 | 4 | 4.0 |
| Supply availability | 5 | 3 | 1.5 |
| Scalability / optionality | 5 | 6 | 3.0 |
| Fit with existing s.r.o. | 5 | 7 | 3.5 |
| **Total** | 100 | | **53.5** |

## Concept, why now
2D plans linked to a room table (room code, area, category, type) from LiDAR/360 capture, per KS-003 level II; automate point cloud to plan to room-code DB with CAFM (EMA+) import. BIM law 330/2025 applies to public bodies from 2027-01-01 [per legal analyst summary, unverified]. Verified demand is in JMK and Zlín, not Prague; no Prague passport tender found on TED (NEN/Registr smluv not verified).

## Competition and public-contract channel
JMK DNS awards (TED API, 2026-12-12): notices 26920-2025, 117451-2025, 717300-2025, 35156-2026, 473497-2026, 727316-2026; 18 awards 154,840-875,000 CZK, total about 9.49M (63% of 15M ceiling); call-off 08 estimated 940,000, awarded 597,000 (36% under) [sourced: https://zakazky.krajbezkorupce.cz/contract_display_41593.html]. Other: Zlínský kraj 224569-2025 3.989M and 449556-2026 2.876M (MDP GEO); Hodonín 517338-2025 5.39M (MDP GEO).
Winners: Visual Systems (2019, Praha 1), MDP GEO (2000, Luhačovice), Intellmaps (2017), Hrdlička (geodesy group), PANOPRO (2019, Třinec).
Private prices [sourced: https://digistav.cz/cenik, 2026-12-12]: apartment building 600 m2 42,900 CZK (about 71/m2), 1,200 m2 74,900 (about 62), 2,500 m2 139,900 (about 56); office 1,000 m2 64,900, 2,000 m2 119,900 (about 60); hall 1,000 m2 49,900; production hall 2,000 m2 84,900 (about 42). VisionPlan 70-110k CZK for 1,200 m2. Matterport partner BIM 12/18/30 CZK/m2. VAT status not stated.
Public-contract lens: classification Primary as written; realistically Subcontract only for a newcomer. NEN, VVZ, Registr smluv not verified. DNS open to new suppliers to 2027-12-31 per E-ZAK page (judge could not re-load page; unverified); admission no fee, 10 working days (ZZVZ §138-140a); DNS qualification documents NOT read.
Barrier: Medium private, Medium-High public.

## Supply
KS-003 level II = 2D drawings + room table; hybrid point cloud/360 recommended; level III BIM/IFC [sourced: koncepcebim.gov.cz KS-003, 31 Mar 2025]. Úřad vlády template asks geodetic tie S-JTSK, ČSN 01 3410 class I (mxy <= 0.04 m), DWG; JMK requirement unknown.
Hardware: Matterport Pro3 114,829 CZK incl. VAT [sourced: https://www.zbozi.cz/vyrobek/matterport-pro3/, 2026-12-12] + about 5.5k CZK/mo subscription; Leica BLK360 about 21,000 EUR excl. VAT (out of budget); Insta360 not survey grade. AutoCAD LT 14,508 CZK/yr. CAD freelancer about 450-700 CZK/h [estimate]; authorised geodet 900-1,500 CZK/h [estimate].
Per 1,000 m2 (3 floors): about 35 h; cash cost 12.7k / 18.2k / 35k CZK; revenue 30k / 55k / 80k [estimate]. Anchor: SPŠ stavební České Budějovice 2022 total 355,550 CZK, m2 unknown [sourced: smlouvy.gov.cz/smlouva/soubor/23788175].

## Legal (rating HIGH, not prohibitive)
Zákon 200/1994: surveying only by qualified persons; §12 results for cadastre/state map/DTM/construction verified by AZI (master's + 5 yrs + exam). Vázaná živnost "Výkon zeměměřických činností". OPEN: whether interior floor plans/room codes fall under either. Zákon 330/2025 effective 2027-01-01 for public bodies. ZZVZ §74/77/79/85, DNS §138-140a; small-scale services limit 3M CZK. Entity: VAT-payer s.r.o. Drone Specific category needs ÚCL authorisation (4,000 CZK). GDPR/security for hospitals and schools. Lawyer/accountant verification required.

## First-year sketch (subcontract route)
| | Low | Base | High |
|---|---|---|---|
| Wins year 1 (at 500k CZK) | 0-1 | 1-2 | 3-4 + private |
| Revenue CZK | 0-300k | 500k-1M | 1.8-2.4M |
| Gross margin | 10% | 30% | 40% |
| Year-1 result CZK | -60 to -80k | 70-220k | 640-880k |
| Steady monthly profit | negative | 6-18k CZK | 50-70k CZK |
| Cash needed | about 100k CZK | about 150k CZK | about 250k CZK |
Fixed costs about 6.7k CZK/month [estimate]. Break-even about 0.5 wins/year; month 6-12 base. Most sensitive: area per call-off (20 vs 60 CZK/m2 moves margin 10% to 67%), newcomer win rate, subcontractor rate.

## Top risks
1. Qualification/reference gate. 2. Margin squeeze (price 70%). 3. AZI/licence scope. 4. Pie closing (DNS ends 2027-12-31). 5. Owner capacity, Brno distance, 90% payment after partial acceptance.

## What would change the verdict
Up: references not needed or subcontractor's count; 50+ CZK/m2; partner takes 60-70% of work; a repeated Prague owner tender on NEN. Down: AZI-signed output required; winning bids at or below 20 CZK/m2; subcontract quotes above 70% of price.

## 30-day validation plan (under 5,000 CZK)
Week 1: obtain DNS documents (E-ZAK registration, free, or call JMK), read qualification and call-off template; list m2/price/winner for the 18 awards; check smlouvy.gov.cz for DNS contracts. Week 2: quotes from 3 CAD/geodesy firms (GEFOS for scanner rental; Visual Systems/PANOPRO as partners); ask a geodet whether interior plans need AZI. Week 3: search NEN/Registr smluv for Prague passport tenders; phone 10 SVJ/property managers at 45-60 CZK/m2. Week 4: recompute margin; GO only if references not a barrier or borrowable, CZK/m2 >= 40, partner accepts 60-70% of cost, and >= 3 of 10 private contacts want a quote. No hardware spend before then.

## Variants
A. As designed (public DNS first, subcontract): 53.5, Pass.
B. Reshaped: private/commercial scan-to-room-database for Prague SVJ, property managers, offices; public work only as subcontractor: 59 (borderline Pass, Low confidence; Investigate only if week-3 test shows paying interest).
C. Pure subcontractor to incumbents: lowest risk, thin margin, no score above A.

## Data gaps and sources
Gaps: DNS qualification terms; m2 per call-off; 2 cancelled call-offs; competitor financials; NEN/VVZ/Registr smluv; KS-003 text confirmed by legal analyst; authorised geodet rates; scanner rental. Judge spot-check: TED notice 26920-2025 (Jihomoravský kraj, 15M CZK, 2025-01-15) confirmed; 240189-2024 earlier notice for same ceiling; E-ZAK page and 473497-2026 not re-verified.
Sources: TED API https://api.ted.europa.eu/v3/notices/search; https://zakazky.krajbezkorupce.cz/dns_display_42.html; https://digistav.cz/cenik; https://www.visionplan.cz/pasport-stavby-co-musi-obsahovat-cena-a-jak-na-to/; https://www.zakonyprolidi.cz/cs/1994-200; https://www.zakonyprolidi.cz/cs/2016-134; KS-003 PDF on koncepcebim.gov.cz; https://www.zbozi.cz/vyrobek/matterport-pro3/.
