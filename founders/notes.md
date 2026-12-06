# Founders Restaurant & Grill (Florida North, Roodepoort): research notes

Stage: RESEARCH ONLY (README step 1 + imagery hunt). Researched 2026-12-06.

## HEADLINE FINDING: the business appears to be permanently closed
- Wanderlog (Google Places data embedded in page JSON, fetched directly):
  `"businessStatus":"CLOSED_PERMANENTLY"`, `"permanentlyClosed":true`.
  Source: https://extensionembed.wanderlog.com/place/details/2802737
- Google review quoted there (dated around Dec 2020): "It is just sad that they will be closing on the 31st of December."
  Review dated 2022-03-08: "This is not Founder's Grill anymore, but now Jolly Rodgers ... I am delighted that a restaurant is open again in the same spot."
- The Citizen headline "West Rand's famous Founders Restaurant & Grill closes down" (search snippet only; page host blocked):
  December was its last month after 35 years; Covid-19 had "a devastating effect on Founders and its bar, Bellows Pub";
  owners Faye and Michael called it "an extremely difficult and heart-breaking decision".
  https://www.citizen.co.za/news/south-africa/west-rands-famous-founders-restaurant-grill-closes-down
- Eat Out venue page (snippet): "Unfortunately Founder's Grill has closed." https://eatout.co.za/?p=118184
- Inference: closed 31 December 2020 (35th birthday was in 2019; closure review dated 2020-12-22). The site now trades as "Jolly Rodgers" (unverified, one Google review).
- This explains "no website" (foundersgrill.co.za does not resolve). **Recommend the orchestrator/user decide whether to drop this business from the demo list**, since a redesign pitch to a closed restaurant has no recipient. If kept, it could only be a "tribute/what it was" concept, and phone/hours must not be presented as live.

## Facts (with sources)
| Fact | Source |
|---|---|
| Name: Founders Restaurant & Grill (also "Founders Grill", "Founder's Grill") | all listings |
| Address: 4 Gordon Road, Florida North, Roodepoort, Gauteng 1716 (Wanderlog: "Gordon Rd, Florida North, Johannesburg, 1716") | WebSearch snippets (SA Yellow, Lekkeslaap/TravelGround), Wanderlog JSON |
| Opened 1984 in Florida Glen / Florida North on Gordon Road, West Rand | Citizen/Roodepoort Record 2019 snippet; TravelGround/Lekkeslaap snippet |
| Owners from 1994: mother and son Faye and Michael Evlambiou; Faye: they had no restaurant experience when they took over | Roodepoort Record 2019 "Happy birthday to Founders" (snippet) |
| 35th birthday celebrated Aug 2019 | https://www.citizen.co.za/roodepoort-record/news-headlines/2019/08/28/happy-birthday-to-founders-restaurant-grill-busy-birthday-at-founders-grill/ (snippet) |
| Gold, restaurant category, 2015 Rocci/FNB Business of the Year Awards | https://www.citizen.co.za/northcliff-melville-times/news-headlines/2015/11/26/founders-grill-gets-gold/ (snippet) |
| Known for grills and traditional favourites: oxtail, "Founders lamb", L.M. prawns, homemade pies | TravelGround/Lekkeslaap listing (snippet) |
| Owner description on Eat Out: matured, wet-aged beef, LM prawns, Founders lamb, oxtail, fresh line fish | Eat Out venue (snippet) https://www.eatout.co.za/venue/Founders-Grill-Restaurant-Florida/ |
| Bar: Bellows Pub | Citizen closure article (snippet) |
| Second franchise at Cresta Shopping Centre, Randburg (Shop L23 B&C); outside catering division "Dinani Caterers"; Cresta had two private rooms and a function menu | TravelGround snippet; Cvent listing snippet |
| Phone: 011 672 3975 (+27 11 672 3975) | Wanderlog JSON; listings |
| Email: info@foundersgrill.co.za (domain dead) | listings via search |
| Hours (old Eat Out): Mon-Fri 12:00-22:00 (outdated) | Eat Out snippet |
| Category: steak house, price level $$ ("affordable") | Wanderlog JSON |
| Google rating 4.4 from 1,045 reviews (Tripadvisor-type 4.0/134) | Wanderlog (third-party; do not use as a testimonial) |
| Review themes: tomahawk steak recommended ("book in advance"), stir-fry missed, warm atmosphere, friendly staff, parking/exit onto busy road awkward | Wanderlog-embedded Google reviews 2019-2022 |

## Brand notes
- No logo, colours or fonts found (own site gone; web.archive.org unreachable from this session; Facebook behind login).
- Mood from sources: family-run West Rand steakhouse, traditional/home-style cooking, pub attached, long local history (1984), award winner. Would suit warm wood/ember tones, a classic serif, "since 1984" heritage cue. All of this would be an assumption, not their real identity.

## Own photos judged usable
- **None (0).** The business site is gone; Eat Out, Citizen, SA Yellow, Lekkeslaap/TravelGround and Cvent are blocked in this session (DNS not allowed or 403/429 bot checks); Wanderlog exposes no photo URLs; Facebook/Instagram are login-walled.
- Any build would be 100% Pexels stand-ins.

