# Peregrin Travel — state

2026-12-26 (supplier order faults, both sites), Claude Code:
- Test order PAO472449530 on onwardticketforvisa.com: paid, supplier marked it ready, NOT delivered. Our site held the PDF:
  no flight details from the supplier, text unreadable, and it says "This is an Electronic Ticket". Orders stay closed.
- Causes found: new PAO order numbers were refused, orders in manual review were never rechecked, admin buttons were broken.
  Fixed and LIVE on onwardticketforvisa.com (multi-site ecba6b7, 439/439).
- PEREGRIN ORDER FIX LIVE on main (94f3a75, 405/405, deployed 03:29 on 26 Dec; diff: reports/peregrin-order-fix-2026-12-26.diff).
  PAO741059340 and PAO313123066 are blocked from automatic sending.
- NOT live, Liam chose "order fix only": holding unreadable PDFs (local branch hold-unreadable-pdfs, ab09182, not pushed;
  diff: reports/peregrin-hold-unreadable-pdfs-2026-12-26.diff). So Peregrin still sends unreadable PDFs to customers
  unchecked and alerts Liam afterwards; AV-735005's was headed "E-Ticket" with a fare.
- Liam emailed those two customers by hand on 26 Dec with the supplier's PDFs. PAO741059340's says "Electronic Ticket" and
  shows a stranger's email and phone; PAO313123066's shows EZE, not AEP as ordered.
- CHECK: AV-215257 (review since 22 Dec) and AV-395790 (19 Dec) have no delivery email on record.
- Before onwardticketforvisa.com opens: add DUFFEL_API_KEY in its Vercel project (city search fails without it) and get
  correct PDFs plus flight details from the supplier.

2026-12-26 (onwardticketforvisa.com, setup check): domain, HTTPS and Resend DNS are right; keys are set in Vercel. Still closed.
- FIXED by Liam: cron-job.org password. The 5-minute check ran at 02:45 and 02:50 (WITA) without errors.
- Sender is now reservations@send.onwardticketforvisa.com; replies go to hello@ (e7c7c1d on multi-site, tests 434/434).
- New private page /admin/setup-check on that site tests Stripe permissions, webhook, email, supplier and the 5-minute check
  without charging anything. Run 02:49 on 26 Dec: all 13 checks passed, 46.5 supplier credits.
- NEXT: Liam places one real test order via /admin/test-order. Orders stay closed until Liam says it passed.
- To confirm: AVIONWARD_WEBHOOK_SECRET was added there. If the supplier's webhook address was changed to the new domain,
  Peregrin stops getting its own supplier messages (its 5-minute check would still catch orders).

2026-12-26 (onwardticketforvisa.com, later): REAL COPY IN AND DEPLOYED, still closed to orders. Branch multi-site, latest commit "NSW governing law",
not merged; peregrin.travel not touched by this work. Tests 430/430. NOTE: main has since moved to c1d8415 (SEO guides,
separate work). multi-site was built on 6ddb3f2, so main must be merged into it (3 conflicts) before the two ever join.
- Built from site-briefs/site-01-onwardticketforvisa.md: config, homepage, FAQ, refund, contact. Replaces the draft below.
- Terms and privacy APPROVED by Liam 2026-12-26, after adding NSW governing law to the terms. The privacy page names
  PostHog automatically once POSTHOG_KEY is set in the new Vercel project (not set yet, so analytics are off).
- DONE (Liam OK, 83063e9): "You choose the flight" now says "the route and date"; the airline line now says "whichever
  airline the reservation is with".
- Extra travellers pay the full price (14.99 / 19.99), from "One price per traveller". Statement suffix is ONWARDTICKET
  ("ONWARDTICKET VISA" doesn't fit behind the account name). Newsletter box off (it feeds Peregrin's list).
- DNS, Resend, Stripe webhook, Vercel keys and the 5-minute cron are still to be added by Liam. No guides yet.
- Next: those steps, then one test order via /admin/test-order, then acceptingOrders true on Liam's word.

2026-12-26 (onwardticketforvisa.com), Claude Code: second Vercel project LIVE AS A CLOSED DRAFT, no orders possible.
Branch `multi-site` (cd71459), still NOT merged; main and peregrin.travel untouched (6ddb3f2). Tests 429/429.
- BLOCKED: Liam's attached copy file (config table, homepage, FAQ, legal text, layout B) never arrived; not on this Mac or
  in Drive. The site shows [Placeholder] text, stand-in prices, colours and logo. Nothing was invented for legal pages.
