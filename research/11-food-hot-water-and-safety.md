# Food, hot water and safety: what makes this safe to drink from and stand next to?

Research date: 24 December 2026. Numbers in square brackets, such as [3], point to the source list. "Snippet only" means I saw the fact in a search result but could not open the page. "My estimate" means my own arithmetic.

## Short answer

1. **Milk is the hard part, not the robot.** Fresh milk may sit out for about 4 hours, and anything it touches at room temperature needs cleaning at least every 4 hours. So a counter robot should not have a fresh-milk pump that lives at room temperature.
2. **The easy fix is a different product.** Shelf-stable creamer already comes in a 1.5 L push-pump bottle that needs no fridge and keeps 30 days after opening. It is close to the "robot-friendly container" in the concept.
3. **Print the robot. Buy everything wet.** Print the frame, mug nest, brackets and pusher. Buy the bottles, pumps, tubes and spouts.
4. **Start with iced coffee.** Near-boiling water burns in about a second. For the hot version, let a bought one-cup dispenser do the hot part and have the robot press one button.
5. **No camera is fine. No sensing is not.** The robot needs at least a mug switch, a clock that locks out old milk, and an emergency stop. These are cheap parts, not AI.

## What the evidence says

### Milk: temperature and time

- FDA's current Food Code is the 2026 edition; its web page is dated 30 September 2026 [1][2]. It is a model for shops and cafes, not a law for home kitchens, but it is the best rule set to copy.
- Cold risky foods stay at 5 °C (41 °F) or below. [1, section 3-501.16]
- Without cooling, food that starts at 5 °C or below must be used or thrown out within 4 hours. A 6-hour version exists if the food never passes 21 °C (70 °F) and its warmest part is monitored. The container must carry the time. [1, section 3-501.19]
- Food from a sealed shelf-stable pack, such as UHT milk, may start its 4 hours at up to 21 °C (70 °F), but must not get warmer than that during those 4 hours. [1, section 3-501.19]
- UK guidance: keep chilled food at 8 °C or below, set the fridge to 5 °C or below, and allow up to 4 hours out. Food out for less than 4 hours may go back in the fridge. [3]
- The US rule is stricter: finish it or bin it. I suggest that habit here, because a blind machine cannot tell how often a bottle has been out.

### What happens in the tube and nozzle

- The milk left in a tube warms quickly because there is so little of it. A 30 cm tube with a 4 mm bore holds about 3.8 mL (my estimate: π × 0.2² × 30). That sip of old milk goes into the next drink.
- Equipment touching risky food at room temperature must be cleaned at least every 4 hours. If the equipment is used inside a refrigerated room or area at 5 °C or below, the interval stretches to 24 hours. [1, section 4-602.11] So a nozzle that pokes out into a warm kitchen stays on the 4-hour rule, even if the bottle is chilled (my reading).
- Cafe-style bulk milk machines keep the whole milk bag chilled. The throwaway tube is cut on a slant with no more than 25 mm (1 in) sticking out of the chilled head. [1, section 4-502.13]
- A North Dakota school procedure pulls the tube back into the cold cabinet between services. [4]
- Siemens tells home users to take apart and wash the milk system after every use. [5]
- There is one official exception. FDA allows sterile-packed milk or creamer to be held warm in a machine built to NSF/ANSI 18; the 2026 code names the 2006 edition. [1, section 4-204.13] A 2010 draft of that standard shows the price of the exception: a sterile valve or similar barrier that passes a germ test, a clock that survives power cuts, and a lockout nobody can override after at most 7 days. The machine must also dump leftover milk when the pack is changed. [6] I could not check the current 2025 text.

**Key lesson:** industry solved warm milk without cameras, but not without sensing.

### Which "milk" suits a counter robot?

| Product | Before opening | After opening | Robot verdict |
|---|---|---|---|
| Fresh milk | Fridge | 4 h limit once out [1] | Only in a cold box, or loaded for one session |
| UHT milk | Room temperature [7] | 4 °C or below, usually 2 to 7 days [7] | Good stock item; acts like fresh once opened |
| Creamer in a pump bottle | About 9 months at room temperature [8] | 30 days, no fridge [8] | **Best first choice** |
| Sweetened condensed milk | Shelf-stable because it is 40 to 45% sugar, though yeasts and moulds can still grow [9] | Refrigerate and use within days; advice ranges from 5 to 14 days (snippet only) | Thick, sticky and sweet; second choice |
| Milk powder | Dry | Keep dry; clumps when damp (snippet only) | Possible, but steam from a mug will clog it |

