# Source register
Browser how-to (URL patterns, consent buttons, scan recipes, what failed): `.claude/skills/browser-harvest-playbook/SKILL.md`.
Where opportunity signals come from and how useful each source has been. Updated by `/harvest`; the yield column is updated as screened ideas get scores.

Line format:
`source | URL | group | market | reachable | usefulness | signals found (backlog ids) | best screen score so far | note`

First full harvest 2026-10-28 (5 groups). Best screen score so far is "-" until backlog ideas are screened.

## High usefulness (reachable, dated, quantified)
NEN public procurement (priority source) | https://nen.nipez.cz/en/verejne-zakazky | C | CZ | yes via browser (English UI; keyword URL /en/verejne-zakazky/p:vz:query=<term>; 50 rows per page as text; values and CPV only on detail pages, not yet tried) | High | C-031 to C-046 | 57 | detail pages work, values come via VVZ search then TED (VVZ https://vvz.nipez.cz/vyhledat-formular and TED https://ted.europa.eu/ both reachable via browser, 4 page views each in run 5); run every browser harvest; ~2,800 hits for "úklid" alone; shows what the state buys repeatedly (buyer type, contract period, repeat buyers); recipe and keyword list in .claude/skills/browser-harvest-playbook/SKILL.md; 2 page views in run 4
ČOI press releases (Q2 2026 e-shop, discount, counterfeit checks) | https://coi.gov.cz/pro-spotrebitele/tiskove-zpravy/ | A | CZ | yes (.docx) | High | A-005, A-006, A-007, A-024 | 59  | primary official data; ČOI selects shops it suspects, so rates are not market-wide
muj-pravnik.cz | https://muj-pravnik.cz/kontroly-eshopu-coi-2q2026/ | A | CZ | yes | High | A-005, A-007 | - | detailed ČOI breakdowns
Seznam Zprávy | https://www.seznamzpravy.cz/ | A | CZ | yes | High | A-001, A-002, A-004 | 36 | dated, quantified parcel-carrier pieces; many search hits old
iROZHLAS | https://www.irozhlas.cz/ | A | CZ | yes | High | A-015 | - | solar fallout April 2026
vzbv Verbraucherreport | https://www.vzbv.de/verbraucherreport/2026/beschwerden | A | DE | yes | High | A-025, A-026 | 59  | best-quantified EU complaint source
Consumentenbond | https://www.consumentenbond.nl/acties-claims/acties/pakketbezorging | A | NL | yes | High | A-029 | 36 | page truncated before survey results
Modrý koník forum | https://www.modrykonik.cz/forum/ | B | CZ | yes | High | B-001 to B-012, B-016, B-020 | 41 (B-011 screens 41, 27) | most productive community source; many threads older than 24 months, search works with domain filter
Lupa.cz | https://www.lupa.cz/ | B,C,D | CZ | yes | High | C-001, D-015 | - | AMSP JMHZ survey coverage
Echo24 | https://echo24.cz/ | C | CZ | yes | High | C-001 | - | full AMSP figures
AMSP | https://www.amsp.cz/ | C | CZ | yes | High | C-001, C-003 | - | primary SME survey source; PDFs often unreadable
e15.cz | https://www.e15.cz/byznys | C,D | CZ | yes | High | C-015, C-025, D-032 | 45 (C-015 buy-small-cleaning-firm 45; succession matchmaker 41) | succession and ESG analyses
Právní prostor | https://www.pravniprostor.cz/ | C | CZ | yes | High | C-008, C-017, C-023, C-024 | - | NIS2, SVJ, packaging, building-law practical pieces
Portál Pohoda | https://portal.pohoda.cz/ | C | CZ/SK | yes | High | C-011 | - | e-invoicing status CZ vs SK
Úřad práce / ČSÚ | https://up.gov.cz/ | C | CZ | yes | High | C-006 | - | primary labour statistics
CzechCrunch (cc.cz) | https://cc.cz/ | D | CZ | yes | High | A-003, D-001, D-002, D-006 to D-011 | 36 | best CZ small-business models with figures
Podnikatel.cz | https://www.podnikatel.cz/ | D | CZ | yes (direct fetch; search tool does not surface it) | High | D-001, D-003 to D-005, D-013, D-014 | - | regulatory change and market shifts
deutsche-startups.de | https://www.deutsche-startups.de/ | D | DE | yes | High | D-016 to D-019, D-020 | 52 | daily "5 neue Startups" gives usable seeds
Franchiseportal.de | https://www.franchiseportal.de | E | DE | yes | High | E-011, E-013 | - | "Brandneu" list with minimum equity and part-time flags; advertiser figures
Für-Gründer Franchisebörse | https://www.fuer-gruender.de/franchiseboerse/ | E | DE | yes | High | E-012, E-014, E-015 | - | concept pages with equity, fees, location counts; advertiser figures
EnergoZrouti.cz / aRecenze.cz | https://www.arecenze.cz/ | E | CZ | yes | High | E-001, E-002 | - | balcony PV rules and price gaps
Novinky.cz | https://www.novinky.cz/ | E | CZ | yes | High | E-007 | - | right-to-repair delay
Nordkurier / OnVista | https://www.nordkurier.de/ | E | DE | yes | High | E-003 | - | fetched directly
pedelec-elektro-fahrrad.de | https://pedelec-elektro-fahrrad.de/ | E | DE | yes | High | E-006 | 53 | bike-leasing market figures via search summary
Verbraucherzentrale | https://www.verbraucherzentrale.de/ | E | DE | yes | High | E-018 | - | Pflegebox rules