- Vercel project `onwardticketforvisa` (https://onwardticketforvisa.vercel.app): production branch multi-site, builds that
  branch only, SITES_ONLY=onwardticketforvisa, FULFILMENT_MODE=avionward, both domains added. No keys added yet.
- DNS at Namecheap (not added yet): A @ 216.198.79.1; CNAME www ad9fd3954a4ea8dd.vercel-dns-017.com. Resend's records
  still to be read after Liam adds the domain there. Resend's send MX needs Custom MX, which may stop Namecheap forwarding.
- Shared Stripe account: this site's orders carry their own labels (stripe-records.js), so Peregrin's live server ignores
  them and this one ignores Peregrin's. Stripe checkout shows this brand; the card statement still starts with the
  account's own prefix. Suffix ONWARDVISA.
- acceptingOrders stays false until Liam says the test order passed. Test order: /admin/test-order (owner only, 2 hours),
  refused while the site is a draft.
- Not tested: real Stripe checkout (incl. its branding), real emails, real supplier order.
- Next: get the copy file, fill in the site, Liam adds DNS + keys + webhook + 5-minute cron, then one test order.

2026-12-25 (multi-site), Claude Code: branch `multi-site` (site repo, bc3de4c), PREVIEW ONLY, NOT MERGED, waiting for
Liam's OK. Worktree /Users/liamconroy/Projects/peregrine-multi-site. Tests 424/424.
- Previews: Peregrin https://peregrin-demo-git-multi-site-peregrin.vercel.app and demo brand "Harbourline"
  https://peregrin-demo-git-multi-site-example-peregrin.vercel.app (branch multi-site-example = same code + empty commit).
- One config per brand in sites/ (how-to: sites/README.md). The hostname picks the brand; unknown hosts get a plain 404.
- Orders, Stripe payments, refunds, PostHog events and alert emails carry the site id. Supplier requests carry it in the
  Idempotency-Key only (their API refuses extra fields).
- Changes order handling when merged: empty flights / no reference / unreadable PDF are HELD and Liam alerted (replaces
  the 6 Dec rule that sent unreadable PDFs); 60-minute alert with a signed 7-day refund link replaces the 2h alert. The
  existing 12h auto-refund is unchanged.
- Peregrin proof: 121 pages x 5 modes same text (only addition: PostHog site tag line); homepage, guide, checkout and FAQ
  pixel-identical at desktop and phone; sample PDF byte-identical. Files in screenshots/multi-site/.
- Not tested: a paid Stripe test checkout, real emails, real supplier calls.
- Next: Liam's OK to merge. After merge: tests on main, check live, remove worktree and both branches.

2026-12-24 (SEO queue: housekeeping MERGED + live; 5 branches and the Brazil e-visa page BLOCKED), Claude Code: site
main 6ddb3f2, tests 397/397, checked on preview and on www.peregrin.travel.
- BLOCKED: seo-malaysia, seo-belize, seo-guatemala, seo-ecuador-ctr, seo-brazil-ctr are not on GitHub or this Mac
  (never pushed, as far as can be seen). Nothing merged. There is also no Belize guide on the site.
- BLOCKED: /blog/brazil-e-visa-flight-reservation not started. Its copy, peregrin/seo-daily/2026-12-24.md, is not in
  the repo, on this Mac or in Drive. Needs saving into automation/. No copy was invented.
- noindex audit: no rankable page had one, none removed. It stays on /verify, /nomad-pass, /admin/*,
  /waitlist/unsubscribe, missing /airlines pages, /onward-ticket/example-country, and the hotel booking, complete and
  cancel pages (hidden). /hotels (4 languages) 302s to the homepage while HOTELS_ENABLED is off. No RU/HI guides exist.
- Sitemap: 83 URLs, all 48 EN + 16 ES guides, guide lastmod 2026-12-24 at Liam's request (GUIDES_LASTMOD_FLOOR in
  server.js; later front-matter dates win). llms.txt unchanged (no merged branches to add).
- Homepage: country count comes from the visa hub rows (34 -> 38, 4 languages); checker guide count too (34 -> 37).
  Sample card dates now roll in the served HTML, not only after the script runs.
- IndexNow: 200 OK for /, /es, /ru, /hi, /onward-ticket-checker. Worktree and local branch removed.

2026-12-16 (search-form-ux MERGED + live), Claude Code: merged to site main as 6236435. Tests on main 394/394.
Checked on www.peregrin.travel at desktop and 375px phone size, no checkout: placeholder + 6 popular (IST MNL BKK MAD
CDG AMS) on focus; "s" suggests; "bang" -> Bangkok (BKK) first; Bangkok then Singapore, focus moves to To, fields show
City (CODE); 2 travellers US$22.98 on the line and the button; Continue -> "Bangkok (BKK) -> Singapore (SIN)" with
Change back (fields and travellers kept); Peru guide link prefills Lima (LIM), To empty, date default. Guide-link focus
on To not confirmable with the browser pane in the background (code unchanged; worked locally). Worktrees and local
branch removed. Next: follow-up branch for traveller-style city names on large airports (Liam's brief was cut off;
asked him for the rest).

2026-12-16 (search-form-ux), Claude Code: branch `search-form-ux` (site repo, da1c7a0), PREVIEW ONLY, NOT MERGED,
waiting for Liam's OK. Worktree /Users/liamconroy/Projects/peregrine-search-ux. Preview:
https://peregrin-demo-git-search-form-ux-peregrin.vercel.app (2+ letter search 401s there: Preview's Duffel key is
invalid, as before). Tests 394/394 (12 new in test/search-form-ux.test.js). From/To start empty; popular 6 = IST MNL
BKK MAD CDG AMS (PostHog search_submitted, 180 days, a field still on the old BKK/SIN default not counted, uniq people
per airport); 1-letter answered locally; City (CODE) labels; auto-pick only 3+ letters; keyboard; live price + Continue
price; details step City (CODE) + Change. New event airport_picked. data/commercial-airports.json rebuilt with city and
name (same 3,244 codes). Screenshots: screenshots/search-form-ux/. Popular list rebuild needs a PostHog personal API
key (scripts/build-popular-airports.mjs); today's file was built from the same query run through the PostHog connector.

2026-12-16 (SEO batch 1 MERGED + live), Claude Code: seo-airlines-batch-1 merged to site main as e18a7fd. Tests on
main 382/382. Live on www.peregrin.travel, all 200 with the right titles: /airlines, the 3 airline pages, NZ guide (new
meta, no booking box). Checker NZ result and softened FAQ schema live; sitemap has the 4 /airlines URLs. IndexNow: 200 OK
for 9 URLs (5 above + Philippines, Thailand, Bali, Fiji guides). Worktrees and the local branch removed. Earlier today:
local branches meta-ads-admin, guide-click-beacon, airport-search-cleanup, claude/pricing-and-design-v1 deleted
(GitHub untouched). Possible later tweak: checker "last updated" shows first-published date, not updated date.

2026-12-16 (SEO batch 1, NZ follow-up), Claude Code: same branch `seo-airlines-batch-1`, now 6fda700, PREVIEW ONLY,
NOT MERGED, waiting for Liam's OK. NZ guide: new meta (151 chars, set in seo-targets.js too, which overrides the
guide's own), intro and step 3 now say paid ticket, and the FAQ "real, checkable booking" line now says booked and
paid for. Checker: NZ result shows the paid-ticket line + guide link, no buy button or search link
(`paidTicketOnly` in data/checker.json). Checker FAQ schema softened (most countries; a few such as NZ need a paid
ticket). No ES/RU/HI NZ pages; hub entry has no claim, left alone. Tests 382/382.

2026-12-16 (SEO batch 1: airline pages + NZ fix), Claude Code: branch `seo-airlines-batch-1` (site repo, a0267ac),
PREVIEW ONLY, NOT MERGED, waiting for Liam's OK. Brief: automation/seo-batch-2026-12-16/BRIEF.md. Preview:
https://peregrin-demo-git-seo-airlines-batch-1-peregrin.vercel.app/airlines (Vercel login). Worktree:
/Users/liamconroy/Projects/peregrine-seo-airlines. Tests 379/379 (11 new in test/airline-pages.test.js).
- /airlines + 3 pages (Cebu Pacific, AirAsia, Jetstar) on the guide template; NZ guide now says paid ticket, no
  box/end block (new front-matter cta: "none"); inbound links; sitemap; llms.txt; footer + /blog links.
- Jetstar CoC checked 16 Dec: labelled August 2026; cl. 3.1 "evidence of onward travel" (page already uses it);
  9.1, 12.1, 12.2 match the page.
- Judgement calls: airline pages keep their own pitch CTA and drop the end block (box + pitch = 2 CTA blocks);
  sticky bar generic on airline pages; forum links nofollow ugc site-wide; visa hub now a live link target (was
  being unwrapped). No NZ line existed in llms.txt, added one. IndexNow is not wired on deploy: run
  scripts/indexnow.mjs with the URLs after merge.
- Open for Liam: Cebu meta measures 156 chars (brief says 154). EN NZ guide still has 3 lines implying a reservation
  works (meta description, intro, step 3). Checker: NZ "proof needed" result still shows the buy button (plain
  link) and the checker FAQ JSON-LD says a reservation satisfies checks like a ticket. No ES/RU/HI NZ pages exist;
  hub NZ entry has no claim.

2026-12-16 (airport search, final), Claude Code: `airport-search-cleanup` MERGED to main with Liam's OK (fb71dcd)
and LIVE. Tests 368/368 on the merged tree and on main. Live /api/places: syd SYD WSI YQY; lon LHR LGW STN LTN LCY;
par CDG ORY PBH PED PBM; new york JFK EWR LGA SWF; mel MEL MEB MLN MBW MLB; bangkok BKK DMK; bali DPS BPN; dps DPS
(also bkk, sin, kul, mnl, han own airport first; Париж CDG ORY; phuket HKT). Edge cache works: second request
x-vercel-cache HIT. Real search on www: picked BKK and SIN from the dropdown, Continue -> traveller details,
BKK -> SIN, US$14.99. No checkout started.
- Removed worktrees peregrine-airport-search and peregrine-merge-airport. site/ on main at fb71dcd.
- Local branches meta-ads-admin, guide-click-beacon, airport-search-cleanup are merged and can be deleted;
  claude/pricing-and-design-v1 still waiting for Liam's call. Nothing else open.

2026-12-16 (airport search cleanup), Claude Code: branch `airport-search-cleanup` (site repo, 4657898), PREVIEW
ONLY, NOT MERGED, waiting for Liam's OK. Preview: https://peregrin-demo-git-airport-search-cleanup-peregrin.vercel.app
(Vercel login). Worktree: /Users/liamconroy/Projects/peregrine-airport-search. Tests 368/368 (12 new in
test/airport-search.test.js, on Duffel responses recorded with the local test key in test/fixtures/places/).
- /api/places: allowlist data/commercial-airports.json (OurAirports, scheduled + large/medium + IATA: 3,244 airports,
  WSI included as large), aliases data/place-aliases.json (121 keys: brief list, main airports of London/Paris/NYC/
  Bangkok/Tokyo/Milan/Istanbul/Sao Paulo/Seoul/Rome/Warsaw/Luanda, ES/RU/HI for top 30 searched cities from
  PostHog), rank, max 5, Cache-Control public s-maxage=86400. Build scripts in scripts/. City-code mapping and
  unknown_airport hold untouched (airportsOnly only got an optional limit).
- Judgement calls: an alias city's airport order ranks above size/name (else STN/LTN beat LHR and Long Beach beats
  London City); Duffel's fuzzy non-matches are dropped when anything matches (removes FKI for bangkok). LAD has
  scheduled_service=no in OurAirports (replaced by NBJ), so it's dropped; Luanda alias -> NBJ.
- Preview: aliases (bali, Париж) answer from data; other queries 401 (preview Duffel key invalid). Edge cache hit
  not verified (needs live). Local run with the test key matched the tests.

2026-12-16 (guide click beacon, final), Claude Code: `guide-click-beacon` MERGED to main with Liam's OK (c4ae5f3)
and LIVE. Tests 356/356 on the merged tree and again on main. Verified on www.peregrin.travel + PostHog: clicked the
Peru guide booking box at 08:43 UTC; PostHog has guide_box_viewed, then guide_to_product_click {slug
proof-of-onward-travel-peru, position box, destination LIM, lang en} 0.4s before the page left, then the homepage
pageview with utm_source=guide. Test browser is peregrin_internal.
- Removed worktrees peregrine-merge-beacon and peregrine-guide-box. site/ on main at c4ae5f3.
- Local branches meta-ads-admin and guide-click-beacon are merged and can be deleted; claude/pricing-and-design-v1
  still waiting for Liam's call (recommend delete). Nothing else open.

2026-12-16 (Meta ads, final), Claude Code: `meta-ads-admin` MERGED to main with Liam's OK (f402194) and LIVE.
Tests 356/356 on the merged tree. One later run on main had 1 failure that did not repeat in 19 further runs; I
could not catch which test (intermittent, not investigated further). Verified on www.peregrin.travel: pixel loads
with 2340030860187063, PageView processed; a real BKK -> SIN search on the homepage called fbq ViewContent once and
went to the traveller details step (no checkout started). META_ADS_TOKEN still not set, so the admin Meta card
shows the "Connect Meta" state (card itself not checked: needs admin password, Liam said skip).
- Not seen directly: the hits reaching Meta (browser tools can't see facebook.com requests). Check Events Manager
  for PageView/ViewContent from www.peregrin.travel. My test search also sent PostHog events (route_entered,
  search_submitted, checkout_started) from a browser marked peregrin_internal.
- Merge worktree removed; site/ now on main at f402194. Local branch meta-ads-admin is merged, can be deleted.
- Still open: guide-click-beacon (worktree /Users/liamconroy/Projects/peregrine-guide-box), waiting for Liam's OK.

2026-12-16 (Meta env on preview), Claude Code: meta-ads-admin 39f333e (test now uses the real pixel ID
2340030860187063; old ID 1006200979236799 was only in that test and an older STATE entry, both fixed; no hardcoded
ID in code). Tests 334/334. PREVIEW ONLY, NOT MERGED. On the preview: pixel loads with 2340030860187063, Meta
serves its config for it, PageView processed by fbevents (eventCount 1); search_submitted (avionward) and
search_results call fbq ViewContent (checked with fbq stubbed, nothing sent).
- Not confirmed: the PageView hit reaching Meta (my browser tools can't see facebook.com requests); a real route
  search on the preview (preview Duffel key invalid, /api/places returns nothing); /admin/overview Meta card
  (needs the admin password, Liam to sign in). META_ADS_TOKEN deliberately not set.

2026-12-16 (housekeeping), Claude Code: no code changed. Confirmed addcece and 83b7a2b on origin/main and live
(Peru guide box with US$14.99 links to /?to=LIM; homepage calendar month dropdown, 24 months). site/ is on
meta-ads-admin and clean (its work was committed as 5a59dc1). With Liam's OK removed worktrees
/Users/liamconroy/Projects/peregrine-posthog and .claude/worktrees/agitated-perlman-49a6bb, and 27 merged local site
branches (remote branches untouched). Kept the July stash on claude/seo-upgrade-night (likely stale).
- Still unmerged: meta-ads-admin (Liam: Meta env vars in Vercel, check preview, OK), guide-click-beacon (worktree
  /Users/liamconroy/Projects/peregrine-guide-box, Liam's OK), claude/pricing-and-design-v1 (July, superseded;
  recommend deleting, waiting for Liam). Both open branches merge cleanly with main.
- Working rules from Liam (this is now the main session): one task at a time, own worktree per task, preview only,
  merge only on explicit OK; after merge run tests on main, check live, STATE entry, delete worktree.

2026-12-16 (guide booking box, final), Claude Code: `guide-booking-box` MERGED to main with Liam's OK (83b7a2b,
merged on top of the PostHog GeoIP merge; tests 347/347) and LIVE. Verified on www.peregrin.travel: ES Peru guide box
links to /es?to=LIM..., price US$14.99, sticky bar shows; clicking it lands on /es with FROM=LIM, TO empty.
- PostHog: guide_box_viewed arrived (07:08 UTC). guide_to_product_click from that sticky-bar click did NOT arrive:
  the page left before PostHog's batch went (65 older clicks exist, so some get through). Fix on branch
  `guide-click-beacon` (940dddc): send that event by beacon immediately. PREVIEW ONLY, waiting for Liam's OK; can
  only be confirmed in PostHog on live (previews have no POSTHOG_KEY).
- My test browser is marked peregrin_internal=1 (test user in PostHog).

2026-12-16 (PostHog GeoIP, final), Claude Code: `posthog-geoip-rageclicks` MERGED to main with Liam's OK (addcece)
and LIVE on www.peregrin.travel. Tests 336/336 on the merged tree. Verified live in PostHog: every event since the
deploy (07:06 UTC) from Sydney reads AU/Sydney, including posthog-js's own compressed browser events; events just
before it read US/Ashburn. Live calendar has the month dropdown and the return opens on the departure month.
- Next: in about a week, check in PostHog that countries look real, homepage $exception volume dropped, and
  calendar rage clicks fell. A few of my live test events/pageviews (geoip_proxy_test, browser "Claude") are in
  PostHog; geoip_proxy_test / geoip_probe events are tagged $internal_or_test_user.
- The site repo worktree /Users/liamconroy/Projects/peregrine-posthog can be removed (branch merged).

2026-12-16 (PostHog GeoIP + homepage rage clicks), Claude Code: branch `posthog-geoip-rageclicks` (site repo,
66b38c6). Since merged, see the entry above. Preview:
https://peregrin-demo-git-posthog-geoip-rageclicks-peregrin.vercel.app (Vercel login). Worktree:
/Users/liamconroy/Projects/peregrine-posthog. Tests 336/336 on main's base (11 new: test/posthog-geoip.test.js,
test/old-browser-syntax.test.js). Screenshots: screenshots/posthog-geoip-rageclicks/.
- GeoIP cause: posthog-js sends every capture to /ingest/i/v0/e/ (trailing slash), which the vercel.json rewrites
  miss, so the Express proxy in iad1 carried them and dropped the visitor IP: PostHog saw Ashburn, US for everyone.
  Fix: proxy forwards the visitor IP as X-Forwarded-For; server-side events set $ip from the request, or
  $geoip_disable when there is none (webhooks, crons). POSTHOG_HOST default now US (prod already sets it: server
  events do arrive). Code in site/posthog-server.js.
- Proof (PostHog event geoip_proxy_test, same Sydney machine): live proxy -> US/Ashburn; preview proxy -> AU/Sydney.
  Countries already recorded stay wrong; correct data starts at merge.
- Rage clicks (no recordings, session recording is off; read from $rageclick $elements): ~98 of 140 were the
  calendar "next month" arrow. It worked, but people tapped it 5 to 23 times to reach their month, and the return
  calendar reopened on today. Fix: month dropdown (24 months), return opens on the departure month, 40px arrows on
  phones, touch-action: manipulation. Next biggest: tapping the From/To fields (24), not changed.
- Errors (72 on /): 63 "Object Not Found Matching Id" = Microsoft link-scanner bots (7 "people", Windows Chrome),
  now dropped in before_send; 5 "Failed to fetch" = search with a dropped connection left the button stuck on
  "Searching", now shows the normal error; 2 "Script error." = opaque third-party script errors, dropped;
  1 "Unexpected token ?" = old browser vs `??` in the app script, rewritten, test bans ?. and ??; 1 "Maximum call
  stack" on iOS Chrome, no usable stack, left alone.
- Not verified: the before_send filter live (PostHog is production-only, check $exception volume after merge).
  Not touched: Meta files. git merge-tree says this and meta-ads-admin merge cleanly; rerun npm test after the
  second merge anyway.

2026-12-15 (guide booking box), Claude Code: branch `guide-booking-box` (site repo, 9e030b1), PREVIEW ONLY, NOT
MERGED, waiting for Liam's OK. Preview: https://peregrin-demo-git-guide-booking-box-peregrin.vercel.app (Vercel
login). Built in a separate worktree, /Users/liamconroy/Projects/peregrine-guide-box. Tests 336/336 (11 new in
test/guide-booking-box.test.js). Screenshots: screenshots/guide-booking-box/.
- Every country guide has `destination: "PE/LIM"` front-matter and a booking box after the intro ("Need proof of
  onward travel from Peru?"), an end block, and a mobile sticky bar between them. Price comes from /api/pricing.
  Buttons link to /<lang>?to=LIM&country=peru&utm_source=guide&utm_content=<slug>#search. The homepage puts the
  airport in FROM, leaves TO empty and focused, and keeps the date at today+21.
- Counts: EN 36 country guides with the box (32 with an airport, 4 country-only), ES 8 (6 + 2), RU/HI 0 (no guides).
  No destination (plain link, end block only): the 12 general guides (onward-ticket-meaning, Schengen, legality...).
- Airport unclear, box links to the plain homepage: Cambodia (PNH replaced by Techo), India (DEL/BOM), USA, Vietnam
  (HAN/SGN). Judgement calls: Georgia TBS, South Africa JNB, Costa Rica SJO, Japan NRT, Bali DPS, Dubai DXB.
- Clean-up: at most two CTA blocks per guide; pitch blockquote + italic CTA removed on country guides; sidebar CTA
  and repeated checklist removed; every ES product link stays under /es. Checker: "proof needed" results link to
  the prefilled search. No /airlines pages exist.
- Tracking: guide_box_viewed {slug} once, guide_to_product_click {slug, destination, position, lang},
  search_submitted gets {prefilled, source_slug}. Verified in the page on the preview, NOT in PostHog: POSTHOG_KEY is
  set for Production only in Vercel, so PostHog doesn't load on previews. Check in PostHog after merge.
- Lighthouse mobile, Peru guide, local, median of 3: before 86, after 84 (LCP ~3.9s both, CLS 0.007 both): noise.
- Next: Liam OKs -> merge to main. Note: site/ checkout is on meta-ads-admin with uncommitted work; merge from the
  worktree, don't switch branches in site/.

2026-12-15 (Meta ads), Claude Code: branch `meta-ads-admin` (site repo, 5a59dc1), PREVIEW ONLY, NOT MERGED, waiting
for Liam's OK. Preview: https://peregrin-demo-git-meta-ads-admin-peregrin.vercel.app (Vercel login). Tests 334/334
(9 new in test/meta-ads.test.js). Screenshots (sample data): screenshots/meta-ads-admin/.
- Pixel (already built 6 Dec, never switched on): PageView everywhere; ViewContent when a route search returns
  results; InitiateCheckout moved to the pay click; Purchase on the success page, event_id = Stripe PaymentIntent id.
- Conversions API Purchase from the Stripe webhook (both paid paths), same event_id, hashed email + fbc only.
- Attribution: first-touch cookie now 30 days (was 90) and keeps utm_content + fbclid; orders store utm_medium and
  utm_content. Meta = utm_source meta OR code INSTA OR fbclid (INSTA used to count as Instagram). Meta row added to
  Traffic sources and Paid by source.
- /admin/overview "Meta ads" card (Marketing API, cached 30 min; without token shows own bookings/revenue + "Connect
  Meta to see spend").
- Liam to add in Vercel (Production + Preview): META_PIXEL_ID=2340030860187063, META_CAPI_TOKEN (Events Manager >
  pixel > Settings > Conversions API > Generate access token), META_ADS_TOKEN (system user, ads_read). Optional:
  META_CAPI_TEST_CODE for testing. Ads' URL parameters must carry utm_content={{ad.id}} for per-ad bookings.
- Not verified: real Meta API calls (no token yet), pixel firing (env not set). Check both on the preview after env.
- PostHog GeoIP + homepage rage clicks/errors: done on its own preview branch, see the posthog-geoip-rageclicks entry.

2026-12-15 (city codes, final), Claude Code: `city-code-airports` MERGED to main with Liam's OK (3a17495) and LIVE.
Tests 325/325. Verified on www.peregrin.travel: /api/places returns airports only (sao paulo -> CGH, GRU, VCP; london,
new york, tokyo -> airports only, no city rows); homepage 200. Not exercised live: a real unknown_airport hold (no
order placed). Note: Duffel labels a few odd codes as airports (e.g. NYS under "new york"); if Avionward rejects one,
the new hold + email catches it. Preview env's Duffel key is invalid (401), so search can't be tested on previews.

2026-12-15 (city codes), Claude Code: branch `city-code-airports` (site repo), PREVIEW ONLY, NOT MERGED, waiting for
Liam's OK. Preview: https://peregrin-demo-git-city-code-airports-peregrin.vercel.app (Vercel login). Tests 325/325.
- Cause: order pi_3UmjaJGkpUSv7NvR0bo9FZDL failed with Avionward unknown_airport because the customer picked SAO
  (a city code). It went down the old 400 path, so it was refunded automatically.
- Fix: 20 city codes map to their main airport (SAO>GRU, LON>LHR, NYC>JFK ... BER>BER) at checkout and again right
  before every Avionward order (avionward.js CITY_MAIN_AIRPORT). The search box (/api/places) now suggests airports
  only: a city result is swapped for its own airports.
- unknown_airport from Avionward now: no auto-refund; order goes to needs_attention (12h auto-refund skips it), Liam
  gets an email with the link, and /admin/orders/<id> has From/To boxes + "Retry order" (new idempotency key, only
  for orders that were never placed). Every other 400 still refunds as before.
- Tests added: SAO>IST placed as GRU>IST; airport-only suggestions; unknown_airport hold, email and retry.
- Next: Liam checks the preview and says OK -> merge to main. Not verified: the real Duffel city result shape on
  the preview (search "sao paulo" should list GRU/CGH/VCP, no SAO row).

2026-12-09 (live checks + guide box), Claude Code: live checks on www.peregrin.travel, all PASS, nothing paid.
- No code: details step and Stripe Checkout US$14.99 one-way, US$19.99 return.
- ?code=INSTA and ?code=REDDIT: "Code ... applied: US$2 off", button US$12.99, Stripe shows the code and US$12.99.
  Stripe opens on AUD for an Australian visitor (adaptive pricing); the USD option shows the figures above.
- 4 unpaid live Checkout sessions were opened (live-check@example.com, reminder unticked): they expire in 1 hour and
  count in "Checkouts started" on /admin/overview today. Screenshots: screenshots/live-checks-2026-12-09/.
- BLOCKED: guide-booking-box. The brief peregrin/CLAUDE_CODE_PROMPT_2026-12-04_GUIDE_BOOKING_BOX.md is not in this
  folder, not in Google Drive (search empty) and not in artifacts; no branch or code has guide_box_viewed. Waiting
  for Liam to put the brief in automation/ (or paste it). No branch created yet.

2026-12-09 (growth, final), Claude Code: `growth-plumbing` MERGED to main with Liam's OK (00dae74) and LIVE. Tests
322/322. Verified on www.peregrin.travel: /, /es, /ru, /hi, /faq, /sample-reservation, /partners (+ /es /ru /hi) all
200; Partners link in the footer; 4 partner URLs in the sitemap; ref script on the homepage; /api/pricing has
partner_ref; the "test" partner is refused in production (POST /api/ref 404, no cookie); no Meta Pixel (META_PIXEL_ID
not set yet).
- Next (Liam): add real partners to site/data/partners.json (code, name, email, rate, active: true) and Claude Code
  pushes it; set META_PIXEL_ID in Vercel to switch the pixel on; run scripts/partner-report.js early each month.

2026-12-06 (growth), Claude Code: branch `growth-plumbing` (site repo, 0306f20), PREVIEW ONLY, NOT MERGED, waiting
for Liam's OK. Preview: https://peregrin-demo-git-growth-plumbing-peregrin.vercel.app (Vercel login). Tests 322/322
(19 new in test/growth-plumbing.test.js). Banned-word audit of the diff: clean.
- Partners: ?ref=<code> listed in site/data/partners.json sets pg_ref (60 days, first click wins, SameSite=Lax,
  Secure) via POST /api/ref. Partner visitors get US$2 off automatically (Stripe coupon), "Partner discount: US$2
  off" on the details step (EN/ES/RU/HI); one US$2 per order, partner beats a ?code. ref on the Checkout session and
  the order, posthog.register({ref}). Only partner now is "test" (test_only: works on previews, never in production).
- /partners (+ /es /ru /hi): 20%, 60-day cookie, monthly PayPal or Wise, free test reservation, "Apply by email"
  (mailto hello@ subject "Partner application"). "Partners" in every footer and the sitemap.
- Monthly payouts: `node --env-file=.env.local scripts/partner-report.js 2026-12` (needs the live Stripe key).
- Every order now stores ph_id (PostHog distinct_id), utm_source, utm_campaign, device. Server-side order events
  use ph_id. /admin/overview: Partner sales, Paid by source (adds Partner, Instagram), Paid by device.
  /admin/orders: Source column. Orders before this merge show "Not recorded" for device.
- Meta Pixel: loads only when META_PIXEL_ID is set in Vercel (not set yet). PageView, InitiateCheckout, Purchase.
- ?code=INSTA = US$2 off, like REDDIT.
- Screenshots: screenshots/growth-plumbing/ (admin tables rendered from the branch code with sample orders; not
  checked behind the preview's admin login).
- Liam to decide: merge. After merge: add real partners to data/partners.json; set META_PIXEL_ID in Vercel.

2026-12-06 (homepage, final), Claude Code: `homepage-fix` MERGED to main with Liam's OK (33565ad) and LIVE. Tests
303/303. Verified on www.peregrin.travel: /, /es, /ru, /hi, /faq, /sample-reservation 200; new H1 in all four
languages; no blue box, personas, reviews or waitlist; phone page 4,107px, From/To above the fold; 8 FAQ
questions; prices from /api/pricing; sticky bar shows past the form and hides at the final button.
- Next: after about a week, compare in PostHog how many visitors search (search_submitted / visitors) against
  the 27% before, and how often hero_cta_click and sticky_cta_click fire.

2026-12-06 (homepage), Claude Code: branch `homepage-fix` (site repo, 1e9650e), PREVIEW ONLY, NOT MERGED, waiting
for Liam's OK. Preview: https://peregrin-demo-git-homepage-fix-peregrin.vercel.app (Vercel login). Tests 303/303.
- Hero: "A real flight reservation in your name, in minutes." + one sub-line ("... From US$14.99."). Blue box,
  eyebrow and the partner-agency box under the form removed. From/To end at 374px on a 390x844 phone.
- One trust strip under the form (4 items + Visa/Mastercard/Apple Pay/Google Pay + the sample-popup link).
- Body: How it works (3 steps + How verification works), pricing (one-way/return + extra traveller, from
  /api/pricing), the four trust cards, FAQ (8 questions from the /faq data), "Get my reservation", footer.
  Removed: "Perfect for", embassy quote cards, 3-card band, reviews section (comes back at 5+ real reviews).
  The 10 ranked country guide links moved above the footer (SEO internal links kept). The green "Flexible by
  design", check-mark and yellow boxes were already gone from the live page; their unused copy is now deleted.
- Mobile sticky "Get my reservation" bar past the form. PostHog: hero_cta_click (Continue), sticky_cta_click.
- Numbers: phone page 5,302px -> 4,107px. Lighthouse mobile performance (local avionward, median of 3)
  80 -> 84; live / before: 80. Accessibility 92 both (old form-label items, not new).
- Also: FAQ "Is this legal?" EN now says "make up booking references" (was "fake"); trust-card descriptions
  now translate (they showed English on /es /ru /hi); SEO map H1 updated (keyword stays in title/meta/sub-line).
- Screenshots: screenshots/homepage-fix-*.jpg. Liam to decide: merge; whether the embassy quotes should return.

2026-12-06 (final), Claude Code: `avionward-pdf-primary` MERGED to main with Liam's OK (6c75d2e) and LIVE.
Tests 298/298. Verified on www.peregrin.travel: /, /es, /ru, /hi, /faq, /sample-reservation 200; homepage popup
"What you receive"; FAQ "You receive two things by email"; /sample-reservation/document.pdf 301 to the page;
/admin/orders 401; temporary /admin/avionward-pdf-check 404; /api/pricing fulfilment_mode avionward.
- Last changes before merge: unverifiable-airline line softened to "This airline may not show held reservations on
  its website. Check-in and immigration staff can see it in the airline's system." (EN/ES/RU/HI). Wording check now
  also holds a PDF that prints lc@peregrin.travel or "Liam Conroy" (incl. CONROY/LIAM).
- Next: watch the first live order (customer email, single Avionward PDF attached, no false hold). UNVERIFIABLE_AIRLINES
  still defaults to "Avianca,Vietnam Airlines"; set it in Vercel once Avionward drops Vietnam Airlines if wanted.

2026-12-06 (latest), Claude Code: real-PDF check DONE on the Vercel preview (admin login, preview's own key,
temporary route, now removed: 600df5e, 404 verified). `avionward-pdf-primary` still NOT MERGED; tests 297/297.
- AV-649625 Vietnam Airlines VN3940 SGN>MNL, ref YZ5CUA: readable, ref found in PDF, PASS, unverifiable flag on.
- AV-201857 Singapore Airlines SQ8615+SQ184 BKK>SIN>SGN, ref E8AM7L (agency "Booking ref" Z79LLV also printed): PASS.
- AV-955400 Emirates EK5151 BKK>SYD, ref CSSICJ: PASS (older PDF layout).
- Bug found and fixed (cd48298): first run HELD VN and SQ for "fare amount" because font/image streams were read as
  text. Now only page-content streams are read; the held alert lists the exact words that matched.
- Liam to decide: (1) the Vietnam Airlines PDF itself says to manage the booking on the Vietnam Airlines website,
  while our email says that airline doesn't show held reservations; (2) the Emirates (older) PDF says "A confirmation
  email has been sent to lc@peregrin.travel" and thanks Liam by name; customers would see our address.

2026-12-06 (later), Claude Code: `avionward-pdf-primary` round 2 pushed (9e193dc), still NOT MERGED. Tests 297/297.
- Unreadable PDF text: sent as normal + alert to Liam (flag "PDF unreadable, sent unchecked"). Only readable
  text with blocked words holds a PDF. Negations ("not a ticket", "not an e-ticket", "not a boarding pass") ignored.
- Homepage sample popup rebuilt as a sample of our confirmation email (EN/ES/RU/HI); no Peregrin document.
- BLOCKED: real-PDF check (AV-649625 Vietnam Airlines, AV-201857 Singapore Airlines, AV-955400 Emirates) needs
  AVIONWARD_API_KEY in site/.env.local (not on this Mac). Then: node --env-file=.env.local scripts/check-avionward-pdfs.mjs AV-649625 AV-201857 AV-955400

2026-12-06, Claude Code: branch `avionward-pdf-primary` (site repo), PREVIEW ONLY, NOT MERGED, waiting for Liam's OK.
Preview: https://peregrin-demo-git-avionward-pdf-primary-peregrin.vercel.app . Tests 294/294.
- Customers now get Avionward's PDF unaltered, named [AIRLINE_REF]-reservation.pdf. Our Peregrin PDF is no
  longer made for Avionward orders (admin "Peregrin PDF" link and route removed).
- On reservation.ready / poller: GET /orders/{n}; flights[], passengers[] (as booked) and airline_reference
  stored on the PaymentIntent (av_flights, av_flights_2, av_pax_booked, av_ref). Local times never converted.
- New ready email (EN/ES/RU/HI): "Your reservation is confirmed.", large airline reference, each flight as text,
  passengers as booked, "Show the attached reservation... Valid until [UTC]", unverifiable-airline line
  (env UNVERIFIABLE_AIRLINES, default "Avianca,Vietnam Airlines"), payment (amount, date, card last 4), support.
  Empty flights: still sent without flight lines, Liam alerted. Sample render: reports/avionward-email-preview-2026-12-06.html
- Wording check: e-ticket / electronic ticket / ticket number / receipt / purchase summary / a fare amount, OR an
  unreadable PDF (reference not found in its text) -> not sent, Needs attention, Liam emailed once with the PDF.
  Admin order page has "Send to customer anyway". 12h auto-refund leaves held orders alone.
- /admin/orders: airline, flight numbers, local times, airline reference, flags (unverifiable airline, PDF held).
- /sample-reservation: describes agency document + our confirmation email, watermarked sample email, no logos,
  no Peregrin PDF sample (old /sample-reservation/document.pdf 301s to the page). FAQ "What exactly do I get?" x4.
- Liam to decide: (1) homepage "See a sample" popup still shows a Peregrin-branded mock document ("This is what
  you show at the desk"); not in the brief, left unchanged. (2) Is "unreadable PDF = hold" right? If Avionward's
  real PDFs don't extract, every order would be held: check the first preview/live order. (3) Duffel/manual modes
  (not live) still generate our airline-branded PDF. (4) Prompt was cut off at "Preview with A".
- Before merge: set UNVERIFIABLE_AIRLINES in Vercel if the default list should differ.

2026-12-03 (later), Claude Code:
- `admin-dashboard` MERGED with Liam's OK (b70215b). /admin now opens /admin/overview: tiles,
  weekly pace vs target, funnel (visitors > route > search > details > pay > paid), last 20 orders,
  sources (first-touch cookie `pg_ft`, 90 days, stored on each order), health (cron + webhook
  heartbeats), guides table. Env: POSTHOG_PERSONAL_API_KEY (LIAM TO ADD in Vercel: PostHog avatar >
  Settings > Personal API keys, project 531706 only, scope Query: Read), WEEKLY_TARGET (default 50).
  Suggest one privacy-policy line about the `pg_ft` first-visit cookie.
- `ui-polish` MERGED with Liam's OK (f19f031), LIVE and verified on www.peregrin.travel (all pages
  200, /admin 401, one H1 on /privacy, no raw "](/", guide bylines, new price line).
- Date fields fix on main (61cb14a), LIVE: on phones the form had shown the browser's raw date box
  ("2026-12-24", "yyyy-mm-dd") since aca8a95. Now the formatted label ("24 Dec 2026", localised
  months, "Select a date") always shows; phones get an invisible native date input on top so a tap
  still opens the phone's picker. Checked at 390px and 1280px, EN/ES/RU/HI. Test added.
- /admin/overview funnel fix on main (c78af8a): steps now use the tile events (search_submitted,
  checkout_started, payment_clicked; route_entered/details_entered only exist from 3 Dec so they
  showed 0). One HogQL query counts each step only for people who did every step above, so steps
  never grow; Paid (Stripe) is capped at Clicked pay with a note if analytics missed a payer.
  "Payment to email" tile is now the median. Tests 282/282. Verified live 3 Dec: 7d 163 > 56 > 41 > 12 > 4,
  30d 733 > 323 > 52 > 12 > 4, today 26 > 6 > 6 > 4 > 2; median 13 min.
- Note: the July guide "Dummy Ticket for a Visa Application" (targets that search term, steers to
  a real reservation) shows in Popular guides lists. It doesn't call our product dummy; left as is. Extras found in review: privacy page no longer repeats its title in the card;
  ordinary guides now carry "By Liam, founder of Peregrin"; desktop comparison table prices wrap.
  Mobile homepage 5,926px -> 5,417px. Banned-string audit 0 on 17 URLs.
- Still Liam: press SEND at /admin/waitlist-email; add a USD bank account in Stripe.

2026-12-03, Claude Code: Prompt A `fixes-and-passengers` MERGED to main (f46e538) under Liam's
pre-approval (tests 269/269; banned-string audit on the preview 0 on all 17 URLs). LIVE, verified:
/api/pricing has extra_one_way 7.99 / extra_return 14.99, homepage shows the new refund promise,
/, /es, /faq, /nomad-pass 200, /admin 401. Prompt B (admin-dashboard) NOT STARTED: Liam said wait.
- Waitlist: legacy 22-28 Nov signups now count (no list tag, legacy audience, or source
  homepage/checkout/sample-reservation; unsubscribed never). /admin/waitlist-email shows the
  recipient count + first 3 masked emails before SEND. NOT SENT: Liam presses it.
- Up to 9 travellers, one Avionward order (passengers[]). Prices: one-way 14.99 + 7.99 per extra,
  return 19.99 + 14.99 per extra (server recomputes; browser total mismatch -> 409 with real total).
  Credits: one-way 1 + 0.5/extra, return 1.5/passenger. Extra travellers stored in metadata `pax`
  ("FIRST|LAST|m;..."), count in `travellers`. All names on admin, emails, our PDF (9 fit on 1 page).
- Copy (EN/ES/RU/HI): date hint, "Need the onward flight date sooner?", refund promise "Full refund
  if we can't issue it", ready email labels both PDFs, opt-in moved under the pay button.
- Codes: no Stripe code box. ?code=REDDIT / ?code=NOMADS = US$2 off once (coupon
  peregrin-usd2-off). Created in LIVE Stripe 3 Dec by two unpaid checkout starts (expire in 1h).
  Code stored on the order (metadata `code`) and on PostHog events.
- Safety net: each authorised /api/cron/avionward hit recorded on Stripe customer
  safety-net@peregrin.travel (metadata only, never charged); /admin/orders shows "last ran X min ago
  (cron-job.org)". GitHub workflow schedule removed (manual dispatch kept).
- Nomad Pass: footer + guide link removed, page noindex, out of sitemap.
- Adaptive Pricing NOT fixable in code: Stripe account is AU, settles in AUD only; Adaptive Pricing
  only converts prices in a settlement currency. Proven in test mode: USD price shows $14.99 to AU
  and UK test customers; AUD price shows UK £12.21. Fix: add a USD bank account in Stripe
  (Settings > Bank accounts and currencies) so USD becomes a settlement currency. No code change.
- Branch `price-lines` MERGED with Liam's OK (6ff4b99), LIVE and verified on production: homepage
  price line, "Payments secured by Stripe" line and the FAQ airfare/refund answers now give the
  extra-traveller prices (EN/ES/RU/HI); fixes the Hindi "Can I add more travellers?" FAQ, which had
  shipped in Russian in f46e538. Tests 270/270; preview audit 0 on 17 URLs.
  Preview: https://peregrin-demo-git-price-lines-peregrin.vercel.app
- Waitlist email p2 still says "pay US$14.99 (US$19.99 return)" (true for one traveller).

2026-12-01, Claude Code: `avionward-api` (incl. manual-fulfilment) MERGED to main with Liam's OK
and LIVE (`0d57c52`). Production has no FULFILMENT_MODE, so it is PAUSED: verified live
/api/pricing fulfilment_mode "paused", homepage waitlist shown, original (non-Avionward) copy,
/api/hold 503 hold_unavailable, /api/avionward-order and /api/manual-order 404, no console
errors; /, /es, /faq, /blog, guides, /sample-reservation (+PDF), /llms.txt all 200;
/admin/login 200 (ADMIN_PASSWORD is set). The branch notes below describe what is now on main.
`sample-reservation-fix` MERGED + live (d6f357f): rolling sample dates, Avionward no-ticket text.
PRODUCTION IS NOW IN AVIONWARD MODE (Liam switched it on). First live order AV-464936: no webhook
arrived; completed only when Liam pressed Re-check (22:10 local).
2026-12-02: `customer-email-privacy` MERGED + live (810c914), privacy line verified on production.
Branch `checkout-conversion` (7714b5e), PREVIEW READY, NOT MERGED, waiting for Liam's OK.
Git email for site/ is now lc@peregrin.travel (repo config); Vercel blocked commits authored as
liamconroy@Liams-MacBook-Pro.local. Branch commits were re-authored and force-pushed.
Also on the branch: llms.txt rewritten for the live product; paused call-out + /#home-waitlist
link removed from the dummy-ticket and is-it-legal guides (EN+ES); paused error text blanked in
live HTML; Avionward order placed only when Stripe payment_status is "paid" and the PI succeeded
(+ checkout.session.async_payment_succeeded). Full grep list: reports/paused-waitlist-grep-2026-12-02.md.
Liam to subscribe the Stripe webhook to checkout.session.async_payment_succeeded too.
2026-12-02 NIGHT (Claude Code, Liam asleep, pre-approved conditional merge + send):
- Preview checks on clean-live 59329c7, ALL PASSED: (1) npm test 265/265; (2) banned-string audit on
  the preview = 0 on all 17 URLs (code included); (3) /, /es, /faq 200 with new copy; checkout start
  200 with a sandbox Stripe URL; /admin/orders 401 = sign-in form (the list itself verified rendering
  locally with clean-live code and the local test password).
- MERGED clean-live -> main as 739393c (tests 265/265 on main), pushed, production live in ~20s.
- IndexNow: key file https://www.peregrin.travel/6e0a7ce4da22891d3bddbe1dda326b12.txt live; ping
  (scripts/indexnow.mjs) -> 202 Accepted for 14 URLs.
- Production checks, ALL PASSED: GPTBot audit 0 banned strings on all 17 URLs; /, /es, /faq 200 with
  new copy; checkout start 200 with a LIVE Stripe URL (unpaid test session, expires in 1h, no email);
  /admin/orders 401 sign-in form.
- WAITLIST "WE'RE BACK" EMAIL: NOT SENT. Sending needs the production admin sign-in, there was no
  session in the browser pane, and Claude doesn't enter passwords. To send: sign in at
  https://www.peregrin.travel/admin/waitlist-email, check the 4 previews (new copy, no discount),
  type SEND, press "Send to waitlist". It's send-once per contact (back_sent marker), so a second
  press won't repeat it.
- Bing URL Submission top 10: /, /faq, /blog/dummy-ticket-visa-application,
  /blog/best-onward-ticket-services-2026, /blog/peregrin-vs-onwardticket,
  /blog/is-a-flight-reservation-for-a-visa-legal, /sample-reservation, /es, /blog,
  /blog/visa-requirements-by-country (all https://www.peregrin.travel).
- Open for Liam: homepage "Verifiable, or your money back / if it doesn't verify" guarantee vs
  facts (refund only if we can't issue); Nomad Pass page still a waitlist for a second product;
  competitor cells marked unsure in reports/clean-live-audit-2026-12-02.md notes; Stripe webhook
  events checkout.session.expired + async_payment_succeeded; GitHub Actions still never run.
Earlier: checkout-conversion MERGED + live (b4786b8). clean-live details: audit
reports/clean-live-audit-2026-12-02.md; competitor facts re-checked on their sites 2 Dec. Was: QUEUED (Liam, 2 Dec): branch `clean-live` from main AFTER checkout-conversion is merged: one live
product everywhere (banned-strings audit, FAQ/JSON-LD, 1 passenger, waitlist "we're back" email
rewrite for avionward, Organization/Product schema, robots.txt AI bots, /hotels 302, comparison
pages facts + byline, privacy Duffel -> partner agency, IndexNow after merge). Production audit
BEFORE saved: reports/clean-live-audit-before-2026-12-02.md. Nothing built yet.
Verified locally (avionward + mock + Stripe sandbox, mobile): onward date field (native picker,
min +10, default +21, hint), reassurance + logos, opt-in reminder, Stripe Checkout (new name,
description, Apple Pay shown, 60-min expiry, recovery on), reminder sent once only to opt-ins,
no Duffel/deadline/demo strings in served /, /es, /faq. Terms checkbox is OFF until Liam writes
TERMS.md, sets the URL in Stripe Dashboard and sets CHECKOUT_TERMS_CONSENT=on. Stripe webhook
endpoint must also subscribe to checkout.session.expired (poller covers it otherwise).
customer_email to Avionward was already the checkout email; now guarded (invalid or
*peregrin.travel -> not placed, needs_attention, Liam alerted) and tested. Privacy policy line
about the partner travel agency added, last updated 2 Dec 2026.
`avionward-reliability` MERGED + live (ba2bd33, 2026-12-01 ~11:30 UTC). Verified on production:
webhook GET says secret_configured true; unsigned POST logged as "avionward webhook 401
missing_signature_header"; cron 401 without auth; pages 200. GitHub Actions STILL 0 runs at 11:35
UTC (55 min after the workflow reached main): Liam to check repo Settings -> Actions and press
Run workflow; external 5-min scheduler recommended. What was on the branch:
- Webhook: secret/key trimmed; every webhook outcome logged with a reason (rejections were silent,
  which is why Vercel Logs showed nothing); GET /api/webhooks/avionward shows secret_configured.
  Production URL itself is reachable (www: our 401; apex 308 -> www). Firewall: no webhook
  requests challenged. Avionward docs: 8 retries, then failed deliveries appear in the wallet.
- Poller: GitHub Actions has NEVER run (0 runs, 44 min after it reached main). Workflow now
  */5 and fails loudly; /admin/orders shows last run. Customer confirmation page re-checks its
  order every 30s. Recommend an external 5-min scheduler (cron-job.org) or Vercel Pro.
- 12h refund re-checks Avionward first; never refunds a ready order (tested against the mock).
To switch Avionward on later: FULFILMENT_MODE=avionward in Production, AVIONWARD_API_KEY,
AVIONWARD_WEBHOOK_SECRET + webhook URL https://www.peregrin.travel/api/webhooks/avionward,
top up credits (0), and the waitlist "we're back" email (still NOT sent).

Earlier, 2026-11-29, Claude Code. `newsletter-hotels` MERGED to main with Liam's OK and LIVE
(`f23f65c`); verified on production (hotel redirects, API 404, no tab/sitemap/guide hotel links,
signup script + guide block, State Dept quote, unsubscribe guard).
- Newsletter "Travel tips and Peregrin updates" in every footer + end of every guide; one Resend
  contact per email with properties list/source/language (waitlist and newsletter share it).
  Verified on preview: signup -> confirmation arrived in lc@peregrin.travel -> unsubscribe link
  worked; re-signup updates instead of duplicating; newsletter_signup {source, language} fires
  (PostHog itself is production-only, so previews send nothing).
- Hotels hidden unless HOTELS_ENABLED=true (redirects, API 404, tab/sitemap/guide links removed;
  LiteAPI code untouched). Homepage waitlist box moved below the fold (it sat under Search on the
  live site since 22 Nov; likely cause of the search/pick drop). Legal page quotes State Dept.
- TODO Liam: set ADMIN_PASSWORD in Vercel (Preview + Production) for /admin/signups.csv.
- MANUAL FULFILMENT on branch `manual-fulfilment` (commits a4c5355 + fdf9f38), PREVIEW ONLY, NOT
  MERGED: https://peregrin-demo-git-manual-fulfilment-peregrin.vercel.app. FULFILMENT_MODE
  paused|manual|api (default paused, verified on preview: no Duffel call, waitlist). Orders live on
  Stripe PaymentIntents (metadata purpose manual_hold); /admin/orders, fulfil form + PDF preview,
  refund, 6h alert / 12h auto-refund (GitHub Actions every 30 min + daily Vercel cron; Vercel
  Hobby rejects sub-daily crons), 07:00 Bangkok digest, /admin/waitlist-email (built, NOT sent).
  Tested locally in Stripe sandbox: order paid -> confirmation page -> admin list/detail -> PDF
  preview -> 13h auto-refund succeeded. Not yet tested: emails + fulfil on preview (needs Preview
  env vars). Liam to set: FULFILMENT_MODE=manual (PREVIEW ONLY), ADMIN_PASSWORD (Preview +
  Production), CRON_SECRET (Production + GitHub repo secret). LAUNCH20 is test-mode only.
  Full manual test PARKED by Liam (2026-11-30) until he adds the Vercel settings.
- AVIONWARD on branch `avionward-api` (based on manual-fulfilment, commit d7b4248), PREVIEW
  ONLY, NOT MERGED: https://peregrin-demo-git-avionward-api-peregrin.vercel.app.
  FULFILMENT_MODE=avionward (default still paused). Route+date checkout with 10-day rule;
  Idempotency-Key peregrin-<payment id>; signed webhook (verified, deduped); balance safety;
  poller (GitHub Actions every 10 min). Mocked locally end to end: ready (fulfilled, both PDFs
  emailed), review (needs attention), failed (refunded, repeat event no double refund), short
  credits (awaiting credits, then placed by poller). Avionward's order data has NO flight
  number/airline/operator, so our PDF shows route/dates/reference/validity and attaches theirs.
  PDF storage = archive email to lc@peregrin.travel (no file storage; Vercel Blob recommended).
  2026-12-01 (Claude Code), latest commit 6a8750b:
  - LIVE CUBA TEST PASSED on preview: HAV>MEX 2026-12-15, Stripe sandbox $14.99 -> Avionward
    AV-383125 (1 credit). Idempotency re-send: 200, same order, idempotent_replay true, no 2nd
    order. Avionward cancelled it -> Re-check -> refunded on our side. Credit balance now 0.
    Not tested live: webhook signature (no secret on Preview; unit-tested), customer emails.
  - Admin sign-in is now a password form (/admin/login), 12h httpOnly Secure session cookie,
    same ADMIN_PASSWORD; CSV export uses it; Basic auth still works for scripts.
  - Avionward wording is "within minutes", valid 72 hours, everywhere incl. Help/FAQ (4 langs).
    Poller re-checks placed orders after 5 min (was 20). Safety net unchanged: 2h alert, 12h
    refund unless in manual review.
  - No "pay the fare and fly" promises in avionward mode (commits 236712d, 685fcce): homepage
    (4 langs, server-rendered), Help/FAQ incl. "Is this legal?" (no Duffel) and "What if I want
    to fly?" (buy a ticket elsewhere), all EN/ES guides (clause dropped at render time), PDF,
    llms.txt (moved to content/ so Vercel doesn't bypass the route). Other modes unchanged.
  - Help page in avionward mode (f66f122): steps "Enter your route and date" (10+ days, partner
    agency picks the flight) and "Hold a real reservation" (partner agency, held 72h); step 3
    unchanged as Liam asked. Price box "US$14.99 one-way, US$19.99 return". 4 languages.
  - 4337a4c: Help step 3 "Get your document by email" (avionward, 4 langs).
  - fba2faf: Avianca is detected from the text of Avionward's PDF (their order data has no
    airline) and shown ONLY to Liam: admin order page "airline: Avianca / not Avianca / couldn't
    read", plus a line in the archive email. Customers get no Avianca note (Liam's call, 1 Dec).
    NOT yet tested on a real Avionward PDF (no ready order so far).
  - Before production: top up Avionward credits (0).
    At merge: AVIONWARD_WEBHOOK_SECRET + webhook URL www.peregrin.travel/api/webhooks/avionward.

Earlier 2026-11-23, Claude Code. GROWTH FIXES live (`ad86704`, `d110d19`):
- LAUNCH WAITLIST. The dead end: on production Duffel refuses live hold orders (403), so a buyer
  who picks a flight and presses "Hold this reservation" got "Reservations are briefly paused...
  check back soon" and nothing else. Now that spot shows the waitlist form (email, optional travel
  date, route prefilled). Compact form also on the homepage (under the price line) and
  /sample-reservation. Signups -> Resend audience "Peregrin launch waitlist" (found or created by
  name; set RESEND_WAITLIST_AUDIENCE_ID to pin it) + server PostHog event waitlist_signup_stored
  (route, date). Confirmation email from send.peregrin.travel with signed unsubscribe link
  (/waitlist/unsubscribe). Client event waitlist_signup (source, route, language). EN/ES/RU/HI.
  Verified live: API stored + emailed (to Resend's test inbox delivered@resend.dev), homepage form
  + PostHog event. Delivery not seen in Resend's dashboard (not signed in).
- STRIPE LAUNCH CODE: LAUNCH20, 20% off once, INACTIVE, coupon cQS6YGL6, promo
  promo_1UeaD7GsWjOCubRAPS9FGHur. Created in TEST MODE (only key on the Mac is sk_test); recreate
  in live mode when Stripe goes live. List NOT emailed.
- SEARCH: new titles/metas/H1s for homepage, dummy-ticket, Turkey, onward-ticket meaning,
  Philippines, Panama, Mexico, Peregrin vs OnwardTicket (before/after in the session report).
  Direct answers at the top of each, Panama airlines section, new FAQ entries; dummy-ticket guide
  gained "which embassies ask" (UK correction: GOV.UK says flight bookings are low-value evidence)
  and "what not to buy". Homepage EN only: ES/RU/HI homepage copy is native-verified, untouched.
- AI ASSISTANTS: robots.txt allows all; every AI crawler UA gets a full 200 page with real HTML;
  no commits at all between 9 Aug and 22 Nov, so the 11 Oct ChatGPT drop was not a site change.
  Vercel firewall/bot settings not checked (dashboard). Added /llms.txt, homepage Product schema,
  and /blog/is-a-flight-reservation-for-a-visa-legal (EN + ES) with official sources.
  US State Department wording NOT quoted (page behind a bot check): Liam to check
  travel.state.gov visitor page and add the line if wanted.
- Sitemap now 80 URLs. 210 tests pass. Bug fixed: hold_failed logged "[object Object]".

Earlier 2026-11-22 (night), Claude Code. GUIDE AFFILIATE PASS live (`1d809a3`, fix `02ea902`):
- 60 guides (45 EN, 15 ES) changed; the 2 comparison pages have no affiliate links. Max 3
  affiliate brands per guide: SafetyWing (kept), Airalo eSIM to the destination's own Airalo page
  (added; every country page checked to exist), things to do (GetYourGuide kept; Klook replaces it
  in East/SE Asia guides). Hotel mentions now link to Peregrin /hotels (/es/hotels in ES). EKTA
  removed (not connected), Agoda slot removed, Saily alternate dropped. Table:
  automation/GUIDE_AFFILIATE_LINKS_2026-11-22.md.
- NOT added this round (would break the 3-brand cap without removing SafetyWing or GYG): Welcome
  Pickups/Kiwitaxi transfers, Localrent for island/road-trip guides. Liam to decide what to swap.
- No RU or HI guides exist (only EN + 15 ES), so there was nothing to translate into RU/HI.
- affiliate_click now sends partner, guide slug and language. Verified live on Japan (EN), Mexico
  (EN), Vietnam (ES): Drive rewrote every Airalo and Klook link (tp-em.com, trs=555961; Airalo
  campaign 541, Klook 137); SafetyWing and GetYourGuide keep their own tracking; events reached
  PostHog. Drive converted every Travelpayouts link it was given.
- INCIDENT: `1d809a3` put a regex in the analytics shim template string; the escaping broke the
  shim and window.peregrinTrack was undefined on every page for about 10 minutes until `02ea902`.
  Product events (search, offer, checkout, affiliate) from that window are missing in PostHog;
  PostHog's own pageviews were unaffected. A test now compiles the rendered shim.

Earlier 2026-11-22 (late), Claude Code. ON-SITE HOTEL BOOKING via LiteAPI, SANDBOX, live on
the site (`3e8eebf`). The Trip.com redirect is gone. DO NOT switch to production keys until Liam
says so.
- Flow: /hotels (+es/ru/hi) place autocomplete -> rates -> "Free cancellation only" toggle (on by
  default) -> guest details -> prebook -> LiteAPI payment SDK (guest pays Nuitee; Peregrin never
  sees cards) -> /hotels/complete books -> signed confirmation page /hotels/booking/:id?t=... with
  PDF ("Hotel booking confirmation") and self-serve cancel page. Confirmation email via Resend with
  the PDF. No database: LiteAPI is the store; links are HMAC-signed.
- Files: site/liteapi.js (client, normalisers, signing, HOTEL_MARGIN_PCT default 8),
  hotel-booking.js (API + routes + email), hotels.js (pages), hotels-copy.js (EN/ES/RU/HI copy),
  hotel-pdf.js. Sandbox vs live follows the LITEAPI_KEY prefix (sand_ vs prod_). Offers priced
  under LiteAPI's suggested selling price are never shown.
- Verified on localhost with test card 4242 (Claude can't enter cards on the live domain): EN
  refundable booked + cancelled (full refund 473.92, paymentStatus "refunded"); ES non-refundable
  booked (no cancel link, cancel page refuses); RU and HI refundable booked + cancelled. Verified
  on production: sandbox mode, search, toggle, rate select, prebook, payment form renders; events
  through hotel_checkout_started reach PostHog. 200 tests pass.
- NOT verified live: confirmation email (no Resend key locally; unit-tested), the
  hotel_booking_confirmed event in PostHog, and a full payment on the live domain. Liam: do one
  sandbox booking on www.peregrin.travel/hotels with card 4242 4242 4242 4242, 12/30, 123.
- LiteAPI findings: Nuitee is merchant of record under the payment SDK; cancel refunds the
  guest's payment (sandbox showed refundType "full"). Commission is earned only after the guest
  checks out, paid weekly. Sandbox bookings also show a "processingFee" (18.95 on a 473.92
  booking, vs 35.10 commission): ask Nuitee who bears it. Go-live = add a credit card in
  connect.nuitee.com to unlock the prod key; free within a 5000:1 search-to-book ratio; places
  autocomplete costs $0.01 per request. Flights API exists (/flights/rates, prebooks, bookings)
  but has no documented book-now-ticket-later hold; not built.
- Open: guestNationality is fixed to US (affects some prices); the payment form itself is
  English-only; ES/RU/HI hotel copy needs native review; set HOTEL_LINK_SECRET in Vercel BEFORE
  go-live (otherwise links are signed with a secret derived from the key, and swapping to the prod
  key would break every emailed link).

Earlier 2026-11-22, Claude Code. Hotels, date fix and checkout tracking LIVE (`97d3145`):
- /hotels, /es/hotels, /ru/hotels, /hi/hotels: free-cancellation hotels via Trip.com. Form
  (city, dates, guests) opens a prefilled Trip.com search in a new tab, plain trip.com URL (no
  affiliate params; Travelpayouts Drive converts it once the Trip.com program is approved).
  Trip.com only prefills from its own numeric cityId (a city name in the URL is ignored), so the
  city list is curated: London, Paris, Rome, Madrid, Barcelona, Lisbon, Amsterdam, Dubai,
  Istanbul, Bangkok, each verified by a real Trip.com search. "Another city" opens
  trip.com/hotels/. Unique title/meta per language, self-canonical, hreflang, all four in the
  sitemap. Events: hotel_search_submitted (city, nights, guests, language) and affiliate_click
  (trip.com added to the affiliate host list; event now also carries partner).
- Homepage: second tab "Hotels with free cancellation" links to the localised /hotels. The old
  in-house Duffel Stays flow (markup, JS, i18n, /api/stays routes, ENABLE_ACCOMMODATION flag) was
  REMOVED, not just hidden: it booked rooms in Peregrin's name. /api/stays/* now 404s.
- Default departure = today + 7 in the visitor's timezone (was hardcoded 15 Aug 2026, which made
  the default search fail). Past dates were already disabled in the calendar. Homepage sample
  reservation dates now roll (issued today, valid 3 days, flights +14 / +42 days).
- Checkout funnel: checkout_started now fires when the traveller-details form opens after
  offer_selected (it used to fire on pay-button press; begin_checkout alias moves with it);
  pay buttons fire payment_clicked {purpose: hold_fee | fare | ticket_conversion}; failed
  /api/hold fires hold_failed {error_message, status, supplier: "duffel", airline}.
- Verified on production: all four /hotels pages 200 with correct tags; homepage tabs localised;
  default BKK-SIN search returns offers; offer_selected, checkout_started, begin_checkout reach
  PostHog; hotel_search_submitted + affiliate_click fire with the right properties; Trip.com link
  opens Lisbon with dates and 2 adults prefilled. 191 tests pass.
NEXT / OPEN:
- RU and HI copy on /hotels is first-pass translation, NOT native-speaker verified (ES is also
  unreviewed). Worth the same review the homepage packs got.
- payment_clicked and hold_failed are covered by tests but not yet seen live (needs a real hold
  or a failing one). Check the PostHog live events after the next real checkout.
- offer_selected/checkout_started arrive without the airline property: offer.owner is not in the
  search payload. Pre-existing, harmless.
- /sample-reservation page and its PDF still show 15 Aug 2026 dates (only the homepage card was
  in scope).
- Free-cancellation is not pre-filtered on Trip.com (its filter ID isn't exposed in a stable
  URL); the tips list tells visitors to tick it.
- Add more Trip.com cities if hotel_search_submitted shows lots of city "other".

Earlier: 2026-08-09 (evening), Claude Code — five-guides batch PUBLISHED (`b992342` +
`4ab70b9`): NZ, Fiji, Maldives, USA, UK live with heroes; sitemap 74, EN guides 47, hub 38
destinations (Oceania region added; the USA guide replaced the US anchor row), checker 38
destinations with USA joined to its real guide and the UK's honest no-hard-rule framing; seven
existing guides interlink the new five; checker _todo resolved. ALSO: PostHog internal-user flag
(?internal=1 once per device sets $internal_or_test_user, persisted in localStorage) — verification
caught that setPersonProperties is absent from the pre-load stub, so the property is applied in
the init loaded callback; verified live on production (property set automatically on load).
GSC MANUAL STEP for Liam: request indexing for the five new URLs (listed in the report).
187 tests pass.

Earlier: four-part pass live (`54e596f`): hub badge legend
+ tooltips; /onward-ticket-checker (34 destinations, tiers from our guides, uncertain passports
defaulted, sitemap 69, checker_used events, linked from hub/homepage/guides); traveller reports on
EN country guides (data/traveller-reports.json seeded empty, /api/traveller-report on the waitlist
pattern, editorial publish loop); localized guide links on /es /ru /hi (popular card localized,
strip resolves localized guide URLs, EN-marker + shared footnote; ROOT CAUSE fixed: listArticles
fell back to the EN directory for unknown langs, making /ru links 404 into /ru/blog). BLOCKED
carried forward: the five-guides batch (NZ, Fiji, Maldives, USA, UK) never landed in the repo (no
files anywhere; searched); recorded as _todo in data/checker.json, hub stays 34. The homepage
"Check your route and passport" see-all link + checker page are EN-copy (embassy_checker_link key
reuses EN text on es/ru/hi pending the localization batch). 186 tests pass.

Earlier: PostHog ingest reverse proxy live (`74ed769` + `7d96dde`):
browser events now flow through www.peregrin.travel/ingest (vercel.json rewrites primary, per
PostHog's Vercel guide, PLUS an Express streaming fallback registered before express.json — live
verification caught that the rewrites miss trailing-slash URLs and posthog-js posts to /i/v0/e/
WITH the slash). Verified in-browser on production: every posthog-js request (array.js, config,
surveys, web-vitals, capture POST) goes via /ingest with 200s, ZERO requests to posthog.com
domains, captures answered {"status":"Ok"}. Also caught + fixed a would-be production crash:
SITE_ORIGIN was defined after the PostHog tag template that now interpolates it (TDZ on cold start
with a key set, masked locally). Plausible remained deleted (6 Aug, 303396d) — re-verified zero
refs in shipped code and built pages. 182 tests pass.

Earlier: 2026-08-06 (evening) — four-change pass (`41d9374`): embassy quotes
localized on /es /ru /hi with the verified 6-Aug translations + translation footnote; the old
flag-chip row replaced by the ranked 10-country strip (each chip to its own guide; /es links the
four guides that exist in Spanish: costa-rica/peru/colombia/mexico — the brief's "only Brazil"
premise was wrong, Brazil has no ES guide); /nomad-pass waitlist live (sitemap now 68, no
database: signups are server-side PostHog events nomad_pass_waitlist_signup + Resend note to
lc@peregrin.travel, per-IP rate limit; live probe accepted 200); "Book this route for real"
Aviasales exit on the reservation confirmation (plain brand URL prefilled from the order's route
+ date, 4 langs, disclosure line; delivery email links back to the on-site page). VERIFIED LIVE:
Drive rewrites inserted aviasales links to tp-em.com with marker 555961 and affiliate_click fires
with domain aviasales.com. 180 tests pass. NOTE: the button's RU/HI/ES disclosure microcopy is
new, not native-verified. Earlier same day: analytics pass (`e6da39a`): PostHog was already
firing on live (captures 200; the "nothing fires" report was stale or adblocked). Added: pageleave
capture, localStorage persistence (still cookieless), Vercel Web Analytics snippet (404s until the
dashboard toggle is enabled — LIAM ACTION), affiliate_click with destination domain (Drive links
resolve u= to the real brand), begin_checkout/purchase aliases + fare-button checkout_started.
Verified live: /i/v0/e/ captures return 200 on / and on a guide. Then Plausible was REMOVED
entirely (`303396d`, per Liam): config, tag, shim forwarding, dead ANALYTICS_ON const, and its
tests; a new test bars any plausible reference from returning. PostHog + Vercel Web Analytics are
the only analytics. Verified live post-removal: 0 plausible refs on all page types, shim still
capturing (200). The PLAUSIBLE_DOMAIN action is dropped; the Vercel Analytics dashboard toggle
remains the one LIAM ACTION. 178 tests pass.

Earlier same day: RU + HI marked native-speaker verified (6 Aug) and the
Organization JSON-LD localised on /es /ru /hi (`75999e4`). Both locales were ALREADY fully live
from the 30 Jul pass (routes, lang attrs, hreflang, sitemap, switcher), so the brief's "restore
from git history" premise didn't apply: nothing was reverted, no copy touched. Sitemap count stays
67 (it already included /ru and /hi; the briefed 67→69 was based on them being absent). Verified
live: /ru /hi 200 with correct lang, localised Org JSON-LD, switcher navigates to /ru in-browser.
175 tests pass (new: localised JSON-LD description, reviewed flags).

## Done — 2026-07-30, Claude Code: seven-job SEO pass

**Job 1 (`1aa28a8`).** The 30 Jul Cowork batch (found in cowork-drafts/blog-en/, not the briefed
publish-batch/ path) published: 10 country guides (argentina, chile, laos, egypt, taiwan, ecuador,
panama, guatemala, south-africa, jordan) + proof-of-accommodation-for-visa pillar. Heroes sourced
from Unsplash via the browser (1600x800 entropy crop, credited in CREDITS.md), front-matter
normalised, 3 em dashes edited out, 11 SEO map entries, SEO_TARGET_MAP.md synced. Verified live:
plain /blog lists 42, all 11 URLs 200, sitemap 67 URLs, 0 broken internal links across all 42.
CDN: per-deployment edge cache invalidated on deploy (fresh content on plain URLs ~15s after push).

**Job 2 (`61e675b`).** Homepage was already single-H1 (the briefed "three H1s" was stale). Applied
the exact specified title (66 chars, "| Peregrin" suffix; homepage-only exception to the map's
60-char rule, documented) and 143-char meta. Verified live.

**Job 3 (no changes needed, verified live).** /es /ru /hi routes, per-route html lang, reciprocal
5-tag hreflang clusters incl. self + x-default, EN/ES guide pairs reciprocal, all language URLs in
sitemap, and the switcher genuinely navigates (browser-tested: selecting ES lands on /es).

**Job 4 (no changes needed, validated).** Org+WebSite on home; Article+BreadcrumbList+FAQPage on
guides. Rich-results-style field validation on home + argentina + dummy-ticket + /es japan: every
block parses, all required fields present, FAQPage carries the real 5 Qs.

**Job 5 (`d27628a`).** Chip rule complete: own guide > Schengen pillar > hub anchor, never plain
/blog. Hub now renders unlinked anchored rows for US and Canada (summaries within what our pages
already document); countryRouteMap falls back to hub anchors; every hub row has an anchor id.
Live audit: 13 homepage chips all specific (10 Schengen guide, India+ its guide, US/CA hub
anchors); 34 hub rows; comparison pages and footer carry no flags; 0 chips at plain /blog.

**Job 6 (`8fed76d`).** EKTA added to flight-itinerary + return-flight guides (own paragraph/bullet,
never with SafetyWing), completing the allowed-context list with the two Schengen pillars. Drive
re-verified live on the new page: SafetyWing referenceID untouched, EKTA rewritten to
tp-em.com…trs=555961. New guides shipped with inline FTC disclosures (verified).

**Job 7 (`4d17503`).** /seo-status.json live with Cache-Control: no-store, built from the shared
sitemapUrls() list (extracted so /sitemap.xml and the status can never disagree). Live values:
67 sitemap URLs (= crawled count), 42 EN / 15 ES guides, 2 comparisons, hub live, robots allows
crawl + references sitemap, last_deploy = commit SHA. New integration test boots the real server
and asserts the reported count equals the emitted <url> entries.

## Done — 2026-07-29, Claude Code: four-job pass (design + guides + affiliates)

**Job 0 + 1 — design handoffs (`4b41cb0`).** Unzipped the 9 .dc.html files into design-exports/.
Implemented: Trust Band in the homepage pricing area (3 real-number claims + verify strip + Stripe
line, EN/ES/RU/HI); Comparison template applied to both comparison guides (roundup table + vs cards
from one data object, "That's us" tag, 27-Jul facts, "Not stated" for unknowns); Visa Hub at
/blog/visa-requirements-by-country (rows derived from our own guides, client search + region
filter, CollectionPage/ItemList schema, joins the search registry; homepage embassy cards + flag
chips now route to a country's guide when it exists via a data-country map that self-updates on
publish); Sample Showcase replacing the old modal (annotated specimen, 4 verify callouts); FAQ
accordion (native <details>, first open, deep links open their item). Itinerary PDF: added the
"Held reservation" header disclosure tag + a specimen path — new /sample-reservation/document.pdf
renders the SAMPLE through the real generator with a PEREGRIN watermark (opts.specimen); customer
PDFs stay clean. Specimen carrier is Thai Airways. Homepage Chrome / SEO Template v2 / Conversion
Sections were already live from the evolution pass; verified present.

**Job 2 — cache audit (`8fd033c`). Guides SKIPPED.** All 56 sitemap URLs return 200 on fresh
no-cache fetches. Invalidation is systematic: in-process page cache keyed on a content signature
(every guide's mtime + index.html mtime); each Vercel deploy gets a per-deployment CDN cache, so a
deploy always serves fresh HTML (observed ~15s after every push). Fixed one gap found while
auditing: the CDN-cache middleware was GET-only, so HEAD probes fell through to the platform
default — now covers HEAD too. Real GET requests are edge-cached (x-vercel-cache HIT, age growing).
**The 11 country guides (argentina, laos, egypt, taiwan, ecuador, panama, guatemala, chile,
south-africa, jordan, proof-of-accommodation) were NOT published: their drafts do not exist
anywhere in the repo or cowork-drafts/ (which holds only already-published guides). Did not
fabricate country visa content — that violates the "verified against official sources" rule and is
Cowork's content deliverable. Ready to publish the moment the drafts land locally.**

**Job 3 — affiliate pass (`8e2294c`), Drive-rewrite VERIFIED LIVE.** Airalo reversal: AIRALO_LINK
now points at plain airalo.com and Drive converts it. EKTA (ektatraveling.com) added at both
Schengen guides as the visa-compliant certificate, in its own paragraph (never with SafetyWing).
Saily added beside Airalo where data options are discussed. SafetyWing gap closed: the PEREGRIN
reward line was missing from 4 guides (vietnam + dummy-ticket, EN & ES) — added, so all 44 carry
the full bonus. GetYourGuide: 22 guides already had a partner_id=LB0806U link; added city-relevant
ones (Bangkok/Bali/Manila/Hanoi) to the 4 destination guides that lacked one; comparison/visa-
process guides left without rather than forced. Booking.com stays a placeholder. New EKTA_LINK/
SAILY_LINK slots; airalo/ekta/saily/getyourguide added to AFFILIATE_HOSTS (rel=sponsored + trigger
disclosure). **Live Drive test (loaded the pages, let tp-em.com run): airalo/ekta/saily get
rewritten to tp-em.com/re?…trs=555961 (our marker); SafetyWing keeps referenceID=26568658 and
GetYourGuide keeps partner_id=LB0806U, both untouched. So Drive only converts plain brand links and
leaves our direct-tracking links alone — no dashboard exclusion needed.** DRIVE_EXCLUSIONS is kept
in blog.js as a documented safety note.

## Done — 2026-07-28, Claude Code: guide/country search (`33a30e1`)

Search box at the top of /blog and /es/blog and in the blog header on every guide page. Filters a
JSON registry of published guides embedded at render time (own language section only, so no
unpublished/wrong-language results possible); live-filters the index cards and shows a dropdown of
matching guide links. Case- and diacritic-insensitive. EN/ES live; RU/HI strings shipped for when
those sections exist. Verified on production: EN registry 31 entries, ES 15 (all /es/blog), typing
"japan" filters 31 cards to 1 and links the Japan guide, "mexico" matches México. 169 tests pass.

## Done — 2026-07-28, Claude Code: Travelpayouts Drive script (`2d7e0f3`, `a2b3592`)

Marker 555961, attributes verbatim, injected via the shared head-tag list so it ships on every
served page. Verified live with fresh no-cache fetches on /, /es, /blog, guides, /faq, /privacy,
/sample-reservation. Found and fixed one gap: /onward-ticket/:country built its own head and had
never included the shared tags (analytics was silently missing there too). TTFB after deploy:
0.39-0.45s typical (one 0.93s cold-ish outlier), unchanged from the pre-change baseline; the
external script loads client-side async so server time is untouched. Travelpayouts' "Check Drive
connection" should now pass; run it from the TP dashboard to confirm on their side.
163 tests pass (new test pins marker URL, async load, and each vendor attribute).

## BLOCKED — 2026-07-28: five Design handoffs are not in local design-exports/

Instruction received to implement Trust Band, Comparison Page, Visa Hub, Sample Showcase and the
Peregrin Itinerary Document "now in design-exports/". Verified on disk: they are NOT there. The
folder still holds only the Jul 24 evolution pass (already implemented) and brand assets. A
project-wide search for files newer than Jul 26 finds nothing but my own STATE/SEO-map edits. The
Jul 24 PDF handoff even references `design-exports/Peregrin Itinerary Document.dc.html`, which has
never existed locally. This is standing rule 5's exact scenario (third occurrence): Claude Design
writes to its own project; exports must be brought into the local design-exports/ (Liam downloads,
or Cowork writes via the connected folder) before Claude Code can integrate.

Done in the meantime (no design needed): dummyticket.com comparison row refined to "US$15 return
itinerary, US$19 visa package" per the 27 Jul price watch (`5bf1f93`).

Ready to execute the moment the files land: all five integrations, including wiring real PNR/
passenger/segment data into the itinerary template, specimen watermark only on /sample-reservation,
and the visa hub sourced from our published guides + cowork-drafts.

## Done — 2026-07-28, Claude Code: conversion pass (`738a38c`)

**Trust numbers, measured not asserted.** Homepage pricing area + results fee banner now carry:
the guarantee ("Verifiable on the airline's own website, or your money back"), delivery time
("about 2 minutes", from timed search ~2-4s + hold ~2s + checkout), and the hold window.
`/api/search` now passes Duffel's `payment_required_by` through as `hold_expires_at`: each offer
card shows its own "can be held unpaid until {date}" line, and the fee banner computes the real
hour-range of the current results. Static copy says "most holds 24 to 72 hours" (live sampling:
24h on BKK-SIN/MEX-BOG/SIN-DPS, 105h on LHR-CDG, so "most/usually" is accurate and the UI always
shows the exact number). FAQ speed/validity/refund answers state the same numbers; refund answer
now leads with the guarantee. All four languages (RU/HI machine-translated as usual).

**Comparison pages.** `/blog/best-onward-ticket-services-2026` (7 services, table-led) and
`/blog/peregrin-vs-onwardticket` (side-by-side incl. a "when OnwardTicket might suit you fine"
section). Competitor prices dated 27 Jul 2026 (from Cowork's verified data); "not stated" wherever
a site doesn't answer — no invented negatives. Both in the SEO map + SEO_TARGET_MAP.md; linked
from dummy-ticket, how-to-show, onward-ticket-meaning guides; in sitemap; FAQPage schema on both.

**Currency clarity.** Offer cards: "Airline's own fare: AUD 259.78, shown in the airline's
currency. Not charged today. You only ever pay it if you later choose to confirm and fly."

**FAQ/schema.** /faq now serves FAQPage JSON-LD (13 questions) generated by vm-extracting the same
faqData the page renders (i18n-pages.js pattern), so schema and page cannot drift. Stable
per-question anchors (`/faq#faq-refund-policy` etc.), footer "Refund guarantee" link, SPA hash
routing handled. 162 tests pass.

**Design handoffs:** evolution pass (trust band, Help nav, FAQ polish, SEO template) verified
already implemented. Comparison template / visa hub / sample showcase handoffs have NOT landed in
`design-exports/` yet — nothing new to integrate (standing rule 5).

## Done — 2026-07-28, Claude Code: charge-safety while live holds are gated (`a017f73`)

**Question:** live Stripe keys are on but Duffel live hold orders are still disabled — can a
customer be charged without receiving a reservation?

**Answer: no, by construction.** The hold is created BEFORE any payment: `/api/hold` makes the
Duffel order with no Stripe involvement; the pay buttons only render after a successful hold; and
both checkout routes look the order up with Duffel before creating a Stripe session, so a failed
or never-created hold can never reach a payment page. With holds gated, every attempt dies at the
hold step — charge-free. Verified end to end on live (real BKK→SIN search, real hold attempt:
Duffel returns 403 insufficient_permissions "not allowed to create hold orders in live mode").

**Two gaps closed anyway:**
1. That raw Duffel 403 was shown verbatim to customers. `/api/hold` now maps it to a stable 503
   `hold_unavailable`; the frontend shows "Reservations are briefly paused… no charge has been
   made" in EN/ES/RU/HI (RU/HI machine-translated, same caveat as the rest). Self-heals the moment
   Duffel enables live holds. Verified live: the API returns the friendly shape now.
2. Real charge-then-fail risk found adjacent: the FARE webhook path charged, then paid the airline
   via Duffel balance, and on failure only logged — keeping the money. Unreachable today (no holds
   → no orders) but live the moment holds are enabled, and an empty Duffel balance is exactly the
   likely failure. It now routes through `issueTicketAfterPayment` (same guarded path as ticket
   conversion): idempotent on webhook retries, automatic full refund if issuance fails.

New `test/hold-gated.test.js` pins the error mapping, the four-language copy, the
order-lookup-before-Stripe-session ordering, and refund-on-failure. 162 tests pass.

## Done — 2026-07-28, Claude Code: homepage search results relocation (`ee6838c`)

**The leak.** Clicking "Search flights" fetched offers correctly, but the results card was positioned
in the DOM *after* the entire marketing block (flexible-by-design, personas, reviews, the six embassy
cards) — about 9,600px down the page, ~7,150px below the search button. Results appeared far
off-screen, so the page looked like nothing happened. A re-reported issue: an earlier pass had added
a loading state + `scrollToEl` + focus, but the results were still so far down that the scroll was a
jarring 7,000px jump and easy to miss. Root cause was DOM ordering, not the scroll.

**Fix.** Moved the results card (and its loading spinner) to sit immediately below the search form,
before the marketing sections. All JS references are by `id`, so the search/loading/scroll handlers
are unchanged. Results now render 428px below the search button and 247px *above* the marketing.

**Verified live** (www.peregrin.travel, BKK→SIN): on submit the button shows "Searching real airline
offers…" and disables (double-submit guard), the results card opens with a spinner; 6 real offers
then render in place with the button restored; results card at doc-offset 2,881px vs the button at
2,453px (in view). Clicking "Reserve" activates the passenger-details view at the top of the flow
with its first field ready to focus. 157 tests pass.

## Done — 2026-07-25, Claude Code: embassy grid, sidebar, affiliate slots, entitlement, analytics

Two commits, pushed to `main`. 106 tests passing.

**Embassy 6-card grid (`28639ca`).** Now an even grid (1 col mobile, 2 tablet, 3 desktop). The sixth
quote is **Canada**, which was already sitting in `EMBASSY_QUOTES_VERIFIED.md` as an optional tier-1
entry with exact wording and an official IRCC URL (checked, 200). So nothing was invented and no
existing quote had to be dropped to make the count even. Canada's card links to `/blog` rather than
the Schengen guide, since pointing a Canada card at a Schengen visa article would mislead.

**Guide sidebar (`28639ca`).** Popular guides, a "Before you fly" checklist, and a reservation CTA.
Two columns from 980px, stacking below the article on narrow screens rather than hiding, because the
checklist is the part worth having on a phone.

**SafetyWing (`28639ca`).** Clean campaign link stays the primary CTA in every guide; the reward-code
bonus line sits directly after it. Nothing was swapped, since the reward is a code and not a link.

**Affiliate slots (`28639ca`).** `AIRALO_LINK`, `AGODA_LINK`, `GETYOURGUIDE_LINK`, `BOOKING_LINK`,
`SAFETYWING_LINK` resolve at render time from one clearly marked block in `blog.js`. Articles
reference them by name, so **filling one in on approval is a single-line edit** with no markdown
changes. An unfilled slot, and a bare `#`, render as plain text rather than a link, which also
retired the existing Booking.com dead links without touching their markdown.

**Durable entitlement (`116bd64`).** The in-memory Set was the only thing granting document access and
did not survive a cold start; on Vercel the webhook usually runs in a different instance from the
download request, so a customer returning without `session_id` could be refused their own document.
**Stripe is now the store**: a PaymentIntent search by order id, no database to provision. Metadata is
copied onto the PaymentIntent at checkout because Stripe can search PaymentIntents by metadata but
not Checkout Sessions.

**Analytics (`116bd64`).** Wired but **OFF** unless `ENABLE_ANALYTICS=true`. Vercel Web Analytics:
same-origin, cookieless, non-fingerprinting, so no consent banner and nothing contradicting the
privacy policy.

### Notes for Liam

- **To turn analytics on:** set `ENABLE_ANALYTICS=true` in Vercel's environment variables AND enable
  Web Analytics in the Vercel dashboard. Both are needed. Worth adding a line to the privacy policy
  when you do, since it is currently silent on analytics.
- **To activate an affiliate programme:** edit the one `AFFILIATE_SLOTS` block in `site/blog.js`,
  replacing `"#"` with the tracking URL. Nothing else to change anywhere.
- Three of the five "outstanding" items were **already done** in earlier sessions: the two new guides
  and their hero images are published, `/privacy` is live, and the lighter disclosure is now the
  standard across all four guides (the banner was duplicating it and is now suppressed when a body
  already carries one).
- `CLAUDE_CODE_HANDOFF_2026-07-24_FUNCTIONAL_AND_GUIDES.md` **does not exist** in `automation/`, so
  that work came from the inline list in the request rather than a spec.
- **`WRITING_STYLE.md` still does not exist** anywhere in the repo (flagged three sessions running).
  The no-em-dash rule is enforced by tests regardless, but the file itself is missing.
  `peregrin/MONETIZATION_PLAN.md` does not exist either.

## Done — 2026-07-24, Claude Code: blog images, affiliate structure, homepage tweaks

Three handoffs, pushed to `main`. 101 tests passing.

**Blog images, source links, affiliate (`a5c6c19`, `8b4fe07`).** Cowork's real SafetyWing links landed
first as their own commit. Then the template was wired for images: hero from front-matter on both the
article and the index card, and inline markdown images as lazy responsive figures. A hero is only
reported when the file is actually on disk, so a post without one degrades cleanly.

Four Unsplash heroes at 1600x800, credited in `content/blog/images/CREDITS.md`. **Unsplash now blocks
non-browser clients entirely** (401 to curl, `source.unsplash.com` retired, search API needs a key we
do not have), so these were chosen through the browser, which is also the only way the photographer
names could be obtained. Attribution had to be real, so that mattered. `heroAlt` was rewritten on
three posts to describe the image that actually shipped.

The four Schengen citations with a verified primary source now link to it, opening in a new tab with
noopener/noreferrer; all four URLs return 200. **Norway is deliberately unlinked**: the verified file
records only "norway.no" with no document URL.

Affiliate structure is a reusable recommended box driven by per-post front-matter plus the disclosure
line. A partner whose tracking URL is still "#" renders as plain text, never a live-looking button
that goes nowhere. The disclosure triggers on what a post actually links to, not a flag someone has to
remember to set.

**Homepage tweaks (`beb6860`).** Gold ribbon rewritten to lead with the benefit ("A real reservation,
held in your name") with one plane emoji, disclosure fully intact and now pinned by a test asserting
all three protective claims. Embassy section moved from gold to the soft accent palette. Every country
links to its guide, with the United States and India going to the index since they have no dedicated
guide. Guides promoted to a header pill plus a CTA under the trust band.

### Notes for Liam

- **Booking.com and Airalo tracking URLs are still placeholders.** Supply them and they light up;
  until then those placements render as text, not dead links. SafetyWing is live.
- Two new blog images are large-ish (Philippines 512K). Fine, but worth replacing with your own
  photography when you have it, per CREDITS.md.
- Thailand, Bali and Philippines guides have **no verified official source links**, because
  `EMBASSY_QUOTES_VERIFIED.md` only covers the Schengen area plus USA/India/Canada/UK/Australia. Those
  posts cite rules in prose only. If you want citations there, they need verified sources first.
- Browser screenshot capture stopped working partway through this session, so the final homepage check
  was done by inspecting the live DOM and computed styles rather than by eye. Everything asserted was
  confirmed that way (teal applied, zero gold left in the section, all links resolving), but a quick
  human look at the homepage is worth it.

## Done — 2026-07-24, Claude Code: RUN_ALL tasks 5 and 6 + PDF itinerary + sample doc

Four pieces, each committed separately and pushed to `main`. 90 tests passing.

**Task 5 — embassy authority section (`8b8c2c0`).** The single Norway pull-quote became five
featured cards drawn only from `automation/EMBASSY_QUOTES_VERIFIED.md` (Norway, Germany, Belgium,
Finland, Denmark), plus a compact "also required by" line for the seven tier-2 countries. Source
URLs are kept in a markup comment for legal backup. Spain is excluded (no primary source exists)
and no "don't buy" wording is attributed to India, which only has a real onward-ticket
requirement. The official quotes now ship in English in every language rather than being
translated, since translating a quotation misquotes it, so `embassy_quote`/`embassy_cite` were
removed from the dictionaries and only the surrounding copy is localised. Flags are emoji with
aria-labels, matching the airport picker's existing `flagEmoji()` output.

**Task 6 — blog + voice pass (`de27fa4`, `6b5b2fd`).** Cowork's rewritten Thailand and Bali
guides and the new Schengen-visa guide are published. Then roughly 230 em dashes were removed
from customer-facing copy, each read in context rather than find-and-replaced: the four i18n
dictionaries, the FAQ dataset in all four languages, markup defaults, JS fallback strings, page
titles and meta descriptions, the server-rendered sample and SEO pages, Stripe line-item names
(these show on the checkout page and receipt) and the delivery email. Russian uses a dash as a
copula, so those became a verb rather than being dropped. A test now guards against regression.

**PDF itinerary (`744fa84`).** The document is populated from the Duffel order instead of
placeholders: operating carrier and flight number (with an "Operated by" line for codeshares),
aircraft type, cabin, terminals when supplied, passenger titles and a real issue date. Airline
logos are drawn as vectors via `svg-to-pdfkit`, because **Duffel serves logos as SVG only and
pdfkit embeds PNG/JPEG only** — worth remembering. `airline-logos.js` fetches with a 2.5s timeout,
a size cap and a cache that also remembers misses; every failure falls back to an IATA chip so a
logo can never block a customer's document. A verification QR now sits by the reservation code.

**`/verify` route added (`744fa84`).** The QR needed a destination and none existed. It
deliberately does **not** resolve a booking reference to an order: the reference is printed on a
document anyone might handle, so looking it up would leak passenger data to whoever scans it. The
page explains how to check with the airline instead.

**Sample document (`45e7c62`).** `/sample-reservation` rebuilt on the real layout with an example
Singapore Airlines round trip, a bundled carrier logo, fine print cut to two lines, and a
watermark tiled across the whole document rather than one centred stamp (a single stamp can be
cropped out of a screenshot). Still static, still noindex.

### Notes for Liam

- The handoff's three PDF "corrections" (em dash, spam line, GDS wording) described strings that
  were only ever in the `.dc.html` design reference, not in the shipped `pdf.js`. There was no
  "Check spam" line and no GDS wording to remove. The intent was applied anyway: the fine print
  now splits into two sentences and credits Duffel as our airline booking provider.
- `design-exports/Peregrin Itinerary Document.dc.html` was **not on disk** (standing rule 5
  again), so the PDF was built from the handoff text. Everything specified was implemented; only
  "match the exact layout" could not be checked against the reference.
- `WRITING_STYLE.md` does not exist anywhere in the repo. Task 6 stated its rule inline so this
  did not block, but the file itself is still missing if it is meant to be a reference.
- Two new dependencies: `svg-to-pdfkit` and `qrcode`, both pure JS.
- Left deliberately: lone "—" glyphs that mark a not-yet-populated value in the UI and are
  overwritten by JS. They are placeholders, not prose.

## Done — 2026-07-24, Claude Code: RUN_ALL rev 2 — blog

`CLAUDE_CODE_RUN_ALL.md` was revised to rev 2 while tasks 1–3 were already complete and deployed;
the only new work was **task 4, the blog**. 71 tests passing (was 60).

**Blog is LIVE at `/blog` and `/blog/:slug`**, launched with the two guides already in
`site/content/blog/` (Thailand, Bali). Server-rendered so it's fast and crawlable and doesn't depend
on client JS. **Publishing a new guide is dropping a `.md` into `site/content/blog/` — no code
change, no redeploy logic.** Front-matter: `title, description, slug, keyword, date, lang,
readingTime`.

- New `site/blog.js` module (front-matter parser + renderers), kept out of `server.js` so it's
  unit-testable. Markdown via `marked`; raw HTML is dropped at the renderer, which sanitises without
  a DOM library.
- SEO done properly: per-article title/description, self-referencing canonical, OG + Twitter,
  `Article` + `BreadcrumbList` JSON-LD (datePublished from front-matter, author/publisher Peregrin),
  `Blog` + `ItemList` on the index, one `<h1>` per page, semantic `<article>`.
- Sitemap now carries `/blog`, every article with **its own** front-matter date as lastmod, and
  `/privacy`. **Fixed a bug found while doing it:** the sitemap stamped *today* on every URL, which
  is a poor crawl signal — it now honours a per-url lastmod.
- Design on existing tokens/fonts, no new colours: editorial index cards (destination chip, reading
  time, hover lift); article at ~66ch / 18px / 1.75 with serif headings; the in-article "where
  Peregrin fits" quote styled as a proper accent pull-quote (the handoff explicitly wanted it not
  reading as a code block); end-of-article CTA card, related guides, breadcrumbs, back link.
- **"Guides" added to the header nav and footer** (localised ×4) so the blog is discoverable and
  passes internal link equity both ways with the homepage.

The one h1 detail worth remembering: each article body already opens with its own `#` heading, so
that heading is lifted out and rendered as the page headline while the longer front-matter `title`
stays as the `<title>`/OG string. Two competing h1s would otherwise ship on every article.

### Next for the blog
More guides = more `.md` files (the handoff notes they come from approved Notion guides). The
handoff's nice-to-haves are still open: a destinations filter on the index, and richer related-guide
logic (currently "other guides, newest first").

## Done — 2026-07-24, Claude Code: CLAUDE_CODE_RUN_ALL pass

All three tasks done. 60 tests passing (was 41). Each committed separately and pushed.

**1. Privacy page — LIVE at `/privacy`.** The finalised text arrived in
`automation/PRIVACY_POLICY_FINAL.md`, unblocking the plumbing built the previous pass. Copied to
`site/PRIVACY_POLICY.md` (Vercel only deploys `/site`, so the text must live inside it). No code
change was needed to publish — the route reads the file per request, so adding it flipped `/privacy`
from 404 to 200 and revealed the footer link. Chrome localises en/es/ru/hi; body English as agreed.

**2. Ticket conversion — BUILT, SHIPPED DISABLED.** `ENABLE_TICKET_CONVERSION=false`; every route
404s and the UI is hidden while off. Fee is `max($29, 7% × airfare)`. Live re-price on quote AND
again at checkout, compared against the total the customer actually saw — a moved fare returns the
new quote instead of silently charging a different amount. Issuance happens ONLY from a cleared
Stripe payment, is idempotent against webhook retries (in-flight guard + a re-check of Duffel's own
state), and auto-refunds in full if issuance fails after payment, logging MANUAL INTERVENTION
REQUIRED if the refund itself fails. **Do not enable** until Duffel live hold orders are on, live
issuance is tested end-to-end, and the refund path is exercised in test mode.

**3. Design polish — SHIPPED.** Built from the Task B handoff + live tokens per Liam's instruction,
since `design-exports/Peregrin Conversion Sections.dc.html` is still not present (the RUN_ALL file
said skip; Liam overrode that mid-run). Closed the real gap the handoff flagged: `.section-h` /
`.section-sub` were used in the markup with **no CSS at all**, so two homepage headings were falling
back to browser defaults. Pillars rebuilt as icon-left rows (two-up) so they no longer read as a
repeat of the four-up persona grid; one icon per persona and pillar; sample-reservation modal with
the diagonal SAMPLE watermark, opening from the existing links while keeping the real href as a
no-JS fallback. Reviews section is **component-only**: the source array ships empty and the section
stays hidden, so no quotes or ratings are invented and nothing blank reaches a customer.

### ⚠ Live bug found and fixed mid-run
The single-page nav handler intercepted **every** internal link, but `routeView()` only renders `/`
and `/faq`. So the `/privacy` footer link shipped an hour earlier changed the URL and then silently
left the visitor on the homepage — **the page never loaded**. Same for the sample-reservation links,
and it would have hit `/onward-ticket/*`. Root-caused rather than patched per link: client-rendered
paths are now an explicit allowlist and everything else falls through to a real navigation, so
future server routes are safe by default. This is the third time this class has appeared
(`routeView` re-showing the stays flow, `renderOrder` resurrecting hidden buttons) — **any state set
at load can be undone by a function that re-runs later.**

### Still deliberately not done
Terms & Conditions remains unwired — entity/jurisdiction placeholders + legal review outstanding.
Only the finalised Privacy shipped.

## Done — 2026-07-24, Claude Code: copy/legal pass + accommodation hidden

Seven-step pass, committed step by step. 36 tests passing (was 27).

1. **Accommodation hidden behind `ENABLE_ACCOMMODATION = false`.** It was live while gated on
   unapproved Duffel Stays — advertising a free product we can't deliver. The whole tab bar is
   hidden (one product left), `switchTab("stays")` is a no-op, and a paired flag in `server.js`
   404s all `/api/stays/*` routes so it isn't reachable even if the UI is bypassed. **Trap caught:**
   `routeView()` runs on every navigation and re-showed `#stays-flow` unconditionally — it would
   have silently undone the flag. Also fixed: the `<title>`, meta description, OG/Twitter cards and
   JSON-LD all still advertised "Hotel"/"accommodation" reservations — the most public part of the
   leak, since that's what shows in search results and link previews.
2. **Customer-facing error strings** no longer leak internal terms ("check server logs", "Duffel
   test balance"); both are now inline, localised, and end with "you haven't been charged".
3–5. **Ticket-reservation copy, footer disclaimer, embassy section.** New hero (eyebrow / headline /
   sub / "See a sample reservation"), reworded trust pillars, "Flexible by design", a four-card
   "Perfect for" persona row, the softened checkout disclosure, the always-visible protective
   footer disclaimer, and "Why a reservation — not a ticket" with **exactly one** named pull-quote
   (Royal Norwegian Embassy) plus the unattributed framing paragraph.
6. **Reservation PDF restructured** — "Your trip to {City}", "Airline reservation code: {PNR}
   ({carrier})", status "Booking confirmed", and the four required fine-print lines, keeping the
   verify note.
7. **Static `/sample-reservation`** — watermarked, obviously-example data, no Duffel call, noindex.

**Legal framing enforced throughout:** core noun is always "reservation"; "ticket" only as "ticket
reservation" or "e-ticket issued once you confirm and pay"; no copy claims a ticket was purchased
(all nine "purchased ticket" occurrences are negations). The confirmation screen's paid state was
still reading "Ticketed" — already localised, but non-compliant — so it now reads "E-ticket issued".
All new/changed strings localised across en/es/ru/hi.

### ⚠ Live financial exposure found and closed (was not in the brief)
The confirm-and-pay button — labelled "Simulate payment (test balance, no card)" — calls
`/api/order/:id/confirm`, which tickets the order **out of Peregrin's own Duffel balance with no
customer payment**. Harmless fake money in test mode, but the site is on live keys, so **any
customer holding a reservation could have had Peregrin buy them a real ticket for free.** Closed on
both sides: the button ships hidden and appears only when the server reports test mode (renderOrder
would otherwise have un-hidden it), and the endpoint 404s unless the Duffel key is a test key —
hiding a button doesn't stop a direct POST. Verified 404 on a simulated live key.

### Testing
The PDF renderer was extracted to `site/pdf.js` so its wording is finally testable — the rendered
PDF compresses and font-subsets its text, so it can't be grepped, and this legally sensitive
document had **no coverage at all**. It now renders through a fake pdfkit doc asserting the header,
fine print, verification note, multi-passenger output, and that no wording claims a ticket was
purchased. Other new guards: exactly one `.pull-quote` block and no other named embassy; the
disclaimer present in all four languages; error strings free of internal terms; accommodation
hidden after load.

### Deliberately NOT done
Terms & Privacy pages are **not wired** — the drafts still carry entity/jurisdiction placeholders
and need legal review. The footer disclaimer alone was in scope and is shipped.

## Done — 2026-07-24, Claude Code: live checkout unblocked (blank family_name)

- **Symptom:** every `POST /api/hold` 422'd from Duffel — `validation_error`, "Field 'family_name'
  can't be blank". Live checkout was completely broken.
- **Actual root cause — NOT what the report assumed.** The handoff suspected the design pass broke
  the last-name input's binding. It did not: typing a last name always produced `family_name`
  correctly (verified in the browser). The real cause is that the traveller-details form shipped
  with **empty name inputs whose placeholders were real-looking names** ("Liam"/"Conroy"), so they
  read as already-filled — and **nothing validated them**. A blank last name submitted happily.
  Duffel test mode didn't enforce the field, so it only surfaced on live keys. The "first name fine,
  last name blank" split is the signature of **browser autofill** partially filling a form whose
  inputs had no `name`/`autocomplete` attributes. Fixing "the binding" would have been a no-op.
- **Fixes shipped:**
  - Inputs now carry `name` + `autocomplete` (`given-name`/`family-name`/`bday`/`email`) so browsers
    fill both names rather than one. The name-like placeholders are gone — nothing that is empty
    should look pre-filled.
  - Client-side validation blocks submit on empty first name, last name, date of birth or email,
    with inline per-field errors and focus on the first problem; values are trimmed.
    (DOB/email included deliberately: they are equally required by Duffel, and non-lead passengers
    ship with an empty DOB — the same incident one step later.)
  - Server-side guard rejects blank required fields with a 400 naming them, **before** spending a
    Duffel call, and trims on the way into the payload.
  - The blanket `alert()` ("this search result may have already been used") is replaced by an inline
    error that surfaces the **real** reason; that "expired result" copy is now used only for the
    offer-request error it actually describes. Server text is HTML-escaped on insertion.
  - New i18n keys for every new string across all four languages.
- **Verified** against live Duffel test mode: a hold with "Ada Lovelace" stores the family name on
  the order; blank and whitespace-only last names are rejected with 400; the full UI flow reaches
  the confirmation screen with `family_name` in the payload.
- **Test coverage for the gap that allowed this:** the stub DOM now parses assigned `innerHTML` into
  real elements, so tests drive the *actual generated* traveller form. Three new tests assert the
  payload carries a non-empty `family_name` from the last-name input, that a blank last name is
  blocked with no request sent, and that failures render inline with the real reason. 26 passing.
  Previously **nothing** covered the dynamically-rendered form, which is why this shipped.

- **Same defect found and fixed in the accommodation guest form.** It carried the identical hazard
  (name-like placeholders on empty inputs, no `autocomplete`, no validation) plus a customer-facing
  `alert("Booking failed — check server logs.")`. Gated on Duffel Stays approval so it wasn't
  breaking today, but it would have failed the same way the moment Stays went live. Validation is
  now shared between both forms so they can't drift. Unit-tested only — that flow can't be driven
  end-to-end until Stays access is approved.

### ⚠ Still outstanding: four other `alert()` error paths (NOT fixed — need a decision)
Found while fixing the above; left alone to keep the urgent fix tight. Two matter:
1. **`public/index.html` search failure** — shows customers *"Search failed — check server logs."*
   This is developer language on the **primary path every visitor hits first**.
2. **Confirm-and-pay failure** — shows *"this uses Duffel's test balance, which may need topping up
   in the dashboard."* On **live keys this is factually wrong** and leaks internal operations to a
   customer — the same trust problem as the test-mode badge that was just removed.
   (The other two are stays rate/quote failures.)
   All four should become inline errors using the `describeHoldError()` + `.hold-error` pattern now
   in place. Small follow-up, but it's customer-visible copy so it's Liam's call.

### Lesson worth keeping
Duffel **test mode does not enforce all required fields that live mode does**. Anything validated
only by the supplier can pass in test and fail on live keys. Required-field validation belongs in
our own code (client *and* server), not delegated to the API — see the go-live checklist.
Second lesson: the test harness had **no coverage of dynamically-rendered markup**, which is why a
form-binding-class bug shipped. The stub DOM now parses `innerHTML`, so generated forms are testable.

## Done — 2026-07-24, Claude Code: test-mode badge gated out of production

- **Problem:** `public/index.html` rendered a "Live Duffel test-mode data" badge unconditionally.
  With production now on live keys it was factually wrong and actively trust-damaging on a product
  whose entire pitch is authenticity.
- **Fix — gated at the source rather than deleted**, so it survives as a local dev aid:
  - `server.js` derives `DUFFEL_TEST_MODE` from the key prefix (`duffel_test_`) and returns it as a
    **boolean** on the existing `/api/pricing` response. The key itself never reaches the browser,
    and no extra request was added.
  - `index.html` ships the badge with inline `display:none` and reveals it **only** on an explicit
    `test_mode === true`. Live keys, a missing field, or a failed request all leave it hidden —
    the fail-safe direction. Shipping it hidden also prevents a flash before JS runs.
- **Verified** against the endpoint with a simulated live key (`false`), a test key (`true`) and no
  key at all (`false`). `.env` was neither read nor modified. Locally (still a test key) the badge
  correctly still shows, so the dev aid works.
- **Tests:** new case asserts the badge stays hidden on live keys *and* when the field is absent,
  and appears only in test mode; the stub DOM now honours inline `display`. 23 passing.

### ⚠ Key-mode status needs confirming in STATE going forward
This session was told production is on live Duffel/Stripe keys, and the badge fix assumes that.
Earlier entries in this file still describe the site as test-mode throughout — **those are now
stale**. Worth a single explicit confirmation of the live/test status of Duffel *and* Stripe (and
whether the go-live checklist items — durable hold-fee entitlement store, live webhook registration —
were completed before the switch), then correcting the older entries. The
`GO-LIVE-CHECKLIST.md` items in `site/` should be re-checked against reality rather than assumed.

## Done — 2026-07-24, Claude Code design-evolution pass

Integrated the Claude Design **evolution bundle** (`design-exports/design_handoff/
design_handoff_evolution_pass/`) — the exports finally landed on disk, unblocking the work that was
previously stuck. The `.dc.html` files were used as **visual reference only**; every change was
recreated with the site's existing tokens/classes/i18n, per the bundle's README mapping.

- **Typeface decision resolved and shipped: Source Serif 4 (h1/h2) + Public Sans (body),
  SELF-HOSTED** rather than a Google Fonts `<link>` — no third-party request, which fits the
  trust/independence positioning. 12 woff2 subsets (latin, latin-ext, + cyrillic for the serif),
  412 KB, with an OFL notice in `site/public/fonts/`. Cyrillic body text and all Devanagari fall
  through to the system stack (those subsets don't exist in these families), so the fallback stack
  is deliberately kept. **This closes the "self-host the fonts" item on `GO-LIVE-CHECKLIST.md`.**
- **Trust band** — the single-line footer trust row is now four pillar cards on a soft accent
  gradient, with the "held reservation, not a ticket" disclosure promoted into a prominent gold
  ribbon above the footer. `footer_trust` kept as a screen-reader fallback. New per-pillar i18n
  keys in all four languages.
- **Help nav** — the existing `.header-link` restyled into the accent-tinted pill with a "?" glyph
  (a CSS `::before`, since `applyLang` sets `textContent`). CSS only; the nav JS was not touched.
- **FAQ page** — added the dark "Ready when you are" CTA card back into the tool. Accommodation FAQ
  still deliberately **out** pending Duffel Stays. (The `ticketed_title`/`ticketed_sub` English-only
  gap was already closed in the previous pass — verified localised ×4.)
- **Programmatic SEO template — the one real build.** New server-rendered route
  `GET /onward-ticket/:country` in `server.js`, driven by a per-country dataset, emitting `FAQPage`
  JSON-LD from the same four Q&A pairs it renders, with the legend's title/meta pattern and exact
  H2 sequence. `sitemap.xml` is now **generated** from that dataset (the static file was removed so
  there's a single source of truth).
- **New test**: asserts all four languages define the same i18n key set (catches a key added to
  `en` but forgotten elsewhere). 22 tests passing.

### ⚠ The SEO pages are PLACEHOLDER — real content still needed
Shipped with **one clearly-placeholder example country** (`/onward-ticket/example-country`) whose
every value is still a literal `{{ token }}`. **No real visa/immigration text has been written** —
that dataset is supplied separately, as the brief required. Placeholder entries render
`noindex,nofollow` and are **excluded from the sitemap**, so an unfinished page can never be indexed
as thin content (the 2025–26 core-update risk the design brief calls out). Unseeded countries 404.
**Next step for this: supply the real per-country dataset**, then flip `placeholder: false`.

Out of scope and untouched: payment/hold ordering — the "Duffel hold created before the fee is
paid" economics flag remains a separate decision for Liam.

## Done — 2026-07-24, Claude Code quick-fix pass (Help link + homepage price)

- **Fixed the Help link not reaching the FAQ.** On the live homepage, clicking "Help" (href="/faq")
  left the URL on "/" instead of navigating, so visitors couldn't reach the FAQ. Root cause: the page
  relied on default anchor navigation for the /faq route, which wasn't taking effect from the homepage.
  Fix: added a small client-side nav handler — internal "/" links are intercepted and routed via
  `history.pushState` + the existing `routeView()` (reload-free single-page transition), with
  `popstate` handling back/forward. Anchors keep real hrefs, so they still work with JS off or on a
  direct hit. Verified with a real click: homepage Help → /faq.
- **Added a flat-fee price line to the homepage**, under the hero search, using existing styles:
  "One flat fee — US$14.99 (US$19.99 return). No airfare, no hidden charges." Localised en/es/ru/hi.
  (Previously the price only showed on /faq and in search results.)
- `npm test` green (21). Deployed to production (test mode). No redesign — a full design evolution
  is still coming separately (TASK 2, blocked on the real Claude Design exports).

## Done — 2026-07-24, Claude Code go-live + FAQ session

- **Shipped the revenue + search work to `main` (deployed to production, test mode).** Cherry-picked
  onto `main`, excluding the design commit per Liam's call:
  - **TASK 1 — hold fee is live** ($14.99 standard / $19.99 return, USD). Document (PDF/email) is
    gated behind a Stripe `hold_fee` payment; the confirm-to-fly fare path is unchanged and never
    conflated with it. Verified end-to-end in test mode.
  - **TASK 3 — search-form widgets**: airport/city type-ahead (Duffel Places API), calendar picker,
    Adults/Children/Infants stepper, plus the multi-passenger completion (hold + PDF now handle
    several travellers). Verified against live Duffel test mode.
  - Both deploys confirmed live on `peregrin-demo.vercel.app` (`/api/pricing`, `/faq` return 200).
- **TASK 2 (design) deliberately kept OFF `main`.** It's on-brand *interpretations* only — the four
  real Claude Design export files never landed on disk. Still on branch `claude/pricing-and-design-v1`
  (commits `eca9925` design + `4ce0feb` NOTES), to be reconciled against the real exports later so
  the work isn't done twice. **The regenerated Claude Design exports are the blocker for TASK 2.**
- **Help/FAQ + support page built and deployed** (`/faq`, linked from header + footer). How-it-works,
  three trust pillars, 13 FAQs from the approved `automation/FAQ_AND_TRUST_COPY_2026-07-24.md`, plus a
  sitewide footer trust bar + "held reservation, not a ticket" disclosure. Support contact is
  **hello@peregrin.travel with an honest "we'll get back to you quickly" — no 24/7 / no response-time
  SLA**. Accommodation FAQ intentionally omitted until Duffel Stays is approved. All 4 languages.
- **Closed the English-only "Ticketed" heading gap (`NOTES-FOR-LIAM.md` §3)** — the confirmation
  screen (ticketed heading/sub, countdown states, verify-status box) is now localised across en/es/ru/hi.
- **`site/GO-LIVE-CHECKLIST.md` written** — captures the deferred pre-launch items: live Stripe + Duffel
  keys and webhook, durable hold-fee entitlement store (in-memory today, not durable on serverless),
  self-hosting the fonts, support/refund ops, and the abandoned-hold Duffel cost.
- **Decisions locked in by Liam this pass** (recorded, not re-litigated): keep the hold fee in USD
  (USD-fee / AUD-fare mix is intended); keep hold-created-before-payment; defer durable entitlement
  storage and self-hosting fonts (both in the checklist).
- `npm test` green (21 tests) before every push. Nothing merged from TASK 2; `main` fast-forwarded
  `6c53efb → df80eee`.

## Done — 2026-07-24, Cowork Project-setup + repo-review session

- **Connected the local repo folder to Cowork** (`/Users/liamconroy/Projects/peregrine-travel`) and
  reviewed the live build directly. Confirmed in `site/server.js` that the **business-critical
  hold-fee fix is implemented**: `/api/order/:id/hold-checkout` charges the flat hold fee
  (`HOLD_FEE_STANDARD` $14.99 / `HOLD_FEE_MULTI` $19.99, USD) via Stripe with `purpose: "hold_fee"`,
  and the webhook calls `markHoldFeePaid()` to release the document **without paying the airline** —
  exactly the intended "sell the reservation, not the ticket" model. Search already filters to
  holdable fares. So the revenue mechanism is correct in code; the only gate to real money is
  Duffel go-live + Stripe activation.
- **Set up the "Peregrin Travel" Cowork Project.** Pasted custom **Instructions** (growth/BD partner,
  B2C-first, legal-framed voice, one-decision-at-a-time). Created a concise business-brief scaffold
  at `claude/peregrin-business-brief.md` in the Project. **Loaded 8 canonical docs into the Project
  knowledge/Context** (CLAUDE.md, STATE.md, BUSINESS_PLAN, MARKETING_PLAN, BRAND, BD_PIPELINE,
  REVENUE_AND_EXPANSION_RESEARCH, ROADMAP_PROPOSAL) so every Project chat is grounded. NOTE: the
  Project copies are point-in-time snapshots — this on-disk STATE.md remains the source of truth.
- **Drafted FAQ + trust copy** (`claude/peregrin/FAQ_AND_TRUST_COPY_DRAFT.md` in the Project; also
  delivered to Liam). Draft-and-hold, grounded in the real product + `BRAND.md` voice + `BUSINESS_PLAN.md`
  §5 legal posture (never "fake"; no guarantee of acceptance). **Two decisions flagged for Liam**:
  (a) exact refund/guarantee terms, (b) whether to commit to a specific delivery-time claim. Ready
  for Claude Code to integrate into `site/public/index.html` (all 4 languages; good time to close the
  English-only "Ticketed" heading gap from `NOTES-FOR-LIAM.md` §3) once wording is approved.
- **Automation investigation written** (`claude/peregrin/AUTOMATION_INVESTIGATION.md`; delivered).
  Reprioritised `ROADMAP_PROPOSAL.md` for Liam's B2C/SEO-first call, expanded to ~20 automations
  across ops/growth/lifecycle/BD/back-office, mapped to real connector availability (Drive live;
  Gmail/Calendar/Notion installed-but-not-enabled-in-chat; no native Stripe/GSC/social). Recommended
  a "turn on this week" set of 5 (go-live watch, competitor watch, SEO drafting, community sweep,
  STATE.md discipline) — none created yet, awaiting Liam's greenlight.

**Strategy note (important):** Liam has **explicitly chosen B2C + SEO + high-trust first** for
fastest revenue, with B2B/API partnerships as an alongside/phase-2 track. This **reverses the
B2B-wedge-first ordering** in BUSINESS_PLAN §2 / MARKETING_PLAN §1 — treat Liam's call as current.
Also: **account-level Memory is stale** — still says "B2B wedge first / avoid retail SEO" and "based
in Bangkok"; Liam is moving to Australia soon. Both lines should be updated in Memory.

## Done — 2026-07-24, later session

- **Claude Design produced 4 layout specs** (homepage x2 directions, booking-flow trust
  treatments, public Verify page, programmatic SEO template) — reviewed in full. Strong,
  closely follows `automation/CLAUDE_DESIGN_BRIEF_2026-07-24.md`. Three decisions made: ship
  homepage direction 1a (tool stays hero), adopt Source Serif 4 + Public Sans typeface (free/OFL),
  no stock photography.
- **Found a business-critical gap while reviewing the design**: the live site currently charges
  nothing for a reservation hold — only the separate "confirm and actually fly" step has a Stripe
  charge. Since most customers never convert to a real ticket, this means the site currently
  cannot earn from its primary intended product. Not a design flaw — Claude Design's mockup
  accurately mirrored the real (fee-less) code.
- **Pricing corrected**: standard hold raised from $9.99–12 to **$14.99**, return from $14–18 to
  **$19.99** — positioned just under `onwardticket.com`'s $16 (the category's actual trust
  leader), rather than underpricing it. Full reasoning in `docs/BUSINESS_PLAN.md` §3 and §9,
  including the corrected Stripe international-card cost basis.
- **New Claude Code handoff written**: `automation/CLAUDE_CODE_HANDOFF_2026-07-24_PRICING_AND_DESIGN.md`
  — three tasks: (1) hold-payment fix, business-critical, do first; (2) full Claude Design
  integration (homepage, trust treatments, SEO template, typeface); (3) search-form UX gaps Liam
  found by comparing directly against onwardticket.com's order form — airport/city autocomplete
  with flags (via Duffel's Places Suggestion API, not a new dataset), a real calendar date picker,
  and an Adults/Children/Infants passenger stepper. Also flagged (not built): a support/FAQ page
  is worth adding, but don't copy onwardticket's "24/7, 30-min response" claim without Liam
  actually staffing it. Branch + Liam-review pattern, same as the morning safety pass, but this
  one is explicitly meant to change customer-visible pricing/behavior. Not yet run.

## Done — 2026-07-24, earlier session
Duffel/Wise/Stripe KYC in progress + overnight research handoff).

## Done — 2026-07-24 session

- **Critical production bug fixed and verified live**: `renderOrder()` and two other spots
  referenced an undefined global `lang`, throwing a silent `ReferenceError` that broke the
  confirmation screen for every successful hold in production. Fixed (all three sites now use
  `localStorage.getItem("peregrin_lang") || "en"`), pushed, and verified live by directly
  invoking `renderOrder()` against a real order. Documented as a permanent gotcha in
  `site/CLAUDE.md`.
- **`peregrin.travel` custom domain connected to the live Vercel deployment** — found and
  resolved an orphaned domain attachment on an unused Vercel project via "Move Domain"; both
  `peregrin.travel` and `www.peregrin.travel` now show "Valid Configuration" and resolve to the
  real site.
- **Demo/partner-preview panel hidden from regular visitors** — gated behind `?demo=1` query
  param instead of always-visible, so the live site no longer looks like an internal demo to
  real visitors while still being usable for partner walkthroughs.
- **Baseline SEO shipped**: `robots.txt`, `sitemap.xml`, canonical tag, updated title/meta
  description, OG/Twitter tags, and JSON-LD `Service` structured data, all pointed at the real
  `www.peregrin.travel` domain.
- **Duffel go-live KYC, Wise Business account, and Stripe account activation** — walked through
  live tonight with Liam (screen-share/browser support, no credentials entered by Claude). Wise
  Business account reached completion ("Individual/Sole Trader", correct business details, all
  currencies). Stripe activation reached the "statement descriptor" step. Duffel KYC in progress
  via the Stripe Connect flow. None of these are confirmed fully approved yet — see Blockers.
  ABN (47707480318) verified directly via ABR Lookup during this process.
- **Claude transcript review** — read and summarized a user-uploaded transcript on effective
  Claude prompting technique; validated that Peregrin's existing `CLAUDE.md`/`STATE.md`/
  `docs/BRAND.md` structure already covers the "persistent context files" pattern it recommended;
  adopted the "four-block prompt" (Instructions/Context/Task/Output format) structure for the
  Claude Code handoff below.
- **Claude Code overnight handoff prepared**: `automation/CLAUDE_CODE_HANDOFF_2026-07-24.md` —
  scoped strictly to safety/test-coverage work (test harness for the class of bug above, an audit
  for similar assumed-global bugs, a `site/README.md`, `npm test`), explicitly excluding any
  pricing/feature/UI changes. Not yet run by Liam as of this writing.
- **`docs/reference/REVENUE_AND_EXPANSION_RESEARCH.md` written, then extended same night** — the
  deep-dive Liam asked for: ranked revenue-maximizing feature ideas, UI/interface recommendations,
  a programmatic-SEO plan (concrete mechanism for `MARKETING_PLAN.md` Phase 3), two distinct
  subscription/pricing models (B2C frequent-flier plan vs. B2B agent credit-pack model, with a
  clear recommendation to model the B2B credit-pack first), a ranked shortlist of adjacent
  travel-related low-overhead businesses (flight delay compensation claims ranked highest fit),
  and — per Liam's follow-up to broaden beyond travel — a wider "portfolio of many small
  commission-taking sites" section covering crypto, iGaming, and marketing/SaaS affiliate models,
  with real economics, real risk data (2025–2026 Google core updates specifically hammering thin
  affiliate/iGaming content), a regulatory flag on iGaming affiliate licensing, and a ranked
  recommendation (marketing/SaaS affiliate site first, iGaming last, pending a licensing check).
  Research/recommendations only — nothing in it has been built; next step is Liam picking what
  to scope into real Claude Code sessions.

## Done — earlier sessions

- Live demo product (`/site`) fully working end-to-end in Duffel test mode: search, hold, verify,
  PDF, email delivery, white-label branding toggle, 4-language UI (en/es/ru/hi), Stripe Checkout
  payment (test mode) with webhook auto-ticketing, accommodation-hold flow (blocked on Duffel
  Stays access).
- Visual redesign shipped (blue/teal/gold palette, wing-mark motif).
- Reservation PDF rebuilt to professional standard (was previously broken — font-encoding bug,
  benchmarked against a competitor sample).
- Email delivery domain fixed (was sending from an unverified root domain, now uses verified
  `send.peregrin.travel`).
- Double-submit bug on the hold button fixed (was causing spurious "Hold failed" errors on
  double-click — Duffel only allows one order per offer request).
- `BUSINESS_PLAN.md` and `MARKETING_PLAN.md` written (real, current documents — not drafted from
  scratch tonight, see docs for full content).
- Full project consolidated tonight into this canonical folder structure, migrated from a Cowork
  session's temporary working folder. `/site`'s git history was preserved intact (copied, not
  reinitialised) — same GitHub remote, same commits.
- `BRAND.md` and `BD_PIPELINE.md` written from real data (colour palette pulled directly from
  site CSS, BD pipeline built from the actual tracking spreadsheets, not estimated).
- Confirmed the business's real Google Drive content lives under `lc@peregrin.travel` (not
  Liam's personal Gmail) — `Peregrin_Marketing_Program.md` and `Peregrin_Supplier_Model_Review.md`
  already exist there as Google Docs, matching content confirmed identical to the local versions.

## In progress

- **Duffel go-live KYC (via Stripe Connect)** — in progress, not confirmed complete.
- **Stripe account activation** — reached the "statement descriptor" step, not confirmed complete.
- **Wise Business account** — appears complete (sole trader, business details, currencies set)
  per Liam's own confirmation, not independently re-verified this session.
- **Claude Code overnight safety-pass** — prompt prepared and handed off
  (`automation/CLAUDE_CODE_HANDOFF_2026-07-24.md`), not yet run by Liam.

## Next

From the 2026-07-24 Cowork session (do these first):
- **Confirm Duffel go-live + Stripe activation status** — Stripe KYC passport run in progress; this
  is the one gate to real revenue.
- **Make the two FAQ decisions** (refund/guarantee terms; delivery-time claim), then hand the
  approved FAQ/trust copy to Claude Code to integrate into `site/public/index.html` (all 4 languages).
- **Greenlight the "turn on this week" automation set** + pick a day/time; paste the life-automation
  chat to merge into `AUTOMATION_INVESTIGATION.md`; optionally enable the Gmail connector in-chat for
  lifecycle-email automations.
- **Update account-level Memory**: B2C/SEO-first strategy (not B2B-wedge-first), and Australia (not
  Bangkok).

1. **Run the Claude Code safety-pass session** (`automation/CLAUDE_CODE_HANDOFF_2026-07-24.md`) —
   adds test coverage for the bug class that shipped tonight, branch-only, ready to paste in.
2. **Review `docs/reference/REVENUE_AND_EXPANSION_RESEARCH.md`** and decide which feature(s),
   if any, to scope into a real (separate, reviewed) Claude Code implementation session.
3. **Confirm Duffel go-live, Stripe activation, and Wise account status** — all three were
   mid-flow as of tonight; need a plain status check next session (approved / still pending /
   blocked on something specific).
4. Once site-readiness and KYC are both closed out, resume `docs/BD_PIPELINE.md`'s open decisions
   (Pipeline A fate, Pipeline B outreach copy) per the prior sequencing call — still deferred.

Automation roadmap (`automation/ROADMAP_PROPOSAL.md`) is written and ranked, waiting on Liam's
go-ahead — independent of the BD-hold decision, could be picked up in parallel if useful.

**Site cosmetic-readiness checklist (logo, visual QA, email delivery, favicon/OG) was already
fully closed as of 2026-07-23** — see git history for that detail if needed; tonight's work was
the production bug fix, domain connection, SEO baseline, and KYC/research above.

## Blockers

- Duffel go-live (production API keys) — KYC in progress via Stripe Connect tonight, not yet
  confirmed approved. No fallback supply path if rejected.
- Duffel Stays access — separate request submitted, accommodation flow blocked on it (also why the
  accommodation FAQ is kept out of the live /faq page).
- **TASK 2 design integration** is blocked on the **regenerated Claude Design export files** — the
  four `.dc.html` specs + `RATIONALE.md` never landed on disk, so the design work stays on branch
  `claude/pricing-and-design-v1` as on-brand interpretations until the real exports exist.
- Stripe account activation in progress tonight (reached statement-descriptor step) — not yet
  confirmed fully live/able to take real charges.
- **The site cannot take real payment or issue real tickets yet even though it looks
  production-ready** — Duffel and Stripe are both still test/sandbox-mode pending the KYC above.
  This was an explicit correction to Liam's "ready to make money tonight" framing earlier this
  session: cosmetic polish (now done) and functional business-readiness (still pending) are two
  different things.

## Open decisions

1. **Git structure for this outer folder.** `/site` is already its own independent git repo with
   a live GitHub remote and Vercel deployment — nesting it inside a new outer repo risks breaking
   that if handled carelessly (embedded-repo warnings, or worse, someone force-pushing over it).
   Planned approach: give the *outer* `peregrine-travel` folder its own separate git repo/GitHub
   repo for docs+automation+specs, with `/site` explicitly excluded (`.gitignore`'d) from the
   outer repo so its own git history and Vercel linkage stay untouched. Flagging this before
   executing since it's the one step in tonight's plan with real risk to a live deployment if done
   wrong.
2. **BD Pipeline A fate** — re-approach the 12 cleanly-contacted agencies with a reframed
   (reseller, not supplier) pitch, or let it lapse and start Pipeline B fresh? See
   `docs/BD_PIPELINE.md`. **Deferred** — Liam wants the site-readiness checklist above closed out
   before touching either BD pipeline.
3. **Google Drive / email identity** — confirmed business content is correctly under
   `lc@peregrin.travel`; worth deciding if Liam wants his default browser profile / Drive account
   on this Mac switched to that identity permanently, or just used situationally.
4. **Claude Code setup** — discussed, not yet installed. Liam chose to set up the Cowork Project
   route first tonight instead.