- The creamer is sold as shelf-stable, with 30 days open at room temperature, at $24.17 for one bottle or $40.30 for a carton of two from one reseller (undated page, read December 2026) [8]. Search results for Nestlé's own professional page give the same 30 days and 9 months (snippet only; the page blocked access). Nestlé lists 300 one-pump servings per 1.5 L bottle (snippet only), so one press is about 5 mL (my estimate: 1,500 ÷ 300). Nestlé also says the pump locks on for good, and a Costco listing warns that chilling can clog it (both snippet only).
- **Limit:** this is sweetened creamer, not milk. It proves the machine, not the final recipe.
- Condensed milk is not sterile. A Brazilian study found an average water activity of 0.85, with brands from 0.83 to 0.87, and yeast in 80% of samples. [10] Water activity means how much water germs can use, on a scale from 0 to 1.

### 3D-printed parts and drinks

- The problem is mostly the surface, not the plastic: gaps between layers trap germs. In one 2023 lab test, uncoated prints held 35 to 194 colonies per cm² after use and cleaning. An epoxy-coated PETG print and ordinary moulded PET held zero. One print smoothed with alcohol did worst, at 512. The epoxy tested had no food-safe certificate, so it shows that a smooth surface cleans well, not that this coating is safe to drink from. The table gives one number per cup type, with no error range. The authors say plain prints are not food safe after longer use, even with food-safe filament. [11]
- In a 2025 test with milk, a 70 °C dishwasher beat hand washing on printed PETG cups. Hand-washed cups got slightly dirtier over 10 days, while dishwashed cups got cleaner. PETG lost 23% of its impact strength. [12]
- PLA started to bend at about 50 °C (122 °F) in an oven test, so it cannot go in a dishwasher or near hot water. [11]
- Prusa, a printer maker, calls PLA, PETG and PP potentially safe but uncertified. It warns of lead in brass nozzles and suggests stainless steel. It recommends food-grade epoxy, but says coated prints are not suitable for dishwashers or hot soup. [13] So the coating rules out the best cleaning method.
- FDA's equipment rule asks for surfaces that are safe, durable, non-absorbent, smooth and easy to clean, and that survive repeated washing. [1, section 4-101.11] A raw layered print fails "smooth" (my reading).
- Brass and copper may not touch food below pH 6. [1, section 4-101.14] Both cold and hot coffee measured pH 4.85 to 5.13 in one 2018 study [42]; other reports run up to about 5.6 (snippet only). So use no brass fittings on the coffee line.

| Part | Print or buy | Why |
|---|---|---|
| Frame, placemat pegs, mug nest, container docks, brackets, pusher | **Print** | Touches only the outside of things |
| Drip tray | Print the holder, buy the tray | It gets wet and must be scrubbed |
| Bottle, pump, valve, tube, spout, funnel | **Buy** | Milk and coffee touch it |
| Powder chute | Buy steel or moulded plastic | Dust and steam make paste in the layers |
| Anything under near-boiling water | **Buy** | Softening, leaks and burns |

### Which rules apply?

| Rule | What it covers | Home prototype | Product you sell |
|---|---|---|---|
| NSF/ANSI 18 | Hand-operated food and drink dispensers; FDA calls it the sole US national standard for them [1] | Copy its ideas | The main target |
| NSF/ANSI 25 | Vending machines (snippet only) | No | If it vends |
| NSF/ANSI 51 | Materials in food equipment (snippet only) | Shopping filter: look for the mark | Yes |
| NSF/ANSI 169 | Special equipment that fits no other standard (snippet only) | No | Possible fallback |
| US 21 CFR 177.1520 | Allows polypropylene in food contact, within set limits [14] | Buy parts that cite it | Yes, for the finished part |
| EU 1935/2004 | Materials must not harm health or change taste [15] | Good principle | Yes |
| EU 10/2011 | Plastics: no more than 10 mg per dm² moves into food, plus a compliance statement down the supply chain up to retail [15] | Ask the seller | Yes |

At home these rules are a shopping list. Once you sell, you must show the finished machine complies, not just the filament. This is a summary, not legal advice.

### Hot water: how fast does it burn?

