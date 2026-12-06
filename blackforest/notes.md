# Black Forest Bakery: research notes

Slug: `blackforest`. Stage: built (index.html, index-drive.html, zip, Drive). Researched 2026-12-06.
Current site: https://www.blackforestbakery.co.za/ (WordPress + Elementor + WooCommerce catalogue, Smart Slider 3 hero).
Note: the site intermittently serves a bot check page ("One moment, please... verifying"); /who-we-supply/ and
/customer-testimonials/ returned only that page. Not bypassed. Testimonials were read from /about/ instead.

Sources key:
- [HOME] https://www.blackforestbakery.co.za/
- [ABOUT] https://www.blackforestbakery.co.za/about/
- [CONTACT] https://www.blackforestbakery.co.za/contact-black-forest-bakery/
- [NEWS] https://www.blackforestbakery.co.za/in-the-news/
- [STORE] https://www.blackforestbakery.co.za/wp-json/wc/store/v1/products (the site's own public product catalogue, 221 products)
- [CSS] the site's Elementor kit CSS (post-21249.css) and Google Fonts links in the homepage
- [WS] web-search result summaries (pages themselves could not be fetched: citizen.co.za, inyourpocket.com,
  pressreader.com, 2summers.net, joburgetc.com all resolve as blocked in this sandbox). Treat [WS] facts as
  secondary; they are paraphrases of those articles/listings.

## Facts

### Identity and contact
- Name: Black Forest Bakery. Tagline in logo: "Crafted with tradition... baked with passion". [HOME, logo image]
- "A family run traditional German bakery for nearly 50 years" (homepage copy). [HOME]
- Shop (factory shop): **102 Juta Street, Braamfontein**, Johannesburg. [HOME, CONTACT]
- Phone: **011 403 0065** / 011 403 4151 (tel:+27114030065, tel:+27114034151). [HOME, CONTACT]
- Email: **info@blackforestbakery.co.za**. [HOME]
- Hours (Braamfontein shop, own site): **Mon-Fri 06:00-14:00, Sat 06:00-12:00** (Sunday not listed, so closed). [HOME footer]
  - Older listings differ (In Your Pocket factory shop: 07:00-16:30, Sat 06:00-12:30) [WS]; use the site's hours.
- Social: Facebook https://www.facebook.com/blackforestbakerysouthafrica/ ; Instagram https://www.instagram.com/blackforestbakerysouthafrica/ ;
  LinkedIn https://www.linkedin.com/company/black-forest-bakery-sa/ [HOME, NEWS]
- Enquiry form on contact page (name, company, email, phone, product interest, comments); "if you would like a quote,
  please do get in touch". [CONTACT]

### Parkmore
- Parkmore branch: **126 11th Street, Parkmore** (Sandton), +27 11 883 1109; described as the northern-suburbs
  off-shoot, a bakery and cafe on Parkmore's main strip, opened 2016. Listed hours: Mon-Fri 07:00-17:30, Sat 07:00-13:30, closed Sun. [WS: In Your Pocket listing 169219v, undated / "more than a year ago"]
- **Not mentioned anywhere on the current official site** (footer, contact page list only Braamfontein). May have
  closed. Open question for the owner. Design: mention Parkmore cautiously ("Parkmore: call ahead") or confirm first.
- The site's photos `shop-4.jpg` (forest-mural wall with espresso machine) and `shop.jpg` (chequered floor, pastry
  counter) look like a cafe interior, possibly Parkmore. Unconfirmed which shop.

### Story / history
- Werner Speer started his apprenticeship in Pforzheim, Black Forest region of Germany, in the mid-1940s just after WWII,
  aged 14. [HOME "Our History"]
- 1970: Werner arrived in South Africa. 1976: Werner and his wife bought **Cafe Echo**, a small coffee shop on
  **Loveday Street**, Johannesburg. [HOME]
- Cafe Echo itself dates from 1935, "opposite the German Club on Loveday Street" (quote attributed to Maike
  Vandereydt-Speer in The Citizen). [WS]
- In the 1980s inner-city demolition notices; moved to Rissik Street, then to Braamfontein in 1998. [WS: Citizen/Joburg ETC]
- Werner Speer (late) credited with bringing San Francisco-style sourdough to South Africa and developing many of the
  rye varieties available locally. [WS: Citizen]
