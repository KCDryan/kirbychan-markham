# Update log

A record of every automated update run, newest first. Written by the updater following
`UPDATE-PLAYBOOK.md`. Check "Needs owner attention" after each run.

---

<!-- Newest entries go directly below this line. -->

## 2026-12-22

**Market figures:** No change. TRREB's community reports page still lists Q3 2026 as the newest Markham report. The Q4 2026 address returned a 404.
**News:** Skipped. Only 1 item dated December 10 to December 22, 2026 qualified, below the minimum of 2: Metrolinx, December 16, naming the two Yonge North tunnel boring machines.
**Fact check:** angus-glen, berczy-village, box-grove. Two corrections. (1) GO commute minutes on all three pages, because a new Stouffville timetable took effect December 19, 2026: Mount Joy 57 to 58, Markham 52 to 53, Unionville 41 to 43. The timetable effective January 2, 2027 shows the same minutes. (2) box-grove said in four places that Highway 407 is south of the neighbourhood. YRT's Route 9 and Route 14 maps show it to the north, so the direction was corrected. Confirmed: Angus Glen Community Centre and Library and its library branch, Angus Glen Golf Club, Pierre Elliott Trudeau High School (YRDSB, 90 Bur Oak Avenue), YRT routes at all three neighbourhoods, the Box Grove hamlet at 14th Avenue and 9th Line and every TRREB Q2 2026 price and sales figure in the quick stats and price bands.
**Monthly city figures:** No change. November 2026 is still the newest Market Watch on trreb.ca. The December 2026 address returned a 404.
**Downsizing guide:** No change. Both tables stay on Q3 2026. Q4 needs the December Market Watch.

Sources:
- TRREB Market Watch page: https://trreb.ca/index.php/market-news/market-watch
- TRREB community reports page: https://trreb.ca/market-data/community-reports/
- TRREB Community Housing Market Report, Markham, Q2 2026: https://trreb.ca/wp-content/files/market-stats/community-reports/2026/Q2/MarkhamQ22026.pdf
- GO Transit PDF schedules: https://www.gotransit.com/en/see-schedules/pdf-schedules
- GO Transit Table 71, effective December 19, 2026: https://assets.metrolinx.com/image/upload/v1796136042/Documents/GO/full-schedules/FS19122026/Table71.pdf
- GO Transit Table 71, effective January 2, 2027: https://assets.metrolinx.com/image/upload/v1797871737/Documents/GO/full-schedules/FS02012027/TABLE71.pdf
- York Region Transit route maps: https://www.yrt.ca/media/izcnh0re/route-008-map.pdf, https://www.yrt.ca/media/kjhlkamk/route-009-map.pdf, https://www.yrt.ca/media/hdbmymzq/route-014-map.pdf, https://www.yrt.ca/media/j3ddmj1b/route-018-map.pdf
- City of Markham, Angus Glen Community Centre and Library: https://www.markham.ca/sports-recreation-fitness/community-centres-libraries/angus-glen-community-centre-library
- Markham Public Library, Angus Glen Branch: https://markhampubliclibrary.ca/locations/ag/
- Angus Glen Golf Club: https://www.angusglen.com
- YRDSB, Pierre Elliott Trudeau High School: https://www2.yrdsb.ca/school-profiles/pierre-elliott-trudeau-hs
- City of Markham, Boxgrove Community Centre: https://www.markham.ca/sports-recreation-fitness/community-centres-libraries/boxgrove-community-centre
- Metrolinx, December 16, 2026 (opened, not used): https://www.metrolinx.com/en/projects-and-programs/yonge-north-subway-extension/meet-the-newly-named-yonge-north-subway-extension-tunnelling-duo

Needs owner attention:
- The same Highway 407 error is in two places this routine may not edit: `src/lib/neighbourhood-hubs.ts` line 83 ("with Highway 407 immediately south") and `src/content/blog/markham-homes-near-rouge-national-urban-park.mdx` lines 86 and 96. Highway 407 is north of Box Grove.
- The other nine neighbourhood pages still quote the September timetable (57, 52, 41 and 35 minutes), as do the blog posts markham-go-train-commute and unionville-vs-markham-village. The December timetable gives 58 from Mount Joy, 53 from Markham, 43 from Unionville and 37 from Milliken. The routine checks three neighbourhoods per run, so the pages will catch up over the next three runs unless you want them done at once. The blog posts need the blog routine or you.
- Earlier question answered: the older Table 71 file linked on the pages was the one effective September 2026, despite its file name.
- Not verified and left as is: the Boxgrove retail area, YCDSB elementary schools, the Trudeau catchment and any boundary review of it, highway noise and drive time statements and Box Grove being "close to the Pickering boundary".
- Opened and rejected for news: York Region newsroom items for December 14 to 21 (appointments, holiday rides, Mulock Drive, a Georgina housing project), the YRT December 20 service changes (no Markham route identified), RECO staffing and governance items, YRDSB and YCDSB school news. The York Region 16th Avenue project page and the YRDSB new schools page show no publication date. The newest City of Markham release listed is dated December 1. No 2027 budget release was found. news.ontario.ca, yorkregion.com, thestar.com and the Globe and Mail would not open.
- Still open from earlier runs: neighbourhood pages quote Q2 2026 prices while the ticker shows Q3 2026, and the Markham Fairgrounds wording on the Markham Village page.
- Commits use the KCDryan noreply address. The task prompt takes the email from the last commit, which today was the listing counts bot.