- US consumer safety agency figures: 150 °F (66 °C) gives most adults a third-degree burn in 2 seconds. 140 °F (60 °C) burns in 6 seconds, 130 °F (54 °C) in 30 seconds, and 120 °F (49 °C) in 5 minutes. [16]
- A chart credited to the same agency gives up to 1 second at 154 °F (68 °C), and slightly shorter times than the leaflet, such as 2 to 5 seconds at 140 °F. It counts second- and third-degree burns together. [17]
- A 2019 review recommends serving hot drinks at 130 to 160 °F (54 to 71 °C). [18]
- A hot drink can still scald a small child 15 minutes after it is made. [19]
- **Cold milk helps, but less than you might think.** 200 mL of water at 95 °C plus 50 mL of milk at 5 °C lands near 77 °C (171 °F), still above the recommended range. 150 mL of water plus 100 mL of milk lands near 59 °C (138 °F). (My estimate, ignoring heat lost to the mug.)

### Getting hot water into the mug without carrying it

The current household kettle and coffee-maker standard is IEC 60335-2-15:2024. It covers water boilers up to 10 L. The new edition adds surface temperature limits and rules for remote operation. [20] So buy an approved appliance and leave its insides alone.

| Option | Volume control | Button | Price seen | Would a blind push work? |
|---|---|---|---|---|
| **Breville HotCup VKT111 (UK)** [21] | Dial, small to large cup; nine sizes per one review site [22] | One press starts, a second button stops, ends by itself | Not found; may be discontinued (see below) | **Best match.** No child lock in the manual, but a press can fail (see below) |
| Breville HotCup VKJ142 (UK) [23] | Fixed, about 250 mL (snippet only) | Press-down switch that turns itself off | £49.99 to £54.99, June 2026 [24] | Yes, but water still comes if it has been on for more than 15 s |
| Xiaomi Mijia 3 L [25] | 250, 500 or 750 mL | Touch controls | Not found | **Blocked by the child lock.** It relocks after 30 s |
| Zojirushi boilers [26] | You hold or time it | Lock, then dispense (snippet only) | Not found | Needs two presses |
| Push-top airpot (Bunn 2.2 L) [27] | Up to 4 oz (about 118 mL) on the first pump | Big top button | $49.99, no longer sold there [28] | Yes, but the dose varies and it is 42 cm tall |
| InSinkErator hot tap [29] | None | Spring lever that shuts when released, 190 to 210 °F | Not found | Mechanically yes, but there is no volume limit |

- **A blind press on the VKT111 can fail silently.** Its manual says the start button cannot be pressed if the water is below MIN, or for a few seconds while the machine is still hot from the last boil. A reset button on the back must also be in. So the robot must check that the mug got heavier. The manual also says to place the machine so children cannot press start by accident, and to unplug it after use. [21]
- The VKT111 manual dates from 2017, and one UK shop lists the model as no longer available (snippet only). Breville also lists a VKJ318 with nine cup sizes and a stop button (snippet only). Check stock, and read that model's own manual, before designing around either.
- One retailer blog says the VKJ142 has nine sizes and a dial [24]. Its own manual shows only an on/off switch [23]. Trust the manual, and check the model number before buying.
- If a robot presses "unlock, then pour", the lock no longer protects a child. Put that safety back with a key switch or cover.
- Both Breville manuals say never to run the machine without a cup under the spout, or leave it unattended in use. [21][23] That limits the "it just arrives" idea.

### Splash, overflow and a missing mug

- Water falling 50 mm hits at about 1.0 m/s; from 100 mm, about 1.4 m/s (my estimate, v = √(2gh)). Keep the spout 20 to 50 mm above the rim, and allow only one approved mug.
- Fill to no more than 70% of the brim. For a 350 mL mug that is about 245 mL for everything, ice included (my estimate).
- FDA wants drips and splash steered away from the cup opening, and the spout shielded from hands. [1, section 4-204.13]
- **Mug missing:** use two simple checks in series. One switch says a mug is in the nest. One load cell says its weight matches the empty mug. If either fails, nothing pours. If the weight does not rise during a pour, stop.
- The tray must hold at least one full dose. The VKJ142 tray holds just over one cup. [23]

### Standing next to the robot