- Managing Director: **Maike Vandereydt-Speer** (spelling per own site; Citizen snippet spells "Maika"). Interviewed by
  Supermarket & Retailer (Issue 12, 2024) on blending traditional German baking with modern innovation, staff training,
  health-conscious products. [NEWS]
- Press: The Citizen, "Braamfontein bakery rises above with handcrafted loaves" (photo: Michel Bega)
  https://citizen.co.za/news/south-africa/braamfontein-bakery-rises-above-with-handcrafted-loaves ; Citizen 2018
  "Forest of heavenly pastries"; Bonisanani - Germany in South Africa video https://www.youtube.com/watch?v=ji7ahY4_QeM ;
  TimesLive 2015 "five of the best Joburg bakeries" listing. [NEWS, WS]
- Named staff in press: counter staffed by "Maisie" for 35+ years (In Your Pocket, undated); baker Themba Ndlovu
  (Citizen). [WS] Use only if confirmed; otherwise avoid names.
- Described as famous for its award-winning rye bread (Wanderlog) [WS]: award not named; do NOT claim an award.

### Operations / services
- Wholesale bakery; "10 trucks leaving for deliveries as early as 4 AM". [ABOUT]
- Classic breads, rolls, Danish and croissants baked each night; special breads (Spelt, Essene, Pure Rye) and cakes
  prepared the day before. [HOME]
- "Our artisan bakers have been with us for years hand crafting all our products"; all-natural ingredients;
  scratch bakers; "century-old traditions"; "German engineering you can taste" (old slider line). [ABOUT, HOME]
- Wholesale customers: German butchery and delis; restaurants and coffee shops; corporate canteens; hotels;
  schools and educational institutions; supermarket deliveries; Spar and PNP Family Store. [HOME]
- Services/range: custom cakes (birthdays, weddings, anniversaries, corporates); custom platters; various breads;
  speciality breads (wheat free, yeast free, seeded, health); catering. [HOME]
- Uber Eats delivery mentioned in one listing. [WS] Unverified.

### Products (from own catalogue [STORE]; NO prices published anywhere, all price fields are 0)
Categories: Bread, Cakes & Tarts, Christmas, Durables & Biscuits, Easter, Laugengebaeck, Morning Goods & Pastries, Rolls, Savouries.
- Rye: Black Forest Rye, Bauernbrot 1.8kg, Kommissbrot, Swiss Rye (large/small), Wholegrain Pure Rye, Pure Rye,
  3 Grain Rye, Linseed Rye, Seeded Rye, Pumpkin Seed Rye, Sunflower Seed & Caraway Rye, Wholewheat Rye, Rye Baguette.
- Wheat-free / special: Spelt (Dinkel), German Spelt, Essene, Health Loaf, Mini Health Loaves, Maize Loaf.
- White & brown: San Francisco Sourdough, Ciabatta, Caraway Bread, Italian in a Tin, Super White/Wholewheat, Baguette, Focaccia.
- Laugengebaeck: Brezel (several sizes), Laugenstangen, Laugen Rolls, Brezel plaited roll, Cheese Brezel, Beer Sticks.
- Rolls: Kaiser, Continental, Seeded Rye, Wheat-free Rye, Bagels, Ciabatta rolls, Panini, Hamburger, Hot Dog.
- Morning goods: croissants (plain, almond, chocolate, cheese), assorted Danish, Berliner jam doughnuts, fresh cream
  doughnut, eclair, Bee Sting slice, scones, muffins, Mini Brioche, Mosbolletjie loaf.
- Cakes: Black Forest Cake (and Black Forest Cake Cups), Sacher Torte, Guglhupf, Apple Strudel, Apple Crumble,
  Baked Cheesecake, Carrot Cake, Red Velvet, Mocca, Hazelnut, Caramel/Chocolate buttercream, Poppy Seed & Nut Striezel,
  Lamingtons, Custard Slice, Bee Sting / Pecan / Strawberry tartlets, Raspberry Tart.