## Medium usefulness
Trustpilot (Zásilkovna, Alza, Vinted CZ, Kiwi.com, DPD DE) | https://www.trustpilot.com/review/zasilkovna.cz | A | CZ/EU | yes | Medium | A-001, A-008, A-012, A-014, A-031 | 36 | dated 1-2 star text; unclaimed profiles, unrepresentative samples; small CZ profiles (Foodora, Notino, Rohlik) Low
Cebia press releases | https://www.cebia.cz/novinky/tiskove-zpravy/ | A,B | CZ | yes | Medium | A-019, B-018 | - | primary data but a commercial seller of the audits; 2023 import data may be dated
ČTÚ / ERÚ via oenergetice.cz | https://ctu.gov.cz/node/560128 | A | CZ | yes | Medium | A-017, A-018 | 49 | annual totals without topic split; ERÚ article from Feb 2025
ECC Czechia / ECC Netherlands | https://evropskyspotrebitel.gov.cz/ | A | CZ/NL | yes | Medium | A-020, A-030 | - | counts and case examples
EU Consumer Scoreboard | https://transition-pathways.europa.eu/policy/2025-consumer-conditions-scoreboard | A | EU | search summary only | Medium | A-028 | - | figures not checked at primary source
Expats.cz | https://www.expats.cz/ | A,B | CZ | yes (articles; forum 404) | Medium | A-021, B-022 | - | tenant disputes
Podnikatel.cz BusinessCenter forum | https://businesscenter.podnikatel.cz/diskuse/ | B | CZ | yes | Medium | B-014 | - | current small-firm tax and payroll threads
Hospodářská komora via praceamzda.cz | https://www.praceamzda.cz/ | C | CZ | yes | Medium | C-005 | - | 450-firm labour shortage survey
Jobs.cz search pages | https://www.jobs.cz/ | C | CZ | yes (first page only) | Medium | C-018 to C-021 | - | useful for outsourcing patterns
SMO ČR EMOS/PMOS reports, NÚKIB | https://smocr.cz/ | C | CZ | yes | Medium | C-009, C-026 | - | municipal demand; undated
Forvis Mazars CZ | https://www.forvismazars.com/cz/ | C | CZ | yes | Medium | C-010 | - | EET 2.0 summary
Bezprawnik.pl | https://bezprawnik.pl/ | C | PL | yes | Medium | C-012 | - | KSeF issues
EU-Startups | https://www.eu-startups.com/ | D | EU | homepage yes, articles 403 | Medium | D-021, D-022 | - | headlines usable, mostly venture-scale
Hospodářské noviny | https://hn.cz/ | D | CZ | headlines only (paywall) | Medium | D-012, D-031 | 52 | logistics and labour pressure
Y Combinator Requests for Startups | https://www.ycombinator.com/rfs | D | global | yes | Medium | D-023 | - | venture-scale, little for a part-time owner
Starter Story | https://www.starterstory.com/ | D | global | partly | Medium | D-024 to D-026 | - | self-reported revenue; startup costs usually missing
Czech franchise sources (ČAF, franchising.cz) | https://www.franchising.cz | E | CZ | yes | Medium | E-010, E-016 | - | counts and member lists
L'Express Franchise, Franchise Warsaw | https://lexpress-franchise.com/ | E | PL/DE | yes | Medium | E-009 | - | easygym details
Allegro Group investor pages | https://strefainwestorow.pl/ | E | PL | yes | Medium | E-008 | - | group GMV only
Forbes.cz | https://forbes.cz/ | B,D,E | CZ | mostly headlines | Medium | B-016, E-024 | - | paywalled; padel court estimates undated
Newstream.cz | https://www.newstream.cz/ | D,E | CZ | via search snippets | Medium | E-004, B-020 | - | company statements, dates unconfirmed