## 2026-12-09

**Market figures:** Updated to TRREB Q3 2026 (July to September). 10 of 12 neighbourhoods reported. Milliken Mills (reported as East and West) and Downtown Markham (not a TRREB community) stay null. New report at /market-reports/november-2026/, which carries the November Market Watch tables and the Q3 neighbourhood table, the same shape as the September report. No October report was created.
**News:** 2 items. /news/2026-12-09/ This is the first roundup published. Window used: November 9 to December 9, 2026.
**Fact check:** thornhill, unionville, wismer. One wording change in unionville: the Arts Unionville programme was described as admitting students "from across York Region". YRDSB limits most disciplines to residents of its east area and only piano is open to all of York Region, so it now reads "from a wider part of York Region". Confirmed: Thornlea Secondary School and Bur Oak Secondary School as YRDSB schools, Unionville High School's audition based arts programme, Bill Crothers Secondary School's own application process, Unionville GO on the Stouffville line with Viva and YRT connections, YRT local routes at Mount Joy GO, the Varley Art Gallery at 216 Main Street Unionville.
**Monthly city figures:** Updated to TRREB Market Watch November 2026 for Markham, Richmond Hill, Vaughan and the City of Toronto. Every average was cross-checked against dollar volume divided by sales and the Markham rows by type (with 12 link sales) add up to the 194 all types sales. October 2026 was never shown because November was already out.
**Downsizing guide:** Neighbourhood table moved to Q3 2026 in all four languages. Citywide table stays on Q3 2026 (Q4 needs the December Market Watch, which returned 404). Both tables now show the same quarter, so the "not out yet" wording was removed. The condo apartment counts (72 of Unionville's 129 sales, 9 of Thornhill's 16) were read from labelled bars in the Q3 report and the counts by type add up to each community's total.

Sources:
- TRREB Community Housing Market Report, Markham, Q3 2026: https://trreb.ca/wp-content/files/market-stats/community-reports/2026/Q3/MarkhamQ32026.pdf
- TRREB Market Watch, November 2026: https://trreb.ca/wp-content/files/market-stats/market-watch/mw2611.pdf
- TRREB Market Watch, October 2026 (opened, not used): https://trreb.ca/wp-content/files/market-stats/market-watch/mw2610.pdf
- Metrolinx news, December 8, 2026: https://www.metrolinx.com/en/news/final-tunnel-boring-machine-arrives-for-yonge-north-subway-extension
- City of Markham news release, November 24, 2026: https://www.markham.ca/about-city-markham/news/news-releases/2026-inaugural-address-mayor-frank-scarpitti
- YRDSB, Arts Unionville: https://unionville-hs.yrdsb.ca/arts-unionville
- YRDSB, Bill Crothers Secondary School application process: https://billcrothers-ss.yrdsb.ca/node/1225
- YRDSB, Thornlea Secondary School: https://thornlea-ss.yrdsb.ca/about-us
- YRDSB, Bur Oak Secondary School: https://buroak-ss.yrdsb.ca/
- Metrolinx, Stouffville line GO Expansion, Unionville GO: https://www.metrolinx.com/en/projects-and-programs/stouffville-line-go-expansion/what-were-building/unionville
- York Region Transit, YRT service to GO stations: https://www.yrt.ca/en/schedules-and-maps/yrt-service-to-go-stations.aspx
- York Region Transit, Explore with YRT: https://www.yrt.ca/schedules-routes-and-services/plan-your-trip/explore-with-yrt/
- Varley Art Gallery of Markham: https://varleyartgallery.ca/

