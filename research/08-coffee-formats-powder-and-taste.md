# Coffee formats, powder dosing, and how exact the measuring must be

Finding ids start with "coffee-formats-". Research date: 24 December 2026. "Snippet only" means I saw the figure in a search result but did not open the page. "My estimate" means my own arithmetic, which is shown.

## Short answer

- **Start with liquid coffee concentrate.** It turns "measure coffee" into "press a pump a fixed number of times". It mixes into cold milk far more easily than powder, and it has no clumping problem.
- **The measuring does not need to be very exact.** In the one coffee study I found that bears on this, tasters as a group could not reliably spot coffee that was 15% or 21% stronger. They could spot 28% stronger. That is one study of hot black coffee, so treat it as a guide, not a rule. A sensible design target is within 10% on coffee and within 10% on milk, with the finished drink within about 15% of its intended strength.
- **In plain units:** for a 30 mL shot of concentrate, being 3 mL off is fine. For 2 g of instant powder, being 0.2 g off is fine.
- **Powder is the second test, not the first.** Turn-a-dial instant coffee canisters already exist and drop about 1 g per turn. But powder dose shifts with packing, and moisture makes it cake.
- **Best shortcut of all:** pre-measured units (sticks, peel-top liquid pods, frozen capsules, cubes) remove the measuring problem completely. They swap it for a gripping or opening problem, which is the thing robots are bad at.

## What the evidence says

### 1. How much error can people taste?