## Low usefulness
Exploding Topics, Trends.vc, Failory, Product Hunt, MEAN CEO blog | https://explodingtopics.com/ | D | global | yes | Low | D-027, D-028, D-029, D-030, B-025 | - | generic trends, old statistics, listicle-style
Kickstarter analyst reports (TCF) | https://www.tcf.team/blog/most-funded-kickstarter-categories-q2-2026 | E | global | yes | Low | E-029 | - | third-party, partial quarter
Grand View Research (pet daycare) | https://www.grandviewresearch.com/ | E | EU | yes | Low | E-023 | - | conflicts with another estimate
Hacker News (Algolia API) | https://hn.algolia.com/api/v1/search | B | global | yes | Low | B-023, B-024 | - | generic Ask HN threads
Chift white paper, DIHK, EIB | https://www.dihk.de/ | C | EU/DE | snippets | Low | C-030 | - | context only

## Reachable via the owner's Chrome (browser harvest 2026-10-28, partial run)
Google Maps reviews | https://www.google.com/maps/search/výdejní+místo+Zásilkovna+Praha | A | CZ | yes via browser (no consent screen or bot check; reviews open in the place panel, text readable; reviews tab opened by click) | High | A-004 (raised to 4), A-036, A-037 | 36 | best source so far for independent confirmation; ratings per outlet are noisy, so read the 1-2 star outlet reviews; sponsored listings mixed in; 5 page views
Google Maps, movers and appliance repair (run 4) | https://www.google.com/maps/search/stěhování+Praha | A | CZ | yes via browser | Medium | A-039, A-040 | - | both categories are rated 4.2-5.0 with large volume: good for ruling ideas out; 2 page views
Google Maps, car services (run 3) | https://www.google.com/maps/search/autoservis+Praha | A | CZ | yes via browser | Medium | A-019 note | - | 10 outlets rated 4.1-4.8; lowest-rated ones carry sponsored links (not clicked); reviews are old and per-outlet, so weak for a market-wide gap; 3 page views
Heureka negative reviews | https://obchody.heureka.cz/alza-cz/recenze/negativni | A | CZ | yes via browser; the permission denial in run 3 was a page-still-loading error, a retry worked; "Negativní" filter URL is /<shop-slug>/recenze/negativni | High | A-038 | 36 | newest negative reviews with shop replies; need the correct shop slug; cookie banner not blocking text; 2 page views, more shops (Notino, Rohlik, Datart, Mall) untried
Allegro.cz | https://allegro.cz/ | E | CZ/PL | loads via browser (consent declined); bestseller list not found: guessed category slug redirected to Music and page text returned one item | not assessed | none | - | needs real category URLs or the "Cenové hity" page; 2 page views
Heureka shop reviews | https://obchody.heureka.cz/alza-cz/recenze/ | A | CZ | yes via browser (cookie banner declined; /obchody/ index and guessed slugs 404; works for real shop slugs) | Low-Medium | A-034 | - | newest-first reviews skew positive; useful part is the 6-month negative-theme counts; needs sort-by-worst, not tried; 3 page views
Amazon.de Hot New Releases / Best Sellers | https://www.amazon.de/gp/new-releases/kitchen/ | E | DE | yes via browser (department pages; Movers & Shakers pages were empty on both the index and Home & Kitchen; Home & Kitchen and Pet Supplies read, ~18 departments left) | Medium | E-032, E-033, E-034, E-035 | - | list renders as page text, ships-to-CZ prices in CZK; only 1 of ~20 departments read; 3 page views
dTest articles | https://www.dtest.cz/clanky | A | CZ | yes via browser (cookie dialog declined; text only via accessibility tree) | Low | A-035 | - | free part is consumer advice headlines, little complaint data; 1 page view
Google Trends Trending Now CZ | https://trends.google.com/trending?geo=CZ&hours=168 | E | CZ | yes via browser | Low | none | - | top 25 of 441 were news, sport, weather; no business signals; category filter not tried; 1 page view
Emimino | https://www.emimino.cz/ | B | CZ | yes via browser (page loads) | not assessed | none | - | my search-URL guess 404'd and the on-site search did not submit; 1 page view, retry with a discussion-category URL
Okoun | https://www.okoun.cz/boards/ | B | CZ | yes via browser (index loads) | not assessed | none | - | front page is a board index only; needs a specific board, general chatter likely low value; 1 page view

