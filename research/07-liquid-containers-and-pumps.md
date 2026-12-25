# Liquid containers and pumps that are already nearly robot-friendly

Research date: 2026-12-24. Numbers in square brackets, such as [1], point to the Sources list. "Snippet only" means I saw the text in a search result but could not open the page. "My estimate" means I worked it out, and the sum is shown.

## Short answer

- **The dose is the easy part.** In a published bench test, an ordinary metal-spring hand pump averaged 4.3 mL (plus or minus 0.1) of water per full press [1]. That is an average over ten presses, not a press-by-press figure. A full press to a hard stop answers most of the "how do you control the measurements?" question.
- **The push is the hard part.** That same pump needed about 21 newtons (N), roughly the weight of 2.1 kg, to reach 90% of its 22 mm stroke with water. Thicker liquids pushed that to 28 or 29 N [1]. A popular low-cost printed arm, the SO-101, is sold as a 500 g payload arm [2], and another maker rates it at only 150 g [3]. That is about 5 N or 1.5 N. A bare arm should not be expected to work a normal pump without a lever or a separate presser.
- **Volume decides the container.** Pumps suit 5 to 30 mL doses: concentrate, creamer, syrup. A 150 mL pour of milk would take about 38 presses of a 4 mL pump. Milk needs a 30 mL food pump, a push tap, or a motor pump.
- **Something very close already exists.** The Coffee-mate 1.5 L bottle has a locked-on pump, holds 300 servings of 5 mL, and needs no fridge [4]. A sister product keeps 30 days once open [5].
- **Best single design for a press-down robot:** a fixed-chamber piston pump of 5 to 10 mL (the syrup-pump family), in a printed holder that adds a wide flat button, a hard stop and a locating foot. Use a push-tap bag or pouch for milk.

## What the evidence says

### The best force and dose data came from a patent

Pump makers' web pages rarely give force or stroke. Aptar's 4 cc HiFlow page gives dose (4 cc) and neck size (28/410 or 33/125), but no force, stroke or tolerance [6]. Silgan's 2 cc ReVive sheet says its lab will measure force, priming and output for customers, which implies those figures depend on the liquid [7].

US patent 11660627 tested six real pumps side by side [1]. This is the strongest data I found. The patent owner has an interest in pump B, so treat B with care; pump A is the ordinary metal-spring control.

| Pump (as named in the patent) | Peak force with water, N | Peak force with shampoo, N | Water, mL per press | Shampoo, mL per press | Full stroke, mm |
|---|---|---|---|---|---|
| A: ordinary metal spring | 21 ± 1 | 28 ± 1 | 4.3 ± 0.1 | 4.2 ± 0.1 | 22 |
| B: patent's plastic spring | 21 ± 1 | 29 ± 2 | 3.9 ± 0.2 | 3.8 ± 0.2 | 22 |
| C: plastic pump, same maker as A | 31 ± 1 | 40 ± 2 | 3.8 ± 0.2 | 3.5 ± 0.1 | 15.5 |
| D: Taplast Mono | 55 ± 6 | 66 ± 7 | 3.9 ± 0.2 | 2.8 ± 0.3 | 13.5 |
| E: Silgan LifeCycle | 30 ± 1 | 41 ± 3 | 4.4 ± 0.2 | 2.6 ± 0.3 | 13.5 |
| F: Hana Eco Green | 28 ± 1 | 38 ± 1 | 3.2 ± 0.1 | 2.3 ± 0.2 | 18 |

Three lessons:

1. **Force varies 2.6 times between pumps of similar output** (21 N against 55 N). Choose the pump by force, not by looks. Shampoo raised every pump's force by 20 to 38% (my arithmetic). Conditioner took pump D to 75 ± 15 N.
2. **Metal-spring pump A kept its dose with thicker liquid, though it needed a third more push. Pumps D, E and F lost about 28 to 41% of their dose.** E fell from 4.4 to 2.6 mL.
3. **All sprang back in under half a second** [1], so the robot does not have to pull the head up. It must simply let go fully.

How the test was run matters. Dose was found by pressing ten times by hand, weighing, and dividing by ten, on at least three packages. Force was measured at 90% of full stroke, so the last push to the hard stop was not measured and may need more. The method section asks for a mean and standard deviation, so the "±" is most likely the spread between packages, **not** the spread from one press to the next. The patent also gives the test speed in two conflicting units: 200 mm per minute beside the tables and 200 mm per second in the method. The test standard ASTM D6534 suggests 35 to 75 mm per second for strokes of this length (snippet only), so force at a robot's real speed should be measured.

