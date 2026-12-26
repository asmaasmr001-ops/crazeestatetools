# CrazyEstateTools — Claude Audit Data Pack, 5 Sample Pages (25 Dec 2026)

Purpose: external audit input. Sayyed checks UI/UX and 41 rules first and approves; only then this pack plus the 5 HTML files go to Claude for final audit. Nothing here is approved yet. No GitHub push or deploy was done in this pass.

## Site plan (approved 25 Dec 2026)
- Total 365 pages: Home 1, category hubs 8, keyword pages 350 (84 tools, 243 info, 23 services), trust/legal 6.
- Categories: Mortgage, Loans & Refinance 67; Market, Guides & Property Basics 56; Selling, Agents & Commission 49; Tax, Insurance, Warranty & Home Costs 46; Home Equity & HELOC 44; Buying, Offers & Closing 42; Investment & Commercial 23; Rental, Landlord & Property Management 23. Sum = 350.
- Source: `~/workspace/your_files/crazyestatetools-final-page-plan-2026-12-25.md`
- Rules: `general-website-rules-final-2026-12-13.md` (41 rules). Checklist: `crazyestatetools-sample-pass-checklist-final-rules-2026-12-18.md`.
- Locked keyword data: `real-estate-primary-keywords-work-first-2026-12-09__3.csv` (600 rows, 350 SERP-coded: code 3 = 32, code 2 = 42, code 1 = 92, code 20 = 46, code 0 hard = 138; 250 unchecked, not in build set). Volume = US volume, KD from same file. Secondary keywords below are real rows from this same 600 list, not invented. Where a secondary has its own coded page in the 350, Rule 8 applies: internal link, never a competing heading.

## Page 1 — Home (`index.html`)
- Primary keyword: none (home page, brand + category intent). H1: "Smart Calculators for Smarter Real Estate Decisions".
- Type/category: Home, separate. Counts shown: 84 tools, 243 guides, 23 service pages (350 keyword pages in plan).
- Secondary/related terms on page: mortgage payment, rent, cap rate, closing costs, property costs. Source: `research/home-research-2026-12-13.md` (competitor calculator hubs grouped buying, investing, closing, rent tools; entities mortgage, cap rate NOI/value, closing costs, DSCR, rent vs buy). No volume claimed for these on the page.
- Tool: quick mortgage calculator, $400,000 price, 20% down, 6.5% assumed rate, 30 years = $2,023/month, loan $320,000. Verified in rendered check.
- Data sources: keyword counts from locked list and approved plan; no live rates claimed.

## Page 2 — Tool (`first-lien-heloc-calculator.html`)
- Primary keyword: first lien heloc calculator. Volume 5,500 US, KD 2, SERP code 3 (very easy), Type Tool, list row #16, source column "calculator.net;seed".
- Category by plan mapping: Home Equity & HELOC (44 pages). Note: sample also linked from Mortgage hub related section.
- Secondary keywords (real rows, same 600 list): heloc calculator 34,000 KD14 code 0; heloc payment calculator 19,000 KD13 code 0; heloc loan calculator 9,800 KD14 code 0; heloc payment calculator free 4,800 KD15 code 0; heloc payoff calculator 1,800 KD3 code 0; heloc repayment calculator 1,800 KD13 code 0; heloc interest only calculator 900 KD5 code 0. Most have their own coded pages, so Rule 8 internal-link treatment, not competing headings.
- Facts and sources: `research/tool-research-2026-12-13.md`. Competitors named there: lendmire, wearecalculator, freemandouglas, recatools. Facts used: first lien HELOC replaces mortgage, first position, line = value x max LTV, variable index plus margin, draw then repayment, CFPB guidance referenced. Example $500,000 home at 85% LTV = $425,000 line, $350,000 payoff leaves $75,000 available, 7% is user assumption only. Rendered check result $425,000 verified.

## Page 3 — Info (`what-does-contingent-mean-in-real-estate.html`)
- Primary keyword: what does contingent mean in real estate. Volume 15,000 US, KD 4, SERP code 0 (hard), Type Info, list row #4, source column "seed".
- Category by plan mapping: Buying, Offers & Closing (42 pages).
- Secondary keywords (real rows, same 600 list): contingent meaning real estate 2,600 KD5 code 0; contingent meaning in real estate 1,700 KD4 code 0; contingent in real estate 1,600 KD5 code 0; what is contingent in real estate 1,500 KD2 code 0; what does contingent mean on a real estate listing 1,400 KD1 code 20; contingent real estate 1,100 KD4 code 0; contingent real estate meaning 1,000 KD4 code 0. Cannibalization risk for Claude to audit: several near-identical variants are coded as separate pages in the 350; Rule 8 and Rule 39 (no near-duplicate pages) may require folding some into this page as sections instead of separate pages. Decision is Sayyed's, flagged not silently changed.
- Facts and sources: `research/info-research-2026-12-13.md`. Sources named: nashvillesmls, quickenloans, jvmlending, realestateexamninja, sofi. Facts: accepted offer plus conditions and deadlines, financing/appraisal/inspection/home sale/title types, contingent vs pending vs sold. No universal fixed period claimed. Embedded deadline tool and CSS infographic on page. Video placeholder honestly labelled, video rule pending (Rule 30).

