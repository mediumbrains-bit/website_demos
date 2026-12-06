# Thunder Gun Steakhouse (Blackheath, Randburg): research notes

Stage: RESEARCH ONLY (README step 1 + imagery hunt). Date: 2026-12-06.

## Current website status (the "known problem")
- `thundergun.co.za` returns 200 but the HTML is an empty SPA shell (`<div id="app"></div>`) that needs
  `/assets/index-TSU1Q4fl.js` (Preact). Everything is client-rendered, so if the JS fails, desktop shows a blank page.
- The host sometimes serves a **bot/WAF challenge page** (HTML with `setTimeout(reload, 5000)`) in place of
  images and assets. My first requests for `logo-primary.png`, `window-1.webp` and `kitchen-salad.webp` got that
  HTML (12 KB) instead of the image, and one retry was a connection reset. This explains the **broken image** (and
  possibly the blank page): an `<img>` that receives HTML is shown broken.
- `canonical`, `og:url`, `og:image` and `twitter:image` all still point to the **old domain**
  `www.thundergunsteakhouse.co.za`, which no longer resolves (proxy: connect_unreachable). Shared links and
  social previews therefore show a broken image.
- JSON-LD hours disagree with the hours the page shows (see Hours).
- Turns **60 in 2028** (founded 1968): a strong hook for the redesign ("60 years in 2028").

## Facts and sources
Key: [SITE] = thundergun.co.za (HTML head, JS bundle `/assets/index-TSU1Q4fl.js`, `/data/menu.json`, fetched 2026-12-06;
the full menu JSON is saved as `menu-source.json` in this folder). [WS] = web-search snippets (listed at the end).

### Identity
- Name: Thunder Gun Steakhouse (the pub is "The Majuba Pub"; listings also say "Thunder Gun Steakhouse & Pub",
  "Thundergun Steak House"). [SITE][WS]
- Founded / "Est. 1968": "Thunder Gun Steakhouse first opened its doors in 1968". The logo window decal and banner say "Est. 1968". [SITE; Winemag via WS]
- Address: 281 Beyers Naude Drive, Blackheath, Randburg, 2195 (corner of Lewisham Rd per Winemag). [SITE JSON-LD][WS Winemag]
- Geo: -26.1419272, 27.9793126 (JSON-LD); the bookings component uses -26.1360665, 27.9752061 (the two disagree; use the address string for map links). [SITE]
- Phone: 011 678 7224 (tel:+27116787224). Email: info@thundergun.co.za. [SITE]
- Bookings: "All bookings are made via phone or dineplan". Dineplan: https://www.dineplan.com/restaurants/thundergun-steak-house .
  Booking cut-offs shown on the site: "No bookings after 12:00" and "No bookings after 18:30", with a "Fri & Sat evenings" label
  (exact pairing unclear from the minified code; treat it as: lunch bookings until 12:00, Fri & Sat evening bookings until 18:30; confirm). [SITE]
- Delivery: Mr D (mrd.com/delivery/restaurant/thunder-gun-steakhouse-cresta-blackheath/17470). [SITE]
- Social: facebook.com/thundergunsteakhouse, instagram.com/thundergunsteakhouse/. [SITE]
- Badge: links to findmy.co.za "Best Ribs" badge (findmy.co.za/food/category-detail/thunder-gun-steakhouse-and-pub/21806). [SITE] (Third-party award badge: mention only as "Featured on findmy.co.za", or omit.)
- Areas: restaurant, enclosed outdoor terrace, pub. [WS safarinow/driveout listing]
- Price range "$$". Cuisine: Steakhouse, South African, Ribs. [SITE JSON-LD]

