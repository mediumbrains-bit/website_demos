# Bismillah Restaurant (Fordsburg, Johannesburg): research notes

Stage: research only (README step 1 + imagery hunt). Date: 2026-12-06.

## Access limits this session (important)
- `bismillahrestaurant.co.za` (and `www.`) does not resolve from this session (curl: "Could not resolve host"; one https attempt returned a 406 stub of 226 bytes). Could be the network allowlist or a dead domain; not confirmed either way.
- Wayback: `archive.org/wayback/available` once answered (latest snapshot 2024-08-24, http://bismillahrestaurant.co.za/), but web.archive.org then reset/failed to resolve. Not worked around.
- WebFetch refused (host outside allowed network): timeslive.co.za, eatout.co.za, 2summers.net, mg.co.za, halaaldining.com, restaurantguru.com. ubereats.com returned 403 to curl.
- images.pexels.com IS reachable (Pexels fill is possible at build stage).
- So every fact below comes from **WebSearch result snippets/summaries**, not from reading the pages. Treat as "listing-grade". To raise confidence, allow these hosts: bismillahrestaurant.co.za, web.archive.org, eatout.co.za, timeslive.co.za, 2summers.net, tripadvisor.com, restaurantguru.com, halaaldining.com, mrd.com.

## Facts (with source and confidence)
High = several sources agree; Med = one decent source; Low = single snippet or conflicting.

### Identity, cuisine
- Name: Bismillah Restaurant (listed variously as "Bismillah Restaurant-B1", "Bismillah Restaurant (Fordsburg)"). High.
- Own site self-description: "South Asian Cuisine (Bangladesh, Pakistan & South-east India) with Halaal Food"; homepage line "At Bismillah Restaurant, we committed to deliver to quality service to our guests" (sic). Source: Google-indexed snippet of bismillahrestaurant.co.za home/branches. Med.
- Fully halaal, no alcohol ("traditional Muslim establishment"). Sources: zabihah.com listing; 2summers.net 2015. High.
- Food & Home Fordsburg guide: Bismillah at 78 Mint Road is its pick for **Bangladeshi** food in Fordsburg; "proper curry at very reasonable prices"; says not to be put off by the decor or the Western dishes on the menu. Source: foodandhome.co.za/lifestyle/fordsburg. Med.
- TimesLIVE 2015 column "A bhindi that's second to naan" (Melville branch) calls Bismillah a decades-old Fordsburg institution and praises the naan ("among the best in the land"). Source: timeslive.co.za 2015-05-28 (snippet only). Med.
- A listing says the chefs are all from Bangladesh and credits a Mrs Rina Hoque with training them. Source: search summary of a listing (findmy/crave). Low.

### Story / history (conflicting: confirm with owner)
- Own site "About us" snippet (via search): founded in South Africa in 1997 by a couple; earlier began as a small restaurant in Karachi in 1985. Low (summariser paraphrase; page not read).
- Another summary: began as a small take-away in Fordsburg in 1997, founders "Jababul and Rokeya Hoque". Low (name not verified, possible summariser error).
- postcard.inc listing: "consistent since +18 years". Low.
- Safe wording for the build: "Serving Fordsburg since the 1990s" or "A Mint Road institution" (TimesLIVE wording). Avoid exact founder names/years unless confirmed.

### Address
- Fordsburg Towers, **78 Mint Road, Fordsburg, Johannesburg 2092**. Sources: own site head-office page snippet, Tripadvisor ("78 Mint Rd"), Food & Home, findmy.co.za, RestaurantGuru. High.
- Other Mint Road numbers appear for related outlets: 56 Mint Rd ("Bismillah Cape to India", zabihah), 71 Mint Rd (zabihah), 77 Mint Rd ("Bismillah Community Hall", zabihah). 2summers (2015): three locations on Mint Road plus Lenasia.

### Phone / email
- **011 838 8050** (+27 11 838 8050). Sources: Eat Out, RestaurantGuru, DinExp. High. Use this as the `tel:` link.
- 011 838 8051: head office per own-site snippet. Med.
- Uber Eats shows +27 11 838 6429. Low.
- Email: info@bismillahrestaurant.co.za (own-site head-office snippet). Med (domain may be dead; prefer phone).

### Hours (conflicting; listings only)
- Eat Out (menu dated Jan 2018): daily 07:30-22:30.
- RestaurantGuru: Mon-Thu & Sat 08:30-22:00, Friday split around midday (Jumuah), Sun to 22:30.
- Uber Eats: ~09:30-21:45, split Friday.
- Halaal Dining: Friday break 12:30-13:30.
- Build suggestion: "Open daily, morning till late. Closed Fridays roughly 12:30-13:30 for Jumuah. Call to confirm." (source: listings).

### Menu items and prices (listings; prices differ by platform)
- Halaal Dining (dine-in?): range R7-R180; Butter Chicken with Cream R99; quarter tandoori chicken tikka R50; Prawn Curry R125.
- Uber Eats: Butter chicken R98; Samosas (4) R26; Prawn biryani R143; Fish Biryani (Kingklip) R124; Plain naan R6; Butter naan R9.
- MRD (delivery, marked-up): Butter Chicken from R152; Samosas (4) from R46; Chicken Biryani from R145; Butter Prawn R232; Roti & Naan section.
- Eat Out user reviews: chicken curry, mutton curry with rice and naan "lovely and spicy".
- Dish names safe to use: butter chicken, chicken/mutton/prawn/fish (kingklip) biryani, chicken tikka / tandoori, prawn curry, mutton curry, samosas, naan / butter naan, roti, bhindi (okra), dhal (common, but not confirmed for this branch: avoid or mark generic).
- Recommend design without prices ("Call or order on Uber Eats / Mr D for today's prices"), or show only dish names.

### Services
- Delivery via Uber Eats ("Bismillah Restaurant, Fordsburg") and Mr D (mrd.com id 16289). High.
- Catering and functions: own site has a /catering page; snippet says venue seats 300 per floor over two floors. Low-Med (capacity figure from summariser). Bismillah Community Hall at 77 Mint Rd (zabihah). Med.
- Own site had a "reservation calendar" (per brief: stuck on March 2012): bookings by phone is the honest replacement.

### Branches (own site /branches snippet + listings)
- Fordsburg (78 Mint Rd, head office), Melville (Main Road; Facebook "BISMILLAH.MELVILLE"; opened ~2015 per 2summers/TimesLIVE), Ormonde, Lenasia (Gemsbok St; +27 11 852 2107; Facebook "786lenasia"), Laudium (Pretoria; Mr D id 16502; Halaltrip gives 012 374 4490, cnr 9th Ave & Tangerine St), Athlone / Cape Town. Med (which are still open is unknown).

### Reputation (do NOT quote as testimonials; no invented reviews)
- Tripadvisor listing exists (d5893384). Uber Eats "Bismillah, Mint Road" shows 4.5 rating (search snippet). Reviews mixed: praise for consistency, friendly service, naan; complaints about waits and some burnt dishes (Wanderlog summary). Use none of this as quotes.

### Social
- Facebook pages exist for Melville and Lenasia branches (not opened: login wall). No confirmed Instagram for Fordsburg.

## Brand notes
- Current site: 2012 build, Flash plugin box, not mobile, keyword-stuffed title ("Indian restaurants Indian Authentic Restaurants ... 5 Star Restaurant Johannesburg Bismillah Restaurant", confirmed by Google-indexed titles), footer (c) 2012. Could not see its colours or logo.
- Logo/colours: unknown (site unreachable). Name "Bismillah" + Facebook handle "786" (Lenasia) suggest Islamic/South Asian cues. Suggested palette for the concept (to be confirmed at build from any imagery found): deep green (halaal / Bangladesh flag green), saffron/turmeric gold, warm cream, tandoor-char near-black, a chilli red accent. Display type: a characterful serif; body a warm sans. Optional Arabic calligraphic "Bismillah" as an ornamental mark only if handled respectfully (no imitation of their logo).
- Mood: busy, generous, no-frills Mint Road canteen open morning to late; Bangladeshi chefs; tandoor and naan; family functions upstairs.

## Own photos judged usable
- **None obtained.** Own site, Tripadvisor, Eat Out, Uber Eats, Facebook all unreachable or login-walled from this session. ownPhotoCount = 0.
- If the site becomes reachable: run `_kit/capture_ref.sh https://bismillahrestaurant.co.za <dir>` and the archived 2024-08-24 snapshot; Flash content will not yield images, but `<img>` tags in /menu, /catering, /branches may.
- Fallback plan: Pexels for butter chicken, biryani pot, naan from tandoor, samosas, chai, spice market / Fordsburg street-at-night mood, a large banquet table for catering. Pexels CDN reachable.

## Gaps / open questions for the owner
1. Founding year, founders' names and the Karachi-1985 / Fordsburg-1997 story (conflicting snippets).
2. Current hours, especially Friday and Sunday.
3. Which branches are still open (Melville, Ormonde, Laudium, Athlone, Cape Town?).
4. Current menu and dine-in prices; signature dish they want featured.
5. Logo files and brand colours; real photos of the food, room, tandoor, staff.
6. Function hall: name, capacity, booking process; catering minimums.
7. Correct phone for bookings (8050 vs 8051) and whether the email still works.
8. Parking, wheelchair access, card payments.

## infoScore: 4/10
Solid core (name, address, phone, halaal South Asian/Bangladeshi cuisine, delivery partners, dish names, branches list, catering/hall exists, press mentions), but history is conflicting, hours conflict, prices vary, and there are zero own photos or brand assets. A full-looking site is possible only with Pexels imagery and careful "call to confirm" wording.

---
## Build plan (README step 2), reference: Dinner Ladies (dinnerladiesltd.com)
Reference read from part-00..03 + full-390 + text.txt + custom.css. Its pattern: thin cream header with
stacked wordmark left and four caps nav links right, under a hairline; full-bleed photo hero with a quirky
display headline top-right and a highlighted "ENQUIRE HERE >" text link; cream intro (line illustration
left, big bold serif h2 + small body right, highlighter link); full-width yellow story band (h2, three
paragraphs, outlined pill link, illustration right); a 3x2 grid of bordered cards (display title, one line,
line drawing, highlighted link); full-bleed food photo; "FEATURED BY" logo carousel with arrows; second
yellow band ("Eat at our table...") with display h2 left and body + pill right; a row of line illustrations
with a pill; footer with link columns, round badge, "Subscribe" display title, address, socials, copyright.
Fonts there: a hand-drawn display face (Mollie Rocky) for h1/card titles, heavy serif for h2, grotesk body.

Section by section for Bismillah:
1. Header: stacked wordmark "Bis/millah" + small "Mint Road · Fordsburg"; nav Menu, Services, Visit, Call (tel). Mobile drawer.
2. Hero: hero-spread (naan, pakoras, curries; Pexels 958546) full-bleed; display h1 top-right "Bold curries & hot naan on Mint Road"; saffron highlighter link "CALL 011 838 8050 >".
3. Intro: line drawing (arm holding a domed tray over a tandoor) left; h2 "Where Mint Road meets the tandoor"; body: South Asian (Bangladesh, Pakistan, SE India), fully halaal, no alcohol; Food & Home's Bangladeshi pick in Fordsburg.
4. Saffron story band: h2 "We take a generous approach to curry & to company"; three paras from press snippets (TimesLIVE: decades-old Fordsburg institution, naan among the best; branches Melville, Lenasia); outlined pill; biryani-pot illustration.
5. Card grid (6): Dine in · Catering · Functions (community hall, 77 Mint Rd) · Delivery (Uber Eats, Mr D) · Tandoor & naan · Our branches. Each with its own SVG line drawing that draws itself on scroll.
6. Menu strip (added, keeps the card language): 4 photo cards, dish names only, "call for today's prices".
7. Full-bleed food band: band-curries (Pexels 10508207), slow parallax.
8. "Written about by" marquee with arrows: TimesLIVE, Food & Home, 2summers, Eat Out set as typographic wordmarks (no logos copied).
9. Saffron band: "Pull up a chair. Tear the naan. Come back hungry." + address, hours (listing-based, call to confirm), pills (Directions, Call).
10. Illustration row (samosas, chai glass, naan, scooter) + pill.
11. Footer: link columns, round "100% Halaal · No alcohol" badge, display "Call to book" with tel button, address, copyright, concept + credit lines.

Palette: cream #fbf5e6, saffron #eba51a (story bands, replaces DL yellow), Bangladesh green #0b5d3b (headings, header rule, badge), ink #1b1812, chilli #b8321c (tiny accents).
Fonts: Fraunces (soft, wonky, 700-800) as the display face standing in for Mollie Rocky; Fraunces 800 roman for h2; Archivo for body/caps.
Imagery: Pexels only (no own photos obtainable), warm grade. Illustrations: drawn by hand as inline SVG for this demo.

---
## Build log (steps 3-7)
- Imagery (all Pexels, warm grade, crops in media/): hero-spread = 958546 (naan basket, pakoras, curries); band-curries = 10508207 (four curry bowls); dish-biryani = 5410401; dish-curry = 10445627; dish-samosa = 9027521; dish-naan = 28125427 (cropped to the naan). Own photos: none obtainable (site unresolvable, socials login-walled).
- Illustrations: hand-drawn inline SVG made for this concept (tandoor + tray, biryani pot, six service drawings, samosa / chai glass / naan / chilli row). They draw themselves on scroll.
- Copy facts used and their sources: address 78 Mint Road / Fordsburg Towers (own-site snippet, Tripadvisor, Food & Home); phone 011 838 8050 (Eat Out, RestaurantGuru); South Asian Bangladesh/Pakistan/SE India (own-site snippet); halaal + no alcohol (zabihah, 2summers); "decades-old Fordsburg institution" and naan "among the best in the land" (TimesLIVE 2015 snippet); Bangladeshi pick, "proper curry at very reasonable prices" (Food & Home); three Mint Road locations in 2015 (2summers); community hall 77 Mint Road (zabihah); Melville + Lenasia branches (own-site snippet, 2summers, Facebook page names); Uber Eats + Mr D delivery; dish names from Uber Eats / Halaal Dining / MRD / Eat Out listings; hours "morning till late, Friday Jumuah break ~12:30" (Eat Out, RestaurantGuru, Halaal Dining; marked "call to confirm").
- Not used on purpose: founding year/founders (conflicting), prices (differ by platform), ratings and reviews, seating capacity.
- Delivery links point to ubereats.com/za and mrd.com home pages (exact store URLs not verified).
- Tests: shoot.js clean at 1440 and 390 (no JS errors, no failed requests, no overflow) for index.html and index-drive.html. Note: _kit/shoot.js line 14 has an invalid regex (/.mp4(?|$)/) that stops it running; I used a fixed copy in my scratchpad and left the kit file untouched.

- Drive (step 8): folder "11 Bismillah Restaurant (Fordsburg)" https://drive.google.com/drive/folders/1paWAE0VDgv4MTzH2mtiEkWWhacUzugrY with index.html (index-drive.html, 47 KB) and the "About this demo" Doc.
