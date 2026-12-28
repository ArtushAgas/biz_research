# Usage log
Token use of subagents per pipeline run, as reported by each agent's completion notice (the harness figure, input plus output). Orchestrator (main session) tokens are NOT visible and are not included, so real totals are higher. Tool uses are the agents' own tool calls.

## 2026-10-28 run 3: /daily-idea, 5 candidates, screen only (no deep dive)
| Stage | Agents | Tokens | Tool uses |
|---|---|---|---|
| Scout (screen mode) | 1 | 83,094 | 22 |
| Screeners | 5 | 153,817 (28,353 / 31,464 / 30,951 / 31,782 / 31,267) | 69 |
| **Total subagents** | 6 | **236,911** | **91** |

## 2026-10-28 run 4: /daily-idea, 10 candidates, deep dive on the top one (grounds maintenance, 57)
| Stage | Agents | Tokens | Tool uses |
|---|---|---|---|
| Scout (screen mode, 10 candidates) | 1 | 122,339 | 45 |
| Screeners | 10 | 322,536 (28.8k-41.9k each) | 144 |
| Stage 1 subtotal | 11 | 444,875 | 189 |
| Deep dive: competition-analyst | 1 | 180,699 | 90 |
| Deep dive: supply-sourcing | 1 | 161,255 | 102 |
| Deep dive: legal-czech | 1 | 204,365 | 75 |
| Deep dive: venture-judge | 1 | 63,003 | 17 |
| Stage 2 subtotal | 4 | 609,322 | 284 |
| **Total subagents** | 15 | **1,054,197** | **473** |

## Reading
- A screen-only run with 5 candidates cost about 237k subagent tokens; 10 candidates cost about 445k (roughly 1.9x); adding one deep dive cost about 609k more (about 1.4x the 10-candidate screen).
- Per screener about 29k-42k tokens; per deep-dive researcher 161k-204k; the judge about 63k.
- The two runs together: about 1.29M subagent tokens, plus the orchestrator.
- The earlier browser harvest and NEN research ran in the main session and are not itemised here.

## 2026-10-28 owner research: warehouse-worker-supply-cz (Amazon and general staffing), 3 agents, no judge
| Stage | Agents | Tokens | Tool uses |
|---|---|---|---|
| competition-analyst (market, Amazon, agencies, prices, public lens) | 1 | 166,051 | 113 |
| supply-sourcing (wages, bill rates, unit economics, cash, workers) | 1 | 138,479 | 70 |
| legal-czech (agency permit, structures, foreigners, VAT, penalties) | 1 | 229,468 | 112 |
| **Total subagents** | 3 | **533,998** | **295** |
Synthesis and scoring were done in the main session (no separate judge).

## Running total for 2026-10-28 (subagents only)
5-candidate screen 236,911 + 10-candidate screen with deep dive 1,054,197 + warehouse research 533,998 = **1,825,106 tokens**, 859 tool uses. Main-session tokens (orchestration, browsing, writing) are not visible and come on top.

## 2026-10-30 (local-physical screen, no deep dive)
Scout 73,879 + screeners 30,032 + 25,644 + 26,870 + 26,610 + 30,694 = **213,729 subagent tokens**. Best screen 47 (self-service-dog-wash-prague), below gate 55; no weekly deep dive due.

## 2026-11-04 (local-physical screen, no deep dive)
Scout 79,919 + screeners 27,131 + 25,379 + 24,983 + 28,030 + 25,960 = **211,402 subagent tokens**. Best screen 38 (damp-wall-remediation-service-prague), below gate 55; no weekly deep dive due (last 2026-11-01).

## 2026-11-05 (trade-regulated screen, no deep dive)
Scout 77,791 + screeners 24,714 + 24,564 + 25,491 + 24,926 + 23,549 = **201,035 subagent tokens**. Best screen 42 (de-oem-czech-subcontractor-sourcing-desk), below gate 55; no weekly deep dive due (last 2026-11-01).

## 2026-11-06 (b2b-services screen, no deep dive)
Scout 104,195 + screeners 22,535 + 24,334 + 24,406 + 25,396 + 26,534 = **227,400 subagent tokens**. Best screen 41 (heat-pump-installer-lead-engine-cz), below gate 55; no weekly deep dive due (last 2026-11-01).

