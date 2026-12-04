# Run status 2026-12-04 (cutoff 2026-12-01)

Portals scraped (Claude in Chrome, newest issue date first, then keyword variations):
- BidNet Direct (keywords: staffing, temporary personnel, information technology, consulting, software, project management, recruitment, data entry) - easily readable list; detail pages gated (Matched unconfirmed).
- Georgia Jaggaer (page 1 only) - 5 new GDOT/DNR eRFQs.
- Texas ESBD (this week, page 1) - 5 items posted on/after 12/01.

Not covered this run: FL, CA, PA, IL, OR, MA, NJ, Bonfire, ionwave portals (covered 2026-12-03 on branch scrape-run-2026-12-03-chrome). No URL status changes.

## Second pass (same day, after request to cover all portals)
Covered with Claude in Chrome: Florida MFMP, Pennsylvania eMarketplace (posted since 12/01), Illinois BidBuy (page 1, Available Date read from detail), OregonBuys (page 1), COMMBUYS MA (page 1), NJSTART (all 19 open), Aloha eBUYS HI (all 17), NC eVP (pages 1-6, posted 12/01-12/03; unmatched construction/supply items with truncated IDs not individually recorded), SUNY and UTSA Jaggaer, ionwave (sawsbid, lonestar, tarrant, allentx, arkansas, fayetteville-ga, goodbuy, lexingtonky), Minnesota SWIFT guest list (all 48 events).

Cloudflare "Just a moment" bot-check (not bypassed): brazosbid, davenport, dmschools, douglascountypurchasing, fayetteville-ar, gccisd, jocogov, lajoyaisd, leegov, lexingtoncounty, lrsd, miamiu-ohiousourcing, nevada ionwave hosts.

NOT covered: ~48 Bonfire portals (list pages carry no issue date; detail pages behind Cloudflare), Virginia eVA, NY Contract Reporter, Kentucky VSS, CT bid board, Colorado VSS, Iowa IMPACS, Georgia Procurement Registry, Cal eProcure for 12/04 (browser tab froze during advanced search), Illinois/Oregon/MA pages 2+, Texas ESBD pages 2+ and ~75 city/county pages.

## Third pass (ionwave, Georgia registry, eVA attempt)
- ionwave hosts read after Cloudflare cleared on its own (no bypass); 18 records saved. supplier.ionwave.net is only an error page. Correction to blocked.md note: most ionwave hosts are readable after waiting.
- Georgia Procurement Registry: 65 open events started 12/01+, 2 saved (Unmatched), none keyword-relevant.
- NOT completed: Virginia eVA (renderer froze twice when filtering by Date Posted/Open), CT bid board, KY VSS, CO VSS, NY Contract Reporter, Iowa IMPACS, Cal eProcure 12/04, Bonfire portals, later pages of IL/OR/MA/TX, remaining city/county pages. Browser tabs became unresponsive (screenshots time out).

## Fourth pass
- Iowa IMPACS (Jaggaer): 45 open events, 3 opened 12/01+ — saved as Unmatched (IA-).
- NY Contract Reporter: 160 ads issued 12/01–12/04 (127 non-subcontracting); IT/admin/consulting-type ones saved (13, NYSCR-; detail gated behind login). Subcontractor "Contractor Ads" excluded as not agency solicitations; Editorial Project Management (CR 2141334) already saved from BidNet.
- Kentucky VSS: listing shows no issue dates and no keyword-relevant solicitations (construction/supplies/engineering) — nothing saved.
- Colorado VSS: SPA stub, tab froze — NOT completed. Virginia eVA: froze on filter — NOT completed.
- Bonfire (~40 hosts): list pages load but show no issue date; detail pages hit a "Verifying you are human" check that did not clear — needs user click. NOT completed.
- Still not done: CT bid board (external link), Cal eProcure 12/04, IL/OR/MA/TX later pages, city/county pages.

## Fifth pass (Bonfire)
- Open Date readable from Bonfire detail HTML after a real page load; fetches get 429 rate-limited by Cloudflare when run in volume.
- Done (no new items): acwd, alamedahsg, alexandriava, alleghenycounty, bernco, bgca, ccsd, ci-lubbock-tx, claytonk12ga, comalisd, cookcountyil, daviefl, dfwairport, hcpss, iehp, mwrd, fairfaxcounty. Done with items saved (BF-): bouldercounty 3, ntmwd 2, cookcountyhealth 1, ggbhtd 2, fortworthtexas 1 (7 of 13 Fort Worth details were rate-limited, partial).
- NOT done / incomplete: habc, homesa, jeffersoncitymo, lawa (4 of 6 rate-limited), mdcourts, mdstad, menv, mps, mtc, pennbid, pinalcountyaz, sccpss, scottsdaleaz, smctd, tohowater, transitchicago, ventura, waukeshacounty, wrd; Fort Worth remainder.

## Sixth pass (Bonfire continued)
- Method: list JSON per host, then real page loads of detail pages for Open Date. Opportunity IDs above ~264640 opened on/after 12/01; lower IDs opened in Oct/Nov (spot-checked), except a few late-published ones. Low-ID items closing within ~1 week were generally not opened individually, so late-published low-ID items may be missed.
- Completed list review: habc, homesa, jeffersoncitymo, lawa, mdcourts, mdstad, menv, mps, mtc, pennbid (141 open; 14 recent checked), pinalcountyaz, sccpss, scottsdaleaz, smctd, tohowater, transitchicago, ventura, waukeshacounty, wrd, fortworthtexas. Saved 15 more BF- records. Ventura 264541 opened 11/30 (excluded).

## Seventh pass (city/county/agency spot checks)
- LA County LACoBids (215 open) and City of Tulsa (current bids): listings show only closing dates (no issue/posted date); detail click did not open in-page. Per Date Filter rule 5 (no issue/start date -> do not save) nothing saved. Same limitation is expected for most remaining city/county pages in easily_scrapable.md (Miami-Dade, DC Water, Annapolis, OCTA, Chugach, PNNL, WMATA, KS supplier portal, aggregators rpfmart/bidsnexus etc.) — not individually visited.
- Still not done: Virginia eVA, Colorado VSS, CT bid board, Cal eProcure 12/04, later pages IL/OR/MA/TX, remaining city/county pages.

## Eighth pass (Texas ESBD pages 2-12)
- Pages 2-12 scanned for Posting Date in Dec 2026; pages 10-12 had none (pages 13-18 not scanned, assumed older). Only keyword-regex candidates examined (volume ~100 Dec postings); saved 3 new TX records (Katy ISD Consulting Services [Matched], TAMU-SA marketing, TTU design RFQ). Other Dec-posted TX items not matching any keyword regex were NOT individually saved (volume), so Unmatched TX coverage is partial.

## Ninth pass
- Illinois BidBuy: page 1 (newest 25 by bid number) already covered earlier; later pages are older bid numbers, not re-read.
- Cal eProcure: 343 posted events load but list shows only End Date; Advanced Search start-date filter froze the tab again — NOT completed (nothing saved).
- Supplement 7 email sent for the 3 TX records.
