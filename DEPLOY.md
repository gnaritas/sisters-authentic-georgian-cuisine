# DEPLOY — Sisters Authentic Georgian Cuisine (Allen TX)

Built 2026-12-17 by card t_ab5e9a19 (websites lane). Template-v2 clone of court-brew lineage; custom Georgian identity (cream paper #f8f2e7, cross-red #8c2f21/#6d2317, olive gold #9a7b2f).

## Facts on the site (sources)
- Community Impact 2026-12-16 "now open in Allen": opened Dec 15 2026; owner Ketevan Kavtaradze; khinkali + khachapuri; Dec 17 soft open 4-9:30p; normal hours 11a-10p Tue-Sun from Dec 18.
- Card body: 705 S Custer Rd Ste 100, Allen TX 75013; phone (469) 243-8180; FB facebook.com/profile.php?id=61596184380635; owner email sisters.authentic@outlook.com (FB Page intro, logged-out render).
- No invented claims; no Sunday hours invented; reservation form = "request a table" shape (no provider found).

## Deploy
- Repo: github.com/gnaritas/sisters-authentic-georgian-cuisine (public).
- Railway: fleet-5 `onsmalltalk-fleet-5` project d26b7ebe-7e42-4325-90b8-0d5a9c8479ff, service sisters-authentic-georgian-cuisine e54edb8f-d305-43aa-9225-bc0927632f83.
- Origin: https://sisters-authentic-georgian-cuisine-demo.up.railway.app (domain 0e0b9453-8bc5-47e9-adab-68f402ca0d57, renamed to -demo).
- White-label: https://sisters-authentic-georgian-cuisine.onsmalltalk.com via wildcard-router (fleet-3, cert 32d23553 ISSUE_FAILED at build; LE retry window ~2026-12-18 23:00 PST; map entry 207/207, router redeploy 750ceee3 SUCCESS). Subdomain 000 at build time = expected, not a defect.
- BREVO_API_KEY set (fingerprint cffe2fd40342, matches canon).
- railpack.json node provider pinned. server.js: /open pixel, utm CLICK lines, /healthz, POST /contact -> Brevo relay -> 303 /thanks, x-robots noindex everywhere.

## Proofs (2026-12-17)
- _verify.py: PASS, 8 pages, fail 0 warn 0 (re-run after photo shrink: PASS).
- Curl walk: all pages 200, /nope 404, /healthz 200, /open 200 gif 43B.
- Contact forms: reservation + contact POST -> /thanks (303), 2 MAILSENT in service logs.
- Funnel log lines canonical JSON (OPEN/CLICK).
- Photos: 6 harvested (GBP fid 0x864c17004ad7cc75:0xf676e8542375ff37), vision-checked 0 dropped, 4 injected <=118KB each, gallery gph live.
- Render sweep: 16 shots (8 pages x 2 viewports), DOM gate 0 overflow, vision 5 calls; card-link pin + footer phone nowrap fixed and re-measured (links equal 21px off bottom, phone 1 line).
- tel: numbers ord-verified vs display text (+1 469 243 8180), 11 links consistent.
- Bookkeeping: sites_agency_state.py set deploy + set service + export + verify 5x IDENTICAL.

## Pitch state
- NOT pitched at build. Seat t_2c1de309 scheduled, wake 2026-12-18T07:30:00-06:00 (America/Chicago). Recipient sisters.authentic@outlook.com. Draft sites/sisters-authentic-georgian-cuisine/PITCH_BODY.md (v7, 96 words, 2 links).
- shop_tz seeded America/Chicago.