Trade sources roughly agree. One Chinese maker's guide gives 15 to 25 N and a 12 to 16 mm stroke for 4 cc pumps, and says low-force versions under 15 N can be requested [8]. That is a second, independent source for roughly 21 N.

### How even is the dose?

- Listed factory tolerances are loose for small pumps: 1.2 ± 0.2 mL, 1.8 ± 0.2 mL and 3.5 ± 0.5 mL [9]. Those are about 17%, 11% and 14% (my arithmetic).
- A syrup-pump maker quotes ± 10% of the rated dose for its own UKS10 pumps, and full output in under 6 presses from new [10]. The check is the average of ten presses, so this too is not a press-by-press figure.
- A cosmetics packager quotes ± 15% on any one press, but 5 to 10% on the average of 50 presses [11].
- A pump maker's guide warns that half-presses are not a reliable way to get half a dose [12]. Always press fully, and choose dose by pump size and press count.

These tolerances describe variation **between** pumps as well as between presses. A robot using one pump can be calibrated: weigh ten presses, divide by ten, and store that number. That removes the fixed offset of that pump. The error left on each press is **not known**: none of these sources measured it with a thin liquid. The nearest figure is a packager's ± 15% on any one press [11]. Weigh presses one at a time to find out.

### Catalogue

Prices are for single or small lots on pages opened in December 2026, unless noted.

| Type | How it doses | Output per action | Tolerance | Stroke and force | Neck | Price | Food use |
|---|---|---|---|---|---|---|---|
| Lotion or soap pump | Piston empties a small chamber | 0.5 to 2 mL normal, 2 to 3.5+ mL high-output [12] | ± 11 to 17% listed [9] | 13.5 to 22 mm, 21 to 55 N for about 4 mL [1] | 24/410, 28/410, 33/410 [9] | Not found in small lots | Not food-rated by default |
| Treatment pump | Same, smaller | 0.1 to 0.5 mL [13] | Not found | Not found | Not found | Not found | Cosmetic |
| Airless pump | Chamber plus rising piston or collapsing bag | 0.15 to 0.5 mL typical [14]; 1 mL largest from Silgan [15]; 5 mL from RPC Bramlage's XL5 [43] | 3.2% average, 6.7% worst in a supplier's own test at 5,000 cP, far thicker than milk [16] | 3.5 to 5.2 N claimed, doubtful (see below) [16]; stroke not found | Silgan 32 or 48 mm [15] | Not found | Cosmetic; food approval not found |
| Foam pump | Mixes liquid with air | 0.4 to 1 mL liquid [13] | 7.5% average, 14.2% worst [16] | Not found | Not found | Not found | Wrong tool: milk would foam |
| Syrup pump | Piston, full stroke | 7.4 mL (1/4 oz) TableCraft [17]; 10 mL full or 5 mL half, SHOTT [18]; 3 mL Monin [19] | ± 10% [10] | Not published | 28 mm [17][19]; 38 mm [18] | $3.82 [17]; $7.79, minimum 6 [18]; $3.79 [19] | Yes |
| Sauce pump | Same, larger | 15 mL (1/2 oz) Torani [20]; 5 to 30 mL Chinese range [21] | Not stated | Not published | 38 mm [20]; 28 to 52 mm [21] | $7.79, minimum 6 [20]; $0.18 to $1.20 at 1,000 pieces [21] | Yes |
| Steel condiment pump | Piston with spacer collars that shorten the stroke | Up to 30 mL in 3.7 mL (1/8 oz) steps [22] | Not stated | Under 5 lbf (22 N) for the related 07794 pump (snippet only, retailers) | Fits a jar | $168.49 [22] | Yes, NSF certified |
| Creamer pump bottle | Locked-on piston pump | 5 mL (1,500 mL / 300) [4] | Not stated | Not found | 38/400 [10] | $29.94 for 1.5 L [4] | Yes |
| Valved squeeze bottle | Slit silicone valve opens under pressure | Whatever is squeezed | None built in | Opens at 25 to 28 inches of water, about 6 to 7 kPa [23] | Various | Not checked | Food versions exist |
| FIFO Portion Pal | Squeeze plus a portion ring | 1/2 oz or 1 oz rings | None found | Not found | Own cap | $16.59 for a 24 oz bottle [24] | Yes |
| Squeeze-to-measure bottle | Squeeze fills a marked top chamber, then tip | Up to 30 mL [25] | None found | Squeeze, then tip | Own | Not shown | Not checked |
| Bar optic | Gravity fills a sealed chamber; pushing swaps the valves | 25 mL [26] | About 2%: 0.7 mL on 35 mL in withdrawn UK guidance [27] | Push; force not published | Cork in bottle | £4.04 plus tax [26] | Made for spirits |
| Bag-in-box push tap | Flows while pressed | About 32 mL per second (1.1 oz/s) [28] | None: needs timing or weighing | 18 N first press, then 13 N average [28] | Bag fitting | Not found | FDA and EU food rules [28] |
| Airpot | Bellows pushes liquid up a tube | Not published | None | Not found | n/a | Not checked | Yes |
| Syringe | Piston position is the dose | Any | Very fine | Small prefilled syringe: 3.9 N to start, 1.2 N to keep moving [29] | n/a | Not checked | Buy food or oral grade |