## Blocked or unusable (to retry or replace)
Reddit (all subs) | https://www.reddit.com/ | B | global | refused by the Claude in Chrome extension ("This site is not allowed due to safety restrictions"); search tool also 403 | Low (owner decision 2026-10-28: ignore Reddit) | none | - | do not retry or work around; Czech parent/consumer/SME signals live on Czech forums, Heureka and Maps; at most a one-off manual expat skim of r/Prague and r/czech if ever wanted
Mamaclub | https://www.mamaclub.cz/ | B | CZ | not reachable from the owner's Chrome 2026-10-28 (Chrome error page on /diskuze/ and the root, 2 attempts) | n/a | none | - | site down or blocked on this network; retry later before dropping
Not attempted yet: Věstník veřejných zakázek, TED, Heureka worst-first sort, other Amazon.de departments | n/a | C,A,E | CZ/EU | untested | High if reachable | none | - | candidates for the next browser run
Reddit (all subs), Emimino, Okoun, Mamaclub, Zive.cz discussions, Stack Exchange, DuckDuckGo HTML | n/a | B | CZ/global | blocked (403/404/tool refusal) | Low | none | - | no community signals from Reddit/Emimino this run; consider an alternative access route
Heureka shop reviews, Google Maps reviews, dTest, nejremeslnici.cz | https://www.heureka.cz/obchody/ | A | CZ | blocked (403/consent/bot wall/429) | High if reachable | none | - | highest-value complaint sources; need another way in (manual export, API, or allowed domains)
businessinfo.cz | https://www.businessinfo.cz/ | C | CZ | blocked (403 on fetch; snippets only) | Medium | C-002, C-003, C-004 | - | many survey articles known only from snippets
Prace.cz, StartupJobs, NEN/Věstník, TED, Eurostat SME data | https://nen.nipez.cz | C | CZ/EU | dynamic/not reachable | Low | none | - | tender and job data need another route
Sifted, Indie Hackers, TrendHunter, Gründerszene, CB Insights, BigIdeasDB | https://sifted.eu/ | D | EU/global | blocked/paywalled | Low | none | - | 403/429/paywall
Amazon.de Movers & Shakers, Allegro bestsellers, Kickstarter live lists, Google Trends | https://www.amazon.de/gp/movers-and-shakers/ | E | DE/PL/global | blocked (503/403/JS) | High if reachable | none | - | product-demand sources worth recovering
Franchise Direct, Franchise UK | https://www.franchisedirect.com/ | E | UK/US | blocked (404/403) | Low | none | - | only UK van-franchise article reached via search