- Savouries: Peppersteak, Cornish and Chicken pies, sausage rolls, vol-au-vent casings, pizza, cheese/bread sticks.
- Christmas: Stollen (Butterstollen/Dresdner, Marzipan, Christstollen 750g, Mohnstollen 675g, Hazelnut, Chocolate 500g),
  Lebkuchen hearts/men/Santa/trees, Gingerbread House (+ DIY kit "Lebkuchenhaus zum Selbermachen"), Zimtsterne,
  Vanillekipferl, Pfeffernuesse, Dominosteine, Spitzkuchen, Basler Laeckerli, Anisplaetzchen, Kokosmakronen,
  Bunter Teller (150g/250g), mince pies, Marzipankartoffeln, Spekulaas gift tins 500g, Christmas hamper.
  Ingredient lines exist for most Christmas items (e.g. Zimtsterne: sugar, egg white, ground almonds, wheat flour, cinnamon).
- Easter: Hot Cross Buns (traditional, cranberry, chocolate), German Easter Bread / Oster Brot, Easter cakes,
  hand-iced bunny biscuits (pre-order).
- Seasonal homepage copy (current, Dec): "It's Beginning to Smell a Lot Like Christmas! The ovens are glowing and the
  aroma of cinnamon, almonds, and festive spice fills the bakery..." [HOME]

### Testimonials (real, published on own /about/ page; may be quoted with attribution)
- Angelique, Head of Retail, German School Pretoria: "...People are absolutely raving about your products."
- Vincent Katzen: "I still thoroughly enjoy your crunchy, crispy crust, flavoursome rye breads, rolls, and delicious pretzels..."
  (also mentions the Dinkel Laib / spelt bread).
- Mr Stef van der Walt, German Chamber of Commerce and Industry NPC: "The Lebkuchen was a perfect addition to our event..."
- James B.: "The pretzel roll thingies disappeared in two seconds..."
- Jade Heylen, Account Manager, Entle Enterprise: "...The team was a real pleasure to deal with."