### Airless pumps: usually small, and the "gentle" claim is weak

An airless bottle has no straw. Each press empties a small chamber. The spring return then creates a vacuum, and a piston in the base slides up behind the product [14]. Liquid always sits against the pump, so there is no straw to suck air near the end. That is why the dose stays more even. Claimed emptying is 90 to 98%, against 70 to 80% for ordinary pumps [14]. Another trade source disputes this, giving ordinary pumps at least 95% for watery products [11].

Sizes run from 5 to 200 mL [14]. Silgan's Pearl comes in 50, 100, 150 and 200 mL with a 1 mL dose [15]. Search results also list 250 and 500 mL jars (snippet only).

For coffee:

- **Milk: no.** At 1 mL a press, 150 mL is 150 presses. Bigger ones exist: RPC Bramlage launched a 5 mL airless pump, the XL5, for bottles of 500 to 1,000 mL [43], but that is still 30 presses. I did not confirm it is still sold. Silgan lists Pearl for medium to high-viscosity formulas [15], and milk is thin.
- **Force: do not rely on the 3.5 to 5.2 N figure.** The same page says airless pumps need about 20% **more** push than ordinary pumps [16]. That would put ordinary pumps near 3 to 4 N, far below the 21 N measured in the patent [1] and the 15 to 25 N in the maker's guide [8]. Silgan does describe Pearl as extremely low force, but gives no number [15].
- **Strong concentrate: possibly.** Five presses for 5 mL, with the force unknown. No source tested coffee in one, and the makers sell them for cosmetics.
- They can also need 5 to 10 presses before first use [14].

### Thin liquids: the sources disagree

Milk is close to water. Raw milk is 3.4 cP (centipoise, a thickness unit; water is about 1) at 0 °C and 2.6 cP at 10 °C [30]. A packaging firm puts lotion pumps' working range at 100 to 10,000 cP [13]. Another says accuracy falls below 1,000 cP [16], and a third advises against 4 cc pumps from 100 to 1,000 cP [8].

Yet the patent measured steady doses with plain water in six pumps [1]. I trust the measurement over the sales pages for **dose**. It did not report **dripping**, so drips remain the open risk. I found no test of milk, half and half or coffee concentrate in a lotion pump.

Four designs fight drips:

- **Suck-back valve:** the outlet valve moves backwards on the return stroke and pulls the last drop into the nozzle [31].
- **Suck-back chamber:** a small space expands after each press and draws leftovers back [32].
- **Slit silicone valve:** opens at 25 to 28 inches of water and snaps shut at 16 to 18 [23]. It holds back a full upside-down bottle.
- **Push tap that seals at the outlet:** the Mustang sheet claims no after-drip [28].

### Products that already pump creamer or coffee

- **Coffee-mate 1.5 L pump:** 300 servings, 5 mL serving size, no refrigeration, $29.94 [4]. That gives 5 mL a pump (1,500 / 300). A pump maker's fit chart also lists 5 mL for this bottle [10]. Nestlé's statement that one pump equals one creamer tub is snippet only, as is its instruction not to refrigerate or freeze the bottle. The pump is tamper-proof and non-removable; a sister plant-based product keeps 30 days open and six months sealed [5]. A retailer warns that chilling can clog it (snippet only).
- **Javy-type coffee concentrate:** 5 mL (1 tsp) serving, 35 per 6 oz bottle, with third-party screw-on pumps (snippet only). Sellers disagree on the pump dose, from 2 mL to 5 mL.
- **Monin cold brew concentrate:** mix 1 to 7, about 30 mL per drink, no refrigeration needed, and a matching 7.4 mL pump at $3.79 [33]. Four presses make a drink. The flavour I checked was out of stock; an unsweetened version was offered at $20.99.
- **Nescafé Espresso Concentrate:** 50 mL into 250 mL cold milk; use within 14 days of opening, refrigerated [34]. No pump is supplied.
- **Condensed-milk pump:** 30 mL per press, 490 baht, with an 1,100 mL glass bottle [35]. This proves a thick dairy product can be pumped at useful volume.
- **Chilled creamer pump:** Server 94000, up to 30 mL a press in 3.7 mL steps, cold for up to four hours on ice packs, $715 list [36].
- **SureShot dairy dispenser:** the café answer to this exact problem. Fridge, button panel and portion control in one box, at $3,849 [37]. No accuracy figure is published.