## Yield update 2026-11-14 (local-physical screens)
MF public lease competitions (mf.gov.cz soutěžní podmínky) | https://mf.gov.cz/assets/attachments/2026-10-15_Soutezni-podminky.pdf | C | CZ | yes (PDF) | Medium | C-050 | 46 | state property leases (Act 219/2000), sporadic, blind rent bid
hlidacstatu.cz contract detail pages | https://www.hlidacstatu.cz/Detail/5453615 | C | CZ | yes | Medium | C-049 | 38 | gives contract value but often no unit count
Startbase / German startup news (StrollMe) | https://www.startbase.de/ | D | DE | yes | Low-Medium | D-036 | 50 | funding signal only, Czech price anchors still needed
Swapfiets price pages | https://swapfiets.nl/ | E | NL | yes | Low | E-036 | 38 | model proven abroad, thin margin after theft/repair

## Yield update 2026-11-15 (trade-regulated screens)
cez.cz PV service page + press release | https://www.cez.cz/cs/sluzby/servis-a-revize-fotovoltaiky | A | CZ | yes | High | A-015 | 41 | utility service prices (7,260 CZK one-off; 399-499/month) cap the orphan niche
autohled.cz import page | https://www.autohled.cz/import/nemecko | B | CZ | yes | Medium | B-018 | 36 | DE import saving and cost anchors
aedshop.cz / Heureka zdravotni-technika | https://www.aedshop.cz/ | A | CZ | yes | Medium | none | 38 | AED street prices
balikovna.cz apartment box page | https://www.balikovna.cz/en/domovni-box/pro-bytovy-dum | A | CZ | yes | Medium | A-004 | 24 | block box price anchor
firmy.cz rentals / hornbach.cz trailers | https://www.firmy.cz/ | A | CZ | yes | Low | none | 36 | trailer rental and purchase anchors

## Yield update 2026-11-16 (digital-saas screens)
idoklad.cz / mojedatovaschranka.cz notification pages | https://www.idoklad.cz/blog/vse-co-potrebujete-vedet-o-povinnem-pouzivani-datove-schranky | C | CZ | yes | Medium | C-002 | 40 | free e-mail and 3 CZK SMS anchors
doxmenu.com Czech QR menu page | https://www.doxmenu.com/qr-menu/czech-republic/ | B | CZ | yes | High | B-008 | 38 | live CZ price 12.99-14.99 EUR/month
landager.com pricing | https://landager.com/cs/pricing | A | CZ/global | yes | Medium | A-021 | 38 | USD 0/10/29 tiers
epravo.cz / forvismazars.com švarcsystém pages | https://www.epravo.cz/ | D | CZ | yes | Medium | D-013 | 38 | seminar 3,975 CZK; bill status 2027
finance.cz Dodomo article | https://www.finance.cz/clanky/527074-vratna-kauce-jistota-dodomo/ | E | CZ | yes | Low | A-021 | 27 | 2019 price only

## 2026-11-19 (local-physical screen)
Best screen 47 (bin-washing-svj-restaurants-prague) below gate 55, no deep dive. Search-only run (no NEN browser, two fetches 403/429). Useful: expats.cz/bezrealitky commercial rents (rent anchors), slevomat/firmy.cz tyre prices, smlouvy.gov.cz/TED for B2G. Weak: Czech per-service price anchors for bin washing and DDD subscriptions not findable via search.

## 2026-11-20 (trade-regulated screen)
Best screen 42 (dog-gut-supplement-private-label-cz) below gate 55, no deep dive (last 2026-11-18). Search-only run, NEN not reachable; A/B/C backlog nearly exhausted (only A-032, A-033, B-015, C-025 open), so a /harvest is due. Useful: nejremeslnici.cz references (radon price), vzp.cz ePoukaz caps, mediaguru.cz non-alc spirits, TED notice pages. Dead end: A-033 lost-parcel shops (King Colis etc. already sell unclaimed lots).

## 2026-11-21 (digital-saas screen)
Best screen 55 (gastro-premises-takeover-broker-prague, E-037 Franchiseportal) deep-dived, final 52.5 Pass. Useful: Lupa (PPWR), Seznam Zpravy (PV sharing), expats.cz commercial listings (odstupne figures), zakonyprolidi.cz (39/2020). Search-only run, NEN not reachable. A/B/C backlog exhausted: a /harvest is overdue.