- For a hand or finger, the industrial robot limits are 140 N of steady clamping force and 190 to 300 N/cm² of pressure, depending on the spot. [30] I read these in an engineering article, not in the paid standard.
- These limits moved from ISO/TS 15066 into ISO 10218-2:2025. The table is now an informative annex. [31]
- The pressure limits mark where pain starts, not injury. They are set at the 75th percentile of the people tested, so about three in four people already feel pain at the limit. [30][43]
- A later lab study proposed much lower pressure limits for some spots: about 70 N/cm² on the fingertip pad and 60 N/cm² on the palm, roughly a quarter of the ISO figures. On the finger joint (150) and back of the hand (170) the gap was smaller or nearly gone. [32] The test tool was not a sharp edge. It was a flat 14 × 14 mm metal face with edges rounded to 2 mm.
- Those lab figures are **peak** pressures read by a sensor film, not force divided by area. The same team's 2019 report also gives the force: with that 2 cm² face, pain began at a typical (median) 43 to 57 N on the fingertip pad and palm. [43] So the peak was about twice the simple average (my estimate: 68 N ÷ 1.96 cm² = 35, against a measured 68 N/cm²).
- **What 50 N does to a finger (my estimate, force ÷ area):** 50 N is about the weight of 5 kg (11 lb). The simple average is 12.5 N/cm² on a 4 cm² pad, 50 on a 1 cm² pad and 250 on a thin 0.2 cm² printed edge. Real peaks run higher, perhaps double. So a hard 1 cm² pad could reach about 100 N/cm² and **would probably hurt**, and even a hard 2 cm² face at 50 N hurt about half the people tested. With a wide 30 mm soft pad, pain typically began at 100 to 120 N, though a few people felt it at 20 N or less. [43] Shape and softness matter as much as force.
- So give the pusher a flat face of at least 4 cm², better 7 cm² (a 30 mm disc), with a soft pad and edges rounded to 2 mm or more. Treat 50 N as a ceiling and use the least force that works the pump. A finger trapped against a bottle cannot pull away, so also limit the motor current and back off if the push takes too long.
- The popular open-source SO-101 arm has no hardware emergency stop, according to one safety guide. Ctrl+C makes it go limp. Unplugging USB leaves it holding its position. Unplugging the power supply makes it drop. [33] A second project also warns of the fall. [34] That guide describes the 12 V version. The project's own parts list treats 5 V as standard and 12 V as an upgrade, so match the supply to the motors. [44]
- EU machinery law says an emergency stop backs up other protection and does not replace it. It also says that after a power cut a machine must not start unexpectedly, and that no moving part may fall. [35] The second point counts against a limp arm. From 20 January 2027 a new law, Regulation (EU) 2023/1230, replaces this directive; it keeps both rules. [45][46] Stop buttons are red on yellow. [36]
- A pusher on a rail is safer than an arm here: losing power drops nothing onto a hot mug (my judgement).

### Electricity near water

- Use a certified Class 2 low-voltage supply. The class is capped at 60 V DC and 100 VA. [37] A 12 V, 5 A supply is only 60 W.
- Keep the power brick out of the wet zone. Let each cable dip below its socket before rising to it, so drips fall off the low point. This is a "drip loop" (aquarium sources, snippet only).
- Plug everything into a GFCI (US) or RCD-protected (UK) socket.
- Never wire into the kettle or its mains. Press its button from outside.

### Coffee concentrate and syrup

- FDA uses acidity and water activity together. Below a water activity of 0.88, food is outside the time and temperature rules. Watery food above pH 4.6 needs a safety assessment. [1, definitions, Table B; the clearer layout is in the 2022 edition, 38]
- Cold brew is watery and only mildly acidic, so treat it as a fridge product. In University of Georgia work, germs did not grow in black cold brew, but some survived 9 to 12 days and one type for over 30 days. [39]
- An industry study found black cold brew did not need chilling for safety (snippet only). Adding milk changes the answer.
- Starbucks concentrate: refrigerate after opening and use within 14 days. [40]
- Monin syrup: 90 to 180 days capped, but 30 to 60 days with a pump fitted. Monin advises **against** washing pumps, because leftover water spoils the syrup. It says to cover the pump opening. [41]
- Instant coffee powder is easiest: dry, no fridge. Its enemy is steam.

**Suggested cleaning schedule** (my synthesis of the sources above)

