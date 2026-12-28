# Blog log

One entry per blog run, newest at the bottom. See `BLOG-PLAYBOOK.md`, section 9.

## 2026-09-17, first batch (written and fact checked in the owner's session)

- Posts: land-transfer-tax-markham, closing-costs-buying-home-markham, fhsa-and-home-buyers-plan, markham-go-train-commute, markham-property-tax, condo-status-certificate-markham
- Each post was researched from primary sources by one writer, then every claim was re-opened and checked by a separate fact checker
- Claims removed because they could not be verified: an 8% sales tax figure on mortgage insurance premiums, "statement of adjustments" proration wording, a "generally $16,000" FHSA room statement, an indexing statement on the $100 status certificate fee
- Follow-up commit the same morning: H1 changed to include the keyword ("Joint tenancy or tenants in common: how Ontario co-buyers take title"), added the refund page's spouse rule (no refund to either spouse if one owned an eligible home while they were spouses) and removed two unsourced frequency words
- IndexNow: 200 for 3 URLs. The post URL still returned 404 a little over three minutes after the push, while the Cloudflare Pages build was still in progress
- Needs owner attention: the first commit (e6c812f) went in under the github-actions[bot] noreply email, because the scheduled prompt takes the email from `git log -1` and the latest commit is the daily listing counts bot. This will repeat every run. Change the prompt to use KCDryan@users.noreply.github.com directly

## 2026-09-20, downsizing batch of three (owner's session)

- Posts: sell-first-or-buy-first-downsizing-markham, how-long-downsizing-takes-markham, what-downsizing-clients-taught-us
- All three set `guide: downsizing-markham` and link to the guide, written to strengthen the pillar page while it sits at the bottom of page one for "markham downsizing"
- The experience post is built only on material the team already publishes: the five client stories in `src/data/client-stories.json` and Kirby's published role and approach. No sales volume, years in business or client anecdote was invented, and the published prices were left on the guide and the client stories page rather than repeated without their dates
- Follow-up commit the same morning: H1 changed to include the keyword ("Joint tenancy or tenants in common: how Ontario co-buyers take title"), added the refund page's spouse rule (no refund to either spouse if one owned an eligible home while they were spouses) and removed two unsourced frequency words
- IndexNow: 200 for 3 URLs. The post URL still returned 404 a little over three minutes after the push, while the Cloudflare Pages build was still in progress
- Needs owner attention: the first commit (e6c812f) went in under the github-actions[bot] noreply email, because the scheduled prompt takes the email from `git log -1` and the latest commit is the daily listing counts bot. This will repeat every run. Change the prompt to use KCDryan@users.noreply.github.com directly

## 2026-09-21, mortgage-stress-test-markham

- Primary keyword: mortgage stress test canada
- Words: about 1309 in the body
- Sources checked: OSFI minimum qualifying rate page (5.25% floor, 2% buffer, annual review, straight switch rule, page dated January 29, 2026), FCAC Preparing to get a mortgage (stress test for insured and uninsured, 39% GDS, 44% TDS, refinance and HELOC), FCAC down payment page (minimum down payment tiers, insurance under 20% down), Finance Canada December 15, 2024 and September 2024 releases ($1.5 million insured cap, 30 year amortization, insured switch at renewal)
- Claims verified: 18. Claims removed because they could not be verified: 1 (that renewing with the same lender needs no stress test). FCAC's down payment page still says insurance is unavailable at $1 million or more, which contradicts its own table and Finance Canada, so the post cites Finance Canada for the cap
- Worked example payments and incomes recalculated in code
- Follow-up commit the same morning: H1 changed to include the keyword ("Joint tenancy or tenants in common: how Ontario co-buyers take title"), added the refund page's spouse rule (no refund to either spouse if one owned an eligible home while they were spouses) and removed two unsourced frequency words
- IndexNow: 200 for 3 URLs. The post URL still returned 404 a little over three minutes after the push, while the Cloudflare Pages build was still in progress
- Needs owner attention: the first commit (e6c812f) went in under the github-actions[bot] noreply email, because the scheduled prompt takes the email from `git log -1` and the latest commit is the daily listing counts bot. This will repeat every run. Change the prompt to use KCDryan@users.noreply.github.com directly

## 2026-09-21, closing-day-ontario-markham

- Written on the owner's request in a session on a second computer, as a second Monday post the same day
- Primary keyword: closing day ontario
- Words: about 1,490 in the body
- Sources checked: CMHC newcomer guide PDF (closing day sequence, certified cheque, 30 to 90 day closing), CMHC closing and moving day page, CMHC home cost page (insurance in place on closing, adjustments), LawPRO buying and selling guide (6:00 p.m. deadline, business day, busy dates, title searches, undertakings, tax split, rental equipment, Toronto only municipal LTT), ontario.ca land registry overview (electronic registration), ontario.ca land transfer tax and first-time buyer refund pages ($4,000, electronic affidavit, 9 months, 18 months), RECO pre-closing visits, RECO Bulletin 7.1 (lockbox codes), RECO buyer's checklist, FCAC home insurance (loss payee clause), City of Markham property tax FAQ (supplementary bill on new homes), tax account changes and water billing pages
- Claims verified: 24. Claims removed because they could not be verified: 4 (lenders requiring insurance as a general statement, late funds as the most common cause of delays, closings usually finishing well before 6:00 p.m., pre-closing visit clauses being common). FSRA's title insurance page returned 403, so title insurance is covered only by a link to the closing costs post. LawPRO's statement that registry offices close at 5:00 p.m. was left out as likely outdated under electronic registration
- Follow-up commit the same morning: H1 changed to include the keyword ("Joint tenancy or tenants in common: how Ontario co-buyers take title"), added the refund page's spouse rule (no refund to either spouse if one owned an eligible home while they were spouses) and removed two unsourced frequency words
- IndexNow: 200 for 3 URLs. The post URL still returned 404 a little over three minutes after the push, while the Cloudflare Pages build was still in progress
- Needs owner attention: the first commit (e6c812f) went in under the github-actions[bot] noreply email, because the scheduled prompt takes the email from `git log -1` and the latest commit is the daily listing counts bot. This will repeat every run. Change the prompt to use KCDryan@users.noreply.github.com directly

## 2026-10-02, eight downsizing and seniors posts from the SEO audit