## 2026-11-24 (local-physical screen)
Best screen 48 (str-linen-partner-laundry-subscription-prague). Useful: Generali Česká and Kooperativa PDR price lists (real per-dent anchors), datart.cz/dopravart (carry-up price anchor), auto.cz DIY workshop article, ADAC rental-workshop prices, hostwash.cz blog (vendor prices). Not useful: nen.nipez.cz via search (site: filter returns nothing), firmy.cz (no prices for tanker/laundry firms). Search-only run.

## 2026-11-27 (b2b-services screen)
Best screen 58 (cz-industrial-exporters-german-leadgen-cz, deep-dived, Pass). Backlog lines C-029, C-030, D-031, C-002 (export pressure, German OEM sourcing) gave the winner; C-041/C-021/C-033/A-037/B-009 (cleaning KPI) 52; C-032/C-036/C-042 (NEN small calls) 46; C-027/D-012/C-006 (haulier) 41; C-005/B-016 (craftsman shortage) 31. Useful new sources: drweb.de agency price comparison (real DACH retainer anchors), sellwerk.de (published agency prices), apiagentura.gov.cz Marketing III PDF (primary grant terms). Weak: ostend.digital (US benchmarks presented as German; CPL claim did not match), NEN site-filtered web search returns nothing (needs browser). Groups A/B/C lines of strength 3+ are nearly all used: a /harvest is advisable.

## 2026-11-30 (trade-regulated screen)
Best screen 46 (window-facade-cleaning-specialist-sub-public-cleaners-prague). Useful: autohled.cz (transfer price anchors), carvago.com/cs/prodat and cc.cz Ajedeš article (consignment fees), PPL/Česká pošta tariffs. Weak: A/B/C backlog exhausted, trade-regulated lines mostly used; a fresh /harvest is overdue.

## 2026-12-01 (digital-saas screen)
Best screen 38 (three-way tie: accessibility pack, portal-stavebnika precheck, estate digital accounts), no deep dive (last 2026-11-27). Useful: dauc.cz Taxomat article (killed investor-tax idea), gov.cz death-life-event page (free contract cancellation), DIA accessibility monitoring report, mmr.gov.cz Verifikátor metodika. Backlog A/B/C exhausted again; /harvest overdue.

## 2026-12-02 (b2b-services screen)
Best screen 58 (amazon-dach-launch-retainer-czech-brands), deep-dived 55 Pass. Useful: drweb.de Amazon agency comparison (DE price ranges, paid listings), clutch.co/cz Amazon agencies, helium10.com/pricing, ppc.land (Amazon agency-fee changes). Weak: A/B/C backlog exhausted again (/harvest overdue); NEN not searchable via site: queries; Czech agencies publish no prices.

## 2026-12-03 (ecommerce-import screen)
Best screen 50 (stroller-baby-gear-spare-parts-eshop-cz), no deep dive. Scout notes backlog A/B/C exhausted, /harvest overdue. Useful: e15.cz unstaffed-gym article (CZ gym market map), businessinfo.cz (2027 care benefit), energozrouti.cz (care/babysitting prices), TED notices. Blocked 403 for fetch: businessinfo.cz, deutsche-startups.de, drmax.cz.

## 2026-12-05 (trade-regulated screen)
Best screen 53 (sewer-cctv-inspection-svj-housebuyers-obce-prague), no deep dive. Backlog A/B/C still exhausted, /harvest overdue. Useful: Czech sewer-camera price lists (prahakanalizace.cz, vservis.cz, tvs-centrum.cz, a-efekt.cz), tipcars.com, cebia.cz, TED notices. Blocked 403 from cloud: deutsche-startups.de, crowe.com, businessinfo.cz; NEN not readable.

## 2026-12-08 (ecommerce-import screen)
Best screen 52 (eshop-micro-acquisition-buy-and-improve-cz), no deep dive. Backlog A/B/C still exhausted, /harvest overdue. Useful: eshopiste.cz (shop asks and revenue), arws.cz and fakturoid.cz (valuation multiples), mzd.gov.cz and epravo.cz (decree 308/2025), head.com/cs_CZ and alza.cz (padel prices). NEN not readable via search.