| Item | Clean or replace |
|---|---|
| Anything touched by fresh or opened UHT milk, at room temperature | Every 4 hours, and after the last drink of a session |
| Milk path kept at 5 °C or below | Every 24 hours |
| Milk container | Every refill; never top up old milk |
| Creamer pump bottle | Wipe the nozzle daily; bin bottle and pump at 30 days |
| Coffee concentrate bottle | 14 days, in the fridge; new or washed pump each bottle |
| Syrup pump | Cover it; keep it dry; replace the bottle at 30 to 60 days |
| Drip tray and mug nest | Daily |

### Hard rules for the first prototype

1. **Iced only.** No water above 49 °C (120 °F). Hotter water burns in seconds. [16]
2. **No mug, no pour.** Use a switch plus weight. Appliance manuals demand a cup under the spout. [21][23]
3. **No printed part touches drink or powder.** Uncoated prints held bacteria after cleaning; moulded plastic held none. [11]
4. **No milk older than 4 hours out of the fridge.** A timer locks the pump, and a power cut counts as expired. [1][6]
5. **Never top up.** Swap or wash the container. Old milk seeds new milk.
6. **No brass on the coffee path.** Coffee is below pH 6. [1]
7. **Limit pushing to 50 N at most, with a soft, flat, rounded face of 4 cm² or more.** Hard, small faces hurt at this force. [32][43]
8. **Real stop button that cuts motor power,** within reach and red on yellow. Software stops are not enough. [33][35][36]
9. **No self-restart after a power cut.** A person must press start. (My stricter version of the "no unexpected start" rule in [35].)
10. **Low voltage only, on a GFCI or RCD socket.** Never modify mains appliances. [37]
11. **Total pour at most 70% of the mug, and a tray that holds a full dose.** A blind robot cannot see overflow. (My estimate)
12. **Someone present, no small children within reach.** The hot-water manual forbids unattended use, and hot drinks scald for 15 minutes. [19][21]

## Numbers to design with

| What | Value | Range or note | Source |
|---|---|---|---|
| Cold milk storage | 5 °C (41 °F) or below | UK legal limit 8 °C | [1][3] |
| Milk time out | 4 h | 6 h if never above 21 °C and monitored | [1] |
| Cleaning interval, room temperature | 4 h | 24 h at 5 °C or below | [1] |
| Milk tube past chilled head | 25 mm (1 in) maximum | One school procedure says 4 in | [1][4] |
| Warm sterile milk system | 7 days maximum with lockout | 2010 draft | [6] |
| Creamer after opening | 30 days | Room temperature | [8] |
| UHT after opening | 2 to 7 days | 4 °C or below | [7] |
| Coffee concentrate after opening | 14 days | Fridge | [40] |
| Syrup with pump | 30 to 60 days | 18 to 27 °C | [41] |
| Third-degree burn, 66 °C (150 °F) | 2 s | 1 s at 68 °C | [16][17] |
| Serving temperature | 54 to 71 °C | 130 to 160 °F | [18] |
| Finger clamping force | 140 N limit | Design to 50 N | [30] |
| Finger pressure | 190 to 300 N/cm² | Lab study, peak pressure: 60 to 70 on fingertip pad and palm, 150 to 170 on finger joint and back of hand | [30][32] |
| Pain onset, hard 2 cm² face | 43 to 57 N | Median, fingertip pad and palm | [43] |
| Pusher face | 4 cm² or more, soft | 12.5 N/cm² average at 50 N; peak perhaps double | My estimate |
| Spout above rim | 20 to 50 mm | About 1.0 m/s at 50 mm | My estimate |
| Fill level | 70% of brim | 245 mL in a 350 mL mug | My estimate |
| Power supply | 60 V DC, 100 VA maximum | Class 2 | [37] |

## Evidence against

- **"The environment never changes" is false for food.** The mat stays the same, but the milk ages every hour. A map cannot show that. Only a clock or a thermometer can.
- **Safe room-temperature milk machines are full of sensing.** The NSF 18 draft requires a clock, a lockout and fault detection. [6]
- **Printed robot-friendly containers are the wrong first move.** The part that most needs a new shape is the part you should not print.
- **Hot appliances are designed to resist blind use.** Child locks block it, and the manuals want a person present. [21][25]
- **The finger limits may be too generous.** The lab study's figures for the fingertip pad and palm are about a quarter of the standard's, though the back of the hand is close. [32]

**Evidence for the thesis:** fixed-dose pump bottles and one-press hot-water machines already work with no vision. The thesis survives if "no camera" does not become "no sensors".

