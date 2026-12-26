# ai-vykaz-vymer-takeoff-assistant-cz: Decision report (2026-12-26)

**SCORE 59/100 | VERDICT: Pass as scoped (borderline; reshaped gated variant ~64 = Investigate, Low confidence) | CAPEX: full build ~12k EUR (range 7-20k incl. legal); staged pilot under 1.5k EUR**
Confidence: Low to Medium. Every price checked is a foreign benchmark; no Czech willingness-to-pay, buyer-firm count, accuracy data or tender data found. FX: 1 EUR = 24.3 CZK, 1 USD = 22 CZK [estimate]. Prices ex-VAT. Hours/week: 15-20 while building (~4 months), then ~10-15 [estimate].
Idea: Czech AI quantity takeoff (výkaz výměr) SaaS; upload PDF drawings, get a reviewable XLSX bill of quantities. Category digital-saas. Screen score 56 (backlog B-016, C-005, C-023).

## Why in 5 lines
1. Product is real and price points plausible; no Czech-language AI PDF takeoff tool found (not proof). Czech construction output ~695 bn CZK in 2024 [sourced: https://csu.gov.cz/produkty/v-roce-2024-se-u-nas-prostavelo-temer-700-miliard, 2026-12-26].
2. The case rests on accuracy on messy Czech PDFs, which nobody has tested. If a human must re-check everything, value and margin vanish.
3. Autodesk Forma Takeoff is the real incumbent, sold in CZ via Graitec/Arkance, ~USD 1,250-1,290/user/year (~2,300 CZK/month) [sourced: https://www.g2.com/products/autodesk-forma-formerly-autodesk-construction-cloud/pricing, buildvisionai.com, 2026-12-26].
4. Break-even for the 1,000 EUR/month target needs ~40 paying users at 1,490 CZK; no evidence that many Czech small trades pay monthly; churn is easy (plain Excel output).
5. Capital is modest and legal burden manageable; a cheap gated pilot is the right next step, not a full build.

## Score breakdown
| Criterion (weight) | /10 | Points | Note |
|---|---|---|---|
| Demand and market size (20) | 5 | 10.0 | Large sector, but no Czech WTP, no firm count, no tender evidence |
| Unit economics (20) | 6 | 12.0 | ~55-75% gross margin with usage cap; CAC, churn, QA unknown |
| Competition and barriers (15) | 5 | 7.5 | CZ AI takeoff empty, but Forma sold locally, Kreo/Togal available, KROS/Callida/RTS can add AI |
| Capital (10) | 8 | 8.0 | ~12k EUR, staged pilot possible |
| Part-time feasibility (10) | 6 | 6.0 | Build 15-20 h/week; run 10-15 h/week |
| Regulatory burden (10) | 6 | 6.0 | No licence; medium: liability caps, DPA, ÚRS code licensing, drawing copyright |
| Supply availability (5) | 6 | 3.0 | LLM/PDF blocks exist; vendor dependence, AGPL traps |
| Scalability (5) | 7 | 3.5 | Expandable to SK/PL/DE, needs localisation |
| Fit with s.r.o. (5) | 7 | 3.5 | VAT status only: use the VAT-payer s.r.o. |
| **Total** | | **59.5 (59)** | Pass (<60) |

## Concept
A 20-40 sheet drawing set goes in; a reviewable XLSX comes out (items, quantities, units, link to source sheet/region). Draft with human review gate; not a guaranteed BoQ, not a tender soupis. Targets: joiners, electricians, HVAC, drywall, floors, windows, and building-materials merchants. Czech opening = Czech legends/vocabulary and Excel that fits KROS/euroCALC workflows, not price.

## Competition
| Tool | Price | CZK/month | Source |
|---|---|---|---|
| Togal Growth | USD 299/mo annual (some listings 199-249) | ~6,600 | [sourced: https://togal.ai/pricing via search, 2026-12-26] |
| Kreo Pro/Plus/Lite | USD 175/70/35 | ~3,850/1,540/770 | [sourced: fitgap, 2026-12] |
| Forma Takeoff | USD 1,250-1,290/yr or 185/mo | ~2,300-4,070 | [sourced: g2.com, buildvisionai.com, 2026-12-26] |
| Bluebeam | USD 260-590/yr | ~480-1,080 | [sourced: drawboard, 2026] |
| PlanSwift | ~USD 2,000/yr | ~3,700 | [aggregator, unverified] |
| KROS 4 Standart II, 3 lic. + ÚRS data | 60,576 CZK after 20% discount (75,720 list), ~20.2k/licence, undated | n/a | [sourced: https://smlouvy.gov.cz/smlouva/soubor/7933099/Cenova_nabidka.pdf] |

Corrections by judge: (a) 990-2,490 CZK is NOT below every foreign tool (Kreo Lite/Plus, Bluebeam at or below the low end; 2,490 at/above Forma annual-equivalent), so the pitch is fit and language, not price. (b) 1,490 CZK/month ≈ 17.9k CZK/year ≈ one KROS seat: price-resistance risk. (c) Callida is a latent threat (BIM budgeting, "AI Cenový poradce" price advice; no PDF takeoff found [https://www.tzb-info.cz/firmy/callida/clanky, 2026-12-26]); the current incumbent is Forma Takeoff. (d) Break-even: 15-30 users in the competition report is revenue, not profit; ~40 users at 1,490 CZK for 1,000 EUR/month profit.
Barriers: Medium (technical high, capital low, moat thin). Substitutes: human rozpočtáři (~450-800 CZK/h [estimate]), manual Excel, merchants' free quoting.

## Public-contract lens
Classification: price/demand benchmark only (indirect); NEN/VVZ/TED not verified (n=0; portals unreadable; smlouvy.gov.cz, kros.cz 503). Decree 169/2016 Sb.: authority supplies the soupis/výkaz výměr, bidders price it unchanged (altering it led to exclusion: ÚOHS R220-229/2012, NSS). Tool helps a bidder check quantities, not produce tender documents. State buys estimating suites as small purchases (KROS example), not takeoff tools. Newcomer lacks 3-year references (ZZVZ §79(2)(b)). Score effect: none/slightly down. Unverified upside: NEN tender documents (drawings + authority výkaz) as free paired ground truth for the pilot; copyright/terms need a lawyer.

## Supply
- LLM vision API + deterministic vector-PDF extraction (scans hard). Prices [sourced: https://platform.claude.com/docs/en/about-claude/pricing, 2026-12-26]: Sonnet $2/$10 per M tokens, Haiku 5.5 $0.10/$0.50. Cost per 30-sheet set: base ~1 EUR, low 0.25-0.40, high 4-6 [estimate].
- Never sell unlimited: fair-use cap 15-20 sets/month, overage per set, cheap-model routing. Supply's 226 EUR/user COGS was a worst-case combination.
- Building blocks (unverified): PyMuPDF (AGPL), pdfplumber, pdf.js, ezdxf, IfcOpenShell, Ultralytics (AGPL).
- ÚRS/RTS/KROS data cannot be bundled: quantities-only MVP, optional mapping to customer's own codes.
- Human QA 450-2,400 CZK/set kills margin: premium option only. Estimator pay 34,278-68,704 CZK gross/mo [sourced: https://www.platy.cz/platy/ekonomika-finance-ucetnictvi/rozpoctar-kalkulant, 2026-12-26].
- Supply risk: Medium.

## Legal (research summary, not legal advice)
Burden Medium, no licence. Use VAT-payer s.r.o.: B2B place of supply = customer seat, 21% domestic; non-VAT s.r.o. cannot charge VAT or reclaim input VAT; registration above 2,000,000 CZK [sourced: zakonyprolidi.cz/cs/2004-235; test method unconfirmed]. Checklist: vendor DPA Art. 28 + EU residency (0-500 EUR); ÚRS/RTS/KROS licence check or code-free design; liability/cyber insurance 500-1,500 EUR/yr [estimate]; lawyer B2B T&Cs 800-2,000 EUR; AI Act likely minimal risk (Art. 4, Art. 50). Total setup 2,000-5,000 EUR, ongoing 1-2k EUR/yr [estimate].
Lawyer/accountant must verify: liability caps in B2B T&Cs (Civil Code section numbers conflict §2898 vs §2920; intent/gross negligence not excludable); licence wording for third-party drawings (AutZ §2(1)); use of ÚRS/RTS/KROS codes; Anthropic/Google DPA and Chapter V; non-VAT turnover test, reverse charge, souhrnné hlášení; director liability; NEN documents as training data; sole traders as consumers.

## First-year financial sketch (EUR; 24.3 CZK/EUR; pre-tax; owner unpaid)
| | Low | Base | High |
|---|---|---|---|
| Price/user/month | 990 CZK (41) | 1,490 (61) | 1,990 (82) |
| Variable cost/user | 22 | 25 | 28 |
| Contribution (margin) | 19 (46%) | 36 (59%) | 54 (66%) |
| Paying users month 12 | 10 | 28 | 55 |
| Fixed/month | 450 | 450 | 600 |
| Capex (build + legal) | 15,000 | 12,000 | 10,000 |
| Users to cover fixed | 24 (not reached) | 13 | 11 |
| Users for 1,000 EUR/mo profit | 76 | 40 | 30 |
| Month-12 profit/month | ~-260 | ~+560 | ~+2,400 |
| Cash needed | 20k+ | ~16k | ~12k |
Fixed base: hosting 40, insurance 60, accounting/legal 100, tools 50, Google Ads 200 [estimate]. CAC 130-250 EUR [estimate; CPC 0.8-1.5 EUR unverified]. Most sensitive: accuracy (review time >40% of manual = churn), paid user count (~1.5k firms to contact), churn/CAC.

## Top 5 risks
1. Accuracy and liability (scans, scales, symbols). 2. Incumbents (Forma now; KROS/Callida/RTS in 12-18 months [estimate]). 3. WTP and churn (add-on costs as much as a KROS seat). 4. Margin blow-out/vendor dependence. 5. Data rights and part-time load.

## What would change the verdict
Pilot ≥90% correct counts/areas within ±5% on 20-30 real Czech sets with review <40% of manual time; 3-5 firms pay or deposit for a paid pilot (1,500 CZK/set or 1,490/month) before any build; Forma weak on Czech drawings; Callida/KROS/RTS confirm no PDF-AI roadmap; NEN sampling shows recurring tenders with paired documents; lawyer confirms liability caps and code mapping. Downward: opposites, or CPC >3 EUR.

## Reshaped variant: score ~64 (Investigate, Low confidence)
Run the 2-week accuracy pilot first (no build); one trade or merchant quoting use case (counts and areas only, not ÚRS budgets); pay per set 600-1,500 CZK or credits, no unlimited tier; start manual-assisted via owner's network, automate only what passes. Scores: demand 6, economics 7, competition 6, capital 9, part-time 6, regulatory 6, supply 6, scalability 6, s.r.o. 7 = 65.5, reported ~64. Scores the better design, not an assumed pilot success. 15-20 sets/month at ~1,000 CZK = ~600-800 EUR/month revenue [estimate]: thin side income.

## 30-day validation plan (budget ≤ ~800 EUR, 40-60 h)
Week 1: gather 20-30 real drawing sets (one trade; vector and scanned; owner network with consent; NEN pairs if terms allow); scoring sheet (count/area/length vs human, review minutes); trials of Forma Takeoff, Kreo, Togal on 5 same sets.
Week 2: vector extraction + vision LLM on the sets (~50-100 EUR API). KILL if <90% of items within ±5% on vector PDFs, or review >40% of manual time, or scans fail on more than half.
Weeks 2-4: Czech landing page ("výkaz výměr z PDF do Excelu") + ~300 EUR Google Ads to measure CPC; demo/interview 15 targets (joiners, HVAC, electrical, merchants); ask resellers about Graitec/Arkance price and Callida/KROS PDF-AI plans. KILL if <3 firms pay/deposit, or CPC >3 EUR with <2% conversion, or existing suites/Forma already satisfy the need.
Day 30: both pass -> staged single-trade per-set build after lawyer review; one passes -> extend ≤2 weeks or stop. Stop loss <1.5k EUR.

## Data gaps
Czech WTP and firm counts by size; Czech prices of Forma, Callida, RTS, KROS in current CZK; Callida/RTS PDF takeoff capability; NEN/VVZ/TED counts (n=0); accuracy on Czech drawings; Google Ads CPC; Czech estimator rate; insurance and dev quotes; Anthropic/Google DPA and EU residency; ÚRS/RTS/KROS licence terms; Civil Code sections; AI Act implementation status.

Sources: see inline URLs. Everything not marked [sourced] is [estimate]. Research summary, not legal advice.