Needs owner attention:
- The neighbourhood ticker and the house prices page now show Q3 2026 medians, but the 12 neighbourhood pages, the other guides and some blog posts still quote Q2 2026 (April to June) figures. They are labelled with their period so they are not wrong, only older. The playbook does not let this routine change them. The same gap was closed by hand on October 13 for Q2.
- The second news item is the mayor's inaugural address (housing, parkland and Viva plans). It is written as stated plans, not approvals. If it reads as too political, delete `src/content/news/2026-12-09.mdx`, because one item alone is below the minimum of two.
- The downsizing guide still says the neighbourhood table "should not be compared directly against the citywide table above". Both now cover Q3, but one shows medians and the other averages, so the sentence was left.
- Not verified and left as is on the three pages: Viva and YRT on Yonge Street and Highway 7 in Thornhill, TTC connections at Steeles, the GO commute minutes (the Table 71 timetable could not be read), Bill Crothers being "sport focused" (the school says it is more than a sports school), Toogood Pond trails, YCDSB elementary schools, Bur Oak's catchment and the Wismer plazas. The TRREB Q2 and GO timetable links were kept in each page's sources because the pages still quote those figures.
- Opened and rejected for news: Markham deputy fire chief appointments (staffing), York Region newsroom items for November 16 to December 4 (none name Markham housing or services), the YRT service changes page (December 20 and January 3 changes to Markham routes, no posting date shown), other Metrolinx items. yrdsb.ca news, news.ontario.ca, yorkregion.com and thestar.com would not open.
- No run was logged for November 22 and this run happened on December 9, not December 8. The task only runs while the Claude app is open.
- Commits use the KCDryan noreply address. The task prompt takes the email from the last commit, which today was the listing counts bot.
- Still on August figures and not touched: the first-time buyers guide (English and Chinese), the Downtown neighbourhood page and the fees video page.

## 2026-10-22

**Market figures:** No change. The TRREB community reports page still lists Q2 2026 as the newest Markham report.
**News:** Skipped. Fewer than 2 items dated September 22 to October 22, 2026 qualified. Opened and rejected: City of Markham releases (online voting, voter letters, a staff appointment, a festival), York Region newsroom and the September 24 council highlights (nothing specific to Markham), the YRT November 1 service changes page (no publication date shown), YRT service advisories (no municipality named), Metrolinx news, the Stouffville line Elgin Mills crossing notice (dated September 9, before the window) and the YRDSB new and replacement schools page (no date shown).
**Fact check:** greensborough, markham-village, milliken-mills. No wording changed. Confirmed: Markham District High School (YRDSB, 89 Church Street), Milliken Mills High School (YRDSB, 7522 Kennedy Road), Milliken GO at 39 Redlea Avenue in Scarborough and Mount Joy, Markham, Unionville and Milliken as Stouffville line stations.
**Monthly city figures:** No change. September 2026 is still the newest Market Watch on trreb.ca.

Sources:
- TRREB Market Watch page: https://trreb.ca/index.php/market-news/market-watch
- TRREB community reports page: https://trreb.ca/market-data/community-reports/
- City of Markham news: https://www.markham.ca/news
- York Region newsroom: https://www.york.ca/newsroom
- York Region Transit, service changes and updates: https://www.yrt.ca/en/schedules-and-maps/service-changes-and-updates.aspx
- Metrolinx news: https://www.metrolinx.com/en/news
- GO Transit Stouffville line timetable, Table 71: https://assets.metrolinx.com/image/upload/v1787962004/Documents/GO/full-schedules/FS05092025/Table71.pdf
- YRDSB school profile, Markham District High School: https://www2.yrdsb.ca/school-profiles/markham-dhs
- YRDSB school profile, Milliken Mills High School: https://www2.yrdsb.ca/school-profiles/milliken-mills-hs
- GO Transit, Milliken GO station details: https://www.gotransit.com/en/find-a-station/mk/station-details

Needs owner attention:
- PDFs can now be read on this Mac (Python pypdf is installed), so poppler is no longer needed. The Table 71 timetable text still came out jumbled, so the 57, 52 and 35 minute commute figures on the three pages were not re-checked. The Table 71 file linked on the pages is the one effective September 2025; worth confirming it is still the current Stouffville timetable.
- Markham Village says the Markham Fairgrounds sit on the north edge of the neighbourhood. The fair's own site gives 10801 McCowan Road at Elgin Mills, which is well north of the old village. Left unchanged because the neighbourhood boundary is not defined; please check the wording.
- Not verified and left as is: YRT and Viva route statements on all three pages, TTC connections at Steeles, the Greensborough plazas and Mount Joy GO being inside Greensborough.
- The YRT page lists November 1 changes to Route 102D Markham Road and Route 129A, and YRDSB lists a proposed Markham Centre elementary school for September 2028 with a boundary review starting fall 2026. Neither page shows a date, so neither was published. A future roundup could use them if dated sources appear.
- Still no news roundup has ever been published.