## 2026-12-09 (local-physical screen + weekly deep dive)
Best screen 46 (rest-area-mobile-wc-service-rsd-dns-cz, tie with senior-meal-delivery), deep dive 39.5 Pass. New useful source: TED API (api.ted.europa.eu/v3/notices/search) works from cloud as NEN substitute for award notices, bidder counts and values; hlidacstatu.cz, smlouvy.gov.cz. NEN pages not readable in cloud. Backlog A/B/C exhausted, /harvest overdue.

## 2026-12-10 (trade-regulated screen, no deep dive)
Best screen 50 (lab-sample-courier-routes-clinics-prague) below gate 55; deep dive done 2026-12-09 so weekly rule not due. TED API (api.ted.europa.eu/v3/notices/search) again the usable NEN substitute, but scout-quoted notice numbers/values could not all be re-verified (ČMI, ZUUL): treat scout TED figures as unverified until opened. Backlog A/B/C still exhausted: /harvest overdue. ceskenoviny.cz (school scheme subsidy rates), energozrouti.cz (UCO prices) useful but undated.

## 2026-12-11 (digital-saas screen, no deep dive)
Best screen 38. Useful: financnisprava.gov.cz (DAC7 stats and bazaar FAQ), mpsv.gov.cz and mv.gov.cz (foreigner records), idoklad.cz and money.cz (vendor VAT-clawback features), businessinfo.cz (Zakazky GOV). TED API usable as NEN substitute. Fetch 403: crowe.com, deutsche-startups.de.

## 2026-12-15 (trade-regulated screen, no deep dive)
Best screen 48 (cbam-importer-declarant-desk) below gate 55; deep dive within last 7 days (2026-12-12), so Stage 2 skipped. Useful: ey.com/cs_cz and bdo.cz (CBAM rules), tzb-info.cz and epravo.cz (heating inspection price ~20-25k CZK), mzd.gov.cz and mzp.gov.cz (asbestos rules), cnb.cz (insurance intermediary registration). Backlog thin: 15 new lines, none unscreened in A/B/C groups; a /harvest is due.

## 2026-12-16 (digital-saas screen, no deep dive)
Best screen 50 (cleaning-kpi-evidence-logbook-app-cz) below gate 55; deep dive 2026-12-12 within 7 days so Stage 2 skipped. Useful: TED API api.ted.europa.eu/v3/notices/search (works from cloud, gave award values), reenio.com/en/pricing, capterra.com (foreign cleaning-app prices), cez.cz flexibility pages, bmluk.gv.at (AT repair bonus). Backlog A/B/C essentially exhausted; /harvest is due.

## 2026-12-17 (b2b-services screen, no deep dive)
Best screen 52 (ai-literacy-workshops-smes-public-bodies-cz) below gate 55; deep dive 2026-12-12 within 7 days so Stage 2 skipped. Useful: digismoothie.com (published e-mail flow prices), gopas.cz course PDFs, tuvsud.com, TED API api.ted.europa.eu/v3/notices/search (worked for scout; screeners without shell could not use it). Weak: BIMobject (no prices), austrian BMF (ZKO3 free). Backlog A/B/C essentially exhausted: a /harvest is due.
## 2026-12-22 (b2b-services screen, no deep dive)
Best 50 (hotel-pricing-as-a-service-prague-independents) below gate 55; deep dive 2026-12-19 within 7 days. Useful: pwc.com/cz success-fee sourcing terms (403 on fetch, snippet only), pricelabs.co/plans (USD 19.99/listing), smlouvy.gov.cz (occupational exam 440-620 CZK), nk-expand.cz (competitor, no public price). TED API via curl works; NEN not readable in cloud.

2026-12-27: TED API search works from the cloud host (filter organisation-country-buyer=CZE; title-phrase queries unreliable). Screen scores today: 36-46 (no source line above 46).

## 2027-01-01 (b2b-services screen, no deep dive)
Best screen 46 (building-notice-lead-feed-for-trades-cz) below gate 55; deep dive 2026-12-31 within 7 days. Backlog A/B/C exhausted, /harvest overdue. Useful: TED API (winner-selection-status clos-nw finds failed tenders; BT-27-Lot lot estimates), safesitefacilities.co.uk and bmi.gv.at (tower rental anchors), fakturoid.cz/idoklad.cz/money.cz (invoicing prices), forvismazars.com (VAT bad-debt 2027 rules).