I could not confirm a pump size for International Delight, and found no pump bottle of **fresh** milk.

### Hygiene

Fresh milk should stay below 40 °F (4 °C) and not sit at room temperature [38]. Food rules adopted in Minnesota call for cleaning surfaces that touch perishable food every 4 hours, stretching to 24 hours for equipment used in a room at 41 °F or below [39]. There is an exception: containers that hold the food in cold storage may instead be cleaned when they are empty [39]. So a milk container that lives in a fridge is treated more gently than one on a mat. Those rules bind businesses, not homes, but they are a fair guide. A pump has hidden springs and valves. The TableCraft syrup pump's listing says it cannot be taken apart for cleaning [17]. Fresh milk in a pump that cannot be opened is a bad idea.

### Milk systems the first pass missed

- **The canteen milk dispenser.** The milk comes in a 3, 5 or 6 gallon bag with its own throwaway tube. The tube threads through a pinch valve and a weighted handle keeps it squeezed shut. Lifting the handle lets milk flow, and one patented version draws the last drops back up the tube [46]. The robot's job would be one simple move on a big handle, and the tube is replaced with the bag. It still has no built-in dose.
- **A pump built into the pack.** PSG's Quantex sells single-use rotary pumps fitted to bag-in-box packs, and markets them for milk, cream and yoghurt with no machine parts to clean (snippet only: https://www.psgdover.com/quantex/markets/food-beverage). This needs a motor drive rather than a press.

### Which container for a robot that only presses down?

Scores are my judgement from the evidence above.

| Design | Dose control | Push needed | Volume per action | Drip risk | Refill and clean | Verdict |
|---|---|---|---|---|---|---|
| Syrup or lotion-type piston pump | Good, fixed | About 21 N or more | 3 to 30 mL | Medium | Flush; many do not open | **Best for concentrate and creamer** |
| Airless pump | Good, fixed | Unproven; 4 to 5 N claimed | Usually up to 1 mL, 5 mL at most found | Low | Hard to refill cleanly | Only for tiny doses |
| Syringe or piston cartridge | Best, any volume | Low if narrow, but needs precise travel | 1 to 60 mL | Medium | Opens fully, easy to wash | **Best if the presser is a motor and screw** |
| Squeeze bottle with slit valve | Poor alone | Varies as it empties | Any | Low | Very easy | Needs a scale |
| Bag or pouch with push tap | Poor alone; timed or weighed | 13 to 18 N, sideways on the front-push Mustang; top-push taps exist [44], force not published | About 32 mL/s | Low | Discard the bag; nothing to wash but the tap | **Best for milk** |
| Bar optic, bottle upside down | Very good with spirits; may misfire with water | Push up, or lower it onto the mug | 25 or 35 mL | Low | Rinse; sugary liquids gum it up | **Dark horse for thin liquids** |

The optic deserves attention. A UK-approved pourer (certificate 3102) dispenses exactly one 25 mL chamber when it is **pressed down onto the rim of the glass** [40]. The inlet and outlet are never open together, so holding it too long cannot over-pour. That is the thesis in one product, already accepted for legal trade. It is approved for spirits, and nobody appears to have tested milk. **There is a warning in the certificate itself:** because of surface tension, the device may sometimes not work correctly with plain water [40]. Milk and coffee are mostly water, so test this before relying on it. The design is not new either: it was first approved in August 2018, and the October 2025 revision mainly changed the named manufacturer. The approval runs to August 2028.

### Features a robot-friendly container should have

| Feature | Why, with evidence |
|---|---|
| Wide flat press surface | The robot may miss by a few millimetres. An off-centre push at 21 N tips a bottle. The Mustang tap's thumb area is only 19 mm [28]. Aim for 40 mm or more (my estimate). |
| Self-centring foot | A cone or key in the mat takes up placement error and resists tipping. No direct test found; standard fixture practice. |
| Fixed height | A 13.5 to 22 mm stroke [1] leaves little room for error in height. |
| Hard stop | Doses are only valid at full stroke [12]. The robot presses "until it stops" and need not judge distance. |
| Adjustable stop collar | Server pumps already set portions with collars [36]. Swap a printed ring to change the recipe. |
| Spring return | Tested pumps returned in under 0.5 s [1], so the robot only pushes. |
| Low force | US accessibility rules cap operable parts at 5 lbf (22 N) [41]. Accessible design is a ready-made source of robot-friendly parts. |
| No-drip nozzle | Suck-back or slit valve [23][31]. |
| One-way fit and locked pump | Coffee-mate locks its pump for food safety [5]. A keyed foot stops milk going in the coffee spot. |
| Readable identity | An optional tag or notch pattern checks that the right container is present. No evidence gathered here; design judgement. |

