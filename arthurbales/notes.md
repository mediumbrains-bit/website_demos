# Arthur Bales (Linden): research notes

Stage: BUILT (steps 2-8), 2026-12-06.
Researched 2026-12-06.

## Sources (short keys used below)
- [SITE] arthurbales.co.za home page (curl, 2026-12-06)
- [ABOUT] arthurbales.co.za/about-us
- [CONTACT] arthurbales.co.za/contact-us
- [SALEBLOG] arthurbales.co.za/sale-sale-sale (own blog, 2021 winter sale memories)
- [CLIP] arthurbales.co.za/vintage-newspaper-clippings-part and -part-2 (own blog)
- [TCS] arthurbales.co.za/legal/online-shopping-ts-cs
- [SHOPAPI] arthurbales.co.za/wp-json/wc/store/v1/products (public WooCommerce store API: 1,489 products)
- [MEDIA] arthurbales.co.za/wp-json/wp/v2/media (public media library listing)
- [NC] Maritz, Thorius & Verhoef, "'Your satisfaction, not mere profit is our aim': A traditional English family enterprise and the textile industry - Arthur Bales and Son, from 1902", New Contree No. 58 (Nov 2009), University of Johannesburg. https://newcontree.org.za/index.php/nc/article/download/383/441 (written with the Bales family's cooperation, Bales Family Archive)
- [2S] 2Summers blog, "Knitting in Joburg: Arthur Bales Turns 120", 2 Aug 2022. https://2summers.net/2022/08/02/knitting-in-joburg-arthur-bales-turns-120/
- [LB] "Our Linden" blog (David Batzofin), "Arthur Bales...another Johannesburg icon in Linden", 26 Jul 2017. https://lindenjohannesburg.blogspot.com/2017/07/arthur-balesanother-johannesburg-icon.html
- [IYP] Johannesburg In Your Pocket venue listing. https://www.inyourpocket.com/southafrica/johannesburg/venues/arthur-bales

## Known problems with the current site (for the pitch)
- Hero heading literally reads "welcome to the home of athur bales" (name misspelled) [SITE].
- Big empty hero area; generic Unsplash/Pexels/iStock stock photos throughout [MEDIA]; an "Events" page still full of Lorem ipsum placeholder text (arthurbales.co.za/events).
- Blog posts are dated only "18 Nov"/"23 Nov", no year.
- The rich 120-year history is buried on About Us; the vintage newspaper ads are hidden in blog posts.
- 2027 = 125 years (founded 1902; store opened 10 July 1902 per [NC]). The 125th anniversary is the obvious hook.

## Basics
- Name: Arthur Bales (company: Arthur Bales (Pty) Ltd) [TCS]. Logo line: "Arthur Bales, EST 1902" [SITE logo].
- Kind: haberdashery and drapery: fabric, yarn, haberdashery, crafts; independent, family run [SITE].
- Self-description: "One of South Africa's oldest running haberdasheries. We are a destination point for the creative handcraft community." [SITE]; "specialises in dress fabrics, quilting fabrics, yarns and haberdashery and is one of the largest and oldest store of its kind in the country" [ABOUT]; "custodians of the Haberdasher and Draper trade" [ABOUT].
- Address: 62 4th Avenue, Linden, Johannesburg (contact page: 62 4th Ave, Linden, Randburg, 2104) [SITE][CONTACT][IYP].
- Setting: "a lovely retail strip below a mid-century apartment block on 4th Avenue in Linden", street vendors outside selling books and baskets [2S].
- Phone: 011 888 2401 (tel:+27118882401) [SITE][CONTACT][IYP].
- Email: info@arthurbales.co.za (Cloudflare-obfuscated on site; plain in listings) [IYP via search snippet].
- Hours [SITE footer]: Weekdays 08:30-17:30 (Wednesdays open 09:00); Saturdays 08:30-15:00; selected public holidays 09:00-13:00; Sundays closed. [IYP] matches.
- Social: Facebook https://www.facebook.com/Arthur-Bales-Pty-397880393729762 ; Instagram https://www.instagram.com/arthurbalespty/ [SITE]. (Not opened: behind login.)
- Newsletter sign-up exists ("get notified about sales and new products") [SITE].
- Store has a seating area / "coffee shop" corner where customers page through pattern books and magazines [LB] (2017; current status unknown).