- A UC Davis study gave 45 people sets of three coffees and asked which was the odd one out. Finer grinding raised strength by 0.15 to 0.16 percentage points of dissolved coffee (15% and 21% stronger in relative terms). Tasters did **not** reliably notice (18 and 15 correct out of 45, where 15 is pure guessing). That shows no difference was detected, not that none exists. [coffee-formats-01] ([Frost, Ristenpart and Guinard 2019](https://pages.uoregon.edu/chendon/coffee_literature/old_literature/2019%20J.%20Food%20Sci.,%20%20Basket%20geometry%20from%20sensory%20--%20no%20control%20for%20concentration.pdf))
- The smallest gap they did notice was 0.24 percentage points, or 28% stronger. It only just passed the test (P = 0.048), and those two coffees also differed in grind and brew basket, so strength was not the only thing that changed. The authors warn the true limit could be lower, and that little other research exists. [coffee-formats-02] (same paper)
- Trained tasters do better. A later study from the same university used 12 trained panellists and hot drip coffee at 1.00%, 1.25% and 1.50% strength (steps of 20 to 25%). Strength clearly changed their scores for bitter, sour, astringent and others. It did not measure a smallest noticeable step. ([Batali and others 2020, full text](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC7536440/fullTextXML))
- The same paper found that ordinary drip brewing varied a lot by itself. One recipe ranged from 0.65% to 1.0% dissolved coffee between brews. So ordinary machines may already wobble this much. (same paper)
- Sugar needs tighter control than coffee, on some evidence. In cola, a cut from 12.0% to 10.89% sugar (about 9%) was noticed by a panel of 41, while 11.25% (about 6%) was not. [coffee-formats-03] ([Purdue cola study, full text](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC10078465/fullTextXML))
- A different study, with 32 trained tasters and sugar in water, found a much looser limit: 20.5%, rising to 33% when acid was present. ([Sucrose and citric acid study, full text](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC9296459/fullTextXML)) That test started from very weak sugar water, about 0.4% sugar, close to the point where sweetness is barely detectable. A sweet drink is nearer the cola case, so plan for the stricter figure. The cola authors put the limit at about 11% sugar, or roughly 8 to 9% less.
- A student thesis reportedly put the limit for sugar in iced coffee at 13% (snippet only; the page refused to load). ([Penn State thesis](https://honors.libraries.psu.edu/files/final_submissions/10351))
- For milk, people notice fat differences more easily by eye than by taste. ([Journal of Dairy Science 2017, abstract](https://www.ebi.ac.uk/europepmc/webservices/rest/search?query=EXT_ID:28088417&format=json&resultType=core)) I found no study on how much *volume* of milk people notice in coffee.

**What a dosing error does to strength (my estimate).** Take 30 mL concentrate and 150 mL milk. Strength is coffee ÷ (coffee + milk).

| What goes wrong | Strength change |
|---|---|
| Coffee 10% high or low | +8% / −9% |
| Milk 10% low or high | +9% / −8% |
| Coffee 10% high *and* milk 10% low | +18% |
| Coffee 15% high *and* milk 15% low | +28%, the level tasters noticed |
| Coffee 8% high *and* milk 8% low | +14% |
| 9 mL of ice melts (all liquids at 4 °C) | −5% |
| 22 mL of ice melts (liquids at 10 °C) | −11% |

Ice melt here is the heat needed to cool 180 mL to 0 °C, divided by 334 J per gram of ice. The lesson: **the ice and the starting temperature matter as much as the pump.**

### 2. Coffee formats compared

Prices are US prices as shown on the pages opened on 24 December 2026, unless noted. Some are sale prices. Per-cup prices are my division.

| Format | Amount per cup | Price per cup | Sealed life | Opened life | How it behaves in a robot |
|---|---|---|---|---|---|
| Spray-dried or clumped-granule instant | About 2 g (my estimate: 7 oz jar ÷ 100 cups) | $0.09 on sale, $0.11 at the regular $10.79 ([Target, Nescafé Clásico, sale price $9.17](https://www.target.com/p/product/-/A-13481368)) | 24 months, dry, under 25 °C ([supplier](https://www.helenacoffee.vn/agglomerated-instant-coffee-guide/)) | Weeks to months, depends on humidity | Fine powder can bridge and clump; granules flow well |
| Freeze-dried instant | 2 to 4 g ([Nescafé recipe](https://www.nescafe.com/mt/recipes/iced-au-lait)) | Not confirmed | As above | As above | Supplier says it dissolves fast hot and cold |
| Cold-soluble instant | 1.5 g per 180 mL ([Nescafé Ice Roast, India](https://www.nescafe.com/in/coffees/nescafe-ice-roast)) | About $0.14 (my estimate: [$12.29 a jar](https://shop.foodmaxx.com/store/foodmaxx/products/37704171-nescafe-ice-roast-clasico) ÷ 85 cups; 85 is snippet only) | Not found | Not found | Made to dissolve in cold milk with stirring |
| Liquid concentrate (strong) | 5 to 50 mL | $0.54 to $1.90 | 12 months for Javy | 14 days to 10 weeks | Pumps cleanly; no dissolving |
| Cold brew concentrate | About 120 to 180 mL, mixed 1:1 | About $1.43 to $1.46 | 90 days for Grady's | About 14 days | Same as above, but needs large doses |
| Frozen capsule | 1 capsule | About $2.60 to $3.30 | 24 or 36 months frozen (maker's page contradicts itself) | 3 to 7 days in fridge | No measuring, but needs freezer, thawing, peeling |
| Single-serve stick | About 3.1 g ([Starbucks VIA](https://www.target.com/p/-/A-15251130)) | $0.96 | Not found | Single use | No measuring, but needs tearing and shaking |
| Compressed soluble tablet | 1.75 g tablet, 1.4 g coffee ([older US patent](https://patents.google.com/patent/US2889226A/en)) | No unsweetened one found on sale | Not found | Not found | Easy to count; tested only in hot water |
| Sweetened soluble cube | One cube (10 g in a snippet; includes palm sugar) | ₹634 a pack in India; the page is unclear whether that is 20 or 30 cubes ([Flipkart, Bevzilla](https://www.flipkart.com/bevzilla-20-instant-coffee-cubes-pack-organic-date-palm-jaggery-assorted/p/itm0b6a33a2b0b50)) | Not found | Not found | Easy to count, but fixes the sugar too; no measured cold-milk dissolving time |
| Liquid pod, peel top | One pod to 240 to 300 mL | $1.89 to $2.16 ([Java House](https://javahouse.com/pages/peel-pour)) | Up to 12 months, no fridge | Drink right away | No measuring and no fridge, but needs peeling |
| Flavoured syrup | About 7.4 mL a pump (snippet only) | Not researched | Not researched | Not researched | Proven pump format; adds sweetness, not coffee |

One trap: Lavazza's new coffee tablets, opened for US pre-order in June 2026, are compressed **ground** coffee for a matching machine. They are not something you drop into milk. Lavazza's US page showed every Tablì item as unavailable when checked ([Lavazza](https://www.lavazzausa.com/en/other-than-coffee/tabli-system-article)). Dissolving coffee cubes do exist, though: Bevzilla in India sells sweetened ones. Jiva sold similar cubes in the US, but listings I found were out of stock (snippet only). [coffee-formats-04] ([Daily Coffee News, June 2026](https://dailycoffeenews.com/2026/06/10/lavazza-launches-tabli-brewer-with-plastic-free-coffee-tablets/))

### 3. Liquid concentrates on sale

| Product | Dose and mix | Caffeine | Price per serving | After opening | Bottle |
|---|---|---|---|---|---|
| Nescafé, US 10 fl oz | 15 mL (1 tbsp) for "up to 20 cups"; directions say 1 tbsp in 6 fl oz (about 177 mL) of cold milk or water, but the nutrition label counts 2 tbsp as a serving ([Giant](https://giantfoodstores.com/groceries/beverages/coffee/instant-coffee/nescafe-black-espresso-coffee-concentrate-10-oz-btl.html)) | About 100 mg per tbsp | $0.54 at 15 mL, $1.08 at 30 mL ($10.79 bottle) | Fridge, 14 days | Plastic ([Target](https://www.target.com/p/nescafe-black-espresso-coffee-concentrate-10-fl-oz/-/A-94473805)) |
| Nescafé, UK 500 mL | 30 mL + 150 mL milk | About 87 mg | Not confirmed | Fridge, 14 days | Recyclable bottle ([Nescafé UK](https://www.nescafe.com/gb/coffees/espresso-concentrated-classic)) |
| Nescafé, global 500 mL | 50 mL + 250 mL milk | 135 mg (Singapore page says [120](https://www.nescafe.com/sg/coffees/espresso-concentrate-black)) | Not confirmed | Fridge, 14 days | Recyclable bottle ([Nescafé](https://www.nescafe.com/coffees/espresso-concentrate-black)) |
| Javy, 6 oz | 5 mL (1 tsp) | [60 to 80 mg](https://help.javycoffee.com/en-US/articles/coffee-concentrates-109385) | $0.63 ($21.98 ÷ 35) | Fridge, about 10 weeks | Small, flip-top ([Taste of Home, Sept 2026](https://www.tasteofhome.com/collection/best-coffee-concentrate/)) |
| Jot, 200 mL | 15 mL + 240 mL | [150 mg](https://reviews.javycoffee.com/old/reviews/jot-ultra-coffee-review) (rival's review page) | $1.50 to $1.90 ([NBC, Oct 2026](https://www.nbcnews.com/select/shopping/best-coffee-concentrates-rcna600689)) | About a month ([2022 review](https://www.mysubscriptionaddiction.com/jot-review)) | Glass, rubber stopper |
| Peet's Ultra | 15 mL per 180 mL | Not confirmed | $1.37 (Taste of Home) | Not found | Not found |
| Java House, 32 oz | 1:4 | Not found | $1.43 ($28.59 ÷ 20, NBC) | Not found | Bottle, material not stated |
| Starbucks Signature Black, 32 oz | 180 mL + 180 mL | 235 mg | About $2, from a $10 price (snippet only) | Fridge, 14 days | Bottle ([Starbucks](https://athome.starbucks.com/products/cold-brew-multi-serve-concentrate-signature-black)) |
| Grady's, 32 oz | 120 mL + 120 mL | 159 mg per 6 oz | $1.46 ($69.95 ÷ 48 cups) | Fridge, 2 weeks ([Grady's](https://www.gradyscoldbrew.com/pages/questions)) | Glass (NBC) |
| Chameleon, 32 oz | 1:1 | 200 to 250 mg per 6 oz (snippet only) | Not confirmed | About 2 weeks (snippet only) | Glass (NBC) |
| Cometeer (frozen) | 1 capsule to 8 parts liquid | 180 mg (snippet only) | $3.28 ($105 ÷ 32, NBC); $2.63 on [its own page](https://cometeer.com/pages/cometeer-latte-box) | [3 to 7 days thawed](https://help.cometeer.com/en_us/how-long-can-i-store-my-cometeer-capsules-in-the-freezer-H1PGhS13v.md) | Aluminium capsule |

Trader Joe's: $7.99 to $8.99, undated, snippet only. Califia: 1:1, snippet only. I found no Kicking Horse concentrate.

**Same name, different strength.** By the makers' own caffeine figures, the US Nescafé bottle has about 6.7 mg of caffeine per mL and the UK one about 2.9 (my estimate: 100 ÷ 15 and 87 ÷ 30). A UK recipe (30 mL) used with the US bottle would be about 2.3 times too strong, at about 200 mg of caffeine. The other way round, it would be less than half strength. [coffee-formats-05]

### 4. How powder dispensers work, and how well

- **Dial canister.** Nestlé Japan's Keepo canister drops about 1 g of instant coffee per full turn, is sold on its airtight seal, and cost 2,680 yen in a starter pack in 2024. [coffee-formats-06] ([Impress Watch](https://kaden.watch.impress.co.jp/docs/news/1559312.html)) A special edition cost 3,120 yen in April 2025, and two turns (about 2 g) make a 140 mL cup. ([Nestlé Japan release](https://digitalpr.jp/r/108468)) The maker says "about", and publishes no tolerance.
- **Push-click dispenser.** Café dispensers advertise one teaspoon per click and work with instant coffee (snippet only; page refused to load). ([IDM](https://www.advantage-catering-equipment.co.uk/products/idm-dpd2-bl-coffee-sugar-dispenser)) No gram figure is given.
- **Vending machine screw feeder.** A small motor turns a spiral at the bottom of a canister for a set time. One maker's service manual accepts a check-weigh that is within 0.3 g per second of running. It says to recalibrate after any change of powder, motor or canister, and to calibrate with the canister at least one-third full. [coffee-formats-07] ([Jetinno JL22 manual](https://shop.jetinno.com/static/upload/file/goods_category/2023/02/22/1677049574311275.pdf)) Refilling with the same powder does not need a recalibration. How big 0.3 g per second is depends on the feed speed: 15% at 2 g per second, but 30% at 1 g per second (my estimate). It is a pass mark for the calibration check, not a measured cup-to-cup accuracy.
- Another vending manual calibrates the same way: run for a set time, weigh, type in the grams. ([Veromatic Attento](https://www.torebrings.se/service-dokument/Kaffeautomater%20Cafeja/Attento%20Instant/Reservdelar.pdf))
- **Rotary pocket.** A turning drum with a fixed hollow collects one dose and drops it. A recent vending patent sets the dose purely by the size of the hollow, but gives no accuracy figure. ([US12383091B2](https://patents.google.com/patent/US12383091B2/en))
- **Industrial fillers** claim about 1% for free-flowing powders (vendor claim, snippet only). Do not expect this from a printed part.
- **Weigh as you go.** An open-source, 3D-printed lab powder doser that watches a scale reports a median error of 1.8 mg on 0.5 g of salt, taking a median of 78 seconds. [coffee-formats-08] ([Powder doser project](https://github.com/vertical-cloud-lab/powder-doser/issues/160)) That is about 0.4%, but it is the best case: 8 doses, after software tuning, on free-flowing salt, using a laboratory balance that reads to 0.1 mg. Across 13 powders the same project got only 24 of 39 one-gram doses within 5%, and three powders, including brown rice flour, did not flow at all. So a scale can correct dose errors only if the powder still flows, and it costs time. A home [supplement dispenser project](https://github.com/mlwhite0907/DIY-Supplement-Dispenser) aims for 0.1 g the same way, but it has not been built and tested yet.
- **Vibratory feeders:** I found no usable food-dose accuracy figure.

### 5. People are a useful benchmark

In a study of 84 caregivers making baby formula, hand-scooped powder was off by 9.0% on average and poured water by 4.45%. About a quarter of powder scoops were off by 10% or more. [coffee-formats-09] ([Frontiers in Nutrition 2024](https://www.frontiersin.org/articles/10.3389/fnut.2024.1385496/full)) So a robot at 10% matches an ordinary person with a scoop. It does not match a careful one: a trained assistant scooping as directed was only about 1% off. Caregivers got liquid right about twice as well as powder.

### 6. Why the same scoop holds different amounts

- A supplier gives 0.20 to 0.26 g per mL for clumped granules, 0.22 to 0.28 for spray-dried powder and 0.24 to 0.32 for freeze-dried. [coffee-formats-10] ([Helena Coffee](https://www.helenacoffee.vn/agglomerated-instant-coffee-guide/)) A patent says the opposite order holds, with freeze-dried usually lighter. ([US5741538A](https://patents.google.com/patent/US5741538A/en)) Treat every brand as its own case.
- **Dose error (my estimate):** a 9 mL pocket holds 2.07 g at 0.23 g/mL. Across 0.20 to 0.26 g/mL it holds 1.80 to 2.34 g, or 13% either way. Change powder type (up to 0.32 g/mL) and it could be anywhere from 1.8 to 2.9 g.
- **Packing down:** when a trained assistant packed formula powder into the scoop, the dose was about 18% off the label weight, against about 1% when scooped as directed. The paper describes this as too much powder. It was baby formula, not coffee. [coffee-formats-11] (Frontiers study above) A jar that is shaken, or a tall full hopper, can do some of this by itself. The same patent notes that granules break into fines, which makes spoon doses less consistent.

### 7. Moisture and steam

- Instant coffee starts to cake at roughly 5 to 7% water. Fresh powder tested at 3.6%. In a thin open layer at 20 °C, it reached about 5.4% within 8 days at 32% humidity, and about 14% within 20 days at 65% humidity. At 11% humidity it stayed dry (about 2 to 3% water). At 32% humidity it ended near the caking range, but the authors saw no notable change in how it looked. [coffee-formats-12] ([MDPI Foods 2025](https://www.mdpi.com/2304-8158/14/10/1826)) The caking limit is cited from earlier work, not measured there. The powder was Nescafé Gold in open trays, so a closed canister should do better.
- At 65% humidity the powder turns from glassy to rubbery at room temperature, which is why it goes sticky. (same paper)
- Baby Brezza, a home formula machine, tells owners to clean the powder funnel after every fourth bottle. ([Baby Brezza](https://babybrezza.com/blogs/news/how-we-test-the-formula-pro-to-ensure-it-dispenses-formula-accurately)) A retailer's support page links skipped cleaning to stuck powder and wrong doses (snippet only). Consumer Reports found that two Baby Brezza models consistently gave less powder than expected and a Baby Exo machine gave more. Baby Brezza blamed natural variation in the powder. ([NBC DFW](https://www.nbcdfw.com/news/consumer-reports/baby-formula-makers-are-they-worth-it-consumer-reports-investigates/3487027/))
- Vending machines use an exhaust fan (listed in the Veromatic manual). My suggestions: keep powder outlets away from the mug, close the outlet between doses, put drying packs in the lid, and never open powder above a hot drink.

### 8. Dissolving and mixing without a spoon

- In a 2026 lab test, instant coffee took 16 to 19 seconds to dissolve in hot water and 98 to 145 seconds in cold. [coffee-formats-13] ([Coffee Science](https://coffeescience.ufla.br/index.php/Coffeescience/article/download/2403/2572/18002)) That was a lab-made robusta powder with added maltodextrin (a starch-based filler), so a shop brand may differ. I could not find the water temperature or stirring method for the cold test in the paper.
- A Nestlé patent application for a coffee powder made for cold milk (published 2000, later withdrawn, never granted) states that ordinary soluble coffee is at best sparingly soluble in cold milk, and that one iced product worked when shaken but not well enough when stirred. [coffee-formats-14] ([EP1020121A1](https://patents.google.com/patent/EP1020121A1/en)) Its own answer was coffee stuck onto coated sugar crystals, which it says dissolved in 10 °C milk after five or six stirs. That makes the drink sweet.
- Another patent tests cold dissolving with a magnetic bar at 250 rpm plus a paddle, in 400 mL of 4 °C water. It aims for 90% dissolved in under 40 seconds. ([WO2023198841A1](https://patents.google.com/patent/WO2023198841A1/en)) So a magnetic stirrer is a real option, but the result needs the right powder and steady stirring.
- Nescafé's own iced recipes dodge the issue: dissolve the powder in 30 mL of just-boiled water first, then add ice and milk. ([Nescafé](https://www.nescafe.com/mt/recipes/iced-au-lait))
- I found no controlled test of pour order or swirling. My estimate is that concentrate first and milk second is best, because the larger, faster stream then does the mixing. Test this with food colouring in water.

### 9. Three recipes to test

| Drink | Recipe | Strength (my estimate) | Mixing |
|---|---|---|---|
| A. Iced latte style, from concentrate | 30 mL concentrate (8.3% coffee, UK type), then 150 mL cold milk, then about 100 g ice | 30 × 0.083 = 2.5 g coffee in 180 mL = 1.4% | Pour order, then 5 to 10 s of magnetic stirring if streaky |
| A-US. Same, US Nescafé bottle | 15 mL concentrate, 165 mL cold milk, ice | About 100 mg caffeine | Same |
| B. Iced instant | 2 g cold-soluble instant, 180 mL cold milk or water, then ice | 1.1% | Stir 60 to 120 s; add ice last |
| B2. Iced instant, ordinary powder | 2 to 4 g powder, 30 mL hot water, stir 20 s, then 110 mL cold milk and ice | 1.4 to 2.9% | Needs hot water |
| C. Hot instant with milk | 2 g powder, 150 mL hot water, then 30 mL milk | 1.1% | Powder first, water stream on top |

A is Nescafé UK's published ratio, and B2 is Nescafé's published recipe. The others are adapted from label amounts. For comparison, the long-standing filter coffee target is 1.15 to 1.35% (snippet only). I found no official strength target for iced milk drinks.

## Numbers to design with

| What | Value | Range | Source |
|---|---|---|---|
| Coffee dose tolerance | ±10% | ±8% or better if milk can be off by as much the other way | My estimate from Frost 2019 |
| Finished drink strength | Within ±15% | 15% and 21% not noticed, 28% noticed, in hot black coffee | My estimate from Frost 2019 |
| Milk dose tolerance | ±10% | ±5% is better | My estimate, table above |
| Sugar or syrup tolerance | ±5% to 9% | 9% to 20% noticed | Cola and sucrose studies |
| Concentrate dose | 30 mL (UK) or 15 mL (US) | 5 to 50 mL by brand | Maker pages |
| Allowed concentrate error at 10% | 3 mL on 30; 1.5 mL on 15; 0.5 mL on 5 | | My estimate |
| Milk dose | 150 mL | 110 to 250 mL | Nescafé |
| Instant dose | 2 g | 1.5 to 4 g | Labels and recipes |
| Allowed powder error at 10% | 0.2 g | | My estimate |
| Instant density | 0.23 g/mL | 0.20 to 0.32 | Helena Coffee |
| Powder pocket for 2 g | 8.7 mL | 6.3 to 10 mL | My estimate: 2 ÷ density |
| Packing gain | About +18% | | Baby formula study, not coffee |
| Caking limit | 5 to 7% water | | MDPI 2025 |
| Safe humidity for powder | 11% was safe; nothing tested between 11% and 32% | Near the caking range at 32%, bad at 65% | MDPI 2025 |
| Cold dissolving time | 98 to 145 s | Hot: 16 to 19 s | Coffee Science 2026 |
| Opened concentrate life | 14 days | Up to 10 weeks (Javy) | Maker pages |

## Evidence against

- **"Just make it a pump" hides a hygiene clock.** Most opened concentrates are rated for only 14 days in the fridge. A bottle sitting on a placemat at room temperature breaks the storage instructions. The placemat needs a cold spot, or bottles that go back in the fridge.
- **The best taste evidence is thin.** It is one study of hot black coffee, with 45 people, and strength changed together with grind and brewer. Iced milk coffee may be more or less forgiving.
- **Fixed positions do not fix fixed doses.** A robot can hit the same mark every time and still dispense the wrong amount. Powder density, an emptying bottle, a clogged outlet, or a dry first pump stroke all change the dose without anything moving on the map. This is the clearest gap in the no-camera idea. A cheap scale under the mug closes it without vision.
- **Vending machines are not "set and forget".** They already use fixed positions and purpose-built containers, yet they need calibrating with a scale whenever the powder type or parts change (though not for a refill of the same powder).
- **A home powder machine went wrong in public.** Consumer Reports found two Baby Brezza models consistently under-dosed powder. Its powder path needs cleaning after every fourth bottle. Coffee is lower risk than infant formula, but the fault is the same.
- **Powder in cold milk is a poor fit for a no-spoon robot,** unless the product is made for it.
- **Concentrate costs more:** roughly $0.54 to $1.90 a cup against about $0.09 for basic instant.

## What this means for a coffee robot

1. **First test: concentrate and cold milk, both pumped.** Aim for 30 mL and 150 mL (or 15 mL and 165 mL with the US Nescafé bottle).
2. **Use several small strokes, not one big one.** If each stroke is randomly 5% off, four strokes average out to about 2.5% (my estimate: 5% ÷ √4). It will not fix a pump that is always 5% low, so calibrate by weighing.
3. **Choose a concentrate dosed at 15 to 30 mL.** At 5 mL a cup (Javy), one weak stroke matters far more. At 180 mL a cup (cold brew), the pump needs too many strokes.
4. **Put a kitchen-scale sensor under the mug spot.** It is not a camera, and it turns a hidden dosing error into a number. It can also refuse to over-pour. That matters because a stuck US-strength pump adds about 100 mg of caffeine every 15 mL.
5. **Count the strokes and the days.** Prime the pump first, stop before the bottle runs dry, and stop at day 14.
6. **Second test: a dial or drum canister for cold-soluble instant.** Copy the Keepo idea, one turn for one gram, because turning a knob is an easy robot action. Print pockets of about 4.3 mL per gram, then adjust by weighing.
7. **Keep powder and steam apart** when the hot version arrives.
8. **Skip sticks and capsules for now.** They have the best dose accuracy but need tearing, peeling or a freezer. An unsweetened drop-in soluble tablet would be an ideal robot-friendly product. The idea was patented decades ago. I found sweetened coffee cubes on sale in India, but no unsweetened tablet.

**First bench experiment (no robot needed):** dispense 20 doses by hand onto a 0.1 g scale. Record the average and the spread with the bottle full, half full and nearly empty. Pass if 19 of 20 are within 10%.

## Gaps

- No published gram accuracy for the Keepo canister, push-click dispensers, protein powder dispensers, or any rotary pocket used with instant coffee.
- No measured flow or tapped-density figures I could open for shop-bought instant coffee. Density figures here come from a supplier page and patents.
- No study of the smallest noticeable change in iced coffee, milk coffee, or milk volume.
- No controlled test of pour order or swirling, and no published dissolving times in cold milk for named shop brands.
- Consumer Reports' own formula machine page (I used a news report of it), several store pages and one thesis refused to load, so no figures from them are used as fact.
- Prices were those shown on the day, some of them sale prices and some from pages showing the item out of stock. Peet's, Java House and Jot storage details were not confirmed by the makers.
- I did not find official Trader Joe's dilution advice, or any Kicking Horse concentrate.
- Accuracy of liquid pumps was outside this topic. I only have an unverified 7.4 mL-per-stroke figure for syrup pumps (snippet only).

## Sources

1. [Effect of Basket Geometry on Drip Brewed Coffee, Journal of Food Science 2019](https://pages.uoregon.edu/chendon/coffee_literature/old_literature/2019%20J.%20Food%20Sci.,%20%20Basket%20geometry%20from%20sensory%20--%20no%20control%20for%20concentration.pdf) (paper, opened)
2. [Just noticeable difference in cola sweetness, 2023](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC10078465/fullTextXML) (paper, opened)
3. [Sucrose and citric acid thresholds](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC9296459/fullTextXML) (paper, opened)
4. [Milk fat noticeable differences, Journal of Dairy Science 2017](https://www.ebi.ac.uk/europepmc/webservices/rest/search?query=EXT_ID:28088417&format=json&resultType=core) (paper, abstract only)
5. [Formula measuring errors by caregivers, Frontiers in Nutrition 2024](https://www.frontiersin.org/articles/10.3389/fnut.2024.1385496/full) (paper, opened)
6. [Moisture and storage of instant coffee, Foods 2025](https://www.mdpi.com/2304-8158/14/10/1826) (paper, opened)
7. [Instant wine-processed robusta, Coffee Science 2026](https://coffeescience.ufla.br/index.php/Coffeescience/article/download/2403/2572/18002) (paper, opened)
8. [Jetinno JL22 service manual](https://shop.jetinno.com/static/upload/file/goods_category/2023/02/22/1677049574311275.pdf) (official manual, opened)
9. [Veromatic Attento instant service manual](https://www.torebrings.se/service-dokument/Kaffeautomater%20Cafeja/Attento%20Instant/Reservdelar.pdf) (official manual, opened)
10. [Keepo canister, Impress Watch 2024](https://kaden.watch.impress.co.jp/docs/news/1559312.html) (news, opened)
11. [Agglomerated instant coffee guide, Helena Coffee](https://www.helenacoffee.vn/agglomerated-instant-coffee-guide/) (supplier, opened)
12. [US5741538A, low density soluble coffee](https://patents.google.com/patent/US5741538A/en) (patent, opened in part)
13. [US12383091B2, constant dose vending device](https://patents.google.com/patent/US12383091B2/en) (patent, opened)
14. [EP1020121A1, coffee powder for cold milk](https://patents.google.com/patent/EP1020121A1/en) (patent, opened)
15. [WO2023198841A1, cold-soluble coffee](https://patents.google.com/patent/WO2023198841A1/en) (patent, opened in part)
16. [US2889226A, self-dissolving coffee tablets](https://patents.google.com/patent/US2889226A/en) (patent, opened)
17. [Powder doser project](https://github.com/vertical-cloud-lab/powder-doser/issues/160) (repository, opened)
18. [DIY Supplement Dispenser](https://github.com/mlwhite0907/DIY-Supplement-Dispenser) (repository, opened)
19. [Nescafé Espresso Concentrate, global](https://www.nescafe.com/coffees/espresso-concentrate-black), [UK](https://www.nescafe.com/gb/coffees/espresso-concentrated-classic), [Singapore](https://www.nescafe.com/sg/coffees/espresso-concentrate-black) (official, opened)
20. [Nescafé US concentrate at Target](https://www.target.com/p/nescafe-black-espresso-coffee-concentrate-10-fl-oz/-/A-94473805) (retailer, opened)
21. [Nescafé Clásico at Target](https://www.target.com/p/product/-/A-13481368) and [Starbucks VIA at Target](https://www.target.com/p/-/A-15251130) (retailer, opened)
22. [Nescafé Ice Roast, India](https://www.nescafe.com/in/coffees/nescafe-ice-roast) (official, opened) and [FoodMaxx price](https://shop.foodmaxx.com/store/foodmaxx/products/37704171-nescafe-ice-roast-clasico) (retailer, opened)
23. [Nescafé iced au lait recipe](https://www.nescafe.com/mt/recipes/iced-au-lait) (official, opened)
24. [Javy help page](https://help.javycoffee.com/en-US/articles/coffee-concentrates-109385) (official, opened)
25. [Starbucks concentrate](https://athome.starbucks.com/products/cold-brew-multi-serve-concentrate-signature-black) (official, opened)
26. [Grady's questions page](https://www.gradyscoldbrew.com/pages/questions) (official, opened)
27. [Cometeer storage help](https://help.cometeer.com/en_us/how-long-can-i-store-my-cometeer-capsules-in-the-freezer-H1PGhS13v.md) and [latte box page](https://cometeer.com/pages/cometeer-latte-box) (official, opened)
28. [NBC Select concentrates, October 2026](https://www.nbcnews.com/select/shopping/best-coffee-concentrates-rcna600689) (news, opened)
29. [Taste of Home concentrates, September 2026](https://www.tasteofhome.com/collection/best-coffee-concentrate/) (news, opened)
30. [Jot review, 2022](https://www.mysubscriptionaddiction.com/jot-review) and [Jot review on a rival's site](https://reviews.javycoffee.com/old/reviews/jot-ultra-coffee-review) (reviews, opened)
31. [Lavazza Tablì launch, June 2026](https://dailycoffeenews.com/2026/06/10/lavazza-launches-tabli-brewer-with-plastic-free-coffee-tablets/) (news, opened)
32. [Baby Brezza accuracy testing](https://babybrezza.com/blogs/news/how-we-test-the-formula-pro-to-ensure-it-dispenses-formula-accurately) (official, opened)
33. [Penn State iced coffee sugar thesis](https://honors.libraries.psu.edu/files/final_submissions/10351) (thesis, not opened, snippet only)
34. [Consumer Reports formula makers](https://www.consumerreports.org/babies-kids/baby-formula/baby-formula-makers-didnt-work-effectively-in-cr-evaluations-a5992055511/) (news, not opened, snippet only)
35. [IDM click dispenser](https://www.advantage-catering-equipment.co.uk/products/idm-dpd2-bl-coffee-sugar-dispenser) (retailer, not opened, snippet only)
36. [Monin pump volumes](https://help.monin.com/hc/en-us/articles/360039409631-How-much-product-does-a-Monin-Pump-dispense) (official, not opened, snippet only)
37. [Chameleon FAQ](https://www.chameleoncoffee.com/pages/frequently-asked-questions) (official, opened; caffeine and two-week figures are snippet only)
38. [Batali and others 2020, Scientific Reports](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC7536440/fullTextXML) (paper, opened)
39. [Nescafé US concentrate at Giant](https://giantfoodstores.com/groceries/beverages/coffee/instant-coffee/nescafe-black-espresso-coffee-concentrate-10-oz-btl.html) (retailer, opened)
40. [Keepo special edition, Nestlé Japan 2025](https://digitalpr.jp/r/108468) (official release, opened)
41. [Java House pods](https://javahouse.com/pages/peel-pour) (official, opened)
42. [Bevzilla coffee cubes at Flipkart](https://www.flipkart.com/bevzilla-20-instant-coffee-cubes-pack-organic-date-palm-jaggery-assorted/p/itm0b6a33a2b0b50) (retailer, opened)
43. [Lavazza US Tablì page](https://www.lavazzausa.com/en/other-than-coffee/tabli-system-article) (official, opened)
44. [NBC DFW on Consumer Reports' formula machine tests, 2024](https://www.nbcdfw.com/news/consumer-reports/baby-formula-makers-are-they-worth-it-consumer-reports-investigates/3487027/) (news, opened)

## Second-reader check

Checked 24 December 2026. Every cited page below was opened again. "Corrected" means the claim was close but needed different wording or numbers.

| Id | Verdict | What changed |
|---|---|---|
| coffee-formats-01 | Confirmed | Numbers match the paper. Added that "not detected" is not proof of "no difference". |
| coffee-formats-02 | Corrected | Numbers match. Added that the result only just passed (P = 0.048) and that grind and basket also differed. |
| coffee-formats-03 | Corrected | Numbers match. The 20.5% figure came from very weak sugar water, so it does not really compete with the cola result. |
| coffee-formats-04 | Corrected | Lavazza part holds, but it was a pre-order launch and showed as unavailable. Sweetened dissolving coffee cubes are on sale in India. |
| coffee-formats-05 | Corrected | Confirmed at a second store. The "too strong" warning only runs one way: UK recipe with US bottle. |
| coffee-formats-06 | Confirmed | Added a 2025 price of 3,120 yen and an opened source for two turns per cup. |
| coffee-formats-07 | Corrected | The figure is a calibration pass mark. Removed "up to 15%": it is 30% if the feeder runs at 1 g per second. Same-powder refills need no recalibration. |
| coffee-formats-08 | Corrected | The 0.4% is a tuned best case on salt with a laboratory balance. The same project's wider tests were far less reliable. |
| coffee-formats-09 | Corrected | Water error is 4.45%. A careful scooper was about 1% off, so 10% matches an ordinary person, not a careful one. |
| coffee-formats-10 | Confirmed | The supplier calls these its targets. The arithmetic is right. |
| coffee-formats-11 | Confirmed | Added that it was a trained assistant and baby formula, not coffee. |
| coffee-formats-12 | Confirmed | Added that no visible change was seen at 32% humidity, and that nothing was tested between 11% and 32%. |
| coffee-formats-13 | Confirmed | No change. |
| coffee-formats-14 | Corrected | It is a withdrawn Nestlé application, not a granted patent. The three options for a robot are our inference. |
| coffee-formats-15 | Corrected | Arithmetic is right. But 15% off on both liquids stacks to +28%, the level tasters noticed, so the limit now applies to the finished drink. |
| coffee-formats-16 | Confirmed | No change. |
| coffee-formats-17 | Corrected | $9.17 was a sale price. At the regular $10.79 it is about $0.11 a cup. |
| coffee-formats-18 | Confirmed | Added a way round it: sealed single-serve liquid pods that need no fridge until opened. |

**Also worth chasing (snippet only):** Nestlé sells a 1.5 L Coffee-mate creamer pump bottle described as needing no fridge and lasting 30 days once opened, at about 5 mL a pump (my estimate: 1,500 mL ÷ 300 servings). If the label confirms it, that is a ready-made squeeze-and-push container for the creamy part of the drink. The store pages refused to load.