## 2026-11-09 (local-physical screen, no deep dive)
Scout 88,920 + screeners 27,244 + 23,223 + 25,955 + 21,609 + 24,383 = **211,334 subagent tokens**. Best screen 50 (winter-service-snow-clearing-svj-prague), below gate 55; no weekly deep dive due (last 2026-11-08). Note: new backlog is thin; a /harvest is due.

## 2026-11-13 (ecommerce-import screen, no deep dive)
Scout 166,463 + screeners 28,761 + 28,403 + 26,392 + 26,371 + 29,333 = **305,723 subagent tokens**. Best screen 50 (compost-bin-tender-distributor-cz), below gate 55; no weekly deep dive due (last 2026-11-08). Note: new A/B/C backlog is exhausted of strong lines; a /harvest is due.

## 2026-11-16 (digital-saas screen, no deep dive)
Scout 110,725 + screeners 23,225 + 26,978 + 26,451 + 28,001 + 22,449 = **237,829 subagent tokens**. Best screen 40 (datova-schranka-inbox-guard-smb-cz), below gate 55; no weekly deep dive due (last 2026-11-15). Note: backlog nearly exhausted of unscreened A/B/C lines; a /harvest is overdue.

## 2026-11-17 (b2b-services screen, no deep dive)
Scout 144,586 + screeners 22,030 + 25,909 + 25,723 + 25,127 + 27,576 = **270,951 subagent tokens**. Best screen 46 (local-trades-google-ads-vertical-agency-prague), below gate 55; no weekly deep dive due (last 2026-11-15). Backlog A/B/C is exhausted of unscreened strength 3+ lines; a /harvest is overdue.

## 2026-11-18 (ecommerce-import screen + deep dive)
Best screen 56 (kitchen-small-appliance-spare-parts-cz) cleared gate 55; deep dive final 48 Pass (variant 52.5). Subagent token counts: scout 123,009; screeners 26,446 + 24,859 + 30,365 + 21,872 + 26,478; competition 63,455; supply 41,640; legal 152,337; judge 47,082. Backlog A/B/C/D mostly exhausted; /harvest is due.

## 2026-11-22 (b2b-services screen, no deep dive)
Best screen 44 (office-plant-rental-care-small-offices-prague) below gate 55; deep dive done 2026-11-21 so weekly rule not due. Scout 132,108 tokens; screeners 23,726 + 27,255 + 25,423 + 25,114 + 22,729. Backlog A/B/C nearly exhausted; /harvest is due.

## 2026-11-23 (ecommerce-import screen, no deep dive)
Best screen 45 (multilingual-bozp-induction-foreign-workers-cz) below gate 55; deep dive done 2026-11-21 so weekly rule not due. Backlog nearly exhausted (only 2 of 5 candidates from live backlog lines): /harvest overdue.

## 2026-11-24 (local-physical screen, no deep dive)
Best screen 48 (str-linen-partner-laundry-subscription-prague) below gate 55; deep dive done 2026-11-21 so weekly rule not due. 4 of 5 candidates fresh-sourced (backlog A/B/C exhausted, only weak A-007/A-032/A-033/C-025 new): /harvest overdue. NEN not readable via search in cloud; public-contract marked not verified. Scout ~129k tokens; screeners 22.9k + 24.0k + 24.8k + 23.5k + 28.4k.

## 2026-11-25 (trade-regulated screen, no deep dive)
Best screen 46 (adr-safety-adviser-retainer-small-hauliers-cz) below gate 55; deep dive done 2026-11-21 so weekly rule not due. Backlog A/B/C exhausted again: /harvest overdue. NEN not verified in cloud run.

## 2026-11-29 (local-physical screen, no deep dive)
Best screen 42 (district-micro-dump-clearance-subcontract-prague) below gate 55; deep dive done 2026-11-27 so weekly rule not due. Backlog A/B/C nearly exhausted (/harvest overdue, only ~19 new lines). NEN not verified in cloud run.

## 2026-12-01 (digital-saas screen, no deep dive)
Best screen 38 (tie of three) below gate 55; deep dive done 2026-11-27 so weekly rule not due. All five screeners had no live Czech price anchors. /harvest overdue; NEN not verified in cloud run.

## 2026-12-07 (b2b-services screen, no deep dive)
Best screen 52 (medical-practice-cleaning-hygiene-plan-prague) below gate 55; deep dive done 2026-12-02 so weekly rule not due. No Czech price anchors for any of the five; NEN not verified in cloud run (TED used). Backlog A/B/C exhausted: /harvest overdue.