## Online shop
- WooCommerce shop with ~1,489 products [SHOPAPI]; PayGate (DPO) card payments, Visa/Mastercard [SITE].
- Delivery: orders processed in 3-5 working days, courier with tracking number by email; courier cost shown before checkout; South Africa only [TCS]. Returns: non-faulty goods within 30 days for credit if unused [TCS].
- Departments [SITE menu]:
  - Fabric: Designer Cottons, Liberty Fabrics, Hand Block Prints, KOKKA, Wagara, Double Gauze, Jersey, Tulle
  - Haberdashery: Dressmaking Accessories, Gift Sets, Scissors & Cutting Tools, Liberty Sewing Patterns
  - Yarn: Knitting & Crochet Accessories, Needles & Hooks, Yarns, Patterns & Books, Bags & Cases, Pom Pom Makers
  - Crafts & Hobbies: Embroidery Thread, Embroidery Kit with Hoop, Counted Cross Stitch, Needlecraft Fabrics, Creative Tools, Needle Felting, Looms, Punch Needle Art, Puzzles
  - Gift Department: Gifts, Gift Sets, Vouchers (gift cards), Christmas
- Brands seen [SHOPAPI]: Liberty Fabrics, Kaffe Fassett Collective "Classics" (PWPJ/PWGP codes), KOKKA (nani IRO, yui, Keshiki), Rowan, Stylecraft, King Cole, Anchor, DMC, Elle Yarns.
- Real prices from the shop API (rands, incl.; fine to quote as "from"):
  - Liberty Tana Lawn prints (Tumbling Posies, Mamie, Chelsea Flower, etc.): R359.00; Tumbling Daisy R99.00 (likely remnant/smaller unit); Liberty Wide Width (e.g. Peacock Dance): R599.00
  - Kaffe Fassett Classics cottons (Bouffant, Spot, Echo Stripe...): R299.00
  - KOKKA nani IRO cotton double gauze: R329.99; nani IRO cotton-silk twill R499.99; Keshiki cotton twill R299.99; Mimosa ripple seersucker R199.99; Retro Charm Strawberries cotton oxford R359.99
  - Stylecraft Cotton Twist DK R129.99; Anchor Baby Pure Cotton R69.99; King Cole Tinsel Chunky R69.99; DMC Eco Vita raffia R129.00; Elle Yarns Charity Trio R29.99, Aura/Panache R39.99
  - DMC Mouliné stranded cotton R15.00
  - Unit (per metre vs per piece) not stated in the API data; Liberty product text gives width 112cm, 100% cotton. Treat fabric prices as "from R..." without unit or say "per unit as listed online". Prices change: verify at build time.
- Free download: Rowan Handknit Cotton crochet "Shopping Bag" pattern (bag 38x38cm, 11cm motifs, 4mm hook) (arthurbales.co.za/free-downloadable-resources).
- Own blog has an interview with Anna Hull (Rowan Technical Design Coordinator) on pattern design ("Passionate about good design").

## Sales calendar (from their own sale banners in [MEDIA], 2026)
- Pre-Sale Week 19-24 January: 20% off purchases over R250.
- Summer Sale 26 January - 7 February: "All Yarns & Fabrics reduced".
- Presale Week 20-25 July 2026: 20% off purchases over R250.
- Winter Sale 27 July - 8 August 2026, extended until 15 August.
- "A couple of big, end-of-season sales each year" [2S]. Winter sale is a family tradition: queues on day one, pamphlets folded and posted by the kids, Braamfontein lunchtime shift with "Granny Bales" [SALEBLOG]. 2020 was the first sale cancelled in "nearly 120 year history" (Covid) [SALEBLOG].
- 120th anniversary (Aug 2022): month-long sale, weekly specials, including "Penny Week" priced in pennies and shillings [2S].