### Hours
- Shown on site (JS `ke` table, likely current): Mon 11:30-20:30; Tue-Thu 11:30-21:00; Fri-Sat 11:30-21:30; Sun 11:30-20:00. [SITE]
- Dineplan (via WS) agrees: Mon 11h30-20h30, Tue 11h30-21h00. Eat Out lists Sunday close as 19:30. [WS]
- JSON-LD in the HTML head (stale?): Mon/Tue/Thu/Sat 11:30-21:30; Wed 11:30-15:00 & 17:30-21:30; Fri 11:30-15:00 & 17:30-22:30; Sun 11:30-20:30. [SITE]
- Use the displayed table and add "Hours may change, call to confirm".

### Story copy (own words on their site; paraphrase, do not invent)
- "For over [57] years we've offered great food, friendly and efficient service, and excellent value for money."
- From Humble Beginnings: started as a neighbourhood steakhouse "built more on word of mouth than on ambition"; rooms familiar,
  menu "deliberately steady", regulars keep coming back. Steaks and ribs bring first-timers; regulars discover burgers, chicken, seafood, starters, desserts.
- Quality: head chef has kept the same standards "since long before sourcing became a marketing term"; cuts from trusted local suppliers, prepared fresh daily, cooked to order.
- Warm Hospitality: "Some of our staff have been here for decades, and some of our regulars even longer."
- Community Roots: sponsors local sports teams and golf days; Christmas lunch for a nearby church and retirement village;
  ongoing discounts for pensioners and Old Boys; partners: Roosevelt Bowls Club, Randpark Golf Club, Randburg Cricket,
  Linden Bowls Club, Northcliff High School, NW Christian School.
- The Majuba Pub: "let's go down to the Gun"; a fixture of Joburg social life; "what many consider to be the finest pint of
  Guinness in Joburg"; occasional impromptu Irish song; "not a sports bar" but big games are watched; good place to wait for a
  table; pub lunch menu.
- Original menu (1968-era scan `original-menu.webp`, captioned "The original menu, circa 1968"): "Same Character. More to Love."
  Menus evolve, but the slow-cooked spare ribs and hand-cut steaks remain; "the spare ribs are still the best in town".