## Gaps
- Confirmation of closure date from the full Citizen article (host www.citizen.co.za not allowed in this session's network).
- Logo, colours, interior/food photos, full menu, prices, current hours (moot if closed).
- Whether Jolly Rodgers is a successor under the same owners (no evidence it is).
- Blocked hosts that would need allowing to dig further: www.eatout.co.za, eatout.co.za, www.citizen.co.za, sayellow.com, web.archive.org; lekkeslaap/travelground return 403, cvent returns a 429 bot check (not to be bypassed).

## infoScore: 3/10
Decent history facts (1984, owners, award, signature dishes, address, phone) but the business is closed, has no own photos, no brand assets, no menu/prices, and live contact details would mislead.

---
# BUILD (steps 2-8), 2026-12-06

## Decision
Built as a farewell/tribute concept, as the task asked, because the restaurant appears closed (see headline finding). The page presents nothing as live: no booking, no phone link, no hours. The phone (011 672 3975) is deliberately left off the page so nobody calls a number that may now belong to someone else; the address appears only as "1984 to 2020" history.
Recommendation stands: consider dropping Founders from the pitch list (no one to pitch to).

## Reference study: sliders.dk/en
Whole page = a closed burger restaurant's goodbye: dark scratched/textured ground, small gold brush logotype centred at top, a centred sans heading ("Thanks for 12 fantastic years"), a centred letter in short paragraphs with bold lead-ins ("To our guests:", "To our staff:"), a lone bold "Thank you.", then one big framed food spread with "TAK." over a central panel, then a black footer. Montserrat/BentonSans, no motion (static UIkit page).

## Plan as built (section by section)
| Reference pattern | Founders version |
|---|---|
| Textured dark ground | Fixed, darkened, warm-graded dark plank photo (Pexels 3705687) under a radial vignette |
| Gold logotype, centred | Typeset wordmark "FOUNDERS" in Cormorant caps with a brass gradient + "Restaurant & Grill" rule line (no real logo found) |
| Centred sans heading | "Thank you for 35 years" (Montserrat 600) + italic brass sub-line "Gordon Road, Florida North · 1984 to 2020" |
| Letter with bold lead-ins | Third-person tribute (not words put in the owners' mouths). Lead-ins: 1984 / From 1994 / In the kitchen / At the bar / Beyond Gordon Road / 2015 / August 2019, then "To the guests:" / "To the staff:" and a lone "Thank you." The only direct quote is the owners' documented phrase from The Citizen. |
| Big food collage with "TAK." over centre panel | 4x3 CSS grid collage (2-col on mobile) of 7 dishes Founders was known for, centre panel of planks with "Thank you." and "1984 · 2020"; captions name the dish on hover (always visible on mobile) |
| Black footer | Address as history, "Redesign concept, not the official site", closure note, photo credit |
Added motion (light, since the reference has none): logotype fade-in, letter paragraphs fade up on scroll, collage tiles stagger in, "Thank you." rises through a padded clip mask, slow zoom on tile hover. All off under prefers-reduced-motion.
Palette: char #0d0b0a, ink #ece6dc, brass #c9a25a / #e2c07c, ember #c0592f (rules). Fonts: Cormorant + Montserrat (Google Fonts). Look: warm grade.

## Imagery (all Pexels stand-ins; no own photos exist online that this session could reach)
| slot | Pexels id | note |
|---|---|---|
| bg-planks (ground + thank-you panel) | 3705687 | dark planks |
| tomahawk | 27772885 | tomahawk on board (reviews recommend the tomahawk) |
| sliced-steak | 8694617 | "wet-aged beef" |
| prawns | 8694616 | cropped wide at the bottom to remove a beer label |
| pints | 1267151 | cropped to the unbranded pint (other glass has a brand) |
| lamb | 15813481 | "Founders lamb" |
| pie | 7368042 | "homemade pies" |
| oxtail | 30746554 | Jamaican oxtail and rice, stands in for oxtail |
Rejected: 1031780 (market stall), 12339070 (branded mug), 34822475 (not oxtail), 5836437 (pecan pie), 4669225, 17988080, 5530253, 12932215/28101611 (alt textures).

## Testing
- shoot.js: 1440 and 390, no JS errors, no failed requests, no horizontal overflow. Round 1 bug: collage images did not fill their tiles (picture not stretched) - fixed with `.tile picture{position:absolute;inset:0}`.
- Kit bug found: `_kit/shoot.js` line 14 has an invalid regex `/.mp4(?|$)/` (SyntaxError, script will not start). I did not edit the shared kit; I ran a fixed copy (`/\.mp4(\?|$)/`) from my scratchpad. Someone should fix the kit file.
- index-drive.html: tested the same way (clean). Because Drive uses the uncropped Pexels originals, I appended a small CSS block to index-drive.html that steers object-position for prawns/pints/oxtail/pie and zooms the prawn tile so the beer label stays out. Re-running drive_version.py would drop this block; re-add it if so.

## Open questions for the owner (if ever relevant)
- Did Founders close on 31 Dec 2020 for certain, and is "Jolly Rodgers" at the same site connected to the family?
- Any original photos, logo or menus the family would want on a memorial page?
- Would they want the phone number or the Cresta branch mentioned at all?

## Delivery
- Zip: /home/user/demos/founders.zip (excludes shots/ and media/.raw/)
- Drive folder "13 Founders Restaurant & Grill": https://drive.google.com/drive/folders/14rVqvlGIXIbAQ6AmrABCCG94sTd-OyMY
  - index.html (index-drive.html, 17,015 bytes, text/html): id 1vW_b0t1u3AtyPkN8xWzdqy_mvROfkYcM
  - About this demo (Google Doc): id 14tO_VOKB5qdEp449NYmmlBXiUxaTcmXyA-HAhtOBCxA