## Numbers to design with

| What | Value | Range | Source |
|---|---|---|---|
| Press force, about 4 mL pump, water, at 90% of stroke | 21 N | 21 to 55 N | [1] |
| Same, thicker liquid (shampoo) | 28 N | 28 to 66 N | [1] |
| Suggested presser rating | 60 N | n/a | My estimate: covers every tested pump with water, and all but pump D (66 to 75 N) with thicker liquid |
| Stroke, about 4 mL pump | 22 mm | 13.5 to 22 mm | [1] |
| Suggested presser travel | 40 mm | n/a | My estimate: 22 mm stroke + 18 mm clearance |
| Spread of ten-press averages between packages, water | ± 0.1 mL on 4.3 mL (2.3%) | 2 to 5% | [1], my arithmetic; not press-by-press repeatability |
| Factory tolerance | ± 10% | ± 5 to 17% | [8][9][10] |
| Presses to prime | Under 6 (syrup) | 1 to 10 | [1][10] |
| Return time | Under 0.5 s | n/a | [1] |
| Concentrate per drink | 5, 30 or 50 mL by brand | 5 to 50 mL | snippet, [33][34] |
| Creamer per press | 5 mL | n/a | [4] |
| Push tap force | 13 N, first press 18 N | n/a | [28] |
| Push tap flow at 4 in head | 32.5 mL/s | Falls as the bag empties | [28] |
| Time for 150 mL through the tap | 4.6 s | n/a | My estimate: 150 / 32.5 |
| Flow when the head halves | 71% of the start | n/a | My estimate: flow follows the square root of height, √0.5 |
| SO-101 payload | 500 g seller, 150 g rival maker | 1.5 to 4.9 N | [2][3] |
| SO-101 push from one 12 V shoulder motor, 20 cm out | 4.9 N at rated load | 14.7 N at stall, which overheats the motor | My estimate: 10 and 30 kg·cm [45] divided by 20 cm |
| Lever needed for 21 N from 5 N | About 4.3 to 1, so 95 mm of arm travel | n/a | My estimate: 21 / 4.9; 22 mm × 4.3. No margin for friction or thicker liquid; 6 to 1 is safer |

## Evidence against

- **A motor pump probably beats all of this on dose.** In a smart-bartender study, peristaltic pumps (rollers squeezing a tube) aimed at 50 mL and averaged 49.92 mL of milk over ten doses, 0.16% off [42]. The study does not report how much single doses varied, so this shows a small average error, not proven repeatability, and it is not a like-for-like comparison with the hand-pump figures. No pressing, no placement, no robot arm. The honest question is why a robot should press a bottle at all. Fair answers are cheap swappable containers, no wetted machine parts, and one robot serving many products.
- **"Robots should be good at pushing" is only half true.** Position is easy. Force is not, for hobby arms.
- **Volume is awkward.** Everyday pumps give 1 to 10 mL. A latte's worth of milk needs a different device.
- **Fresh milk undermines the "leave it on the mat" idea.** It needs cold and frequent cleaning.
- **Squeezing is the weaker half of the thesis.** Squeeze bottles have no built-in dose. Pressing to a hard stop does.
- **The bottle is not a fixed environment.** Level drops, pumps lose prime, sugar gums valves. Reviewers of a cheap syrup pump report some leaks and clogs [17]. A no-sensor robot would not notice an empty bottle.

## What this means for a coffee robot

1. **Version one, iced:** concentrate from one press (5 mL) or four presses (30 mL), creamer from one press (5 mL), plus cold water or milk from a push tap. Shelf-stable concentrate and creamer avoid most of the fridge problem.
2. **Do not print the wet parts.** Buy a food-grade pump: the TableCraft one is $3.82 singly, while the SHOTT and Torani ones are $7.79 each but sold in sixes. Print the holder, button cap, stop collar and foot.
3. **Do not rely on a bare arm to press.** Build a small down-only presser rated around 60 N (a motor with a screw or cam), or put a lever of about 6 to 1 on each container. The lever could be part of the robot-friendly container itself.
4. **Answer to the measurement question:** full stroke, hard stop, count presses, calibrate by weighing ten presses one at a time, so both the average and the spread are known.
5. **Add one cheap sensor.** A kitchen-scale sensor under the mug keeps the "no camera" rule. It also catches empty bottles, lost prime and a missing mug, and it turns the push tap into a measured one.
6. **First test:** three pumps, cold milk and concentrate, 50 presses each, weighed, with drips counted for a minute after each press. This fills the largest gap below.