## Brand notes
- Logo: dark olive-green oval (approx #313A18, the Elementor "secondary" colour) with cream "Black Forest" arched
  serif lettering, large "Bakery" in a soft display serif, gold/amber pretzel emblem with wheat ears, tagline in italic
  script below. Logo file: `2017/11/green-logo.png` (205x188 only: too small, redraw as SVG/text lockup).
- Site colours: olive #313A18, green #467C45 (headings/links), cream #FFF6CD, amber/gold #F1B855 / #FFBC7D, text #333/#666.
  The packaging labels use the same olive oval with gold pretzel. Product photography sits on deep red cloth,
  black and bottle-green backgrounds (Christmas), so a warm palette of olive, cream, gold and a deep red accent fits.
- Fonts used now: Abril Fatface (display), Ubuntu (body), Bilbo Swash Caps (script accent), Playfair Display.
  Mood: old-world German, serif + script. Redesign could use a sturdier serif (e.g. Playfair/Fraunces) plus clean sans.
- Voice: warm, punny ("All you KNEAD to know"), German words used proudly (Laugengebaeck, Brezel, Stollen, Lebkuchen).
- Known problems on current site: blank gaps, clip-art illustrations (`breads-1.png` windmill/bread and `dark-chef.jpg`
  baker-at-oven sketches, also the og:image), Smart Slider labels "header-1"/"header-6" showing as text, slow loading screen.

## Own photos judged usable (all looked at)
Base URL: `https://www.blackforestbakery.co.za/cms/wp-content/uploads/`
Bakery floor / process (best for hero, story, wholesale; 2016 shoot, 1024x683 max, fine for half-width, soft at full-bleed):
- `2017/08/20160719-0108-untitled.jpg` rows of crusty rye loaves on a rack (strong hero/story image)
- `2017/08/20160718-0019-untitled.jpg` floured scored rye boule on steel table
- `2017/08/20160719-0087-untitled-2.jpg` baker's hand piping icing on poppy-seed pastries, racks behind
- `2017/08/20160719-0086-untitled.jpg` two rustic loaves on a board
- `2017/08/20160706-0088-untitled.jpg` two seeded tin loaves
- `2017/08/20160706-0071-untitled.jpg` scored white loaf
- `2017/08/20160719-0090-untitled.jpg`, `20160718-0049-untitled.jpg`, `20160718-0003-untitled.jpg` loaves / Brezeln on boards (235 = pretzels)
- `2017/08/baking-square-1.jpg` (1020x1020) baker loading loaves into the deck oven
- `2017/08/bread-dough-square-1.jpg` (1020) dough in proofing basket, floury hands
- `2017/08/bread-square-1.jpg`, `rolls-square-1.jpg` (1020)
- `2017/08/baking-trays.jpg` (600x788) rack trolley of bread
- `2017/08/baking.jpg` (604x788) hands shaping croissants; `hand-made.jpg` (800x568) hands plaiting Brezel dough
- `2017/08/delivery.jpg` (800x568) crate stamped BLACK FOREST BAKERY (wholesale/delivery section)
- `2017/08/jozi-5.jpg` rye loaves in crate, `jozi-7.jpg` croissants on trays, `jozi-8.jpg` hands rolling dough,
  `jozi-6.jpg` flour sacks: only 300x300, thumbnails/small tiles only.
Shop / cafe interior (small, 253x332; use small or skip): `2017/08/shop-4.jpg` forest mural + espresso machine; `2017/11/shop.jpg` pastry counter.
Studio product shots (1024-1200px, consistent dark/red cloth sets; ideal for menu grid and seasonal section):
- Bread: `2017/11/Schwarzwalder_1.jpg` (scored rye on black, 807x768), `2017/08/Bread.jpg` (1024x1434 portrait), `2017/11/Assorted-Rye-Bread.jpg`,
  `2017/11/Kommissbrot.jpg`, `2017/11/Seeded-Rye-Bread.jpg`, `2017/11/Health-Loaf.jpg`, `2017/11/Sliced-Whole-Wheat-Bread.jpg`, `2017/11/Ciabatta.jpg`, `2017/11/Assorted-Rolls.jpg`
- Laugengebaeck: `2017/08/Laugengeback.jpg` (1024x1434), `2017/11/Laugenstangen.jpg`, `2017/11/Laugen-Rolls.jpg`, `2017/11/Brezel-platted-roll.jpg`, `2017/11/Cheese-Bretzel.jpg`
- Pastry: `2017/11/Croissants-Almond-Chocolat.jpg`, `2017/11/Cheese-Croissant.jpg`, `2017/11/Croissants-Almond-plain.jpg`, `2017/11/Danish.jpg`, `2017/11/Fresh-Cream-Doughnut.jpg`
- Cakes: `2017/11/Black-Forest-Cake_m_Label.jpg`, `2025/10/Black-Forest-Cup.jpg` (and `2017/08/Black-Forest-Cup.jpg` 1024x1344), `2017/11/Sacher-Cake.jpg`,
  `2017/11/Apple-Strudel-1.jpg`, `2017/11/Apple-Crumble.jpg`, `2017/11/Raspberry-Tart.jpg`, `2017/11/Strawberry-Tartlets.jpg`, `2017/11/Hazelnut-Cake.jpg`, `2017/11/Chocolate-Buttercreme-cake.jpg`, `2025/10/Caramel-Buttercream-Cake.jpg`
- Savouries: `2017/08/Savouries.jpg` (pie on gingham, 1024x1434)
- Christmas: `2017/08/Christmas_1.jpg` (Lebkuchen tree in bag, 1024x1434), `2017/11/Dresdner-Stollen-Slices.jpg`, `2017/11/Mohn_Stollen_750kg.jpg`, `2017/11/Hazellnut-Stollen.jpg`,
  `2017/11/Vanillekipferl.jpg`, `2017/11/Schoko-Lebkuchen.jpg`, `2017/11/Gingernread_Heart_Cherry.jpg`, `2017/11/Gingerbread-House.jpg` (has baked-in text, crop),
  `2017/11/marzipan-potatoes.jpg`, `2017/11/Stollen_Sizes.jpg` (2400x1829, has size labels)
- Easter: `2025/04/Easter-Bread-packaged.jpg`, `2026/03/Oster-brot.png`
Skip: `breads-1.png`, `dark-chef.jpg` (clip-art), logo files (tiny), `small-shelves.jpg` (blurry, 535x332),
`Christmas biscuits` shots with baked-in "SPECIAL ORDER"/"build yourself" text, birthday cakes with personal names
(e.g. "Herzlichen Glueckwunsch 90 Hermine", "Happy Birthday Tiny") since they show private customers' names.
Total clearly usable own photos: about 60 (roughly 20 process/bakery-floor, 40 studio product shots).
Some downloads hit the bot-check page (Cakes.jpg, Danish.jpg, logo jpg, Citizen article image, a few product shots); retry later, do not bypass.

## Gaps / open questions
- Parkmore branch: still open? Hours? Not on own site; only an undated listing.
- No prices anywhere (catalogue prices are 0): design "Call or email for today's prices / wholesale quote".
- No published ordering cut-offs for custom cakes or Christmas pre-orders.
- Sunday trading not stated (assume closed).
- Exact founding framing: "nearly 50 years" (since 1976) vs Cafe Echo 1935. Use "since 1976" with the Cafe Echo /
  Loveday Street story; mention 1935 only as Cafe Echo's origin, attributed.
- No high-res shopfront or team portraits; no video of their own (YouTube Bonisanani feature exists, third-party).
- Rye "award" unnamed: do not claim.

## Score
infoScore: 8/10. Strong real story (Pforzheim apprenticeship, Cafe Echo, Loveday St -> Braamfontein), full product
catalogue with German names and ingredients, contact, hours, wholesale customer types, five real testimonials, press,
and ~60 own photos. Missing: prices, confirmed Parkmore details, high-res shop/team imagery.


## Plan and build (2026-12-06)
Reference: The Salad Project food page (saladproject.co.uk/food). Section by section:
1. Floating pill nav (logo + 4 links) left, small pill right (EN|FR there -> phone | email here). Mobile: full-width pill + Menu, olive drawer.
2. Full-bleed macro hero with one centred line + one button -> close-up of a cut rye loaf (Pexels 11513152), the logo tagline
   "Crafted with tradition, baked with passion." as the line, gold "See what's baking".
3. Split intro: statement bottom-left with a small outline triangle + outline button; tall stacked photos right ->
   own bakery-floor photos (rye rack, piping icing on poppy seed pastries).
4. Product browser (the core pattern): category radios, 3-col blurred thumbnails (sharp when active/hover), large product shot,
   name + buttons, dark panel with ingredient chips and big figures. Here: 6 categories (Christmas default, "in season"),
   45 products with the bakery's own studio shots. Panel shows "/ Ingredients" (only where the bakery's catalogue publishes
   them: the Christmas range) or "/ Also in the range" (real sibling products from the catalogue), and big figures only for
   real weights (Bauernbrot 1.8 kg, Christstollen 750 g, Mohnstollen 675 g). No prices: "No prices online, call ...".