## What this means for a coffee robot

**Version 1 (iced).** One mug in a printed nest with a switch and a load cell. A creamer pump bottle and an instant-coffee dispenser or chilled concentrate pump, all bought, in printed docks. One flat pusher. Cold water and ice are added by hand at first.

**Version 1b (real milk).** Load a small bottle of cold milk for one session, start a 4-hour timer, then remove and wash. Better: a small cold box holding the pump and nozzle too.

**Version 2 (hot).** Place a dial-type one-cup dispenser on its own marked spot. The robot presses start only after both mug checks pass. Use 150 mL of water to 100 mL of milk for a drink near 59 °C.

**What the ideal container looks like:** factory-filled, pump permanently attached, one full press per dose, big flat top, a keyed base that fits only its own spot, a covered nozzle, and a written open date. When empty, the whole thing is replaced, so nobody has to clean a tube.

## Gaps

- I could not open the paid text of NSF/ANSI 18, 25, 51 or 169, ISO/TS 15066, ISO 10218 or IEC 60335-2-15. Finger limits come from a secondary article, checked only against the published paper on pain limits.
- The Xiaomi product page could not be reopened for the second check, so its volumes and 30-second relock now rest on the first reading plus matching search results.
- NSF and Nestlé pages blocked access. NSF 25, 51 and 169 scopes are snippet only, and the 30-day creamer claim comes from a reseller. Check the bottle label.
- I found no measured lead transfer from brass print nozzles into food. The concern is real but not quantified.
- I did not find measured bacterial growth in small milk pump tubes; one search on milk growth rates was refused by the search tool. The 4-hour rule stands in for this.
- I found no published force needed to press an airpot, a HotCup button or a creamer pump. Measure with a kitchen scale.
- I found no controlled data on homemade sugar syrup life. Keep it in the fridge.
- I did not confirm an EU-wide chilled temperature, or current prices for most hot-water dispensers.

## Sources