## Gaps

- No published dose, drip or foaming test of milk, half and half or coffee concentrate in any hand pump.
- No force or stroke figures from Aptar, Silgan, Rieke or Berry product sheets. They supply these on request.
- No published force for syrup, sauce or creamer pumps. The 21 N figure is from a personal-care pump. A 30 mL pump may need more.
- No measured press-to-press spread for any hand pump with a thin liquid. The published "±" figures are averages of ten presses, supplier tests in thick fluid, or factory tolerances.
- Thickness of half and half, coffee concentrate and syrup: no good table found.
- International Delight pump volume, airpot volume per press, and the legal tolerance for a 25 mL optic not confirmed.
- Nestlé, Monin help, Costco and some retailer pages blocked automated reading, so those facts are snippet only.
- Many trade figures come from packaging sellers' blogs with no test report. Treat [8], [11], [13], [14] and [16] as rough.
- SO-101 payload is not the same as downward push. Nobody seems to have published a push test.

## Sources

| No. | Title | URL | Type | Opened |
|---|---|---|---|---|
| 1 | US11660627B2, Recyclable pump dispenser | https://patents.google.com/patent/US11660627B2/en | Patent | Yes, most of it |
| 2 | Seeed SO-101 arm kit | https://www.seeedstudio.com/SO-101-Low-Cost-AI-Arm-Kit-Pro-p-6427.html | Retailer | Yes |
| 3 | SO-ARM 102 README (compares SO-101) | https://raw.githubusercontent.com/roboninecom/SO-ARM-102/main/README.md | Repo | Yes |
| 4 | Coffee-mate French Vanilla pump bottle | https://www.mycoffeesupply.com/coffee-mate-french-vanilla-liquid-pump-bottle | Retailer | Yes |
| 5 | Vending Times, plant-based creamer in a pump bottle | https://www.vendingtimes.com/blogs/nestl-professional-beverages-introduces-first-plant-based-creamer-in-a-pump-bottle/ | News | Yes |
| 6 | Aptar HiFlow | https://www.aptar.com/products/beauty/hiflow/ | Official | Yes |
| 7 | Silgan ReVive 2cc sheet | https://silgandispensing.com/wp-content/uploads/2023/03/ReVive-2cc-One-Pager-01.25-HR-2.pdf | Datasheet | Yes |
| 8 | Yuyao Jinhai 4cc pump guide | https://www.jhglassball.com/news/4cc-lotion-pump-the-complete-guide-to-dosage-compatibility-and-choosing-the-right-pump-for-your-product.html | Maker blog | Yes |
| 9 | Lotion pump listing, Plastemart | https://www.plastemart.com/plastic-packaging-films-bags-furniture-houseware/sprayers-dispensers-pumps-lotion-pump-china/3009/pr | Retailer | Yes |
| 10 | UKPACK syrup pump guide | https://www.ukpackchina.com/syrup-pump-guide/ | Maker guide | Yes |
| 11 | Vellapack, airless vs pump | https://vellapack.com/blog/airless-vs-pump-bottle-for-serum | Maker blog | Yes |
| 12 | Boyu, output per stroke | https://www.boyupackaging.com/lotion-pump-output-per-stroke/ | Maker blog | Yes |
| 13 | Yolanda, lotion pump engineering | https://www.youlandapackaging.com/blogs/lotion-pump-principles-structure-and-types-an-engineering-deep-dive/ | Maker blog | Yes |
| 14 | Yolanda, how airless works | https://www.youlandapackaging.com/blogs/how-does-an-airless-pump-bottle-work-the-engineering-behind-zero-air-dispensing/ | Maker blog | Yes |
| 15 | Silgan beauty catalogue | https://silgandispensing.com/wp-content/uploads/2023/03/Beauty-Catalogue-06.25-HR.pdf | Datasheet | Yes |
| 16 | Aonux pump comparison | https://aonux.com/comparative-analysis-of-various-lotion-pump-heads-design-functionality-and-applications/ | Maker blog | Yes |
| 17 | TableCraft 66128 syrup pump | https://www.webstaurantstore.com/tablecraft-66128-coffee-syrup-pump-25-oz/80866128.html | Retailer | Yes |
| 18 | SHOTT 0.33 oz pump | https://www.webstaurantstore.com/shott-0-33-fl-oz-pump-for-1-liter-glass-bottles/711SYPPUMP10.html | Retailer | Yes |
| 19 | Monin 3 mL pump | https://www.webstaurantstore.com/monin-3-ml-concentrated-flavor-pump/544P225.html | Retailer | Yes |
| 20 | Torani 0.5 oz sauce pump | https://www.webstaurantstore.com/torani-5-oz-sauce-pump/712P1521.html | Retailer | Yes |
| 21 | Food-grade sauce pump, Made-in-China | https://cosmetics-packaging.en.made-in-china.com/product/vJcRrwSHHmYo/China-38-400-38-410-38-415-Food-Grade-Sauce-Dispenser-Pump-for-Honey-Chocolate-Gallon-Bottles.html | Retailer | Yes |
| 22 | Server 1 oz steel condiment pump | https://www.webstaurantstore.com/server-stainless-steel-condiment-pump/71883000.html | Retailer | Yes |
| 23 | US5439143, slit silicone valve | https://patents.google.com/patent/US5439143 | Patent | Yes, part |
| 24 | FIFO Portion Pal 24 oz | https://www.webstaurantstore.com/fifo-innovations-280-1932-portion-pal-24-oz-portion-control-fifo-squeeze-bottle/3592801932.html | Retailer | Yes |
| 25 | McMaster squeeze-to-measure bottle | https://www.mcmaster.com/product/14925T9/ | Retailer | Yes |
| 26 | Beaumont K493 25 mL optic | https://www.easyequipment.com/k493.html | Retailer | Yes |
| 27 | UK liquor measuring guidance (2011, withdrawn 2021) | https://assets.publishing.service.gov.uk/media/5ff6f0048fa8f53b71de9cfd/intoxicating-liquor-guidance-version2__1_.pdf | Official | Yes |
| 28 | Rapak Mustang push tap sheet | https://cdn.shopify.com/s/files/1/0410/1075/7795/files/Mustang_sheet.pdf | Datasheet | Yes |
| 29 | Break-loose and glide force in syringes | https://eu-assets.contentstack.com/v3/assets/blt0a48a1f3edca9eb0/blt62d77174b97943ac/68013c339ae250582475f34f/23-4-Jadhav.pdf | Paper | Yes, part |
| 30 | Engineering Toolbox, food viscosities | https://www.engineeringtoolbox.com/absolute-viscosity-foods-d_1827.html | Other | Yes |
| 31 | US5687877A, suck-back outlet valve | https://patents.google.com/patent/US5687877A/en | Patent | Yes |
| 32 | US10667655B2, vacuum anti-drip | https://patents.google.com/patent/US10667655B2/en | Patent | Yes |
| 33 | Monin 7:1 cold brew concentrate | https://www.webstaurantstore.com/monin-maple-pumpkin-cold-brew-coffee-7-1-concentrate-1-liter/544SYPFT342F.html | Retailer | Yes |
| 34 | Nescafé Espresso Concentrate Black (NZ) | https://www.nescafe.com/nz/coffees/espresso-concentrate-black | Official | Yes |
| 35 | Koffeemart condensed milk pump | https://www.koffeemart.com/en/product/1936/%E0%B8%AB%E0%B8%B1%E0%B8%A7%E0%B8%9B%E0%B8%B1%E0%B9%8A%E0%B8%A1%E0%B8%99%E0%B8%A1%E0%B8%82%E0%B9%89%E0%B8%99%E0%B8%AB%E0%B8%A7%E0%B8%B2%E0%B8%99-30-ml-%E0%B8%82%E0%B8%A7%E0%B8%94%E0%B9%81%E0%B8%81%E0%B9%89%E0%B8%A7-1100-ml | Retailer | Yes |
| 36 | Server 94000 chilled dispenser | https://server-products.com/equipment/pumps/cold-food-dispensers/Chilled-Thin-Food-Dispenser-94000.htm | Official | Yes |
| 37 | SureShot IntelliShot 2.0 | https://www.webstaurantstore.com/sureshot-solutions-ac220-v2pct-intellishot-2-0-2-tank-dairy-dispenser-120v/93B220PCT.html | Retailer | Yes |
| 38 | Clemson, safe handling of milk | https://hgic.clemson.edu/factsheet/safe-handling-of-milk-dairy-products/ | Official | Yes |
| 39 | Minnesota Rule 4626.0845 | https://www.law.cornell.edu/regulations/minnesota/Minn-R-4626-0845 | Standard | Yes |
| 40 | UK type approval certificate 3102 rev 2 (Oct 2025) | https://assets.publishing.service.gov.uk/media/68f2215328f6872f1663f002/UK-certificate-3102-revision-2.pdf | Official | Yes |
| 41 | US Access Board, operable parts | https://www.access-board.gov/ada/guides/chapter-3-operable-parts/ | Standard | Yes |
| 42 | Smart bartender dosing study, MDPI Inventions 2019 | https://mdpi.com/2411-5134/4/2/26/html | Paper | Yes |
| 43 | RPC Bramlage XL5 5 mL airless pump (about 2018) | https://resources.made-in-china.com/article/industry-view/pqXJzRHrsxlN/RPC-Bramlage-Launches-New-Airless-Pump-for-Large-Dose | News | Yes (second reader) |
| 44 | Liquibox self-closing taps, including VINItap top push | https://www.liquibox.com/worldwide-dispensers/offering/self-closing-taps/ | Official | Yes (second reader) |
| 45 | Waveshare ST3215 servo specifications | https://docs.waveshare.com/ST3215_Servo | Official | Yes (second reader) |
| 46 | US5938078A, valve for beverage dispenser (milk) | https://patents.google.com/patent/US5938078A/en | Patent | Yes, part (second reader) |