## 2026-10-08

**Market figures:** No change. TRREB has not published a Markham community report newer than Q2 2026. The Q3 2026 address returned a 404.
**News:** Skipped. Fewer than 2 items dated September 8 to October 8, 2026 qualified. Opened and rejected: City of Markham releases (voter information letters, a staff appointment, a festival and the Highway 404 crossing release dated September 2), York Region newsroom items for September 24 to October 6 (nothing specific to Markham housing or services), Metrolinx news (Rail Safety Week and Woodbine GO construction), YRT news (Thanksgiving holiday service and a customer survey), YRDSB and YCDSB news (no Markham school openings or boundary reviews). The YRT fall service changes took effect September 6, before the window.
**Fact check:** cathedraltown, cornell, downtown. No wording changed. Confirmed: YRT routes on Major Mackenzie Drive, Cornell Community Centre and Library at 3201 Bur Oak Avenue, Markham Stouffville Hospital as part of Oak Valley Health, York University Markham Campus.
**Monthly city figures:** No change. September 2026 is still the newest Market Watch on trreb.ca. The October 2026 address returned a 404.

Sources:
- TRREB Market Watch page: https://trreb.ca/index.php/market-news/market-watch
- City of Markham news: https://www.markham.ca/news
- York Region Transit, service schedules: https://www.yrt.ca/en/schedules-and-maps/service-schedules.aspx
- York Region Transit, service changes and updates: https://www.yrt.ca/en/schedules-and-maps/service-changes-and-updates.aspx
- City of Markham, community centres and libraries: https://www.markham.ca/sports-recreation-fitness/community-centres-libraries
- City of Markham, Cornell Community Centre and Library: https://www.markham.ca/sports-recreation-fitness/community-centres-libraries/cornell-community-centre-library
- Oak Valley Health, our hospitals: https://www.oakvalleyhealth.ca/our-hospitals/
- York University, Markham Campus: https://www.yorku.ca/markham/
- York University, Markham Campus contact: https://www.yorku.ca/markham/contact/

Needs owner attention:
- Not re-verified this run and left unchanged on the three pages: the TRREB price and sales figures (Q1 2026 and August 2026) and the GO commute minutes. The TRREB and GO Transit PDFs downloaded but this Mac has no tool that can read PDF text (poppler is not installed), so the figures could not be checked line by line. Their existing source links were kept on the pages. Installing poppler (`brew install poppler`) would let future runs read these PDFs.
- Also not verified because no source page would open: the Cathedral of the Transfiguration, the Cornell Bus Terminal, Viva service on Highway 7, the school statements on all three pages and the cinema, restaurants and squares in Downtown Markham. The wording was left as it is.
- The Cornell page says four times that the hospital sits on the neighbourhood's edge. Oak Valley Health lists Markham Stouffville Hospital at 381 Church Street. No source states its position relative to Cornell, so the wording was left alone.
- Still open from October 7: the neighbourhood pages quote January to March 2026 figures while the ticker shows Q2 2026 medians.
- No news roundup has ever been published. yorkregion.com and CBC Toronto block automated reading and the Ontario newsroom and gotransit.com service updates load their content with scripts, which leaves few readable sources.

## 2026-10-07

**Market figures:** Updated to TRREB Q2 2026 (April to June). 10 of 12 neighbourhoods reported. Milliken Mills (reported as East and West) and Downtown Markham (not a TRREB community) stay null. New report at /market-reports/september-2026/, which carries the September Market Watch tables and the Q2 neighbourhood table, the same shape as the August report. No separate Q2 report was created.
**News:** Skipped. Fewer than 2 items dated September 7 to October 7, 2026 could be confirmed on an opened source page. Candidates opened and rejected: the Highway 404 crossing release (dated September 2, before the window), a Metrolinx Stouffville line service notice (dated October 2025), York Regional Council highlights for September 24 (nothing specific to Markham) and three City of Markham releases (an appointment, an event and the election candidate list).
**Fact check:** angus-glen, berczy-village, box-grove. No wording changed. Confirmed: Angus Glen Community Centre and Library and its library branch, Angus Glen Golf Club, Pierre Elliott Trudeau High School (YRDSB), Unionville GO, Markham GO and Mount Joy GO as Stouffville line stations.
**Monthly city figures:** Updated to TRREB Market Watch September 2026 for Markham, Richmond Hill, Vaughan and the City of Toronto. Every average was cross-checked against dollar volume divided by sales.