## History (with sources; note conflicts)
- Name: "There is no coincidence that the Family name Bales shares the same name as a 'bale of wool'." [ABOUT]. Bales family associated with wool and textiles in Norfolk "since Norman days" [LB quoting older site].
- Arthur Bales I, draper from Norwich, England (five-year drapery apprenticeship), arrived Cape Town 1893 [NC]; worked in drapery stores in the Eastern Cape, managed one in Whittlesea, where he met his wife Edith [NC].
- During the South African (Boer) War 1899-1902 he lived in Kimberley and worked as a photographer, photographing the siege era; savings funded the shop; photos still in the Bales Family Archive [NC]. ([2S]: "initially worked as a traveling photographer".)
- 10 July 1902: Arthur Bales Drapery and Outfitting Store opened in Braamfontein, corner of De Korte and De Beer Streets [NC][ABOUT]. Sold imported clothing, curtains and linen, a fitting/alteration service, imported Christmas gifts [NC]. The corner became known as "Bales' Corner" [NC] (also on the vintage ads: "Bales' Stores, Bales' Corner, Braamfontein").
- Branches in La Rochelle and Doornfontein [NC][ABOUT].
- 1904 Bales Calendar: "The leading house for general, fancy ... and furnishing drapery." [NC]. Early ads: "look into our window" [NC]; Christmas Bazaar with tickets; own calendars, in-house magazine, coupons [NC].
- 1922 (early 1920s per [ABOUT]): flagship moved to corner of De Korte and Biccard Streets, "The Daylight Store" (built so no artificial light was needed) [NC]; that address for about 70 years [ABOUT].
- Arthur Bales I died 1927 [NC] ("late 1920s" [ABOUT]); widow Edith and daughter Dorothy ran the store; son Arthur Haylock Bales II did his drapery apprenticeship in Norwich and London and joined in the 1930s [NC][ABOUT][LB].
- 1969: Linden store at 4th Avenue opened by Arthur John Bales III [NC][ABOUT][2S]. CONFLICT: [NC] also says a first Linden clothing shop opened in 1948; [LB] says "mid-60s". Use 1969 (the business's own site).
- Mid-1990s: Braamfontein branch closed after 90+ years; Linden became the flagship [ABOUT][LB][2S]. Focus moved from clothing to fabrics, needlecraft, patterns and yarn [NC]. Also bought a small school-uniform supplier across the road in Linden (Laerskool Louw Geldenhuys, Hoërskool Linden) [NC] (2009; current status unknown).
- Arthur Bales II died 2002 [NC].
- Family in 2009: Arthur John Bales III, wife Gaynor, children Gina, Jonathan (IV) and Nicci [NC]. Now "actively managed by two members of the fourth generation" [ABOUT] (names not stated on the site; do not guess which two).
- Some customers loyal for over 60 years [ABOUT].
- Staff: Natalia Valentin, consultant in her 90s who designs samples and helps knitters (2022) [2S]. Do not feature by name without consent; at most a general "consultants who knit".
- Covid: Arthur Bales acted as an essential service provider during lockdown [2S, citing the Bales Bulletin].
- Bales Bulletin: an in-store newsletter with the brand's history, old photos and vintage ads (Aug 2022) [2S].
- 125 years: 10 July 2027.
- Generation numbering differs between sources ([ABOUT] calls Arthur John the "third generation"; [LB] calls Arthur Haylock the "second"); both are consistent if Arthur I = gen 1. Fine.

## Quotes usable (attributed, real)
- "We simply love what we do and hope to inspire you to create something beautiful." [SITE]
- "Our online store now alive and knitting" [ABOUT]
- "Our Braamfontein branch may have closed years ago, posted pamphlets a thing of the past. But the winter sales will carry on. We are here to stay." [SALEBLOG]
- "Your satisfaction, not mere profit is our aim" (title of [NC], apparently an old Bales slogan; attribute carefully or skip)
- "The leading house for general, fancy ... and furnishing drapery." 1904 Bales Calendar [NC]
- Press line: "My favorite yarn and fabric shop" [2S]. "Even today the Linden shop has a pleasant, old-timey feel to it." [2S]
- No star ratings or review counts gathered; none to be invented.

## Brand notes
- Logo: royal blue (#103593 measured; site uses #1a3282 and #485b9a, #6a7aad tints) brush-script wordmark "Arthur Bales" with small "EST 1902" under the B. File: https://arthurbales.co.za/wp-content/uploads/logo.png (982x280, transparent). Favicon: cropped-Arthur-Bales-favicon6.
- Sale banners pair the blue script with tomato red (#e0352b-ish), gingham, daisies, autumn leaves.
- Site fonts: Merriweather / Merriweather Sans, Dancing Script.
- Mood: heritage draper (1900s newspaper ads, "Bales' Corner", the Daylight Store), colourful fabric bolts, Liberty florals, old-timey shop. Palette idea: Bales royal blue + cream newsprint + one warm red, with fabric prints for colour.

## Own imagery (looked at every candidate)
Usable, business's own (archive):
1. https://arthurbales.co.za/wp-content/uploads/get-a-look-in-at-clearance-sale-001-scaled.jpg (1861x2560) - early 1900s newspaper ad "Get a look in at... Bales' Clearance Sale", Bales' Stores, Bales' Corner, Braamfontein. Great for history section.
2. https://arthurbales.co.za/wp-content/uploads/get-a-look-in-at-clearance-sale-detail-001-scaled.jpg (2560x2325) - detail crop: Edwardian shoppers illustration "Coming from... Bales' Sale, See Windows!". Strong hero/heritage image.
3. https://arthurbales.co.za/wp-content/uploads/jaarlikse-winter-verkoping-1978-pg-1-001-scaled.jpg (1861x2560) - 1978 Afrikaans winter sale pamphlet ("Jaarlikse Winter Verkoping", Biccard Straat Braamfontein + Vierdelaan 62 Linden, prices R3.99). Lovely, red/black.
4. https://arthurbales.co.za/wp-content/uploads/newspaper-ads-mix-001-scaled.jpg (1861x2560) - collage of old ads "Sale Ahoy!", "Arthur Bales, Bales' Corner", "Bales Stores", Seasonable News. Good texture/collage.
5. https://arthurbales.co.za/wp-content/uploads/logo.png - logo (for header/footer, not a photo).
Usable as product tiles (supplier product shots, sold by them, small ~500px; fine at card size, not heroes):
6. https://arthurbales.co.za/wp-content/uploads/04775954A.jpg Liberty Wildflower Field (light blue floral) - no watermark, good.
7. https://arthurbales.co.za/wp-content/uploads/04775602X.jpg Liberty Tumbling Daisy (pink) - clean.
8. https://arthurbales.co.za/wp-content/uploads/PWPJ061.BLUE_.jpg Kaffe Fassett Bouffant (blue floral) - has ruler strip at bottom, crop.
9. https://arthurbales.co.za/wp-content/uploads/YK-36010-2A.jpg KOKKA Retro Charm Strawberries.
10. https://arthurbales.co.za/wp-content/uploads/EGX-11430-1.jpg nani IRO Waterfall double gauze (draped lengths, photographic).
11. https://arthurbales.co.za/wp-content/uploads/EKX-4810-1.jpg Keshiki twill (lifestyle: garments on rail).
12. https://arthurbales.co.za/wp-content/uploads/110.jpg DMC Mouliné skeins on embroidery (photographic).
13. https://arthurbales.co.za/wp-content/uploads/232.jpg Stylecraft Cotton Twist DK ball (on white).
14. https://arthurbales.co.za/wp-content/uploads/Be_Inspired_Block.png (465x503) - Rowan cable-knit swatches with yarn and pattern sketches (likely Rowan press image).
15. https://arthurbales.co.za/wp-content/uploads/Knitting-Needles.jpg (1200x640) - knitting needles on grey; origin unclear, OK as filler.
Rejected: Liberty swatches with "LIBERTY FABRICS" watermark (01667313.jpg, 0166W68201A.jpg and most 01667xxx); text-baked sale banners (banner-1-scaled.webp, design-01jjk7n94e-*.jpg); the many unsplash-/pexels-/istockphoto- files in the media library (third-party stock); Mannequins.jpg, sale.jpg (stock cut-outs); payment logos.
Not usable (third-party copyright, store interior): 2Summers photos (window display, interior, fabric counter, yarn walls, old signage) and Our Linden blog photos. They show the shop has strong visuals: someone should ask the owners for real interior shots.
Raw downloads: /home/user/demos/arthurbales/media/.raw/

=> Own usable photographs of the actual store: 0. Own usable images: 4 archival ads + logo, plus ~9 product shots.
Pexels fill needed for: hero/atmosphere (fabric bolts on shelves, yarn wall, haberdashery buttons/ribbons, tape measure, hands knitting, scissors cutting fabric), Linden street feel.

## Gaps / open questions for the owner
- No real photos of the Linden shop, shopfront, staff or family (biggest gap).
- Which two fourth-generation family members run it today (names, roles)?
- Is the seating/coffee corner still there? Workshops/classes? (Events page is placeholder.)
- Fabric prices per metre? Delivery fees, click-and-collect option?
- Any 125th-anniversary plans for July/August 2027?
- Permission to show the Bales Family Archive (Arthur I's Boer War photographs, the Daylight Store photo, 1904 calendar, 1969 Christmas catalogue).
- Parking, accessibility.

## infoScore: 8/10
Very rich story (dated history, places, people, 1904 calendar line, Daylight Store, Bales' Corner, sale traditions, academic article), full contact/hours, real product range and prices, sale calendar, delivery terms, real archival ad imagery. Held back by zero own photos of the store/people.

## Build plan (README step 2): reference = Bresca (brescadc.com)
Bresca's page: thin dark top bar (address + phone), solid gold nav bar with a letter-spaced wordmark, links and a dark
"Reservations" button; full-bleed hero gallery (slick fade carousel, 9 slides, arrows, pause control); a navy hours band
("Dine In" times, centred, small); then alternating 50/50 split blocks: navy panel with centred uppercase Raleway title,
short paragraph and a small gold button, beside a gold panel holding a framed photo (photo inset ~22px); full-bleed
photos between some blocks; a seasonal popup (navy card, italic sub-line, price, link, photo); footer = gold band with
round social icons left and small uppercase links right, then a navy "powered by" line. Type: Raleway throughout
(uppercase titles, generous letter-spacing on nav/buttons), Miriam Libre secondary.

Arthur Bales version, section by section:
1. Top bar (deep navy): "62 4th Avenue, Linden, Johannesburg" + tel 011 888 2401.
2. Nav bar: cream (newsprint) bar instead of gold, the real blue script logo (as a CSS mask, so it can be recoloured),
   uppercase spaced links (Our Story, Fabric, Yarn, Shop Online, Sales, Visit) and a blue "Shop online" button. Sticky.
   Mobile: burger + full-screen blue drawer.
3. Hero gallery: 5 full-bleed slides cross-fading (the Bales' Sale newspaper ad detail first, then Pexels spools/buttons,
   yarn, thread rail, knitting), prev/next arrows, pause button, slide counter, slow Ken Burns. A small cream caption card
   (EST 1902 line + "Fabric, yarn and haberdashery on 4th Avenue, Linden").
4. Hours band (navy): Weekdays 08:30-17:30 (Wed from 09:00), Sat 08:30-15:00, selected public holidays 09:00-13:00,
   Sun closed.
5. Split block OUR STORY (blue panel left / red frame right: 1900s "Bales' Clearance Sale" ad).
6. Full-bleed band: folded fabrics (Pexels).
7. Split block FABRIC (red frame left: cutting floral fabric (Pexels) / blue panel right: departments + "from" prices).
8. Split block YARN (blue left / frame right: yarn basket (Pexels)): brands, needles, the free Rowan bag pattern.
9. Full-bleed band: hands knitting (Pexels).
10. Split block SHOP ONLINE (frame left: 2x2 grid of four real product swatches from their shop / blue right): ~1,500
    products, PayGate cards, 3-5 working days courier with tracking, SA only, 30-day credit returns.
11. Split block THE SALES (blue left / frame right: 1978 "Jaarlikse Winter Verkoping" pamphlet): summer + winter sale,
    pre-sale week 20% off over R250 (2026 dates as the pattern), family memories quote.
12. Split block 125 YEARS (frame left: newspaper ads collage / blue right): short dated timeline 1893-2027.
13. Visit block (blue left: address, phone, email, socials / framed Google map right).
14. Seasonal card (Bresca's popup, made non-blocking): slides in bottom-right after a few seconds, "125 years on
    10 July 2027", dismissible, remembered per session.
15. Footer: red band with round Facebook/Instagram icons + small links; navy bottom line with concept + photo credits.
Palette: Bales blue #103593 (panels), deep navy #0a1a4f (top bar, hours band, bottom line), cream newsprint #f4eddc,
warm red #c9372a (frames, buttons; stands in for Bresca's gold). Fonts: Raleway (Bresca) for titles/nav/body +
Merriweather italic (the business's current site font) for sub-lines and quotes.
Motion: hero cross-fade + zoom, blocks fade/slide in on scroll, framed photos ease-zoom on hover and drift slightly
(parallax) inside their frames, band photos parallax, sticky header shrinks. All off with prefers-reduced-motion.

## Imagery used (README step 3), graded "neutral" with grade.py except the four swatches (resized only, true colour)
- hero-ad, story-ad, sale-1978, years-ads: Arthur Bales' own archive scans (their site, wp-content/uploads).
- sw-wildflower, sw-daisy, sw-bouffant, sw-strawberry: product photos from arthurbales.co.za shop (Liberty, Kaffe
  Fassett, KOKKA lines they sell).
- Pexels: hero-spools 1855203, hero-yarn 7612424, hero-threads 3769010, hero-knit 19479498, fabric-cut 8527511,
  yarn-basket 2070676, band-fabric 365066, band-knit 11232170.
- Logo: arthurbales.co.za/wp-content/uploads/logo.png (blue on white, not transparent), turned into an alpha mask
  inlined as a data URI.

## Build log (steps 4-7)
- index.html built from a macro source (scratchpad build.py, same approach as radium). Single file, inline CSS/JS,
  Google Fonts only (Raleway + Merriweather italic). Logo inlined as a 8 KB alpha-mask PNG data URI.
- Tested with shoot.js (a copy with its mp4 regex fixed: the kit's shoot.js has `/.mp4(?|$)/`, an invalid regex in
  Node 22; the kit file itself was left unchanged). Rounds: (1) frames invisible (clip-path reveal on the observed
  element) -> reveal the frame's contents instead; price rows overflowing at 390 -> stack on phones; (2) img inset
  bug zoomed framed photos and bands -> fixed; swatch tiles not filling -> fixed; (3) hero credit legibility, arrow
  contrast on the pale newspaper slide, red-on-blue "2027" contrast; swatches set to eager load. Final: no JS errors,
  no failed requests, no horizontal overflow at 1440 or 390.
- index-drive.html made with drive_version.py (all 16 media names mapped) and tested the same way: clean.
- Copy decisions: prices are quoted only as listed in the shop API (Dec 2026); sale dates shown are the 2026 ones,
  labelled 2026, with 2027 dates "by email". The 1948 Linden date and staff names are left out (conflicting/consent).
  The seasonal card says only what is certain: opened 10 July 1902, 125 years in 2027.
- Drive (step 8): folder "08 Arthur Bales" https://drive.google.com/drive/folders/1oyluwHiqkzudSFBUN3bELezNGswOT2gV
  index.html (45,980 bytes, matches index-drive.html) and the "About this demo" Google Doc.
  index-drive.html was slimmed before upload: inlined logo mask replaced by the remote logo.png (multiply blend on cream,
  inverted + screen blend on the red footer and blue drawer), srcsets reduced to one large src, comments stripped.
  Re-tested with shoot.js: no errors, no failed requests, no overflow.