- Written on the owner's request ("create everything" after the October 2 SEO audit), each by a research writer working from primary sources, then checked with check-style, check-blog and npm run verify
- selling-a-parents-house-markham. Keyword: selling parents house markham. Sources: ontario.ca power of attorney, guardianship, probate and long-term care pages, Substitute Decisions Act (e-Laws), CRA principal residence and Folio S1-F3-C2. Left out: Land Registry requirements for attorney sales (only a 1994 bulletin found), principal residence rules for vacant homes
- power-of-attorney-sell-house-ontario. Keywords: can power of attorney sell a house ontario, selling without power of attorney. Sources: ontario.ca power of attorney, guardianship, OPGT and probate pages, Substitute Decisions Act sections, O. Reg. 100/96. Left out: joint ownership mechanics, OPGT fees and timelines, attorney compensation
- life-lease-housing-markham. Keywords: life lease markham, 55+ communities markham. Sources: ontario.ca life lease guide (updated January 7, 2026), O. Reg. 88/04 land transfer tax exemption, OHRC age and housing policy, CAO status certificates, Bethany Lodge (Bethany Courts named factually). Note: OHRC says only 65+ housing is protected, so age rules are described neutrally with advice to see a lawyer
- markham-seniors-property-tax-relief. Keyword: markham property tax seniors deferral. Sources: markham.ca senior tax relief and tax relief and rebates pages (2026 rules), york.ca, CRA and ontario.ca Senior Homeowners' Property Tax Grant (up to $500). Left out: whether interest applies to deferrals
- condo-vs-retirement-home-markham. Keywords: condo vs retirement home, retirement homes markham cost. Sources: ontario.ca care options and long-term care pages ($70.00 a day basic co-payment from July 1, 2026), RHRA FAQ and register, CAO fees and status certificates, markham.ca tax bill, TRREB mw2608. Left out: all retirement home prices
- retiring-in-markham. Keyword: retiring in markham. Sources: Oak Valley Health, YRT fares and On-Request 65+, GO seniors, ontario.ca seniors transit tax credit, markham.ca older adults pages, Markham Public Library. No "good place" judgements
- parent-moving-to-retirement-home-house. Keyword: moving parents to retirement home what to do with house. Sources: CRA principal residence (change in use, 45(2) election), T776, Residential Tenancies Act and standard lease, ontario.ca long-term care co-payments. Left out: rent guideline, vacant home insurance specifics, vacancy tax
- stay-or-sell-aging-in-place-ontario. Keywords: aging in place grants ontario, renovate or downsize. Sources: CRA Home Accessibility Tax Credit, Multigenerational Home Renovation Tax Credit, Budget 2025 measures, Ontario Seniors Care at Home Tax Credit, 2023 Ontario fact sheet (Seniors' Home Safety Tax Credit ended after 2022), markham.ca permits. Left out: York Region homeowner grants (none open confirmed), renovation costs
- Needs owner attention: none beyond normal review. The OHRC note on age-restricted housing is worth reading before promoting the life lease post

## 2026-10-06, eight posts dated October 3 to 6 (two a day)

- Written on the owner's request, each by a research writer (Sonnet) from primary sources, then checked with check-style, check-blog and npm run verify
- title-insurance-ontario (Oct 3). Keyword: title insurance ontario. Sources: FSRA Understanding Title insurance (opened in a browser and checked line by line, since the writer was blocked), FCAC Buying a home. Left out: premium amounts
- markham-water-bill (Oct 3). Keyword: markham water bill. Sources: markham.ca rates page, Alectra billing pages. Left out: due dates, late fees, account setup fee
- principal-residence-exemption-downsizing (Oct 4). Keyword: principal residence exemption downsizing. Sources: CRA principal residence page, Folio S1-F3-C2. Left out: inclusion rate, penalties
- condo-fees-markham (Oct 4). Keyword: condo fees markham. Sources: Condominium Act 1998, CAO pages. Left out: any typical fee amounts
- home-inspection-ontario-buyers (Oct 5). Keyword: home inspection ontario. Sources: ontario.ca, RECO, CMHC, FCAC. Left out: Home Inspection Act 2017 status, Tarion
- deposit-on-a-house-ontario (Oct 5). Keyword: deposit on a house ontario. Sources: RECO deposit insurance, FAQ and Bulletin 8.1, FCAC, Tarion, ontario.ca. Left out: typical deposit percentage, the trust deposit timing rule
- selling-house-in-probate-ontario (Oct 6). Keyword: selling house in probate ontario. Sources: ontario.ca apply for probate, estate administration tax. Left out: listing before the certificate is issued
- estate-administration-tax-ontario (Oct 6). Keyword: estate administration tax ontario. Source: ontario.ca Estate Administration Tax (one source only; the return page and the Act would not load). Worked example recalculated: $9,150 on $660,000
- Needs owner attention: the probate and estate tax posts are law heavy and worth a read; the "15 business days" probate figure is ontario.ca's "typically"

## 2026-10-07, no post published (Wednesday, selling a home in Markham)

- Topic considered: Selling your Markham home: a step by step timeline (left unticked)
- Reason: WebFetch to reco.on.ca, ontario.ca, canada.ca, cmhc-schl.gc.ca and markham.ca all returned EGRESS_BLOCKED from the network egress proxy, so no primary source page could be opened this run. WebSearch snippets are not an opened page, so nothing could be cited or verified
- Claims verified: 0
- Needs owner attention: the egress proxy allowlist for this environment needs the government and regulator domains in playbook section 4 (reco.on.ca, ontario.ca, canada.ca, cmhc-schl.gc.ca, markham.ca at minimum) before posts can resume

## 2026-10-07, real-estate-commission-ontario

- Topic taken from Wednesday: How real estate commission works in Ontario. The earlier no-post entry for today (selling timeline) was a blocked-sources run on the cloud environment; this run ran locally with working access
- Primary keyword: real estate commission ontario
- Words: about 1,650 in the body
- Sources checked (each re-opened and every quoted sentence matched against the page text): RECO consumer page on signing a contract with a brokerage, RECO Bulletin 2.3 (representation agreements), RECO Bulletin 6.2 (remuneration clause in an agreement of purchase and sale), CRA GST/HST in special cases, CRA GST/HST place of supply (13% for Ontario)
- Claims verified: 37 quoted sentences matched. Claims removed because they could not be verified: what happens to commission if a deal does not close (no primary source found, now only a checklist question), Competition Bureau material (investigation notice only), statute and regulation section numbers (e-Laws pages would not render, so every legal requirement is attributed to RECO and not to the Act). Worked example ($800,000 at 4% of the first $500,000 plus 3% of the rest, $29,000, HST $3,770, total $32,770) recalculated and labelled as made-up rates
- Needs owner attention: no statute or regulation text was read, so the post says what RECO says the rules require. The HST line assumes the brokerage is registered and that Ontario's 13% place-of-supply rate applies, and the post says so. Concurrent npm run verify runs from other sessions in this folder collided with this run's build and Tina schema check until they finished; the final verify passed with nothing else running

## 2026-10-09, porting-mortgage-canada-when-you-move-up

- Friday theme: upsizing. Topic taken: Porting a mortgage in Canada when you move up
- Skipped first: "Bridge financing explained for move-up buyers" (left unticked). Reason: the FCAC bridge page returned 404 and the searches surfaced only lender, broker and content-site pages, which the playbook does not allow as sources. `sell-first-or-buy-first-downsizing-markham` already explains bridge financing in its body and FAQ, so the topic would repeat that post.
- Primary keyword: porting a mortgage canada
- Words: about 1,017 in the body (below the 1,200 target; only two primary pages could be opened for this topic, so nothing was padded)
- Sources opened this run: FCAC "Reduce prepayment penalties" (page details date October 15, 2025; first fetch timed out, retry succeeded) and CMHC "Mortgage loan insurance portability" (no effective date on the page, copyright 2026). FCAC "Choosing a mortgage" timed out and was not used.
- Claims verified: 22 against the two pages. Claims removed because they could not be verified on an opened page: that porting spares you from breaking your contract, that a transfer to another lender cannot be ported, and that the lender must be asked before you list or make an offer (these came from search snippets only). The $3,000 interest figure in FCAC's example was recalculated and checks out.
- Worked premium credit example is labelled as illustrative ($10,000 premium is made up; only CMHC's percentages are used).
- Needs owner attention: the CMHC portability page says a request must be received within 6 months of the original closing date, and also says insurance is portable beyond 2 years. The post states both and says the lender or CMHC must confirm which applies. Please check this with CMHC before promoting the post.
- verify: passed (house style, blog, photos, translations, tina lock, build, links, thin pages)

## 2026-10-12, no post published (Monday, first time home buyers)

- Topic taken: Offer dates and bidding in Ontario: how multiple offers work (left unticked). Primary keyword: multiple offers ontario
- A post was written and fact checked but not published, because `npm run verify` fails at the house style step on a file this run did not create: `src/content/blog/quick/best-commuter-towns-by-train-in-the-gta.mdx` contains the American spelling "realize" (line 54 of the file, reported as line 52 of the body). That file arrived in commit 4b93d55 on October 9, 2026 from tinacloud-app[bot] ("TinaCMS content update"). Playbook section 2 says not to fix it, so nothing was changed. `npm run check:blog` passed with the new post in place; the build, link and thin page steps were never reached
- The draft is saved outside the repository at `/Users/ryanchan/Kirby Chan Markham/blog-drafts/multiple-offers-ontario-how-they-work.mdx` (about 1,550 words, 9 sections, so one needs merging to meet the 5 to 8 rule). It must be checked against the sources again before any later run publishes it
- Sources opened this run, all reco.on.ca: Competing offers (buyers), About open offers, Bulletin 4.1 Number and content of competing offers, Bulletin 4.2 Managing a delayed offer presentation process, Inquiring about the number of offers on a property, TRESA FAQs, Know the risks of representing yourself, Bulletin 2.4 Dealing with a self-represented party, Signing a contract with a real estate brokerage. Each page was downloaded again after the writer finished and every claim matched against the page text
- Claims verified: 40. Reworded after the check: 7 (for example, Bulletin 4.2 says a delayed presentation "depends on" communicating the date and time, not that it must be communicated). Left out because no opened page supports them: that a seller may accept, reject or counter any offer, brokerage record keeping for offers, pre-emptive offers (Bulletin 4.3 not opened), any statute or regulation section number, any Markham bidding statistic
- Needs owner attention: change "realize" to "realise" in the quick post above (or fix it in TinaCMS, where it was written), otherwise every scheduled blog run will stop at the same step. Posts saved through TinaCMS are not passing the house style check before they reach main

## 2026-10-13, two posts at the owner's request

- multiple-offers-ontario-how-they-work. Keyword: multiple offers ontario. This is the draft written on October 12 (saved then outside the repository because verify failed on a Tina post). Re-checked this run against nine reco.on.ca pages reopened today; eight cited. Reworded or cut: open bidding in the media, "no rules for how it is conducted", RECO fee and scope claim. Merged to eight sections
- selling-a-house-in-markham-timeline. Keyword: selling a house in markham. Sources opened: RECO signing a contract with a brokerage, RECO seller's checklist, RECO competing offers, RECO open offers, CRA principal residence page. Left out: commission rates, days on market, prices, typical condition lengths, TRESA clause numbers. Steps 4, 6 and 7 carry no source of their own, so I cut the process detail that no opened page supports and kept the stage names and the RECO checklist items
- Fixed one word in the Tina post best-commuter-towns-by-train-in-the-gta ("realize" to "realise") so the house style check passes again. It stopped the October 12 run
- Needs owner attention: Tina posts that fail the house style check stop every scheduled blog run. Cloudflare repairs them in its own build, but a local run does not. The timeline post's marketing step is thin

## 2026-10-14, no post published (Wednesday, selling)

- Topic taken: Seller property disclosure in Ontario: what you must say (left unticked). Primary keyword: seller disclosure ontario. Slug planned: seller-disclosure-ontario-markham
- Skipped first (left unticked): "Pricing a home in Markham: how comparable sales work" (no primary source explains comparable sales or listing price; only brokerage and content sites, which the playbook bans); "Preparing a Markham home for sale" (RECO seller's checklist is the only primary page and has a few sentences); "What a listing agreement commits you to under TRESA" (same question and RECO sources as real-estate-commission-ontario); "Building permits in Markham ... open permit" (markham.ca pages opened say when a permit is needed but nothing about open permits or what they do to a sale). "Best time of year to sell" and "What a seller pays at closing" were not researched this run
- A draft was written (about 1,445 words, 8 sections) and `npm run check:blog` passed with it, but it was not published because `npm run verify` fails at the house style step on a file this run did not create: `src/content/blog/quick/greensborough-markham-homes-for-sale-why-the-train.mdx` line 29 has an em dash in a source name. That file arrived in commit a116011 on October 13, 2026 from tinacloud-app[bot] ("TinaCMS content update"). Playbook section 2 says not to fix it
- The draft is saved outside the repository at `/Users/ryanchan/Kirby Chan Markham/blog-drafts/seller-disclosure-ontario-markham.mdx`. Sources opened: RECO Bulletins 7.3 (material facts), 7.4 (facts a seller has a legal obligation to disclose), 7.5 (stigmas), 3.1 (disclosures, consents and acknowledgements), RECO seller's checklist, markham.ca building permit process. Several claims (latent and patent defect definitions, buyer beware, stigma examples, litigation after closing) were matched only against fetch summaries, not verbatim page text, so the draft must be re-checked against the full RECO pages before any later run publishes it
- Claims left out because no opened page supports them: what an open permit does to a sale, Markham penalties for unpermitted work, effective dates for Bulletins 7.4 and 3.1, OREA Form 299
- Needs owner attention: (1) fix the em dash in the Greensborough quick post (in TinaCMS or the file), otherwise every scheduled blog run will stop at the same step. This is the second Tina post in a week to fail the house style check. (2) That same post cites another brokerage's directory ("Greater Toronto Home Pros / The Polsinello Team") as a source, which BLOG-PLAYBOOK section 4 does not allow

## 2026-10-16, no post published (Friday, upsizing)

- Topic not taken. `npm run verify` fails at the house style step before any writing, on a file this run did not create: `src/content/blog/quick/greensborough-markham-homes-for-sale-why-the-train.mdx` line 29 has an em dash in a source name. The same failure stopped the October 14 run. Playbook section 2 says not to fix files outside the three allowed, so nothing was researched or written
- Sources opened this run: none
- Needs owner attention: fix the em dash in that Greensborough quick post (in TinaCMS or the file), otherwise every scheduled blog run will keep stopping at the same step. It also cites another brokerage's directory as a source, which BLOG-PLAYBOOK section 4 does not allow

## 2026-10-16, townhouse-to-detached-markham-costs

- Second Friday run. The Tina blocker from this morning is cleared: the Greensborough em dash was fixed in PR #3 (0951a91) and `npm run verify` passed on main before writing
- Skipped first (left unticked again): "Bridge financing explained for move-up buyers". The FCAC bridge financing page still returns 404, and a search limited to canada.ca, cmhc-schl.gc.ca, fsrao.ca, osfi-bsif.gc.ca and ontario.ca found no consumer page that explains bridge loans (only the Canadian Armed Forces relocation directive and CMHC insurance pages). `sell-first-or-buy-first-downsizing-markham` already covers bridge financing in its body and FAQ
- Topic taken: From townhouse to detached in Markham: what the step up costs
- Primary keyword: townhouse to detached markham
- Words: about 1,260 including tables
- verify: passed after one fix (the upsizing service link first pointed to /services/upsizing/, which does not exist; changed to /upsizing-markham/)
- Sources opened this run: TRREB Market Watch September 2026 PDF (Markham rows for detached, link, semi, att/row/townhouse and condo townhouse, plus the Markham MLS HPI detached benchmark), ontario.ca Calculating land transfer tax (updated April 22, 2026), FCAC Saving for a down payment (page details 2025-10-15), Department of Finance release of December 15, 2024 (insured price cap raised to $1.5 million, 30 year amortization for first-time buyers and new builds), CMHC Mortgage loan insurance costs (premium table, Ontario PST note)
- Claims verified: 31. Worked figures recalculated: land transfer tax on $1,380,000 ($24,075), minimum down payments at $1,380,000, $1,499,000 and $1,500,000 ($113,000, $124,900, $300,000), CMHC premium at 91.8% loan to value ($50,680), the price gaps ($463,010 on medians, $556,180 on averages) and the worked example table. The equity example ($920,000 sale, $450,000 mortgage, $45,000 costs) is labelled as made up
- Claims removed because they could not be verified on a page opened this run: that Markham has no municipal land transfer tax (true per the existing LTT post, but no page opened today says so), that move-up buyers generally cannot get the first-time refund, a description of how the MLS HPI works, and the 25 year amortization limit for other insured buyers
- Needs owner attention: the FCAC down payment page still contains a sentence saying insurance is unavailable at $1 million or more, which contradicts its own table and the Department of Finance $1.5 million cap. The post follows the Department of Finance and the FCAC table. September figures are one month and small samples (30 townhouse sales), and the post says so

## 2026-10-19, joint-tenancy-tenants-in-common-ontario

- Monday, first time buyers. `npm run verify` passed on clean main before writing
- Skipped first (left unticked): "York Region schools: how to confirm a school boundary" (same intent as the quick posts york-region-school-boundary-map-finding-your-childs and wismer-commons-school-boundary-what-buyers, both from the last ten days); "Markham townhouses: freehold or condo" (covered by the quick post freehold-townhouse-markham-condo-fees-what-buyers-miss and by townhouse-to-detached-markham-costs)
- Topic taken: Buying a home with family members on title in Ontario
- Primary keyword: joint tenancy tenants in common ontario
- Words: 1,366 in the body, including tables
- Sources opened this run: Conveyancing and Law of Property Act s. 13 and Partition Act ss. 2 and 3 (e-Laws, read in the in-app browser because WebFetch gets an empty JavaScript shell), ontario.ca land registration bulletin 2000-6 (survivorship application and the Family Law Act s. 26(1) severance statement), ontario.ca first-time homebuyer land transfer tax refund page (proportional refund and parent and child example), ontario.ca estate administration tax page (jointly owned assets excluded). The statutes were matched against the rendered page text in the browser and the three ontario.ca pages against raw text pulled with curl, not against fetch summaries
- Claims verified: 18. Removed because no opened page supports them: HBP and FHSA limits for co-buyers (CRA pages opened did not address buying with others), what happens to a tenant in common's share at death, severance in general, that the lawyer decides the title wording or registers the transfer on closing day, and a line that many buyers sign co-ownership agreements
- verify: passed after one fix (the draft linked /services/first-time-buyers/, which does not exist; changed to /first-time-home-buyers-markham/)
- Follow-up commit the same morning: H1 changed to include the keyword ("Joint tenancy or tenants in common: how Ontario co-buyers take title"), added the refund page's spouse rule (no refund to either spouse if one owned an eligible home while they were spouses) and removed two unsourced frequency words
- IndexNow: 200 for 3 URLs. The post URL still returned 404 a little over three minutes after the push, while the Cloudflare Pages build was still in progress
- Needs owner attention: the first commit (e6c812f) went in under the github-actions[bot] noreply email, because the scheduled prompt takes the email from `git log -1` and the latest commit is the daily listing counts bot. This will repeat every run. Change the prompt to use KCDryan@users.noreply.github.com directly

## 2026-10-19, queued selling-a-house-in-ontario-costs, to publish 2026-10-28

- Wednesday, selling. Primary keyword: selling a house in ontario costs (was seller closing costs ontario; slug renamed from seller-closing-costs-ontario in the follow-up pass below). Topic: "What a seller pays at closing in Ontario"
- Skipped first: pricing and comparable sales, preparing a home for sale and the listing agreement (same reasons as the October 14 entry); best time of year to sell (would need monthly sales totals, which these drafts do not state)
- Different from the closest posts: markham-downsizing-costs covers a downsizer's sale and purchase together, and real-estate-commission-ontario covers commission only. This one covers what comes off a sale price: commission HST, prepayment penalties (FCAC), the Markham tax certificate fee, the buyer paying land transfer tax, CRA principal residence reporting and the non-resident 10 day notice and 25% holdback
- Sources opened: RECO seller's checklist and Bulletin 6.2, CRA GST/HST special cases and rate calculator, FCAC reduce your prepayment penalties, ontario.ca land transfer tax, CRA principal residence page, CRA disposing of certain Canadian property, markham.ca tax account changes
- Removed because no opened page supports them: the late designation penalty amount, who orders the tax certificate, how adjustments are split. The worked example is labelled as illustrative

## 2026-10-19, queued older-homes-markham-what-to-check, to publish 2026-10-30

- Friday, upsizing. Primary keyword: older homes in markham. Topic: "Buying a detached home in Markham: what to check on older houses"
- Skipped first: bridge financing (still no primary consumer page, as logged October 16)
- Different from the closest post: home-inspection-ontario-buyers covers what an inspection is. This one covers checks specific to older houses from sources it does not use: ESA on knob and tube and aluminum wiring, Health Canada on asbestos, Markham on pre-1953 lead service lines, the Private Plumbing Protection Rebate amounts and 2027 deadlines, the building permit list, the four heritage districts and Tree By-law 2023-164
- Sources opened: esasafe.com knob and tube and aluminum wiring pages, Health Canada asbestos and your health, markham.ca tap water quality, basement flooding prevention, building permit process, heritage districts, tree permit application

## 2026-10-19, queued conditions-in-an-offer-ontario, to publish 2026-11-02

- Monday, first time buyers. Primary keyword: conditions in an offer in ontario. Topic: "Conditions in an Ontario offer: financing, inspection and status certificate"
- Skipped first: York Region school boundaries and Markham townhouses (same reasons as this morning's entry)
- Different from the closest posts: home-inspection-ontario-buyers, condo-status-certificate-markham and multiple-offers-ontario-how-they-work each cover one piece. This one covers how conditions work as a set: CMHC on changing or cancelling the offer if a condition is not met, FCAC on why a pre-approval is not final approval, RECO on waiving conditions
- Sources opened: CMHC making an offer and closing the deal (PDF, read as page images), CMHC making an offer to purchase a home, CMHC condominium buyer's guide chapter 4, FCAC getting preapproved, RECO buyer's checklist and home inspections, ontario.ca what to know before buying a home, CAO status certificates
- Left out: typical condition lengths and what happens to the deposit when a condition fails (no opened page states them). The CMHC offer PDF is dated 2011, so confirm it is still current before publishing
- Needs owner attention for all three: BLOG-TOPICS.md was not ticked (this session was told not to edit it), so tick these three topics before another writer picks them. `npm run verify` stops at check:blog in this environment because `node_modules/yaml` is missing; run `npm ci` and then `npm run verify`. No new photos were used, so photo-credits.json is unchanged

## 2026-10-19, follow-up pass on the three queued drafts

- Wrote `research/markham-blog-map.md` (target query, required internal links and sources for each draft) and edited each post to it: target query verbatim in title, description, first paragraph, H1 and an H2; titles 60 characters or fewer; descriptions 145 to 155; every required link present and pointing at a built page or a published post
- Publishing order is now selling costs 2026-10-28, older homes 2026-10-30, conditions 2026-11-02
- Needs owner attention: tick `BLOG-TOPICS.md` as noted above

## 2026-10-21, not published selling-a-house-in-ontario-costs

- Wednesday run (Grokbot). Earliest draft was selling-a-house-in-ontario-costs (queued for 2026-10-28). Its photo hold is cleared: 0139200 replaced the 72ad8b6 photo
- Pre-publish checks passed: every dated figure re-read on its source today (13% Ontario HST, FCAC penalty rule, Markham tax certificate fee $146.00 as of January 1, 2026, CRA 10 day notice, $25 a day penalty with $100 minimum and $2,500 maximum, 25% or 50% holdback, Schedule 3 and T2091(IND)); target query in title, description, first paragraph, H1 and an H2; title 53 and description 148 characters; all five required links present; FAQ and sources filled; own photo, alt text and credit present and not used on the Toronto or North York sites
- Not published: `npm run verify` fails at check:style on a file this run did not touch, `src/content/blog/quick/neighborhood-built-from-relocated-buildings-what-to-know.mdx` (TinaCMS commit dbe169c, 2026-10-20), with 9 American spellings ("neighborhood"). The draft edit was reverted and nothing was pushed

### Needs owner attention

- Fix the American spellings in that quick post (in TinaCMS or the file), or have Claude make `npm run verify` apply the same quick post fixes the Cloudflare build applies. Until then every scheduled publish stops at the same step

- 2026-10-21, selling-a-house-in-ontario-costs, published (delayed from 8am by verify failure on quick post, fixed in 21fb446)

## 2026-10-23, multigenerational-home-markham

- Friday, upsizing. Primary keyword: multigenerational home markham. Topic: "Multigenerational homes in Markham: what buyers ask for"
- Skipped first: bridge financing (again no primary consumer page on canada.ca, cmhc-schl.gc.ca or fsrao.ca); older homes is already written and queued for 2026-10-30, so it is left unticked until it goes live; school catchments (two quick posts from the last ten days already cover York Region and Wismer boundaries)
- Different from the closest posts: legal-basement-suite-vs-finished-basement covers suite registration and stay-or-sell-aging-in-place names the MHRTC. This one is the purchase angle: full MHRTC eligibility (qualifying individual and relation, one claim per lifetime, unit must be newly created, purchase price not listed as an expense), CMHC Refinance terms for adding a suite (since January 15, 2025, 90% LTV, under $2,000,000, up to 4 units, 30 years, no rentals under 90 days) and Markham's three units per lot rule
- Words: about 1,400 body
- Sources checked: CRA MHRTC overview, who can claim and expenses pages; CMHC Refinance page; Department of Finance October 2024 secondary suites release; markham.ca registration of basement apartments and second suites
- Claims verified: 26, each against raw page text this run. Left out because no opened page confirmed them: Markham garden suite and coach house rules, Ontario ARU rules (ontario.ca returned 403), any property tax reduction for family-occupied units, the Canada Secondary Suite Loan Program
- Draft written by a Sonnet subagent and fact checked by the main run. Links fixed before publishing: Cornell quick post (draft), older homes post (future dated) and /services/upsizing/ (does not exist, used /upsizing-markham/)
- Needs owner attention: none

## 2026-10-23, queued markham-waste-collection-calendar (draft, dated 2026-10-07)

- Replaces the TinaCMS quick draft `greensborough-markham-homes-for-sale-a-buyers-guide` (draft, 2026-10-07), removed as a clear duplicate of the live quick post `greensborough-markham-homes-for-sale-why-the-train` (2026-10-13): same primary keyword "greensborough markham homes for sale", same Mount Joy GO and Wismer/Berczy comparison angle and the same FAQ questions
- Primary keyword: markham waste collection calendar (BLOG-TOPICS.md, Saturday list). Category moving-to-markham. Kept as a draft with the replaced draft's date
- First choice was "rouge national urban park markham", dropped because parks.canada.ca could not be reached from this environment, so nothing could be verified
- Different from the closest posts: retiring-in-markham mentions the windrow programme and assisted collection only. Nothing live covers collection frequency, set out rules, the 2026 blue box move to Circular Materials and Miller Waste, yard material dates, depots, road classes or winter parking
- Sources opened this run (raw page text via curl): markham.ca collection schedules, curbside collection, clear bag garbage, green bin, blue box, yard material, furniture and bulky items, apartments and condos, recycling depots, household hazardous waste, electronics and batteries, winter road services, who owns this road
- Photo: "Markham Suburbs in Winter" by Daniel Hu, CC BY 3.0, Wikimedia Commons, credited in photo-credits.json
- Words: about 1,550 body
- Needs owner attention: the collection schedules page says yard material runs April to December, while the yard material page gives April 7 to October 30, 2026. The post uses the dated 2026 page. Re-check every date before publishing and set the real publish date

### Queue review, 2026-10-23

Other queued drafts checked against live posts: living-in-unionville-markham-a-neighbourhood-guide (quick), cornell-markham-real-estate-what-makes-it-different (quick), older-homes-markham-what-to-check, conditions-in-an-offer-ontario, seller-disclosure-ontario, ontario-non-resident-speculation-tax, selling-tenanted-property-ontario and capital-gains-inherited-property-ontario. Also neighborhood-built-from-relocated-buildings-what-to-know (quick), set to draft upstream in d974182. None shares a target keyword with a live post, so none was replaced. Partial overlaps to watch: the Unionville draft sits close to the /unionville-markham/ guide and four live Unionville quick posts; the Cornell draft overlaps the /cornell-markham/ guide and the live downsizing-in-cornell quick post; NRST gets one sentence in land-transfer-tax-markham; inherited homes get one line in principal-residence-exemption-downsizing

## 2026-10-26, buyer-representation-agreement-ontario

- Monday, first time home buyers. Primary keyword: buyer representation agreement ontario. Topic: "What a buyer representation agreement commits you to under TRESA"
- Skipped first, in topic order: York Region school boundaries (two quick posts from the last ten days already target it: york-region-school-boundary-map and wismer-commons-school-boundary); freehold or condo townhouses (the live quick post freehold-townhouse-markham-condo-fees covers the same intent); conditions in an offer (already written as a draft queued for 2026-11-02, left untouched)
- Different from the closest posts: real-estate-commission-ontario is built on Bulletin 2.3 from the seller side (contents, holdover, remuneration clause, HST) and selling-a-house-in-markham-timeline covers designated and multiple representation for sellers. This one is the buyer's position: client versus self-represented party under TRESA (Bulletins 2.4 and 2.6, customer category removed December 1, 2023), the seller's agent's duty to share what you tell them, the RECO Information Guide before signing (Bulletin 2.1), buyer scope limits, team members named as designated representatives (Bulletin 2.2), what the buyer owes when the seller offers nothing and the remuneration clause route from the TRESA FAQs
- Words: about 1,700 body, 8 H2 sections
- Sources checked (all reco.on.ca, HTTP 200, raw page text this run): signing a contract with a real estate brokerage, know the risks of representing yourself, RECO Information Guide, understanding multiple representation, buyer's checklist, TRESA FAQs, Bulletins 2.1, 2.2, 2.3, 2.4 and 2.6. ontario.ca/laws not opened, so the statute itself is not cited
- Claims verified: 40, each matched to an exact sentence in raw page text by the main run. Left out because no page said it: any legal right for a buyer to cancel early (RECO only says the agreement should state termination terms), any fee amount or rate
- Draft written by a Sonnet subagent and fact checked by the main run. Fixes before publishing: added the missing RECO Information Guide source, cut from 9 to 8 H2 sections, reworded one table cell that was inference
- Needs owner attention: none

## 2026-10-28, best-time-to-sell-house-markham

- Wednesday, selling. Primary keyword: best time to sell house ontario (used as "best time to sell a house in Markham"). Topic: "The best time of year to sell a home in Markham"
- Skipped first, in topic order: pricing with comparable sales (the live quick post markham-home-value-what-your-home-is-really already has a comparative market analysis section for the same searcher); preparing a home for sale (no primary source says what is worth spending on, and step 3 of selling-a-house-in-markham-timeline covers preparation); listing agreement under TRESA (would be a near copy of buyer-representation-agreement-ontario from two days ago with the audience swapped, and real-estate-commission-ontario already covers listing agreement contents and holdover)
- Also ticked "What a seller pays at closing in Ontario" with slug selling-a-house-in-ontario-costs, published October 21
- Different from the closest posts: nothing on the site covers seasonality. The market reports and /markham-house-prices/ show one month; this post sets out Markham sales, new listings, days on market, sale to list ratio and months of inventory for every month from January 2025 to September 2026
- Words: about 1,320 body, 7 H2 sections, 2 tables
- Sources checked: 21 TRREB Market Watch PDFs (mw2501 to mw2609), each downloaded this run (HTTP 200) and the City of Markham all home types row read from the summary table. Each row was checked by dollar volume divided by sales equalling the average price, and September 2026 matches src/data/trreb-monthly.json and the September 2026 market report
- Claims verified: every table cell (105) and every prose figure against the extracted rows. Removed: a statement that the counts are not seasonally adjusted (no opened page says so). No price trend or prediction claims
- Draft written by a Sonnet subagent and fact checked by the main run
- Needs owner attention: none

## 2026-10-30, older-homes-markham-what-to-check

- Friday, upsizing. Primary keyword: older homes in markham. Topic: "Buying a detached home in Markham: what to check on older houses". This is the draft queued October 19 for today, re-verified in full this run and published by removing `draft: true`, the same way as selling-a-house-in-ontario-costs on October 21
- Skipped first: bridge financing (no primary consumer page, as logged October 16 and October 23, and `research/markham-blog-map.md` records that /upsizing-markham/ and sell-first-or-buy-first-downsizing-markham already own the intent)
- Different from the last ten days of posts: none covers knob and tube or aluminum wiring, asbestos, vermiculite, lead service lines, the plumbing rebate or the tree by-law. The live Unionville heritage quick post is linked rather than repeated. Today's TinaCMS quick post (jobs in Markham) carries a UTC date of October 30 but was committed the evening of October 29 Toronto time, so it did not count as today's post
- Words: about 1,630 including tables, 8 H2 sections, 9 internal links
- Sources checked this run: esasafe.com knob and tube and aluminum wiring, markham.ca tap water quality, basement flooding, building permit process, heritage districts and tree permit application (all HTTP 200, raw page text via curl); Health Canada asbestos and your health (curl timed out, read in the in-app browser). Commons file data for the photo confirms Main Street Unionville
- Claims verified: every claim in the body, takeaway, FAQ and tables, about 60, each matched to the source text. Rebate amounts, the April 30 and July 31, 2027 deadlines and the $20.50 tree fee are unchanged since October 19
- Reworded because no opened page said it: ESA described as the Ontario body overseeing electrical safety, "one of the costliest surprises in any house", "older houses have usually been renovated", "most larger private trees". Added from the sources: Markham encouraging owners to replace lead lines, Health Canada's advice not to disturb vermiculite or use the attic for storage, a link to the Unionville heritage post
- Commit identity: used the KCDryan noreply address, because `git log -1` currently returns the TinaCMS bot
- Needs owner attention: the post's photo is the Arch Tree House, a house on Main Street Unionville. Playbook section 5 bans photos of private homes. It was kept because commit 0a68cff chose it on purpose and photo files are off limits to this run; please confirm or swap it

## 2026-11-02, conditions-in-an-offer-ontario

- Monday, first time buyers. Primary keyword: conditions in an offer in ontario. Topic: "Conditions in an Ontario offer: financing, inspection and status certificate". This is the draft queued October 19 for today, re-verified in full this run and published by removing `draft: true`, the same way as selling-a-house-in-ontario-costs and older-homes-markham-what-to-check
- Skipped first, in topic order: York Region school boundaries (the quick posts york-region-school-boundary-map and wismer-commons-school-boundary already target it); freehold or condo townhouses (the quick post freehold-townhouse-markham-condo-fees covers the same intent)
- Different from the last ten days and the closest posts: home-inspection-ontario-buyers, condo-status-certificate-markham and multiple-offers-ontario-how-they-work each cover one piece. This one covers how conditions work as a set, with facts they do not use: the FCAC points on final approval and the options after a refusal, the Ontario statement that resale condos have no cooling-off rules and a table of what a buyer relies on when each condition is waived
- Words: about 1,470 body including tables, 8 H2 sections, 8 internal links
- Sources checked this run: CMHC making an offer and closing the deal (PDF, text extracted), CMHC making an offer to purchase a home, CMHC condominium buyer's guide chapter 4, RECO buyer's checklist and home inspections, ontario.ca what to know before buying a home (updated July 28, 2026), CAO status certificates (all HTTP 200, raw page text via curl); FCAC getting preapproved (curl timed out, read in the in-app browser). Also opened to test the 2011 PDF, not cited: CMHC Buying your first home in Canada (2016) and Homebuyers checklist (2009)
- Claims verified: every claim in the body, takeaway, FAQ and tables, about 40; all direct quotes string matched to the source text
- The October 19 note asked to confirm the 2011 CMHC PDF is current. It could not be confirmed: CMHC still serves it, but the current CMHC page and the 2016 guide do not repeat "you can change or cancel the offer, even if the seller has already accepted it". So that line was removed from the takeaway, short answer and FAQ, kept once in the body dated to 2011 and qualified with "your options depend on how your offer was written" (the wording of home-inspection-ontario-buyers). The FAQ answer on "legally binding" now names the guide's 2011 date
- Reworded because no opened page said it: "Many first-time buyers assume", "a seller may prefer an offer with fewer conditions", "the three a buyer meets most often", "of the request" on the 10 day deadline, "keep your contingency plan in writing". Trimmed the inspection, status certificate and waiver sections where they repeated the linked posts. Left out: typical condition lengths and what happens to the deposit when a condition fails (no opened page states them for Ontario)
- Research and rewrite done by the main run rather than a Sonnet subagent, because the post already existed and the work was checking quotes against raw text
- Commit identity: used the KCDryan noreply address, because `git log -1` currently returns the github-actions bot
- Needs owner attention: the post's photo is a Wikimedia CC0 shot of a Markham condo townhouse complex with a building number (316) readable on the sign. Playbook section 5 bans photos of private homes. Kept because photo files are off limits to this run; please confirm or swap it

## 2026-11-09, seller-disclosure-ontario

- Published from the queued draft after a source, figure and phone spot-check (no phone number in the post). Live 200, in sitemap-0.xml, own og:image, first on /blog/. IndexNow 200. Commit 0d743dc
- Drafts left after this publish: markham-waste-collection-calendar, ontario-non-resident-speculation-tax, selling-tenanted-property-ontario, capital-gains-inherited-property-ontario

## 2026-11-09, revised draft markham-waste-collection-calendar (still draft)

- Yard material corrected: every other week April to October, every week November to mid-December (curbside collection page), with the 2026 fall leaf season November 3 to December 11 (yard material page). Removed "April 7 to October 30, 2026", which the yard material page no longer gives. Updated takeaway, short answer, frequency table and the leaf section; added the 7 a.m. set out rule, bushel baskets, twigs, flowers and root balls, the no grass clippings in garbage rule and Earl Turcott as a garbage drop off
- Winter parking now dated November 15, 2026 to April 15, 2027, as the winter road services page states. "As published by the City in October 2026" changed to a November 2026 re-check
- Target keyword now in an H2: "How the Markham waste collection calendar works" (was "How often each stream is collected")
- Other facts (frequencies, set out times, holiday shift, clear bag rules, appliance fee, bulky items, blue box and Miller Waste, depots and prices, HHW depot, road standards, windrow programme, road ownership) were left as written: the page text supplied for this run matched them
- Changes follow the City page text in the task brief, which was checked against the live City pages. No sources added or removed
- Kept `draft: true`, the 2026-10-07 date and the photo. Not published
- Needs owner attention: set the real publish date before publishing
- Spot-checked by Markham against the live City pages on 2026-11-09 after commit 2c8940d: yard schedule, H2 keyword and winter parking dates match; left as a draft for a later publish


## 2026-11-09, Markham specificity: playbook rule and draft revisions (no publish)

- Owner instruction: "Make the blogs more specific to the cities." Added "Every post must be specific to Markham" under section 3 of `BLOG-PLAYBOOK.md` and fact check step 7 in section 8. No other playbook rule changed
- Revised drafts, all still `draft: true` with their dates, photos and slugs unchanged:
  - capital-gains-inherited-property-ontario: title, H1, three H2s, example and checklist now name Markham; new section on City of Markham tax certificate ($146.00 from January 1, 2026) and Property Ownership Change form (markham.ca tax account changes, added to sources); links to /blog/markham-property-tax/ and /services/estate-sales/. CRA rules unchanged and re-checked on the CRA capital gains page
  - selling-tenanted-property-ontario: title, H1 and checklist name Markham; new section on registering a two-unit house with Markham Fire ($260 inspection, $246 registration, pre-July 1, 1993 declaration, Bill 23 three units), from markham.ca basement apartments and second suites (added to sources). RTA and N12 rules unchanged; N12 instructions re-checked
  - ontario-non-resident-speculation-tax: title and two H2s name Markham. Rate and effective date re-checked on ontario.ca
  - quick/neighborhood-built-from-relocated-buildings-what-to-know: replaced the Tucson, Calgary and Los Angeles examples with Markham Heritage Estates (markham.ca page and the City's February 2021 administrative guidelines): 1988 origin, 42 lots, Highway 48 and 16th Avenue, eligibility, designation, heritage easement, City approval of exterior changes, five year forgivable mortgage. Headline, summary, quick answer and two FAQs updated; three non-primary sources removed, three markham.ca sources added
- Left alone: markham-waste-collection-calendar (revised in 2c8940d, already Markham-specific), quick/living-in-unionville-markham-a-neighbourhood-guide and quick/cornell-markham-real-estate-what-makes-it-different (already Markham-specific). No published post touched
- Needs owner attention: the relocated-buildings quick post still relies on Wikipedia and Seattle Met for the general house-moving mechanics section; replace or cut before publishing. Set real publish dates on all drafts before publishing

## 2026-11-09, quick/neighborhood-built-from-relocated-buildings-what-to-know: banned sources cut (still draft)

- Removed the Wikipedia (Structure relocation) and Seattle Met sources and everything that relied on them: the "How do movers actually relocate an entire house?" section with its jacking, cribbing, dollies and resetting list, the generic overhead-utility and few-miles distance claims, the steel beams, dishes in cabinets and long-distance utility cost bullets, the old-growth lumber table and the two FAQs on moving a whole house and how far a house can be moved
- Replaced with a section sourced only from the City's February 2021 Markham Heritage Estates Administrative Guidelines: moving cost factors, pre-move inspection, police escort, oversize Road Occupancy Permits (City, Region of York, MTO), wire lifting by each wire owner, half load season March 1 to May 1, City insurance certificate and the guidelines' budget moving cost estimates. Added the guidelines' note on higher operating and maintenance costs
- Rewrote FAQs to be Markham-specific (origin of the houses, why they were moved) and softened the financing and checklist answers to "ask your lender, insurer, lawyer and the City" with no invented requirements
- Re-checked the markham.ca Heritage Estates page, the guidelines PDF and the heritage districts page: 42 lots, last resort, below market lots, 1988, eligibility, designation, easement, City approval of exterior changes including colours and the five year forgivable second mortgage all still match. Sources are now the three markham.ca pages only
- Kept `draft: true` and the 2026-10-20 date. No photo on this post. Not published, IndexNow not run

## 2026-11-11 (Markham, Wednesday publish)
- markham-waste-collection-calendar: NOT published. Figures re-checked against City pages today (yard weekly Nov 3–Dec 11, 2026; winter parking Nov 15, 2026–Apr 15, 2027; windrow and road standards) and SEO/photo checks pass, but `npm run verify` fails check:links: broken internal link `/services/relocation/` (src/pages/services has only [slug].astro and index.astro; no relocation page). Needs owner attention: Claude to fix the link (use an existing page) in the post.

## 2026-11-11, markham-waste-collection-calendar: broken link fixed (still draft)
- Removed the broken `/services/relocation/` link (no such page); "relocation service" left as plain text. `/relocating-to-markham/` was already linked in the same sentence
- Kept `draft: true`. Not published, IndexNow not run

## 2026-11-11 — Published markham-waste-collection-calendar (catch-up)
- After Claude's link fix (798db8f), flipped draft off and set published 2026-11-11 (19887d1). Verify passed (no broken internal links).
- Dated figures re-checked this morning against City of Markham pages (weekly yard collection Nov 3–Dec 11, 2026; winter parking Nov 15, 2026–Apr 15, 2027).
- Live 200, own og:image, in sitemap-0.xml, first on /blog/. IndexNow 200.
- Hold: ontario-non-resident-speculation-tax still links to missing /services/relocation/ (line 143); needs Claude fix before it publishes.

## 2026-11-11, ontario-non-resident-speculation-tax: broken link fixed (still draft)
- Removed the broken `/services/relocation/` link (no such page); "relocation service" left as plain text. `/relocating-to-markham/` was already linked in the same paragraph
- Kept `draft: true`. Not published, IndexNow not run

## 2026-11-13, minor-variance-markham-deck-addition (new draft, not published)

- Primary keyword: minor variance Markham (title 51 characters, description 157, H1 90). Category selling, Wednesday theme. Does not overlap the unticked "building permits and open permit" topic: this post is about the Committee of Adjustment, mentions permits only for context
- Words: about 1,890 (body). `draft: true`, `published: 2026-11-13` (next free Friday slot after the latest draft date, 2026-11-11). Set the real date on publish day
- Sources opened this run: markham.ca Minor Variance (MNV) page, What to Expect at a COA Hearing, Committee of Adjustment page, Decks construction permits, Building permit process, Zoning and development by-law information, Building permits services page, ePLAN request pages (compliance report, certificate of completion), Fee By-law 211-83 PDF consolidated to January 1, 2026 (text read directly from the PDF; Table 7 fees and footnotes), ontario.ca Citizen's guide zoning bylaws
- Fees quoted: $2,942 residential under 50 square metres, $6,931 for 50 square metres or more, $2,412 technical variance, $0 heritage variance (where Heritage staff asked for a historic condition). By-law indexes fees each January 1 (CPI, up to 5 percent), so RE-CHECK on publish day, especially after January 1, 2027
- Claims left out because not verified: the Planning Act text itself (e-Laws page does not render), Bill 60 changes, zoning numbers for deck or garage setbacks in By-law 2024-19, what a Compliance Report or Completion Certificate covers and costs, any statement that an approved variance transfers to a new owner, how lenders or title insurers treat unapproved structures
- Figures and dates to re-check on publish day: Jan 31, 2027 transitional date, the four fee lines, hearing format (Zoom and livestream), OLT appeal fee ($400 plus $286 plus HST), 20 day appeal period
- Photo: MarkhamCivicCenter20.jpg, author Raysonho, CC0 1.0, https://commons.wikimedia.org/wiki/File:MarkhamCivicCenter20.jpg, resized to 1920x1272 JPEG quality 80, entry added to src/data/photo-credits.json. No private home shown
- Illustrative Cornell example is labelled as invented
- Needs owner attention: confirm the publish date. The post is not in a publish queue

## 2026-11-13, fact check of pending drafts (all still draft)

- ontario-non-resident-speculation-tax: ontario.ca NRST page (updated May 4, 2026) still says 25% effective October 25, 2022, anywhere in Ontario, designated land one to six single family residences. Rebates page (updated November 21, 2025) and exemptions page (updated March 27, 2024) match the draft. Federal ban section was stale: Budget 2026 (tabled November 5, 2026, budget.canada.ca chapter 3) proposes extending the ban on existing residential properties to January 1, 2029 and exempting new residential properties. Added that sentence, flagged as a proposal not yet law, and added the Budget 2026 source. CMHC page still shows January 1, 2027 as the legislated date. Re-check the federal status on publish day
- selling-tenanted-property-ontario: removed "Since September 21, 2026" for the 120 day own use notice exception. The N12 instructions say only "Updated: September 21, 2026", not when the exception began. Reworded to cite the instructions and limit the exception to the own use reason. Markham fire fees ($260 inspection, $246 registration) re-confirmed on markham.ca
- capital-gains-inherited-property-ontario: CRA T4037 (2025) still says the 2025 inclusion rate is 50 percent; Markham tax certificate $146.00 as of January 1, 2026 re-confirmed. The post said the certificate fee "is emailed the next day" for online requests; the City page agrees. Left as written
- quick/living-in-unionville: the GoTransit source URL returns 404, so the "7:59 a.m. to 8:40 a.m." trip was removed from the FAQ and the body and the source dropped. Metrolinx 2022 upgrade page re-confirmed (286 net new parking spots). Festival: City page confirms June 1 and 2, 2024 only
- quick/cornell-markham-real-estate: not changed. Needs owner attention: sources are Wikipedia, a York University paper and an UrbanToronto forum thread, with no markham.ca source; no photo
- quick/neighborhood-built-from-relocated-buildings: not re-fetched this run (markham.ca sources checked 2026-11-09). No photo, as already flagged

- Publish run 2026-11-13: minor-variance-markham-deck-addition set to draft: false, published 2026-11-13 (owner approved the Nov 13 batch). npm run verify passed. Other drafts left as drafts.

## 2026-11-16, home-insurance-first-time-buyers-markham (Monday publish)

- Topic: Monday list. Skipped "York Region schools: how to confirm a school boundary" (quick posts york-region-school-boundary-map-finding-your-childs and wismer-commons-school-boundary already target that intent) and "Markham townhouses: freehold or condo" (quick post freehold-townhouse-markham-condo-fees-what-buyers-miss covers it). Took "Home insurance basics for a Markham home"
- Primary keyword: home insurance for first-time buyers in Markham (title 47 characters, description 158, H1 80, in the opening paragraph). Category buying. No other post targets home insurance; closing-day and closing-costs posts mention it in one line each
- Words: about 1,950 (body)
- Reserve drafts at start of run: 6 (full: ontario-non-resident-speculation-tax, selling-tenanted-property-ontario, capital-gains-inherited-property-ontario; quick: neighborhood-built-from-relocated-buildings, living-in-unionville, cornell-markham-real-estate). None used, so 6 remain
- Sources opened this run: FCAC Home insurance and Unexpected events and disasters pages; Government of Canada Overland flood insurance page; FSRA Property and other insurance; ontario.ca Apply for disaster recovery assistance; CMHC Closing and moving day; markham.ca Water and Sewer Programs (Flood Control Program), Basement Flooding and Sewer Back-up Prevention, Homeowner Maintenance Guide, Commercial Flood Proofing Program. www.markham.ca refused direct connections from the run environment all day (DNS 69.172.201.71, connection refused), so the four City pages were read through the r.jina.ai reader proxy, which returned the live pages dated November 16, 2026
- Markham facts used: 30 year Flood Control Program approved February 2013; pre-1978 drainage areas more susceptible; priority areas West Thornhill, Don Mills Channel, Markham Village and Unionville (basement flooding clusters); stormwater fee on the final tax bill; downspout disconnection program completed December 6, 2022 in Thornhill, Unionville and Markham Village; Private Plumbing Protection Program exists (subsidies for private plumbing); City maintains pipes to the property line; frozen pipe advice (15 C); City advice to businesses to include sewer back-up coverage and share flood control work with insurers; contact 905.477.5530
- Claims left out because not verified: Private Plumbing Protection rebate amounts and end date (the program tab did not render through the proxy; contractor sites and markhammuseum.ca mirrors not used), any premium figures, any statement that lenders require insurance by law
- Photo: RougeRiverMarkham.jpg, author Raysonho, CC0 1.0, https://commons.wikimedia.org/wiki/File:RougeRiverMarkham.jpg, City of Markham Rouge River sign at Birchmount and Highway 7, no private home. 1920x1272 JPEG quality 62 (457 kB source, Astro serves 27 kB to 268 kB responsive versions). Credit added to src/data/photo-credits.json
- Checks: npm run verify passed (style, blog, photos, translations, tina-lock, astro check 0 errors, build, no broken internal links across 256 pages, thin check). One H1, no heading skips, 17 internal links all resolve, canonical set. Headless Chrome at 390 px: no horizontal overflow, both tables 350 px wide
- Needs owner attention: closing-day-ontario-markham and closing-costs-buying-home-markham say CMHC states property insurance must be in place on the day you close. The CMHC Closing and moving day page opened today no longer contains that sentence. Re-source or reword those lines (not changed in this run, per playbook section 2)

## 2026-11-18, selling-house-open-permit-markham (Wednesday publish)

- Topic: Wednesday list. Skipped "Pricing a home in Markham: how comparable sales work" (quick post markham-home-value-what-your-home-is-really already targets that intent), "Preparing a Markham home for sale" (no primary source for what is worth spending on) and "What a listing agreement commits you to under TRESA" (Ontario-wide, fails the Markham find and replace test). Took "Building permits in Markham for renovations, and what an open permit does to a sale"
- Primary keyword: selling a house with an open permit in Markham (title 46 characters, description 159, H1 79, in the opening sentence). Category selling. minor-variance-markham-deck-addition covers zoning and the Committee of Adjustment and older-homes-markham-what-to-check has one buyer-side section on permits; neither covers a seller checking for an unfinished permit, the ePLAN search, service requests or the Building By-law fee lines. No post on the Toronto, North York, New York or Tampa sites covers building permits
- Words: about 1,750 (body)
- Reserve drafts at start of run: 6 (full: ontario-non-resident-speculation-tax, selling-tenanted-property-ontario, capital-gains-inherited-property-ontario; quick: neighborhood-built-from-relocated-buildings, living-in-unionville, cornell-markham-real-estate). None used, so 6 remain
- Sources opened this run (markham.ca reachable directly today): Building permit process, Fee schedule (2026 tab, Building By-law 2025-121, applies to applications after December 31, 2025), Building Investigation Request, Building Investigations, Certificate of Completion Request, Property Compliance Report Request, Request Access to Permit Drawings, ePLAN Public Search and Sign-On; ontario.ca Citizen's guide to land use planning, Building permits (read through r.jina.ai because ontario.ca does not render to a plain fetch)
- Fees quoted (2026 schedule): Certificate of Completion $210, Compliance Letter $210, additional inspection $210 (work not sufficiently complete) and $315 (non-remedied infraction), transfer permit to another owner $315, suspended or incomplete housing permit $420 a year, zoning search $131, pre-application review $100, minimum residential permit fee $151, permit extension past 12 months 2 times the permit fee to $3,150, Order to Comply $525, Stop Work Order $1,575, order issued before permit 50 percent of permit fee to $5,000 for individuals, registration of an order on title $525. RE-CHECK after January 1, 2027, when the City normally posts a new schedule
- Claims left out because not verified: any definition of "open permit" by the City (the post says the City's pages do not define it), what a Property Compliance Report, Compliance Letter or Certificate of Completion confirms, how lenders or title insurers treat open permits, Building Code Act section numbers (e-Laws not opened), when a permit expires or is revoked
- Photo: CaterpillarExcavator.JPG, author Raysonho, CC0 1.0, https://commons.wikimedia.org/wiki/File:CaterpillarExcavator.JPG, an excavator on a Markham construction site, no private home. 1920x1280 JPEG quality 72 (230 kB source). Credit added to src/data/photo-credits.json
- Illustrative Unionville basement example is labelled as invented
- Needs owner attention: the City's Building permit process page gives two different end dates for the Zoning By-law 2024-19 transitional provisions (January 27, 2027 and January 31, 2027). minor-variance-markham-deck-addition quotes January 31, 2027; not changed in this run
- Checks: full verify passed (style, blog, photos, translations, tina-lock, astro check 0 errors, build of 267 pages, no broken internal links, thin check, post photo check). Built page has one H1, canonical, FAQ schema and the photo credit on /photo-credits/

## 2026-11-20, buying-house-with-pool-markham (Friday publish)

- Topic: Friday (upsizing) list. Skipped "Bridge financing explained for move-up buyers" (the upsizing-markham guide already has a bridge financing section and FAQ, and no primary source gives Markham-specific facts), "Upsizing for a growing family: school catchments" (quick posts york-region-school-boundary-map-finding-your-childs and wismer-commons-school-boundary target that intent), "Angus Glen homes" (quick post relocating-to-angus-glen and the Angus Glen guide), "Berczy Village vs Wismer" (quick post wismer-vs-berczy), "Pre-construction deposits" (quick post buying-pre-construction-in-ontario), "Cornell vs Greensborough for families" (framing risks the Human Rights Code rule on family status; Cornell and Greensborough quick posts exist), "Tarion and HCRA warranty" and "HST new home rebate" (Ontario-wide, fail the Markham find and replace test). Added and used a new Friday topic: buying a house with a pool in Markham
- Overlap check: no post or draft on the Markham, Toronto, North York, New York or Tampa sites covers pool enclosures or pool rules (Toronto's Leaside pages mention pools only in passing). Today's posts on the other sites (Toronto Vacant Home Tax, North York status certificates, New York senior move planning, Tampa hurricane season) do not overlap
- Primary keyword: buying a house with a pool in Markham (title 49 characters, description 159, H1 78, slug buying-house-with-pool-markham, in the opening sentence). Category buying
- Words: about 2,000 (body, plus tables)
- Reserve drafts at start of run: 6 (full: ontario-non-resident-speculation-tax, selling-tenanted-property-ontario, capital-gains-inherited-property-ontario; quick: neighborhood-built-from-relocated-buildings, living-in-unionville, cornell-markham-real-estate). None used, so 6 remain
- Sources opened this run (markham.ca reachable directly): Pool Enclosure By-law 2015-96 consolidated PDF (definitions, sections 4 to 10 and 17, Schedule A), Fences and Swimming Pools by-law summary (fence by-law 277-97 heights, By-law Enforcement 905-479-7782), Building permit process (pool enclosure fence needs a permit, other fences do not, ePLAN only, 10 business day target for pool enclosure permits), ePLAN Quick Reference Pool Enclosure (May 2023, submission list including the Alectra utilities clearance), ePLAN Public Search and Sign-On (portal moved to eplanportal.markham.ca)
- Claims verified: 34. Claims removed because they could not be verified today: the ePLAN public search "verify whether an address has applied for or obtained a permit" wording (not on any page opened today; the post now points to the open permit post instead), a statement that lots in Unionville, Markham Village and Angus Glen back onto ravines (not in the neighbourhood guides), any pool enclosure permit fee (not on the 2026 building fee schedule or in By-law 2025-121; the Outdoor Pool line there is an assembly occupancy rate), any zoning setback for pools, any insurance or inspection cost figures
- Note: the City's summary page says fence by-law offenders can be fined up to $5,000; the pool by-law itself sets $200 to $50,000 (first conviction). The post quotes the pool by-law
- Photo: Swimming pool cover.jpg, author Sikander Iqbal, CC BY-SA 4.0, https://commons.wikimedia.org/wiki/File:Swimming_pool_cover.jpg, a closed in-ground pool under a winter safety cover, no house front shown. Cropped to 1920x1280, JPEG quality 60 (about 399 kB; Astro serves smaller responsive versions). Credit added to src/data/photo-credits.json
- Needs owner attention: none

## 2026-11-23, overnight-parking-in-markham (Monday publish)

- Topic: Monday list. Skipped "York Region schools: how to confirm a school boundary" and "Markham townhouses: freehold or condo" (already covered, see the 2026-11-16 entry) and "The 10 day cooling-off period for new condos in Ontario" (Ontario-wide, fails the Markham find and replace test; the quick post buying-pre-construction-in-ontario-what-the-contract and the new-construction guide already cover it). Also rejected basement suites (quick post legal-basement-suite-vs-finished-basement-key-differences) and tree permits (older-homes-markham-what-to-check). Added five new Monday ideas and used the first: overnight parking in Markham
- Overlap check: no post or draft on the Markham, Toronto, North York, New York or Tampa sites covers overnight street parking, monthly permits or curb cuts. markham-waste-collection-calendar mentions winter parking in one paragraph and is linked from the new post
- Primary keyword: overnight parking in Markham (title 51 characters, description 159, H1 70, slug overnight-parking-in-markham, opening sentence). Category buying
- Words: about 1,900 (body, plus two tables)
- Timely fact: the City's Overnight Street Parking Request page says the $6 exemption fee is paused starting November 23, 2026 (publish day), with up to 10 exemptions per plate a year and the same at no charge from 2027
- Sources opened this run (markham.ca reachable; read through r.jina.ai for clean text): Overnight Street Parking Request, Monthly Overnight Parking Permit, Winter and Summer Parking, Curb Modification Application, Parking landing page (15 day dispute window, Parking Operations contact), Parking and Anti-Idling By-law summary
- Claims verified: 31. Claims left out: the by-law summary page still says 5 exemptions a year and no exemptions from November 1 to March 31; the newer request page says 10 and suspends exemptions only during winter operations, so the post follows the request page and does not quote the summary. Left out because no page gave them: monthly permit price, which streets are approved permit zones, driveway width or zoning parking minimums, curb cut fee amount, the odd-side winter rule (already in the waste calendar post, linked)
- Photo: Markham in February (24462853724).jpg, author Reg Natarajan, CC BY 2.0, https://commons.wikimedia.org/wiki/File:Markham_in_February_(24462853724).jpg, snow-covered cars in a parking lot, no private home. Cropped to 1920x1280, JPEG about 220 kB. Credit added to src/data/photo-credits.json
- Reserve drafts at start of run: 6, none used. Reserve schedule (separate dates, no clash with each other or with routine days already used): selling-tenanted-property-ontario Wednesday November 25, 2026; ontario-non-resident-speculation-tax Monday November 30, 2026; capital-gains-inherited-property-ontario Wednesday December 2, 2026. Quick drafts living-in-unionville, neighborhood-built-from-relocated-buildings and cornell-markham-real-estate stay as extra reserves (the Cornell one still has weak sources and no photo)
- Needs owner attention: the three full reserves were written as Ontario-wide topics; re-check each against the Markham find and replace test and re-verify its figures on the day it goes out

## 2026-11-24, search refresh of three existing posts (by hand, owner request)

- No new post, no schedule or reserve change. URLs, H1s, images and FAQ format unchanged. Chosen from the owner's Search Console review (figures kept out of the repo)
- york-region-school-boundary-map-finding-your-childs: search title and description now name the YRDSB and YCDSB School Locators; new section on using both locators (YRDSB Find My School page and schoollocator.yrdsb.ca, YCDSB locator.ycdsb.ca), FAQ answer names them, YRDSB section corrected (it does run a locator), unsupported Myers Park heading replaced with "Are Markham high schools catchment schools?", links to the Pierre Elliott Trudeau and Wismer Commons posts. Sources opened: YRDSB School Boundaries, YRDSB Find My School, YCDSB School Locator
- difference-between-markham-and-thornhill-explained: search title leads with "Is Thornhill part of Markham?"; fixed "eastern boundary" (Thornhill is on Markham's western edge); school bullet corrected (both halves are in YRDSB and YCDSB; the school depends on the address); new "Is Thornhill in York Region?" section and FAQ; links to /thornhill-markham/, /markham-vs-vaughan/ and the school locator post; "Yonge subway extension connections" replaced with Line 1 at Finch
- markham-waste-collection-calendar: search title and description now say "leaf collection schedule 2026" and the weekly November 3 to December 11 season already in the post; leaf section heading renamed. No facts changed

## 2026-11-25, selling-tenanted-property-ontario (Wednesday publish, reserve used)

- Topic: the reserve scheduled for today (Wednesday, selling theme). No post dated today was live and nothing else was being published (no open PR, no run in progress, publish-due workflow not committed). Topic ticked in BLOG-TOPICS.md
- Overlap check: no other post on the site covers selling with a tenant in place or the N12 for a purchaser; the old /services/investors/ link (now a 301) replaced with /services/; links out to the investment property guide, the selling timeline, the principal residence post, sellers, investors, valuation and contact pages
- Primary keyword: selling a tenanted property (title 49 characters, description 154, slug selling-tenanted-property-ontario, H1, opening sentence). Category selling
- Changes today: published date set to 2026-11-25, draft off, opening sentence and closing call to action rewritten in the owner's longer, enrolling voice. No facts changed
- Sources re-opened today: Tribunals Ontario N12 instructions (page says updated September 21, 2026; 60 days, last day of period or term, no door posting, +1 business day courier, +5 days mail, compensation required for a purchaser, 120 day exception only for the landlord's own use, L2 from immediately after notice to 30 days after termination date, tenant 10 days early notice, one-year stay named only for own use); Ontario.ca Renting in Ontario: your rights (updated September 18, 2026: tenant need not move without an LTB order, fines up to $100,000 individual and $500,000 corporation, affidavit for no-fault evictions, bad faith remedies); LTB How a Landlord Can End a Tenancy (agreement to end, fines); City of Markham Registration: Basement Apartments and Second Suites (Bill 23 three units, all two-unit houses registered, steps including the July 1, 1993 declaration, $260 fire inspection, $246 registration, court action and fines warning, building permit for new construction)
- Not re-opened today: the e-Laws text of the Residential Tenancies Act (ontario.ca/laws refused automated reading today); section references follow the LTB and Ontario.ca pages above. Guideline 12 and CRA T4036 not re-opened
- Photo: existing aerial view of a Markham subdivision (credit already in src/data/photo-credits.json)
- Reserve schedule after this run (separate dates, no clash): neighborhood-built-from-relocated-buildings-what-to-know (quick post, Markham Heritage Estates) Friday November 27, 2026; ontario-non-resident-speculation-tax Monday November 30, 2026; capital-gains-inherited-property-ontario Wednesday December 2, 2026. Spares: living-in-unionville-markham-a-neighbourhood-guide (check overlap with the Unionville neighbourhood page first), cornell-markham-real-estate-what-makes-it-different (weak sources, no photo)
- Needs owner attention: scripts/publish-due.mjs and .github/workflows/publish-due.yml sit in the folder uncommitted, so the automatic 9 a.m. publish is not active; they were left out of this commit

## 2026-11-27, buying-house-markham-heritage-estates (Friday publish, reserve used)

- Topic: the reserve scheduled for today (Markham Heritage Estates). No post dated today was live, no open PR or run was publishing one. The quick draft neighborhood-built-from-relocated-buildings-what-to-know (never live) was rebuilt as a full post with a photo, new slug and SEO fields, and moved out of quick/
- Primary keyword: buying a house in Markham Heritage Estates (title 42 characters, description 152, H1 80, slug, opening sentence). Category buying
- Overlap check: no post covers Heritage Estates; links to the Unionville heritage district post, older homes, open permit, Markham Village and Unionville guides
- Sources opened today: City of Markham Markham Heritage Estates page (42 lots, Canada's first heritage subdivision, last resort, Highway 407, below market lots, Galloway House c.1858 moved 1995); Administrative Guidelines February 2021 (1981 to 1988 forty demolitions, 1988, 7 hectares near Highway 48 and 16th Avenue, eligibility, designation, easement, no exterior changes including colours, 50% lot price interest free mortgage forgiven 20% a year over five years, running costs, 16th Avenue noise clause); City Heritage Districts page (four districts)
- Removed from the draft: the moving cost table and moving logistics (applicant information, not buyer information); the claim that the mortgage balance is due if the owner leases or moves out (not in the guidelines in that form)
- Photo: John Galloway House - 4 David Gohn Circle Markham Ontario1.JPG, Erwin Stuhr, CC BY-SA 3.0, cropped 1920x1280, about 410 kB, credited
- Checks: style, blog, photos, translations, Tina lock, astro check (0 errors), build, links, thin, post photo all passed. Built page: one H1, FAQ schema, canonical, viewport, in sitemap-0.xml
- Reserve schedule: ontario-non-resident-speculation-tax Monday November 30, 2026; capital-gains-inherited-property-ontario Wednesday December 2, 2026. Friday December 4, 2026: no prepared reserve yet. living-in-unionville duplicates the /unionville-markham/ guide and cornell-markham-real-estate has weak sources and no photo, so neither was scheduled. Next idea with sources started: Rouge National Urban Park access points on the Markham side (Parks Canada directions pages for Bob Hunter Memorial Park and the Reesor Road area)

## 2026-11-30, ontario-non-resident-speculation-tax (Monday publish, reserve used)

- Topic: the reserve scheduled for today. No post dated today was live (URL returned 404), no open PR or run was publishing one. It sits in the Thursday relocation list; the November 23 entry assigned it to this Monday
- Primary keyword: Ontario non-resident speculation tax (title, description, slug, H1, opening sentence). Category buying
- Changes today: date set to 2026-11-30, draft off, Markham neighbourhoods named in the opening, relocation service linked, closing rewritten in the owner's voice naming Kirby Chan and eXp Realty Brokerage. No facts changed
- Sources re-opened today: Ontario.ca NRST main page, exemptions, rebates and transitional provisions; Ontario.ca calculating land transfer tax; Budget 2026 chapter 3 (proposed extension to January 1, 2029, new homes exempt, no definition); CMHC Act page (ban to January 1, 2027). Land transfer tax on $1,500,000 recalculated: $26,475
- Re-check on January 1, 2027: the federal ban section depends on whether Parliament has passed the extension
- Photo: existing credited aerial view of Markham
- Search Console export (2026-11-24) read: neighbourhood and Cornell, Greensborough and Box Grove demand informed the Friday reserve. Queries and Pages are separate tables, so no query is matched to a page
- Reserve schedule (dates verified, no clash): capital-gains-inherited-property-ontario Wednesday December 2, 2026; markham-homes-near-rouge-national-urban-park Friday December 4, 2026 (new); supplementary-tax-bill-new-home-markham Monday December 7, 2026 (new, adds detail to one paragraph in markham-property-tax)
- The reserve drafts are drafts (not on the site). Re-verify figures on the day each goes out. capital-gains: the City certificate fee and the CRA pages on capital gains at death and the clearance certificate were confirmed today. Still to confirm before December 2 (pages too long to read in full today): the quoted 2025 inclusion rate in T4037, the one half sentence in the T3 guide and the trust categories in folio S1-F3-C2. Its CRA quotes must match the page word for word or be reworded
- New reserve sources opened today: Parks Canada (directions, Bob Hunter, Tallgrass, Reesor Way, Monarch, Woodland, Black Walnut), TRCA (permit applications, decks, regulation mapping), City of Markham tax pages (account changes, FAQ, about your bill, payment options), MPAC (supplementary and omitted, Homeowners' Hub)
- Needs owner attention: none
- Checks: style, blog, photos, translations, Tina lock, astro check (0 errors), build (272 pages), links, thin, post photo all passed. A test build with the three reserves switched on also ran. Mobile checked at 390 pixels wide

## 2026-12-02, capital-gains-inherited-property-ontario (Wednesday publish, reserve used)

- Topic: the reserve scheduled for today. No post dated today was live (URL returned 404), no open PR or run was publishing one (open PRs 5 and 6 are template and tooling changes). Topic ticked in BLOG-TOPICS.md
- Primary keyword: capital gains on inherited property in Ontario (title now "Capital Gains on Inherited Property in Ontario: Markham", 55 characters; description 151; slug, H1, opening sentence). Category costs-and-taxes
- Changes today: draft off; the round-number tax illustration table removed (no tax calculations); three CRA statements that the pages do not make in that form were reworded or removed: the "inclusion rate for 2025 is 50%" quote (the T4037 guide only says "the IR for 2024 is 1/2"), "the property's cost to you is equal to the deemed proceeds" (not found in T4037) and "a trust's taxable capital gain is generally one half" (not found in the T3 guide). "Vest" changed to the CRA's "locked in" for the 36 month spousal rule; the folio sentence now says "tax years beginning after 2016" and four categories
- Sources re-opened today: CRA Capital gains on property for someone who died (deemed sale just prior to death, Schedule 3 and Form T1255 even when fully exempt, 36 months, elect out); T4037 (adjusted cost base wording, keep a record of fair market value on the date you inherit); T3 Trust Guide (Schedule 1 for an actual disposition); Folio S1-F3-C2 (paragraph 2.11 short period, paragraph 2.66.1 four trust categories); City of Markham Tax Account Changes ($146.00 certificate fee as of January 1, 2026, emailed the next day; no 2027 fee posted yet)
- Re-check after January 1, 2027: the City certificate fee
- Photo: existing credited calculator photo (jakeandlindsay, CC BY 2.0)
- New reserve written today: mpac-assessment-appeal-markham ("MPAC Assessment Appeal in Markham: A Seller's Guide"), Wednesday December 9, 2026. Sources opened: MPAC RfR page, MPAC Notices and Notifications, MPAC How we assess residential properties, City of Markham Property Assessment, Assessment Review Board, Ontario.ca Property tax. Left out: ARB fees, tax rates, any reassessment date. Its photo is the Markham aerial already used on two other posts; swap for a distinct one if time allows
- Reserve schedule (separate dates, no clash): markham-homes-near-rouge-national-urban-park Friday December 4, 2026; supplementary-tax-bill-new-home-markham Monday December 7, 2026; mpac-assessment-appeal-markham Wednesday December 9, 2026
- Follow-up: markham-property-tax still quotes the March 31, 2026 Request for Reconsideration deadline; MPAC's page now gives the 2027 wording

## 2026-12-04, markham-homes-near-rouge-national-urban-park (Friday publish, reserve used)

- Topic: the reserve scheduled for today. No post dated today was live (URL returned 404), no open PR or run was publishing one (open PRs 5 and 6 are template and tooling changes). Topic ticked in BLOG-TOPICS.md
- Primary keyword: Markham homes near Rouge National Urban Park (title 44 characters, description 158, slug, H1, opening sentence). Category neighbourhoods
- Changes today: draft off; "reopen by 7:30 a.m." changed to "reopen in the morning" because the Bob Hunter page now gives 7 a.m. to 8 a.m. while the directions page says by 7:30 a.m.
- Sources re-opened today: Parks Canada directions (dated 2026-06-11: many points of entry, Toronto, Markham, Pickering and Uxbridge, 9 p.m. lot closing, inclement weather), Bob Hunter (7277 14th Avenue, free limited parking, seasonal portable washroom, no direct GO link, YRT 14 to Vettise Avenue and 20 minute walk), Tallgrass (3.2 km, crushed limestone, 1 to 1.5 hours, limited free parking all year), Reesor Way (3.3 km, moderate, Little Rouge River, section closed), Black Walnut (10725 Reesor Road, 10.5 km, 10.7 km, 5.1 km), TRCA regulation mapping update (2025 map, 2026 review reported early 2027, regulationmapping@trca.ca), TRCA accessory structures (decks, pools, garages, sheds; permit before new development activity), TRCA permit applications (section 5 exceptions, fence)
- Photo: Rouge park trail panorama, The Cosmonaut, CC BY-SA 2.5 CA, credited
- Search Console export (2026-11-24): Queries and Pages are separate tables, so no query is matched to a page. Relocation and newcomer demand plus the open moving-to-markham topic list informed the new Friday reserve
- New reserve written today: ontario-health-card-after-moving-to-markham ("Ontario Health Card After Moving to Markham"), Friday December 11, 2026. Sources opened: Ontario.ca Apply for OHIP and get a health card (updated November 9, 2026: no waiting period, in person at ServiceOntario, form plus three separate original documents, 153 day rules, 212 days outside), Ontario.ca Exchange an out-of-province driver's licence (updated September 23, 2026: 60 days, exchange list, DriveTest or ServiceOntario Bay and College, vision test). Left out: fees, ServiceOntario and DriveTest addresses in Markham (not confirmed on an official page today). Its photo reuses the Raymerville aerial from the NRST post; swap for a distinct one if time allows. The topic list's health card line (116) is not ticked until it publishes
- Reserve schedule (separate dates, no clash): supplementary-tax-bill-new-home-markham Monday December 7, 2026; mpac-assessment-appeal-markham Wednesday December 9, 2026; ontario-health-card-after-moving-to-markham Friday December 11, 2026
- Needs owner attention: scripts/publish-due.mjs and .github/workflows/publish-due.yml remain uncommitted, so there is no automatic 9 a.m. publish

## 2026-12-09, mpac-assessment-appeal-markham (Wednesday publish, reserve used)

- Topic: the reserve scheduled for today. No post dated today was live, no open PR or run was publishing one (open PRs 5 and 6 are template and tooling changes). Topic ticked in BLOG-TOPICS.md
- Primary keyword: MPAC assessment appeal in Markham (title 51 characters, description 151, slug, H1, opening sentence). Category costs-and-taxes
- Changes today: draft off; Ontario.ca property tax source updated to its current address (/page/property-tax-0, the old address redirects). No facts changed
- Sources re-opened today: MPAC RfR page (free review, deadline on notice, 180 plus 60 days, who can file, evidence list, online fastest, form not saved, mail option, Minutes of Settlement, ARB described as independent body of the Ministry of the Attorney General, 90 days to appeal), MPAC Notices and Notifications (January 1, 2016 valuation for 2027, "this property, selling on that date", 2020 update postponed, August 16, 2023 regulation, March 31 of the 2027 tax year), MPAC How we assess residential properties (five factors), City of Markham Property Assessment (Roll Number and Access Key, keep paying taxes, account changed only after MPAC or ARB notice, 120 days for supplementary or omitted notices, MPAC phone 1.866.296.6722), ARB Before Filing an Appeal (RfR first for residential), Ontario.ca Property tax (legislated valuation date January 1, 2016)
- Claims verified: 17. Claims removed: 0
- Missed slot: Monday December 7, 2026 published nothing (the supplementary tax bill reserve stayed a draft because no scheduled publisher runs). That reserve is re-dated to Monday December 14, 2026
- Photo: existing credited aerial of Markham suburbs (IDuke, edited by Sting, CC BY-SA 2.5)
- New reserve written today: selling-a-house-in-markham-in-winter ("Selling a House in Markham in Winter: City Snow Rules"), Wednesday December 16, 2026. Sources opened: City of Markham Winter Road Services (clearing starts at snowfall, up to 24 hours, roads typically within 16 hours, sidewalks 5 cm and 24 hours, road classes, windrow program 7.5 cm, 4 hours, eligibility, rear lanes excluded, responsibilities), City of Markham Winter and Summer Parking (street parking prohibited during winter maintenance, permits suspended). Left out: hydrant and snow dumping by-law details (not opened directly), plowing hour ranges that differ between the page and the FAQ PDF. Photo reuses the credited Markham in February photo (Reg Natarajan, CC BY 2.0)
- Second-suite topic considered and dropped: the quick post legal-basement-suite-vs-finished-basement-key-differences already covers it
- Reserve schedule (separate dates, no clash): ontario-health-card-after-moving-to-markham Friday December 11, 2026; supplementary-tax-bill-new-home-markham Monday December 14, 2026 (re-dated from December 7); selling-a-house-in-markham-in-winter Wednesday December 16, 2026
- Checks: style, blog, photos, translations, astro check (0 errors), build, links, thin, post photo all passed
- Needs owner attention: scripts/publish-due.mjs and .github/workflows/publish-due.yml remain uncommitted, so there is no automatic 9 a.m. publish (that is why December 7 was missed)

## 2026-12-11, ontario-health-card-after-moving-to-markham (Friday publish, reserve used)

- Topic: the reserve scheduled for today. No post dated today was live (URL returned 404), no open PR or run was publishing one (open PRs 5 and 6 are template and tooling changes). Topic ticked in BLOG-TOPICS.md
- Primary keyword: Ontario health card after moving to Markham (title 43 characters, description, slug, H1, opening sentence). Category moving-to-markham
- Changes today: draft off. No facts changed
- Sources re-opened today: Ontario.ca Apply for OHIP and get a health card (updated November 9, 2026: no waiting period, in person at ServiceOntario, form plus 3 separate original documents, photocopies not accepted, 153 day rules, 212 days outside), Ontario.ca Exchange an out-of-province driver's licence (updated September 23, 2026: 60 days, exchange list, DriveTest or ServiceOntario Bay and College, vision test, 12 month wait before the G road test)
- Photo: existing credited aerial of Markham houses
- Search Console export (2026-11-24): Queries and Pages are separate tables, so no query is matched to a page. Not used to pick today's post, which was the scheduled reserve
- New reserve written today: pre-delivery-inspection-new-home-markham ("Pre-Delivery Inspection on a New Home in Markham"), Friday December 18, 2026, upsizing theme. Sources opened: Tarion The Pre-Delivery Inspection (required walk-through, PDI Form, designate, CCP, what to look for, weather note, substitutions, common elements, not a warranty request), Tarion Claim forms and timelines (Initial day 1 to 41, Mid-Year day 42 to 183, Year-End day 183 to 365, Second-Year, Major Structural Defect to 7 years, MyHome), Tarion Coverage and coverage limits after you move in ($400,000 freehold and $300,000 condo unit for agreements signed on or after July 1, 2023; date of possession), City of Markham Building permit process (inspection at occupancy, Housing Occupancy Inspection Checklist). Left out: HCRA licensing detail, the 10 day Year-End grace period, delayed closing compensation, what each warranty year covers (not opened in enough depth). The new construction guide already gives the general Tarion coverage, so this post stays on the inspection day and the form dates
- Photo for the reserve: "On the edge of town (7178411498).jpg", Loozrboy, CC BY-SA 2.0, Wikimedia Commons, credited, 219 KB
- Reserve schedule (separate dates, no clash): supplementary-tax-bill-new-home-markham Monday December 14, 2026; selling-a-house-in-markham-in-winter Wednesday December 16, 2026; pre-delivery-inspection-new-home-markham Friday December 18, 2026
- Needs owner attention: scripts/publish-due.mjs and .github/workflows/publish-due.yml remain uncommitted, so there is no automatic 9 a.m. publish

## 2026-12-23, held draft selling-a-house-in-markham-in-winter fixed (no publish)

- Held by the Markham site agent today. Nothing was published and every draft below stays draft: true
- Photo: the draft reused the photo live on /blog/overnight-parking-in-markham/ (same file, same imageAlt). Replaced with "Streets are already plowed (16314155770).jpg", Ben Babcock, CC BY 2.0, Wikimedia Commons (licence checked on the file page, FlickreviewR passed), cropped to 1920x1280 to leave out a house number and a licence plate. Checked by credit source and perceptual hash against the Markham, Toronto and North York sites: no reuse. New imageAlt and photo-credits.json entry. The overnight parking post and its photo and credit are unchanged
- Closing: removed the eXp Realty Brokerage mention and the contact call to action. The post now ends with a pre-showing walk-through step and one mention of the home valuation page
- FAQ: dropped the filler "Is winter a good time to sell a house in Markham?" (5 to 4 items, schema allows 3 to 8)
- pre-delivery-inspection-new-home-markham: removed the eXp Realty Brokerage closing paragraph and contact call to action and cut the list of links to one (closing day in Ontario). Photo checked across all three sites, not reused, unchanged
- public-transit-in-markham: removed the eXp Realty Brokerage closing paragraph and contact call to action. Now ends with a checklist step and one link (GO train commute). Photo checked across all three sites, not reused, unchanged
- Quick drafts cornell-markham-real-estate-what-makes-it-different and living-in-unionville-markham-a-neighbourhood-guide: checked, no post photo of their own (quick posts use the neighbourhood photo) and no eXp Realty or Team Forward mention, so not changed. Both still end with a contact invitation, worth a look before they go live

## 2026-12-23, winter draft lead-in, eXp closings removed from five live posts, unique health card photo (no publish)

- Nothing was published. selling-a-house-in-markham-in-winter stays draft: true. The five live posts below stay live (draft: false)
- selling-a-house-in-markham-in-winter: the checklist lead-in no longer claims firsthand practice ("Here is the checklist we share with sellers:" is now "Here is a checklist to work through:"). Checklist and the rest of the post unchanged
- Live posts: removed the closing paragraph naming the Kirby Chan & Co. Real Estate Team at eXp Realty Brokerage and its contact call to action. Each now ends with a practical step from the post and at most one relevant link. No facts, sources or dates changed
  - supplementary-tax-bill-new-home-markham: ends with setting aside the unbilled amount from closing and one link (new construction guide)
  - ontario-health-card-after-moving-to-markham: heading "Settling in with a team that knows Markham" renamed "What to do next". Dropped the buyer services pitch and the filler paragraph. The section now has a night-before document check (from facts already in the post) and links to the neighbourhood guides, the relocating guide and the non-resident speculation tax post. The check keeps the body over the 900 word minimum and the neighbourhood guides link meets check:blog's guide or service link rule
  - markham-homes-near-rouge-national-urban-park: ends with walking one trail and running the TRCA map check, plus one link (upsizing guide)
  - mpac-assessment-appeal-markham: ends with checking AboutMyProperty and the Request for Reconsideration deadline, with the home valuation page and the sellers page (the sellers link is needed for check:blog's guide or service link rule)
  - ontario-non-resident-speculation-tax: ends with the relocating guide and the neighbourhood guides (the second link is needed for check:blog's guide or service link rule)
- None of the five posts names eXp Realty or Team Forward any more
- Photo: ontario-health-card-after-moving-to-markham shared a byte-identical photo and imageAlt with ontario-non-resident-speculation-tax. The health card post now uses "ServiceOntario5694Hwy7East2.JPG", Raysonho, CC0 1.0, Wikimedia Commons (licence checked on the file page), a ServiceOntario storefront in Markham. Cropped to 1600x1067, with a person in the shaded doorway blurred. Checked by credit source and perceptual hash against the Markham, Toronto and North York sites: no reuse. New imageAlt and photo-credits.json entry. The non-resident speculation tax post keeps its aerial photo, imageAlt and credit unchanged

## 2026-12-23 — Needs owner attention: selling-a-house-in-markham-in-winter held
- After 2642c93, the dated City snow, windrow and parking figures were re-checked and still match. The photo is now unique, the eXp closing is gone, and the checklist lead-in is neutral.
- npm run verify failed: the body needs a link to at least one neighbourhood guide, service, buyers or sellers page. The existing /home-valuation/ link does not satisfy check:blog. Publish edit reverted; the post stays a draft.

## 2026-12-23: Winter draft sellers link, capital gains closing, eXp scan
- selling-a-house-in-markham-in-winter: added one link to the [page for Markham sellers](/sellers/) in the closing paragraph so check:blog has a sellers page link when the post is published. No other changes; photo, title, FAQs and facts untouched. The post stays draft: true.
- capital-gains-inherited-property-ontario: closing paragraph rewritten to one sentence with the home valuation and sellers links. Removed the eXp Realty Brokerage mention and the contact call to action, the same pattern as 2642c93. Facts, sources, dates and photo unchanged. The post stays live (draft: false).
- Scan for eXp Realty and Team Forward across src/content/blog, src/content/blog/quick and drafts/: the only other mention was in a FAQ answer in drafts/What-Downsizing-Clients-Have-Taught-Our-Team.mdx (the TinaCMS file kept out of the site). Removed that one sentence; its draft flag is unchanged. Non-blog pages such as src/pages/cecilia-guo.astro were left alone.

## 2026-12-23 — Published selling-a-house-in-markham-in-winter
- After Claude's fixes (63b8236, 2642c93, 2df56e2), flipped draft off and set published 2026-12-23 (1b784df). Verify passed.
- City of Markham snow, windrow and parking figures re-checked today and still match. Unique photo, no eXp closing, neutral checklist lead-in, sellers-page link present.
- Live 200, own og:image, in sitemap-0.xml, first on /blog/. IndexNow 200.

## 2026-12-25: PDI draft discarded, transit draft fixed (no publish)
- pre-delivery-inspection-new-home-markham (held Friday December 25): discarded. The advice is Tarion's province-wide pre-delivery inspection process, so the post would read the same with Toronto or North York swapped in. The only City detail, checked again today on markham.ca's Building permit process page, is that building officials inspect at occupancy for compliance with the permit documents and the Ontario Building Code. That inspection is separate from the builder's PDI and does not change anything the buyer does that day. The Cornell and Angus Glen mentions were padding. Under the Dec 21 guidelines (a location gets its own article only when verified local details change the advice), it is a city swap. Deleted the post, its photo ("On the edge of town (7178411498).jpg") and its photo-credits.json entry after a repo grep showed nothing else used the photo. The new construction service page already covers the PDI
- public-transit-in-markham (next up, Monday December 28): meta description cut from 156 to 154 characters. Firsthand-practice lines made neutral ("so we like to look at it before an offer", "as we read them", "We have copied them", "so we treat it as a snapshot"). Dropped the filler FAQ "Who runs public transit in Markham?", which repeated the opening (6 to 5 items). Re-checked the fares, Ride to GO, the TTC cross-boundary routes, the GO station route lists, the trip planner features and the Viva purple stations on the yrt.ca pages and PDFs listed in its sources: all match. It already links to 4 internal pages, including the Downtown, Unionville and Cornell guides. Photo unchanged. Passes check:blog with the draft flag lifted for testing
- Nothing was published. Every remaining draft stays draft: true

## 2026-12-28: public-transit-in-markham published
- public-transit-in-markham: published. Passed the editorial gate; fares (effective July 1, 2026) and GO station route lists re-checked today on yrt.ca and match. Live 200, og:image is its own photo, in sitemap. IndexNow 200.
- Queue now empty: 0 Markham drafts remain. Refill needed.