Sources:
- TRREB Market Watch, September 2026: https://trreb.ca/wp-content/files/market-stats/market-watch/mw2609.pdf
- TRREB Community Housing Market Report, Markham, Q2 2026: https://trreb.ca/wp-content/files/market-stats/community-reports/2026/Q2/MarkhamQ22026.pdf
- TRREB Community Housing Market Report, Markham, Q1 2026: https://trreb.ca/wp-content/files/market-stats/community-reports/2026/Q1/MarkhamQ12026.pdf
- GO Transit Stouffville line timetable, Table 71: https://assets.metrolinx.com/image/upload/v1787962004/Documents/GO/full-schedules/FS05092025/Table71.pdf
- City of Markham, Angus Glen Community Centre and Library: https://www.markham.ca/sports-recreation-fitness/community-centres-libraries/angus-glen-community-centre-library
- Markham Public Library, Angus Glen Branch: https://markhampubliclibrary.ca/locations/ag/
- Angus Glen Golf Club: https://www.angusglen.com
- YRDSB school profile, Pierre Elliott Trudeau High School: https://www2.yrdsb.ca/school-profiles/pierre-elliott-trudeau-hs

Needs owner attention:
- The neighbourhood ticker and the house prices page now show Q2 2026 medians, but the neighbourhood pages still quote January to March 2026 figures in `quickStats.priceRange`, `priceBands`, the FAQ and the body. They are labelled with their period so they are not wrong, only older. The playbook does not let this routine change them. For example Angus Glen is described as the highest median on the site for Q1. In Q2 Markham Village ($1,260,000) and Cathedraltown ($1,230,000) were higher than Angus Glen ($1,210,000).
- The sentence saying Unionville's median is pulled down by condo apartment sales was removed from the note in `src/data/market.json` and left out of the September report, because the Q2 report shows sales by type only as a chart that could not be read with certainty.
- Not re-verified this run and left unchanged: the GO commute minutes on the three pages (the timetable PDF could not be read column by column), the YRT route statements and school catchments. yorkregion.com could not be opened and YRT and YRDSB news pages returned errors, which is part of why there is no news roundup.
- An uncommitted file, `src/content/blog/real-estate-commission-ontario.mdx`, appeared in the working tree during this run. It was not created by this routine and was left untouched and uncommitted.


## 2026-10-13 (done by hand at the owner's request)

**Community figures:** The 12 neighbourhood pages, the 7 English guides and their French, Farsi and Chinese copies, 3 blog posts, 2 video pages, the hub FAQ and 3 hard-coded page sentences were moved from TRREB Q1 2026 to Q2 2026 (April to June). This closes the item left open on 2026-10-07 (neighbourhood pages still quoting January to March 2026).
**How:** By-type sales and prices were read from the Q2 report's charts (rounded to the thousand by TRREB, so written as "about"). For every community the by-type sales add up to the all-types sales in the summary table. Ranking, "highest" and "pulled down by condos" claims were recomputed from Q2 rather than carried over.
**Left as is:** `src/content/market-reports/august-2026.mdx` still cites Q1, because it is the August report and Q1 was the latest community report when it was written. `lastReviewed` dates were not changed, since only the figures were re-checked.
**Not done:** Downtown Markham has no TRREB community figures. Milliken Mills is two communities (East and West) and is shown as two.

## 2026-11-09 (done by hand at the owner's request)

**Downsizing guide:** `/downsizing-markham/` and its `zh`, `fr` and `fa` copies moved their citywide table to TRREB Q3 2026 (July to September). Sales are the three months added together and each average is summed dollar volume divided by summed sales. No median is shown because monthly medians cannot be combined. The types plus link and co-op rows add up to the 815 all types sales. The land transfer tax example now uses averages, so the condo figure went from $7,751 (August median) to $8,835 (Q3 average). The market did not move by that much.
**Left on Q2:** the neighbourhood table. `community-reports/2026/Q3/MarkhamQ32026.pdf` returned 404 today. Last year's Q3 report was posted on December 1. Task E in the playbook picks it up.
**Still on August figures, not touched:** the first-time buyers guide (English and Chinese), the Downtown neighbourhood page, the fees video page and the August market report.

Sources:
- TRREB Market Watch, July 2026: https://trreb.ca/wp-content/files/market-stats/market-watch/mw2607.pdf
- TRREB Market Watch, August 2026: https://trreb.ca/wp-content/files/market-stats/market-watch/mw2608.pdf
- TRREB Market Watch, September 2026: https://trreb.ca/wp-content/files/market-stats/market-watch/mw2609.pdf