5. Full-bleed statement with text bottom-left -> Pexels video 11265881 (hands in flour), "Baked overnight. On the road by four."
   (overnight baking and 10 trucks from 4am, both from the bakery's own site).
6. Added in the same vocabulary: Story (split, sticky photo stack + timeline), Wholesale (olive band with chips for
   customers and services, photos, the five real testimonials from /about/ in a snap row).
7. Centred question block ("Got a question?" pattern) -> "Need a cake, a platter or today's bread?" + call/email, then shop, hours, contact.
8. Green footer: link columns, right column form (newsletter on the reference) -> quote request that composes an email.
Palette: cream #F2ECDD, olive #313A18 (logo), gold #F1B855 (site amber / pretzel), deep red #7C1E19 (Christmas cloth).
Fonts: Fraunces (headings, nod to the logo serif), Hanken Grotesk (text and tracked caps labels like the reference).
Motion: hero scale-in, masked word reveals, clip reveals on photos, crossfading product stage, blurred-thumb focus, video plays only on screen; reduced-motion respected.
Media: 45 products x (main 0.85 crop + square thumb) + 8 section photos graded "warm" with grade.py; hero from Pexels; video via video.sh.
Note: _kit/shoot.js had an invalid regex (/.mp4(?|$)/); a fixed copy was used from the scratchpad. The kit file was not changed.
Drive poster for the video uses the bakery's own bread-dough photo (Pexels video posters are not served at a stable URL).
Drive: folder "03 Black Forest Bakery" https://drive.google.com/drive/folders/1zPntxyPHPCt7E1JIXGNEIPe8n1jwjSod
(index.html = compacted index-drive.html, 68 KB: thumbnail URLs are expanded by a small script to keep the upload small; "About this demo" Google Doc).