1. FDA Food Code 2026. https://www.fda.gov/media/194741/download (official, opened as PDF)
2. FDA Food Code 2026 landing page. https://www.fda.gov/food/fda-food-code/food-code-2026 (official, opened)
3. GOV.UK, Food hygiene: chilling and freezing. https://www.gov.uk/food-hygiene-businesses/chilling-and-freezing (official, opened)
4. North Dakota bulk milk dispenser procedure, updated August 2026. https://www.nd.gov/dpi/sites/default/files/documents/ChildNutrition/SNP/NDBulkMilkDispenserSOP.pdf (official, opened)
5. Siemens, cleaning the milk system. https://www.siemens-home.bsh-group.com/ae/customer-service/cleaning-care/coffee-machines/eq500/daily-cleaning/milk-system (manufacturer, opened)
6. NSF/ANSI 18 draft revision, issue 13, January 2010. https://standards.nsf.org/higherlogic/ws/public/download/6907/18i13r1.pdf (draft standard, opened)
7. Hong Kong Centre for Food Safety on UHT milk. https://www.cfs.gov.hk/english/multimedia/multimedia_pub/multimedia_pub_fsf_236_04.html (official, opened)
8. Coffee mate 1.5 L pump bottle listing. https://www.directsolutionstexas.com/p/NES13799/Coffee-mate-Liquid-Coffee-Creamer-Sweetened-Original-15-L-Pump-Bottle-/ (retailer, opened)
9. Canadian Food Inspection Agency, formulation controls. https://inspection.canada.ca/en/preventive-controls/dairy-products/dairy-processors/formulation-and-processing-controls (official, opened)
10. Sweetened condensed milk study, Brazil. https://scielo.br/j/cta/a/wpPKthx7MKTkgYLrtDXPSMr/?lang=en (paper, opened)
11. Food safety-based evaluation of 3D printed objects, 2023. https://ojs.bibl.u-szeged.hu/index.php/analecta/article/download/44893/43564/56501 (paper, opened)
12. Effect of dishwasher on 3D printed food-contact material, 2025. https://real.mtak.hu/247468/1/446-article-p135.pdf (paper, opened)
13. Prusa, how to make food grade 3D printed models. https://blog.prusa3d.com/how-to-make-food-grade-3d-printed-models_40666/index.md (manufacturer, opened)
14. 21 CFR 177.1520. https://www.law.cornell.edu/cfr/text/21/177.1520 (regulation, opened)
15. European Commission, food contact legislation. https://food.ec.europa.eu/food-safety/chemical-safety/food-contact-materials/legislation_en (official, opened)
16. CPSC, Avoiding Tap Water Scalds. https://www.cpsc.gov/s3fs-public/5098-Tap-Water-Scalds.pdf (official, opened)
17. A. O. Smith Bulletin 34, CPSC burn chart. https://hotwater.com/info-center/technical-bulletins/bulletin-34.html (manufacturer, opened)
18. Abraham and Diller, hot beverage temperatures, 2019. https://foodsci.oregonstate.edu/sites/agscid7/files/foodsci/attachments/hot-bev-temp.pdf (paper, opened)
19. nidirect, burns and scalds. https://nidirect.gov.uk/articles/keeping-children-safe-burns-and-scalds (official, opened)
20. IEC 60335-2-15:2024 summary. https://webstore.iec.ch/en/publication/70372 (standard summary, opened)
21. Breville VKT111 manual. https://www.breville.co.uk/on/demandware.static/-/Sites-breville-uk-Library/default/dwaba2631c/documents/instruction-manuals/VKT111-VKT111%20-%20Instruction%20booklet.pdf (manual, opened)
22. Kettle Reviews, VKT111. https://www.kettlereviews.co.uk/breville/vkt111-hotcup-hot-water-dispenser (review, opened)
23. Breville VKJ142 manual. https://www.breville.co.uk/on/demandware.static/-/Sites-breville-uk-Library/default/dw3185632d/documents/instruction-manuals/VKJ142_Rev9.pdf (manual, opened)
24. Pickcompass, VKJ142 review, 24 June 2026. https://pickcompass.co.uk/blog/breville-hotcup-hot-water-dispenser-2l-review (review blog, opened; partly contradicted by 23)
25. Xiaomi Mijia Instant Hot Water Dispenser. https://www.mi.com/uk/product/mijia-instant-hot-water-dispenser (manufacturer, opened)
26. Zojirushi water boiler overview. https://store.zojirushi.com/blogs/zojirushi-food-culture-blog/everything-you-need-to-know-about-zojirushi-water-boilers (manufacturer, opened)
27. Bunn airpot specification sheet. https://argo.webstaurantstore.com/documents/specsheets/2342869600021.pdf (datasheet, opened)
28. WebstaurantStore airpot listing. https://www.webstaurantstore.com/bunn-28696-0006-zojirushi-2-2-liter-glass-lined-push-button-airpot/234286960006.html (retailer, opened)
29. InSinkErator instant hot water. https://www.insinkerator.com/us/en/instant-hot-water-dispensers (manufacturer, opened)
30. ISO/TS 15066 force limits explained. https://robotic-industries.com/collaborative-robots/iso-ts-15066-force-limits/ (trade article, opened)
31. Review of ISO 10218:2025 changes. https://arxiv.org/pdf/2602.17822 (paper, opened)
32. Statistical model of biomechanical limits, 2021. https://www.frontiersin.org/articles/10.3389/frobt.2021.667818/full (paper, opened in part)
33. SO-101 safety guidelines. https://www.roboticscenter.ai/hardware/so-101/safety (third-party guide, opened)
34. SO-101 workshop repository. https://github.com/iltlo/so101-robotic-arm-workshop (repository, opened)
35. Machinery Directive 2006/42/EC, Annex I. https://www.legislation.gov.uk/eudr/2006/42/annex/I (law, opened)
36. Schneider Electric, stop button colours. https://www.se.com/ie/en/faqs/FAQ000283554/ (manufacturer, opened)
37. GlobTek, Class 2 supply limits. https://www.globtek.com/en/technical-articles/limited-power-sources-lps-iec62368-1-vs-ul1310-for-ac-dc-power-supplies-and-adapters (manufacturer, opened)
38. FDA Food Code 2022 copy. https://www.wallingfordct.gov/Customer-Content/www/CMS/files/Wallingford_Health_Department/Food/2022_FDA_Food_Code_w_RegAuthority_013123.pdf (official, opened)
39. University of Georgia, cold brew safety. https://fieldreport.caes.uga.edu/can-cold-brew-coffee-make-you-sick/ (university, opened)
40. Starbucks cold brew concentrate. https://athome.starbucks.com/products/cold-brew-multi-serve-concentrate-signature-black (manufacturer, opened)
41. Monin FAQ. https://monin.us/pages/monin-faq (manufacturer, opened)