## Page 4 — Service (`commercial-real-estate-agent.html`)
- Primary keyword: commercial real estate agent. Volume 3,200 US, KD 5, SERP code 3 (very easy), Type Service, list row #65, source column "seed".
- Category by plan mapping: Investment & Commercial (23 pages), because "commercial" matches before "agent" in mapping order. Borderline: could sit in Selling, Agents & Commission. Flagged for Sayyed/Claude, not silently moved.
- Secondary keywords (real rows, same 600 list): commercial real estate broker 1,800 KD3 code 3; what is commercial real estate 1,800 KD5 code 1; commercial real estate appraisal 1,000 KD2 code 1; how to buy commercial real estate 900 KD4 code 20; how to get into commercial real estate 900 KD4 code 1; commercial real estate development 700 KD2 code 2. Unchecked rows (not in 350 build set): commercial real estate loan calculator 1,400 KD12, commercial real estate calculator 600 KD4, commercial real estate mortgage calculator 600 KD10.
- Facts and sources: `research/service-research-2026-12-13.md`. Sources named: passive.investments, kdsdevelopment, rodneydavis, mhlre. Facts: verify license, closed deals in type/market, written plan, commission negotiable, dual agency conflicts, broker supervision. No standard commission rate claimed, estimator uses user input (rendered check: 4% of $1,000,000 = $40,000). No listings, reviews or agent matching claimed.

## Page 5 — Category Hub (`mortgage-loans-refinance.html`), built 25 Dec 2026
- Primary keyword: none (category hub). H1: "Mortgage, Loans & Refinance". Title: "Mortgage, Loans and Refinance Calculators" (41 chars).
- Category: Mortgage, Loans & Refinance, 67 planned pages (48 tools, 18 info, 1 service), derived from the 350 coded rows with the same mapping logic used for the approved plan counts.
- Hub lists all 67 real primary keywords with type and US volume from the locked list, search box and type filter (All 67 / Tools 48 / Guides 18 / Services 1). Every listed page is marked "Planned, not live yet" with no links, so no dead or fake links. Top planned by build order include recast mortgage calculator 6,400 code 2, mortgage recast calculator 7,800 code 1, interest only mortgage calculator 5,800 code 1, commercial mortgage calculator 8,300 code 20, fha loan calculator 15,000 code 0, va loan calculator 11,000 code 0.
- Mapping borderline rows for audit: rental application form pdf, free rental application, rental application, home rental application, rental application pdf/template landed here because mapping matched "application"; real estate forecast next 5 years landed here because mapping matched "recast" inside "forecast"; manufactured/mobile home loan rows are here. Counts still match approved plan exactly (67 = 48/18/1). Moving rows between categories changes approved counts, so it needs Sayyed approval.
- Tool above fold: same quick mortgage calculator as home, $400,000 / 20% / 6.5% / 30 years = $2,023, loan $320,000, verified rendered. No live rates, listings or matching claims.

## 41-rules checklist result per page (25 Dec 2026 audit)
All 5 pages: exactly 1 H1; meta title 41 to 53 chars (limit 60); meta description 126 to 137 chars (limit 160); direct answer 58 to 64 words (Rule 10 range 50 to 70); 16 visible FAQs with matching FAQPage schema count 16 (Rule 11); full value stack present: tool above fold, free PDF section, paid kit section, Listen, Print, Share, mascot chatbot, table of contents, breadcrumbs, email signup, related pages, internal links between all 5 samples, author/date box, schema (Rule 16); no em dashes (Rule 36); no dead "#" links; old pre-plan counts 191/382 removed, plan counts 84/243/23 shown.
Fixes made in this pass: category hub built; email signup and author/date box added to the 4 older samples; FAQ "Question N:" prefixes removed from visible text and schema; counts updated to approved plan; date updated to 25 December 2026; calculator initial results now render on load (home $2,023, HELOC $425,000, commission $40,000) instead of blank until input; hub link added to nav and related sections.
FAQ honesty note: FAQs are PAA-style questions from competitor headings and page topic (research files say "PAA style"), not a scraped live People Also Ask export. Claude should audit them as such; a fresh live PAA pull per page is still owed before bulk build.

## Rendered check scope (25 Dec 2026)
Headless Chromium, desktop 1280x900 and mobile 390x844, all 5 pages, screenshots taken. Click-tested: mascot open and ask (answers from page FAQ or honest do-not-know), first FAQ accordion opens, Share button, Print button (stubbed), calculator results as above, hub search "va loan" shows 3 of 67, hub Tools filter combined shows 2, reset shows 67 of 67. No horizontal overflow on any page at either size. Not tested: real speech synthesis voice output, real print dialog, real Web Share sheet, live URL behaviour (no deploy in this pass), Core Web Vitals numbers (local file render only, Rule 41 numbers owed on deployed URL).

## Known gaps, Sayyed lane and pending
- Social mining (Reddit, Quora, YouTube, Facebook, Instagram, TikTok, X, LinkedIn, Medium) not done for any sample; research files record this gap honestly. Rule 5 not yet satisfied.
- Free PDF and paid kit are labelled placeholders. Gumroad account, listing, price and files are Sayyed lane. No payment taken.
- Video: pending under Rule 30, no video rule locked. Info page placeholder labelled.
- Named author, reviewer, contact email: placeholder box on every page, owner to supply, nothing invented.
- Email signup: placeholder form, collects nothing, provider connection is owner lane.
- Design: neon aqua/gold is owner-chosen style (Rule 29 exception). Home design not declared final by Sayyed; these samples are ready for his UI/UX and 41-rules check, not approved.
- Mascot character/logo direction not chosen; current button is a generic house glyph answering only from page FAQ data.
- Repo name typo `crazeestatetools` vs `crazyestatetools`, public now, private at end, Vercel deploy pending. Push/deploy gate is separate and was not done in this pass.
- Bonus keywords (6 calculator candidates 356,000 volume, bill of sale template 38,000) are record only, not in the 365 plan, need Sayyed plus Ghaffar go and duplicate check.