- Wild West theme throughout: "Quick Draw Starters", "Outlaw Salads", "Mavericks", burgers called "Guns" ("each Gun comes in a 180g
  caliber, with extra ammo"), 404 page "This bounty is currently in the wind." Icons: wanted poster, sheriff badge, compass rose.
- Press/third-party: Winemag review ("Thundergun, Randburg"; notes no ribs on the 1968 menu; ribs "smokey and slightly spicy");
  Time Out Johannesburg "best steak in Johannesburg" list (pork ribs "juicy, fall-off-the-bone"); Sunday Times 2011 "Best old-school
  steakhouses"; 2summers.net blog 2012; Eat Out Neighbourhood Gems listing ("iconic Egoli eatery ... largely the same for over half a century"). [WS]
  Quote only as short attributed snippets, or just "As featured in" names. Do not invent ratings.
- Owner / founder names: NOT found.

### Weekly specials [SITE menu.json]
- Monday: Carvery, R155 per person.
- Tuesday: Pensioner Discount, 25% off (only until 3pm).
- Wednesday: Wild West Steaks, "Order 200g, get 300g".
- Carvery Chuck Wagon: Fri, Sat, Sun and Mon; roast beef, pork and lamb, homemade veg, roast potatoes, rice and gravy; R188.95.

### Menu with prices (all from [SITE] /data/menu.json; full detail in menu-source.json)
- Quick Draw Starters: Prawn Cocktail R134.95; Creamy Garlic Prawns R138.95; Calamari R125.95; Garlic Snails R109.95; Roquefort Snails R125.95;
  Crumbed Mushrooms R88.95; Halloumi & Prawn Kebab R138.95; Chicken Livers R85.95; Chicken Wings R118.95; Potato Skins R96.95; Halloumi R76.95; Jalapeno Poppers R76.95.
- Outlaw Salads (S/L): French 66.95/84.95; Greek 108.95/168.95; Roquefort 128.95/182.95; Chicken 126.95/178.95; Bacon & Avo 126.95/178.95; Veg Platter L 146.95.
- Mavericks, Steak Specialties (200g/300g): Amour Fillet 282.95/364.95; Boston Fillet 288.95/368.95; Jalapeno Fillet 282.95/362.95; Cajun Sirloin 212.95/268.95;
  Rubbed Sirloin 192.95/248.95; Camembert Rump 252.95/294.95; Roquefort Rump 236.95/276.95.
- Spare Ribs (Original/Portuguese): Lone Ranger 1kg R446.95/458.95 ("Badder than Leroy Brown"); Billy the Kid 600g 320.95/334.95 ("Quicker than Doc Holiday");
  Mary Lou's 300g 210.95/224.95 ("Babe with an attitude"); Beef Spare Ribs 800g 338.95/352.95.
- Chicken: Full R198.95; Half R146.95; Grilled Breast 165.95; Schnitzel 165.95; Cajun Breast 165.95; Cordon Bleu 170.95; Bacon & Avo Schnitzel 184.95.
- Seafood: Calamari 218.95; Hake & Chips 188.95; Lady's Hake 128.95; Queen Prawns (8) 278.95.
- Charcoal Grill: Gourmet Cut 200g R192.95; Super Rump 300g 248.95; Big Chief 500g 346.95; Superior Rump 200g 206.95 / 300g 262.95; Point Rump 350g 286.95;
  Cut for Taste 200g 192.95; New York Cut 300g 248.95; Lady's Fillet 200g 258.95; Maxi Fillet 300g 339.95; Mini T-Bone 300g 204.95; Super T-Bone 500g 334.95;
  Mega T-Bone 800g 399.95; Beef Kebab 400g 188.95; Ribeye 300g 330.95; Lamb Chops 4x100g 324.95; Marrow Bones 34.95; Combos: Rump/Sirloin 200g + 300g ribs 338.95, Fillet 200g + 300g ribs 392.95.
  Sauces R40.95 (Mushroom, Garlic, Chilli, Pepper, Cheese, Monkeygland, BBQ) / R50.95 (Cheese Whizz, Roquefort, Dijon Honey, Madagascar, Portuguese).
- Big Gun Burgers (180g "caliber", chips or baked potato): The Gun R138.95 ("the colt 45 of burgers"); most Guns R155.95; Bacon & Avo / Bacon & Cheese / Whizz / Hawaiian / Bacon & Crackle R169.95; Roquefort Gun R162.95.
- Kids (under 12): Ribs & Chips R120.95, Steak & Chips 94.95, Kiddies Carvery 80.95, burgers 88.95-94.95, etc.
- Desserts ("Sweet Surrender"): Peppermint Crisp Sundae 78.95, Crème Brulé 68.95, Brownie 82.95, Volcano Cake 78.95, Sticky Toffee 68.95, etc. Dom Pedros / liqueur coffees R62.95.
- Pub Lunch: Steak, Egg & Chips R118.95; Bangers & Mash 98.95; Cottage Pie 94.95; Fish & Chips 128.95; Liver, Onions & Mash 106.95; Roast Beef Roll & Chips 68.95; etc.
- Seasonal specials: Tempura Prawns 138.95; Bacon Wrapped Halloumi 89.95; Hake Thermidor 210.95; Bacon & Camembert Schnitzel 198.95; 300g Rump & Roquefort Snails 282.95; Peppermint Crisp Dream 78.95.
- Prices are .95-suffixed rand. Fine to show (owner's own site), with a "prices may change" line.

## Brand notes
- Theme: Wild West / cowboy saloon steakhouse. Logo: oval brown badge, cowboy hat over "THUNDER GUN" in cream western slab
  lettering with dark-brown outline (`logo-primary.png`, only 156x92, so too small for big use; rebuild as type or use the window decal photo).
- Banner: sepia illustration of a gunslinger and riders with "THUNDER GUN Est 1968" (2292x759; text baked in, looks AI-generated; use sparingly or not at all).
  `watermark-transparent.webp` = gunslinger silhouette (761x891, transparent) that can serve as a decorative graphic.
- Site palette (CSS frequency): cream #f3efe4, parchment #e8deb7 / #c1af8c / #d4cdb1, oxblood/rust browns #471607, #632113, #6c2d22, #8b4a37, #a86148,
  accent brick red #c75a43, dark bottle green #222f28 (theme-color) / #1a1f1d. The interior photos agree: oxblood-red walls, teal/bottle-green
  wainscoting, dark varnished wood, brass lamps.
- Fonts used: Rye and Sancreek (western display), MonteCarlo (script), Instrument Serif (body/headings). Mood: saloon poster + chalkboard
  (specials are drawn as a "board-surface" chalkboard with "Mouthwatering / Specials").
- Voice: warm, dry, understated ("You don't last this long by reinventing yourself every season"), with Western puns on the menu.

## Own photos judged usable (base: https://thundergun.co.za ; local copies in media/.raw/)
All are on the business's own site. Sizes are the largest offered (thumbnails exist as `-thumb.webp`).
Note: the host sometimes returns a challenge page; send a desktop User-Agent and retry if a download is about 12 KB of HTML.

Hero / food (strong):
- /images/restaurant/ribs-plated-1.webp (1200x750): full rack on a board, salad and chips. Hero candidate.
- /images/restaurant/ribs-plated-2.webp (1200x800): same set-up, closer.
- /images/restaurant/ribs-grill-3.webp, ribs-grill-4.webp (1200x800): ribs on the flames, dramatic orange. Good for a full-bleed band (they look like a pro shoot; possibly stock, ask the owner).
- /images/restaurant/ribs-grill-1.webp (1200x733), ribs-grill-2.webp (1200x886): flames close-up.
- /images/restaurant/steak-grill-1.webp (1200x897), steak-grill-2.webp (1200x826): steak on a flaming grill.
- /images/restaurant/steak-plated-1/2/3.webp (1200x~800): steak, chips and onion rings on a board.
- /images/restaurant/point-rump.webp (1600x1165): point rump, onion rings and sauce (casual phone shot, real).
- /images/restaurant/cordon-bleu-2.webp (2400x1480): cordon bleu and onion rings (casual, real).
- /images/restaurant/peppermint-crisp-dream-1.webp (1131x1600): seasonal dessert, portrait.
- /images/restaurant/ribs-small-1.webp (1080x720): small rack on a board, teal background.
- /images/restaurant/kitchen-salad.webp (1200x819): lettuce and salad prep (OK filler).

Interior / pub / atmosphere (strong, clearly their own):
- /images/restaurant/restaurant-4.webp (2304x1536): long dining room with a "Carvery R___" chalkboard and an "Est 1968" sign. Best interior wide.
- /images/restaurant/restaurant-2.webp (1200x800): red walls, saddle, framed pictures, booths.
- /images/restaurant/restaurant-1.webp (1200x800), restaurant-5/6/7.webp (1080x720): dining rooms with teal wainscoting.
- /images/restaurant/restaurant-3.webp (1200x1800, portrait): booth row.
- /images/restaurant/restaurant-8.webp (1080x720): terrace/pub area with SA flags and benches.
- /images/restaurant/pub-counter.webp (1200x800): bar counter, warm. Pub section hero.
- /images/restaurant/pub-draught.webp (1200x1800, portrait): draught pint.
- /images/restaurant/pub-bottles.webp (1200x800), pub-wine.webp (1200x800).
- /images/restaurant/window-1.webp (1080x720): etched "THUNDER GUN Est. 1968" window logo. Good for the story/heritage section.
- /images/restaurant/restaurant-signs-1.webp (1200x1650): "Cowboys leave your guns at the bar" sign with a holster. Great character detail.
- /images/restaurant/restaurant-signs-2.webp (1200x776): brass bathroom sign (cowboy hat / bonnet).
- /images/branding/original-menu.webp (1536x2116): the original c.1968 menu, framed. Use in the heritage section.
- /images/branding/watermark-transparent.webp: gunslinger silhouette graphic.

Rejected:
- /images/restaurant/ribs-served.webp: a waiter with ribs in front of a **"RIBSHACK" sign**, so probably not Thunder Gun (third-party). Do not use.
- /images/branding/logo-primary.png (156x92) is too small except as a small mark. The banner has baked-in text.

Expected Pexels need: little. Maybe one charcoal/coal texture or video for motion (search Pexels for "grill flames ribs" video), plus Guinness pour if a pub video slot exists.

## Gaps / open questions for the owner
- Owner and founder names, and why it is called "Thunder Gun" and "Majuba" (not found anywhere).
- Which hours are current (displayed table vs JSON-LD vs Eat Out's Sunday 19:30).
- Exact booking cut-off rules.
- Whether the flame/grill and plated studio shots are their own or licensed stock.
- Plans for the 60th anniversary in 2028 (events, a commemorative menu?).
- Functions, private hire, kids' facilities, parking, payment methods: unknown.
- Third-party pages (winemag.co.za, 2summers.net, eatout.co.za) were not reachable from this session's network; facts from them come from search snippets only.

## Sources
- https://thundergun.co.za (HTML, /assets/index-TSU1Q4fl.js, /assets/index-D597PuYd.css, /data/menu.json)
- https://www.dineplan.com/restaurants/thundergun-steak-house (snippets: "Famous for its secret basting sauce and generous portions", hours)
- https://winemag.co.za/food/restaurant-review/thundergun/ (snippets: address & Lewisham Rd, founded 1968, no ribs on the 1968 menu)
- https://neighbourhoodgems.eatout.co.za/restaurants/thunder-gun-steakhouse/ and https://www.eatout.co.za/?p=105426 (snippets)
- https://driveout.safarinow.com/destinations/blackheath/Restaurants/Thunder-Gun-Steakhouse.aspx (restaurant, terrace, Majuba pub, pub lunches, weekend carvery, pensioners' Tuesday)
- https://www.timeout.com/johannesburg/restaurants/best-steak-in-johannesburg (snippet on the pork ribs)
- https://www.timeslive.co.za/sunday-times/lifestyle/food/2011-10-03-best-old-school-steakhouses/ (listed)
- https://2summers.net/2012/04/20/thundergun (blog, listed)
- https://www.pressreader.com/south-africa/9was/20181126/283424897667995 ("THUNDER GUN STEAKHOUSE & PUB", 2018 print feature, not read)

## Score
infoScore: 9/10. The full priced menu, weekly specials, hours, phone, email, booking and delivery links, a long own-voice story
(heritage, pub, community), the original 1968 menu, and about 30 good own photos (food, interiors, pub, signage). Missing: owner names and name origin.

---------------------------------------------------------------------------------------------------
## BUILD PLAN (README step 2) — reference: warpigs.dk
Warpigs pattern, top to bottom: thin top nav (small spaced caps links left, two outlined buttons with icons right),
full-bleed overhead "trays of meat" hero with a big pale western logotype in the middle, a fixed brick-red pill bottom-left
(Gift card), then alternating 50/50 photo + text blocks (bold geometric caps heading, short paragraphs, outlined caps buttons),
one full-width black band with a centred western display headline, paragraph and a wide interior photo, more alternating blocks,
and a black footer: logo + blurb + contacts + socials, an hours table with an open/closed dot, a right column of CTAs.
Motion on warpigs is minimal (Webflow fades); I add: hero slow push-in + logotype letters rising, image reveal (clip-path wipe)
and soft parallax in the split blocks, headline word rise, and a sticky header that turns solid.

Section by section (Thunder Gun content):
1. Header: Menu · Specials · Majuba Pub · Our story · Visit  |  [Order on Mr D] [Book a table] (Dineplan) ; burger menu at mobile.
2. Hero: own photo ribs-plated-1 (rack, salad, chips on a board; portrait crop ribs-plated-2 on phones), logotype "THUNDER GUN"
   in Rye, "Steakhouse & The Majuba Pub · Blackheath · Est. 1968". Fixed pill: "Call 011 678 7224" (replaces Gift card).
3. Split (img L): "Slow-cooked ribs and hand-cut steaks since 1968" — story copy (word of mouth, steady menu, cooked to order).
4. Split (img R): "The finest pint of Guinness in Joburg" — The Majuba Pub ("let's go down to the Gun"), pub lunch. Photo: draught.
5. Dark band (warpigs' black band, here dark saddle-brown): Rye headline "Same Character. More to Love." + heritage paragraph +
   wide dining room photo; second row: the framed 1968 menu and the etched window.
6. Split (img R): "Something's always on the grill" — weekly specials board (Mon carvery R155, Tue pensioners 25% off until 3pm,
   Wed order 200g get 300g, Chuck Wagon carvery Fri-Mon R188.95). Buttons: Book / Call.  Photo: ribs on the flames.
7. Split (img L): "The Chuck Wagon" — carvery details. Photo: saloon dining room (saddle on the red wall).
8. Menu (parchment): tabbed menu (Ribs, Steaks & grill, Mavericks, Big Gun burgers, Starters, Pub lunch, Sweet surrender) with real
   prices from menu.json, "Prices may change" line, image of the plated steak.
9. Split (img R): "Cowboys leave your guns at the bar" — warm hospitality + community roots (partners list). Photo: sign.
10. Photo strip: booths, counter, terrace, hat sign, dessert, cordon bleu (horizontal scroll drift).
11. Footer (dark): logotype + blurb, email/phone/address, socials, hours table with live open/closed dot (Africa/Johannesburg),
    booking rules, Dineplan / Mr D / map buttons; redesign line + photo credits.

Palette (from logo, site CSS and the room): saddle-black #1b110c (replaces warpigs black), parchment #f3efe4 / #e8deb7,
oxblood #632113, brick #c75a43 (accent, pill), brass #c9a66b, bottle green #222f28 (menu tabs / pub). Fonts: Rye (western display,
their own font) for hero + band; Montserrat 700 caps for block headings (warpigs' Gotham role); Instrument Serif italic (their
body face) for small accents; Archivo for body.
Imagery: all 19 slots use Thunder Gun's own photos (graded warm); no Pexels needed (Pexels overhead candidates 4001869,
23744962, 8279981, 4669225 were checked and rejected: other cuisines / not their room). Gunslinger watermark from their site as
a faint decoration.

## BUILD LOG (steps 3-8)
- Imagery: 19 graded crops (warm look) of Thunder Gun's own photos + their gunslinger watermark; media-sources.json maps each to
  https://thundergun.co.za/images/... . No Pexels photos used.
- index.html built; shoot.js rounds: (1) split/band photos left a gap under the image (margin-top % bug) and the mobile hero image
  filled only half the screen -> fixed; (2) hero sub-line wrapped mid-phrase on phones -> nowrap spans; (3) clean: no JS errors,
  no failed requests, no overflow at 1440 or 390; mobile menu and menu tabs tested by click.
- Note: _kit/shoot.js has an invalid regex (/.mp4(?|$)/); I ran a fixed private copy (/\.mp4(\?|$)/) and left the kit untouched.
- Drive version: index-drive.html loads photos from thundergun.co.za, whose firewall intermittently answers image requests with
  HTTP 415 (the same fault behind the broken images on their live site). Added a small retry-on-error script (up to 5 tries with
  a cache-busting query); in tests every image recovered. If the host blocks harder, some photos in the Drive copy may not show;
  the zip version has all photos locally.
- Drive: folder "01 Thunder Gun Steakhouse" https://drive.google.com/drive/folders/1PEcYrV-CZG07Yl_xh1P75k2VvFX6o2_b
  with index.html (index-drive.html, 54.8 KB) and the Google Doc "About this demo". Zip: /home/user/demos/thundergun.zip.