42. Rao and Fuller cold brew acidity study, 2018, university release. https://www.sciencedaily.com/releases/2018/11/181101085137.htm (news release, opened)
43. Fraunhofer IFF pain-threshold report for the German accident insurers (DGUV), project FP 430, December 2019. https://www.dguv.de/projektdatenbank/0430/ab_18.12.2019_fp430_englisch.pdf (research report, opened)
44. SO-ARM100 / SO-101 parts list. https://github.com/TheRobotStudio/SO-ARM100 (project repository, opened)
45. European Commission, machinery. https://single-market-economy.ec.europa.eu/sectors/mechanical-engineering/machinery_en (official, opened)
46. Regulation (EU) 2023/1230, Annex III. https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32023R1230 (law, opened)

**Snippet-only pages (seen in search results, not opened):** NSF food equipment standards, https://www.nsf.org/nsf-standards/standards-portfolio/food-equipment-standards ; Nestlé Professional creamer, https://www.nestleprofessional.us/coffee-mate/sweet-original-liquid-creamer-2x15 ; Costco creamer listing, https://www.costco.com/p/-/nestl-coffee-mate-coffee-creamer-hazelnut-pump-bottle-507-fl-oz/100381470 ; cold brew pathogen study, https://eurofinsus.com/food-testing/resources/microbial-safety-of-cold-brewed-black-coffee-during-retail ; Georgia cold brew thesis, https://openscholar.uga.edu/record/2327/files/ParraAngelaMS.pdf ; Argos VKJ142, https://www.argos.co.uk/product/1979099 ; Zojirushi CV-DCC40 manual, https://manuals.plus/m/829d2755a02a03593e52bd4089fc60515944b62e1e231e4f3d45cc66fa40cae2 ; drip loop guide, https://www.aqueon.com/-/media/project/oneweb/aqueon/files/us/driploop.pdf ; condensed milk after opening, https://foodhow.com/how-to-store-condensed-milk-after-opening ; milk powder storage, https://agris.fao.org/search/en/records/675abfc00ce2cede71d0103e

## Second-reader check

Checked 24 December 2026 by reopening the cited pages. "Confirmed" means the source says it.

| Id | Verdict | What changed |
|---|---|---|
| safety-01 | Confirmed | Nothing in the claim. Added that UHT milk must also stay at or below 21 °C during its 4 hours. |
| safety-02 | Corrected | The 24-hour interval is for equipment used inside a refrigerated room or area, not just a chilled bottle. A warm nozzle stays at 4 hours. |
| safety-03 | Confirmed | Added the two-bottle carton price ($40.30). |
| safety-04 | Confirmed | Draft allows a valve or similar barrier. Added the rule that leftovers are dumped, and that FDA names the 2006 edition. |
| safety-05 | Corrected | Numbers are right. Added that an alcohol-smoothed print held 512, and that the epoxy was not certified for food. "Buy, do not print" is our advice, not the paper's finding. |
| safety-06 | Confirmed | Added a second chart with slightly shorter times. "Iced only" is our decision. |
| safety-07 | Corrected | The button can refuse to press when water is low or the machine is still hot. The model may be discontinued. |
| safety-08 | Confirmed | None. The mug check and nearby person are our conclusions. |
| safety-09 | Could not check | The page refused access. Search results for Xiaomi's own pages agree. |
| safety-10 | Confirmed | Added that the limit is the 75th percentile of pain onset. |
| safety-11 | Corrected | The tool was a flat, rounded 2 cm² face, not a sharp edge. The gap is about four times on the fingertip pad and palm, but small on the back of the hand. |
| safety-12 | Corrected | Arithmetic is right, but it compared average pressure with peak pressure. A hard 1 cm² pad at 50 N would probably hurt. Advice is now a larger, softer pad. |
| safety-13 | Corrected | The 12 V supply applies to one version. The project's standard parts use 5 V. |
| safety-14 | Corrected | The wording is "must not start unexpectedly". The directive is replaced on 20 January 2027 by a regulation that keeps both rules. |
| safety-15 | Confirmed | Coffee acidity now has an opened source: pH 4.85 to 5.13. |
| safety-16 | Confirmed | None. |
| safety-17 | Confirmed | None. |
| safety-18 | Confirmed | Arithmetic redone: 77 °C and 59 °C. |