## 2026-12-11 (digital-saas screen, no deep dive)
Best screen 38 (tie: foreign-staff-permit-compliance-tracker-cz, marketplace-seller-dac7-records-and-tax-pack-cz) below gate 55; deep dive done 2026-12-09 so weekly rule not due. Backlog A/B/C exhausted, /harvest overdue. TED API worked; NEN not verified in cloud run; no live Czech paid-competitor prices for tender trackers or permit trackers. Zakazky GOV (free, AI summaries, bid submission since 15 Jun 2026) is a new substitute for B2G tooling ideas.

## 2026-12-12 (b2b-services screen + deep dive)
Best screen 57 (building-floorplan-passport-dns-public-landlords-cz) cleared gate 55; deep dive final 53.5 Pass (reshaped private/SVJ variant 59). TED API worked (verified JMK DNS awards); NEN not verified in cloud run. Backlog A/B/C exhausted: /harvest overdue.

## 2026-12-13 (ecommerce-import screen, no deep dive)
Best screen 46 (cleaning-robot-dealer-raas-cleaning-firms-prague) below gate 55; deep dive within last 7 days (2026-12-12), so Stage 2 skipped. Others: affiliate 41, used e-bike DACH 40, de-icing salt 35, e-scooter parts 33. A/B/C backlog exhausted; /harvest overdue (16 new lines left). NEN not verified (site: search returns nothing); TED API worked. Idea Radar republished.

2026-12-15 | trade-regulated screen: CBAM desk 48, haulier insurance broker 46, drone roof survey 41, asbestos coordinator 34, SVJ heating inspection 31. Best 48 below gate 55, deep dive 2026-12-12 within 7 days so Stage 2 skipped. Backlog thin (15 new, A/B/C exhausted): /harvest overdue. NEN not verified; TED/web worked. Idea Radar republished (v19).

2026-12-16 | digital-saas screen: cleaning KPI app 50, eval analytics subcontract 47, PV flex setup 36, pet CRM 27, repair bonus desk 22. Best 50 below gate 55, deep dive 2026-12-12 within 7 days so Stage 2 skipped. Backlog exhausted: /harvest due.

2026-12-21 | digital-saas screen: tip-pool payroll tool 46, RSD rest-area DNS upkeep 44, public media DNS agency 34, material-list RFQ basket 31, master-franchise scout 30. Best 46 below gate 55, deep dive 2026-12-19 within 7 days so Stage 2 skipped. A/B/C backlog exhausted (3 of 5 candidates built from TED/news): /harvest overdue. NEN and browser not available in cloud.

2026-12-22 | b2b-services screen: hotel pricing service 50, procurement success-fee sourcing 44, DE support desk e-shops 40, preventive-health programmes 33, pallet booking desk 33. Best 50 below gate 55, deep dive 2026-12-19 within 7 days so Stage 2 skipped. A/B/C backlog exhausted (candidates built on fresh research); /harvest due.

2026-12-24 | local-physical screen: beer-line sanitation route 49, SVJ window servicing 48, sandpit sand exchange 38, ride-hail driver bundle 33, coffee grounds collection 31. Best 49 below gate 55, deep dive 2026-12-19 within 7 days so Stage 2 skipped. Backlog nearly exhausted (all 5 candidates freshly researched, no backlog ids): /harvest overdue. NEN and browser not available in cloud.

2026-12-25 | trade-regulated screen: PENB lead engine 50, DNS revision desk 44, care-aids rental 41, age-check audits 38, SVJ meter catch-up 24. Best 50 below gate 55, deep dive 2026-12-19 within 7 days so Stage 2 skipped. NEN/browser unavailable; TED notices unreadable. Backlog A/B/C exhausted: /harvest overdue.

2026-12-28 | ecommerce-import screen: surplus-vehicle auction flip 41, car-electronics retrofit 36, foreign family-brand distributor 36, festive-decor subcontract 33, hospital footwear supplier 28. Best 41 below gate 55, deep dive 2026-12-26 within 7 days so Stage 2 skipped. Backlog A/B/C exhausted (all 5 fresh scout research, no backlog ids): /harvest overdue. NEN/browser unavailable in cloud.