Snippet-only facts and where they surfaced: Server 07794 under 5 lbf (https://www.katom.com/003-07794.html); ASTM D6534 test speed (https://store.astm.org/d6534-18.html); Coffee-mate "one pump equals one single", do not refrigerate, and clogging when chilled (https://nestleprofessional.us/node/673, https://www.costco.com/p/-/100381452); Javy serving size and pump doses (https://netrition.com/products/coffee-concentrate-by-javy-coffee, https://www.amazon.com/Coffee-Syrup-Bottle-Precise-White/dp/B0HL64Q4LP); large airless jars (https://www.makeupcontainerexperts.com/pet-airless-pump-jars-100-200-250-500ml-p5782125.html); FIFO 1/2 oz ring (https://www.wasserstrom.com/restaurant-supplies-equipment/fifo-p9150-6-portion-pal-blue-1-2-oz-portion-control-ring---6---pk-6014998).

## Second-reader check

Checked 2026-12-24 by opening the cited pages again. "Confirmed" means the page says it. Wrong wording was fixed in place above.

| Id | Verdict | What changed |
|---|---|---|
| liquid-containers-01 | Corrected | Numbers are right. Force was taken at 90% of stroke, not at the hard stop, and dose is a ten-press average, so ± 0.1 mL is not press-to-press repeatability. |
| liquid-containers-02 | Corrected | Water figures are right. Added what was left out: shampoo raised force to 28 to 66 N, and conditioner reached 75 N on one pump. |
| liquid-containers-03 | Confirmed | Both payload figures are there. They are ratings, not tests. Added a torque estimate that agrees: about 5 N at rated load, 20 cm out. |
| liquid-containers-04 | Confirmed | A pump maker's chart also lists 5 mL for this bottle. |
| liquid-containers-05 | Confirmed | Applies to one almond-milk product announced in November 2019. The short answer had applied its 30 days to the ordinary bottle; fixed. |
| liquid-containers-06 | Corrected | The ± 10% is for the maker's own UKS10 pumps and is checked as a ten-press average. |
| liquid-containers-07 | Corrected | Prices and sizes are right, but SHOTT and Torani are sold in sixes. |
| liquid-containers-08 | Corrected | The volumes are ten-dose averages. Single-dose spread is not reported, so "doses better than any press-down container" is likely but not proven. |
| liquid-containers-09 | Contradicted | The source says airless pumps need about 20% more push than ordinary ones, so its force figures do not fit the patent. A 5 mL airless pump has also been launched. "Not for milk" still stands. |
| liquid-containers-10 | Confirmed | 18 N, 13 N, 1.1 oz per second and the 4.6 s sum all check. It is a water test, and the push is sideways. |
| liquid-containers-11 | Corrected | Operation is as described, but the certificate warns it may misfire with water. First approved in 2018. |
| liquid-containers-12 | Corrected | Listing figures are right (it has four pumps, not two). Weigh presses singly, or the spread stays hidden. |
| liquid-containers-13 | Confirmed | The guide is about people half-pressing. A robot could hold a shorter stroke, so a printed stop collar is a fair test. SHOTT itself advertises half presses. |
| liquid-containers-14 | Confirmed | Pressures and the kPa conversion check. The need for a scale is the researcher's inference. |
| liquid-containers-15 | Confirmed | 50 mL in 250 mL, 14 days refrigerated. |
| liquid-containers-16 | Confirmed | The flavour cited is out of stock. |
| liquid-containers-17 | Corrected | The 4-hour and 24-hour rules are right, but containers in cold storage may be cleaned when empty. |
| liquid-containers-18 | Confirmed | All figures match the maker's page. |

**What this changes for the design:** a full press on a cheap pump is still the best starting point. But nobody has published how even single presses are with thin liquids, and the push needed is likely higher than 21 N in real use. Both can be settled with one kitchen scale and one afternoon of testing.
