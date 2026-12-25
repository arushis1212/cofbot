# How to control the measurements without cameras or AI

Notes written 2026-12-24. Prices are US list prices seen that day unless noted. "My estimate" means arithmetic shown here, not a published figure. "Snippet only" means I saw it in search results but could not open the page.

## Short answer

- **Let the container do the measuring, then let one scale check it.** A pump gives roughly the same amount each press. A scale under the mug says whether it really arrived. Neither needs a camera or AI.
- **The spread between presses is not the main problem.** Good pumps vary by about 3% per press, and that shrinks as presses add up. The real dangers are a steady offset (every press is 7% short), a pump that has lost its prime, and an empty bottle. More presses do not fix any of those.
- **Idle time is the trap.** In a lab study of hospital dispensers, some thin-liquid pumps gave almost nothing on the first press after hours of rest. A pump can be very steady in constant use and still do this. A blind robot that counts presses would make a weak drink and never know.
- **About $10 to $20 of parts fixes most of it.** A load cell (a metal bar that senses weight) plus its amplifier costs $8.90 to $20.45, not counting the small controller board that reads it. Expect the scale to be right within about ±1 g typically and ±2 g at worst if set up well (my estimate). Drips and overshoot come on top.
- **The thesis survives with one edit.** No camera and no AI: yes. No sensing at all: only for a demo. Commercial milk dispensers are still calibrated on a scale.

## What the evidence says

### Ways to measure a dose

| Method | Typical error | Cost | Cleaning and drip | How it drifts |
|---|---|---|---|---|
| Count full pump strokes | Lab test of 3 wall pumps, 80 presses: 1.56 ± 0.04 mL and 1.47 ± 0.04 mL (about 3%), but 1.75 ± 0.3 mL (17%) for a leaky one ([study](https://pmc.ncbi.nlm.nih.gov/articles/PMC7310242)) | $4.69 for a 0.25 oz (7.4 mL) syrup pump, minimum order 6 ([retailer](https://www.webstaurantstore.com/monin-25-oz-syrup-pump/544P230.html)) | Strip and wash; nozzle can drip | Loses prime when idle; worse as the bottle empties |
| Partial stroke of a piston or syringe | Lab robot: ±0.7% offset, 0.15% spread at 1 mL ([Opentrons](https://docs.opentrons.com/ot-2/pipettes/)). Expect 1 to 2% for a home build (my estimate) | About $175 per open-source syringe pump plus $100 controller ([Karpova Lab](https://karpova-lab.github.io/syringe-pump/v4.0)) | Barrel and seal need washing; little drip if pulled back slightly | Seal wear, trapped air |
| Peristaltic pump (rollers squeeze a tube) | 7 to 11% short even after the pump's built-in 15-second calibration, but repeatable to 0.5 to 0.7% at 20 to 100 mL. At 10 mL the spread was 10%, partly because the tube was moved ([vendor test, one pump, water](https://www.dfrobot.com/blog-23157.html)) | $24.90 to $24.95 ([DFRobot](https://www.dfrobot.com/blog-23157.html), [Adafruit](https://www.adafruit.com/product/1150)) | Easiest: only the tube touches milk. Buy food-grade tube; the bundled one is not | Tube wears; moving the tube changed doses |
| Gear pump | No number I could open. Some liquid always slips back through the gears, and slip grows with wear ([Micropump guide](https://www.michael-smith-engineers.co.uk/mse/uploads/resources/useful-info/Positive-Displacement-Pumping-Guides/Micropump-guide-to-gear-pump-repeatability.pdf)) | Not priced | Milk sits inside the gears: poor choice | Wear, thickness of liquid |
| Gravity and pinch valve, by time | Flow slows as the tank empties. One design runs 1 oz (30 mL) in 0.4755 s ([patent](https://patents.google.com/patent/US8534497B2/en)), so 10 ms of timing error is about 0.6 mL or 2% (my estimate) | Lab valves are costly; a servo pinching a tube is the cheap version (my suggestion) | Very good: only the tube touches milk | Tank level, valve delay |
| Flow meter | ±5%, but only above 2 L/min; 450 pulses per litre ([DFRobot](https://dfrobot.com/product-1517.html)) | $8.99 | Has a wheel in the milk | Fails at slow flow |
| Weigh the mug | About ±1 g (my estimate, below) | $8.90 to $20.45 | Touches no food | Temperature, but re-zeroing removes it |
| Pre-portioned packs | UK rules tolerate 9% short on 5 to 50 g packs and 4.5% on 100 to 200 g ([trading standards](https://www.bromley.gov.uk/leaflet/122651/7/709/d)) | Per-pack cost and waste | None | None |
| Auger (powder screw) by turns | Vending canister patent (Nestlé, granted 2004, its own tests): about 4.2% spread for the ordinary type; 3.4%, 1.3% and 1.3% for three improved ones ([patent](https://patents.google.com/patent/US6834779B2/en)) | Not priced | Steam makes powder cake (my judgement) | Ordinary canister faded after fewer than 17 throws with about half the powder still inside |

Two of these deserve a warning. The cheap flow meter gives one pulse per 2.2 mL, so 30 mL is only about 13 pulses, and small pumps run far below its working range (my arithmetic). And hobby peristaltic pumps are slow: at 1.29 mL per second, 150 mL of milk takes about two minutes.

### The pump problem nobody expects

- Hungarian and Swiss researchers tested 22 hand-rub dispensers in a lab. Seven (32%) lost over 30% of their dose after 8 hours idle. In one dispenser already known to be leaky, gel stayed at 97% of the dose after 4 hours idle while thin liquid fell to 1%, because its one-way valves let liquid run back down. The three dispensers tested press by press recovered within three presses ([study](https://pmc.ncbi.nlm.nih.gov/articles/PMC7310242)). Cold milk and coffee concentrate are thin liquids.
- **Steady in use does not mean safe after a rest.** The two pumps with only 3% spread in constant use (B and E in the study) lost 96% and 52% of their dose after 8 hours idle. In those two, the second press was even smaller than the first. So choose a pump by an overnight test, not by a string of quick presses.
- **Good pumps exist.** Nine of the 22 (41%) lost less than 5% even after 12 hours. Age was not the cause: 8 of the 10 worst were new. A lower liquid level made the loss worse.
- A 2023 follow-up by two of the same researchers tested 13 more dispensers. Some gave half their dose after only 5 minutes idle ([study](https://acta.uni-obuda.hu/Bansaghi_Haidegger_137.pdf)). In one of them, doses faded over the last 23 mL or so before it ran dry, so an emptying bottle can give weak doses before it gives none.
- In a German hospital, only 164 of 834 working dispensers (19.7%) gave a full dose on the first press. After two extra presses 90% gave a full dose, and after three 98% ([study](https://aricjournal.biomedcentral.com/articles/10.1186/s13756-024-01470-w); totals are my sum of its Table 3). The study does not say how long each had been idle, so using this as an "after a rest" rule is my inference.
- In that same hospital, 27.1% of 946 dispensers had cosmetic defects, poor performance or were unusable. The most common reason was being empty (12.7%).

### Weighing the mug

**Real accuracy.** A small 1 kg load cell is specified at ±0.05% of full scale each for straightness, hysteresis and repeatability, ±0.1% creep over 30 minutes, and ±0.20% shift in zero per 10 °C ([TAL220F datasheet](https://cdn.shopify.com/s/files/1/0761/6561/1847/files/TAL220F.pdf)). In grams on a 1 kg cell, that is 0.5 g each, 1 g and 0.2 g per °C. Combining the first three gives about 0.9 g (my estimate). This covers the metal bar only, not the mounting or the amplifier. A drink takes a minute or two, so re-zeroing before each pour removes nearly all the drift.

**Noise.** The HX711 amplifier chip is rated at 50 nV noise, 10 or 80 readings per second, and 400 ms to settle after power-up ([datasheet](https://e2e.ti.com/cfs-file/__key/communityserver-discussions-components-files/73/HX711.pdf)). On a 1 kg cell that noise is only about 0.01 to 0.02 g (my estimate). The bar and the mounting limit you, not the chip.

**Size matters.** One hobbyist's setup of unstated capacity drifted about 43 g per °C with 13 g of noise ([blog](https://newscrewdriver.com/2023/07/13/observations-on-24-hours-of-hx711-data)). That is why bathroom-scale parts are a bad pick. A 350 g mug plus 180 g of drink is 530 g, so use a 1 kg cell.

**Price.** Amplifier $4.95 ([SparkFun](https://www.sparkfun.com/sparkfun-load-cell-amplifier-hx711.html)). For a normal mug, a 1 kg load cell at $3.95 ([Adafruit](https://www.adafruit.com/product/4540)), so $8.90 for the pair. That page gives no accuracy figures, so test it with a known weight. The $20.45 figure uses SparkFun's $15.50 load cell ([500 g](https://www.sparkfun.com/mini-load-cell-500g-straight-bar-tal221.html)), which is too small for the 530 g above and suits only a light plastic cup. Neither total includes a controller board, power or a platform.

**The robot pressing nearby.** If the arm leans on the mug's platform with 5 N, the scale reads an extra 510 g (my estimate: 5 ÷ 9.81). So the scale should touch nothing but the mug, the pumps should stand on a separate frame, and the robot should read the weight only after it lifts off.

**The last drops.** Espresso scales stop early on purpose.
- The open-source shotStopper starts by stopping 1.5 g early. It waits 3 seconds for drips, weighs again, and adds the miss to next time's head start. If the new head start would be more than 5 g, it assumes a fault and changes nothing ([code](https://github.com/tatemazer/AcaiaArduinoBLE)). That is a few lines of arithmetic, not AI.
- Decent's espresso app lists each scale's reading delay, from 0.20 to 0.64 seconds for four popular models, and allows for it ([code](https://github.com/decentespresso/de1app)). The code credits a James Hoffmann video for these numbers, so they are not Decent's own measurements.
- La Marzocco says its version predicts the last drip and improves with use, but gives no tolerance ([support page](https://support-iot.lamarzocco.com/brew-by-weight/)).

Overshoot is flow times delay. At 1.3 mL/s and 0.5 s it is 0.65 g. At 10 mL/s it is 5 g (my estimate). So pour fast, then finish slowly.

### Statistics: random spread versus steady offset

**Random spread** partly cancels. With N presses, total spread in mL grows by √N, but the percentage shrinks by √N. **A steady offset** never cancels.

Worked example, assuming 5% spread per press:

| | 30 mL concentrate, 4 × 7.5 mL | 150 mL milk, 5 × 30 mL | 150 mL milk, 20 × 7.5 mL |
|---|---|---|---|
| Spread of one press | 0.375 mL | 1.5 mL | 0.375 mL |
| Spread of the total | 0.375 × √4 = 0.75 mL (2.5%) | 1.5 × √5 = 3.35 mL (2.2%) | 0.375 × √20 = 1.68 mL (1.1%) |
| 95% of drinks fall within | ±1.5 mL | ±6.7 mL | ±3.4 mL |
| Every press 5% short | −1.5 mL | −7.5 mL | −7.5 mL |
| First press is air | −7.5 mL (−25%) | −30 mL (−20%) | −7.5 mL (−5%) |

What the drinker gets: 30 in 180 mL is 16.7% concentrate.
- Random spread alone moves strength by about 2.8%.
- Concentrate 5% high and milk 5% low moves it by +8.6%.
- One lost concentrate press moves it by −22%. Two lost presses move it by −45%, and that is realistic: in the pump study some pumps gave short doses on both the first and second press after a rest.

**Would anyone notice?** The smallest strength gap tasters could tell apart in one drip-coffee study was 0.24 percentage points, a 28% relative difference. The authors say the true limit may be lower ([paper](https://pages.uoregon.edu/chendon/coffee_literature/old_literature/2019%20J.%20Food%20Sci.,%20%20Basket%20geometry%20from%20sensory%20--%20no%20control%20for%20concentration.pdf)). It was hot coffee served at about 65 °C, not iced milk coffee. It was also not a clean strength test: the coffees differed in basket and grind too, and 0.24 was simply the smallest gap among four coffees that people could tell apart. So ±10% being fine is a reasonable guess, not a finding. A lost press is near the noticeable line, and two lost presses are well past it.

### What commercial machines achieve

| Machine | Published precision |
|---|---|
| SureShot milk and cream dispenser | No tolerance found. The manual has you weigh four test shots per product on a digital scale and type in the grams, before first use and again when the machine asks. Tanks are cleaned and tubes replaced every 72 hours; milk goes in at 1.1 to 4.4 °C (34 to 40 °F) ([manual](https://argo.webstaurantstore.com/documents/pdf/93b110pct_intellishot_manual.pdf)). A one-tank model lists at $2,469 ([retailer](https://www.webstaurantstore.com/sureshot-solutions-ac110-v2sst-flexoshot-2-0-1-tank-dairy-dispenser-120v/93B110SST.html)) |
| McDonald's cream dispenser | 3/8 oz (11 mL) shots, checked with a 3 oz test. The sheet blames wrong volumes on mechanical faults, not programming ([maintenance sheet](https://merc.partstown.com/devicemodelresources/content/78/11258)) |
| Milkshot (UK) | ±1% claimed by the maker (snippet only) |
| Legal pouring measures under 100 mL | ±2 mL to a line, or −0/+4 mL to the brim ([current rule, Directive 2014/32/EU Annex X as kept in UK law](https://www.legislation.gov.uk/eudr/2014/32/annex/X); same numbers as the [2006 UK regulations](https://legislation.gov.uk/uksi/2006/1264/schedule/1/made?view=plain), which were revoked in December 2016). On 25 mL, ±2 mL is 8% |
| Corob D300 paint tinting | ±1% for shots over 1 mL ([manual](https://www.manualslib.com/manual/3064327/Corob-D300.html)) |
| Opentrons P1000 | ±0.7% offset, 0.15% spread at 1 mL ([docs](https://docs.opentrons.com/ot-2/pipettes/)) |
| Hamilton 1000 µL channel | 1.0% offset, 0.75% spread at 1 mL (snippet only) |

So a bar pour can legally be 8% off, and ±1% is specialist-machine territory. A coffee robot does not need laboratory precision.

### Cheap sensors for a blind robot

| Mistake | Part and price | How far to trust it | Seen in a real product |
|---|---|---|---|
| Mug missing | The scale itself (free), or a lever switch, $1.39 ([Pololu](https://www.pololu.com/product/1528)) | High. Weight also catches a mug that is already full | Crane vending patent: light beams the cup blocks, to prevent overflow ([patent](https://patents.google.com/patent/US7912579B2/en)) |
| Bottle not seated | Magnet in the base, hall sensor in the mat, $2.00 ([Adafruit](https://www.adafruit.com/product/158)) | High for "something is here". It cannot tell milk from coffee | Coffee-machine tanks use a magnet and sealed reed switch ([Standex](https://pr.mono.ipros.com/en/standex/product/detail/2001683214/)) |
| Wrong bottle | NFC reader $39.95 ([Adafruit](https://www.adafruit.com/products/364)) plus $2.95 per tag ([Adafruit](https://www.adafruit.com/products/2800)) | High, but tiny tags must nearly touch the reader | Coca-Cola Freestyle: a cartridge in the wrong slot stops the machine ([RFID Journal, 2009](https://www.rfidjournal.com/?p=81795)) |
| Bottle empty | Count doses, or watch the mug gain no weight (free) | High with a scale | A milk-dispenser patent weighs the tank before every pour ([patent](https://patents.google.com/patent/US8534497B2/en)) |
| Pump not pressed | Servo position plus current (free) | Medium; see below | Open-source gripper stall detection |
| Spill | Water-sensing board, $1.95 ([Adafruit](https://www.adafruit.com/product/4965)) | Fine as yes/no. Must be wiped, or it stays "wet" | Not found |

Better than identifying the wrong bottle is making it impossible: give each base a different shape so it fits only its own spot (my suggestion). It costs nothing on a 3D printer.

### Motors as a sense of touch

**Feetech STS3215** (the servo in the popular SO-101 arm):
- The "load" reading is really how hard the motor is being driven, in 0.1% steps, not a force. Current comes in 6.5 mA steps. By default it trips after 2 seconds above 80% torque, then drops to 20% ([memory map](https://docs.waveshare.com/Memory_Map_Explanation/ST_Servo_Memory_Map_Explanation)).
- In one community test of the gripper only, free motion read about 3 counts, a small object or light hand hold only 19 to 21 (the gripper simply closed through them), and a true jam climbed to 123. A threshold of 50 caught the jam in 0.81 seconds but missed the light contacts ([LeRobot pull request, still open](https://github.com/huggingface/lerobot/pull/4447)).
- A 2026 paper got force errors of 0.47 to 0.73 N on this arm, but only with a trained neural network. On a better arm, simple current-to-force conversion was off by 1.41 N, against 0.12 N for the network ([paper](https://arxiv.org/html/2607.11734)).

**Trinamic stepper drivers** (used in 3D printers) can feel a hard stop with no switch. Klipper's manual says detection is unreliable below 10 rpm and changes with motor temperature, and is not accurate enough for precise axes ([docs](https://www.klipper3d.org/TMC_Drivers.html)). One user measured 0.60 to 0.93 mm spread ([forum](https://klipper.discourse.group/t/klipper-sensorless-homing-false-triggers-repeatability-and-why-one-working-threshold-isnt-tuned-corexy-tmc5160/26260)). On a 30 mm piston, 0.6 mm is 0.42 mL (my estimate).

**Verdict:** motors can answer "did I hit something solid?" They cannot say how much came out. The best trick is comparing position with effort. Reaching the bottom with no resistance means no bottle. Heavy resistance too early means a jam.

## Numbers to design with

| What | Value | Range | Source |
|---|---|---|---|
| Spread per press, constant use | 3% | 3 to 17%; says nothing about the first press after a rest | [Pump study](https://pmc.ncbi.nlm.nih.gov/articles/PMC7310242) |
| Priming presses after idle | 3 | 2 fixes 90%, 3 fixes 98% (idle time not recorded) | [Dispenser study](https://aricjournal.biomedcentral.com/articles/10.1186/s13756-024-01470-w) |
| Peristaltic offset left after the built-in calibration | −10% | −7 to −11% | [DFRobot](https://www.dfrobot.com/blog-23157.html) |
| Load cell size | 1 kg | 500 g only with a light cup | My estimate |
| Scale error per ingredient | ±1 g | up to ±2 g | My estimate from [datasheet](https://cdn.shopify.com/s/files/1/0761/6561/1847/files/TAL220F.pdf) |
| Scale reading delay | 0.5 s | 0.20 to 0.64 s | [de1app](https://github.com/decentespresso/de1app) |
| Stop-early start value | 1.5 g | cap at 5 g | [shotStopper](https://github.com/tatemazer/AcaiaArduinoBLE) |
| Wait for drips | 3 s | | [shotStopper](https://github.com/tatemazer/AcaiaArduinoBLE) |
| Milk line cleaning | every 72 h | | [SureShot manual](https://argo.webstaurantstore.com/documents/pdf/93b110pct_intellishot_manual.pdf) |
| Noticeable strength change | 28% | may be lower | [Tasting paper](https://pages.uoregon.edu/chendon/coffee_literature/old_literature/2019%20J.%20Food%20Sci.,%20%20Basket%20geometry%20from%20sensory%20--%20no%20control%20for%20concentration.pdf) |
| Servo jam threshold | 50 counts (about 325 mA) | set per arm | [LeRobot](https://github.com/huggingface/lerobot/pull/4447) |

## Evidence against

- **"The environment never changes" is not true inside the bottle.** Level, air, temperature and wear all change while the outside looks identical. The pump studies show this directly.
- **Open-loop powder dosing has failed in public.** In March 2024, Consumer Reports found two Baby Brezza formula makers consistently gave too little powder and a rival gave too much ([KSAT](https://ksat.com/news/local/2024/03/05/3-baby-formula-makers-didnt-work-well-in-consumer-reports-tests)). The company blames natural variation in powder ([response](https://babybrezza.com/pages/consumer-reports-article)). A September 2026 lawsuit cites an average 15% shortfall; that is an allegation (snippet only). This is a warning for the push-down instant coffee idea.
- **Serious dispensers still sense things.** SureShot needs scale calibration, one competitor's design weighs its tank, and Freestyle reads tags. "No camera" is normal in industry. "No sensors" is not.
- **Sensors add faults too.** A drifting scale or a wet moisture board can stop a good drink.

## What this means for a coffee robot

**Level 1: no sensors.** Use fixed-stroke pumps. Weigh 10 presses once on a kitchen scale and set the press count from that. Prime three times into a waste cup after any long rest. That wastes about 22 mL of concentrate, or 90 mL of milk with a 30 mL pump (my estimate). Count doses and refill early.
Expected: about ±10% per ingredient, so 30 ± 3 mL and 150 ± 14 mL. That is roughly 5% random at the 95% level plus up to 5% leftover offset (my estimate). This holds only if the pump is properly primed. It fails silently: an empty bottle gives no coffee and no warning.

**Level 2: one scale (recommended first build).** Zero with the mug on. Press, lift off, wait, read. Repeat until close, then finish with a partial press or slow pump.
Expected: the scale is right within ±1 g typically, ±2 g at worst. That is about 3 to 7% of the concentrate and 1% of the milk (my estimate). Drips and overshoot add to that until the stop-early number is tuned. Lost prime, empty bottle, missing mug and missed pump all show up as too little weight gained. The scale says that something failed, not which one, and it cannot spot the wrong bottle. It also ends the need to throw away priming shots: weak presses still land in the mug, so the robot just keeps pressing until the weight is right.
One catch: a pump that only does whole 7.5 mL presses can still miss by half a press, 3.75 mL. The scale then checks the dose but cannot refine it. The last press must be adjustable.

**Level 3: fully checked.** Add a hall sensor under each bottle, keyed base shapes, a spill board and motor-current limits. For three bottles the parts are about $30 with the scale (my estimate: $20.45 + 3 × $2.00 + $1.95 + $1.39 = $29.79, before magnets, wiring and a controller board; about $18 with the $3.95 load cell). NFC adds about $49.
Expected: the same pour accuracy as Level 2. What improves is catching the wrong bottle, a tipped bottle or a spill before it ruins the drink.

**Container choices that follow**
- Milk: replaceable tube with a pinch or peristaltic pump, kept cold. Only the tube needs washing or replacing.
- Concentrate: small piston pump, 5 to 7.5 mL per press, with a good spring-loaded valve. Valve quality matters: the pump with 17% spread was the one whose valves both leaked (the link is my inference). In the pump whose spring-loaded valve worked but whose lower ball valve leaked, half the dose was still lost in 8 hours, so both valves have to seal.
- Instant coffee: pre-portioned pods or a measured chamber, not a timed screw. Weigh powder too, but 2 g on a ±1 g scale is a poor check, so trust the chamber.

## Gaps

- No published stroke tolerance found for food syrup pumps. The best data is from hand-rub pumps, which are similar but not identical. The first test should be 50 weighed presses with real concentrate, fresh and after 1, 8 and 24 hours idle.
- No tolerance found for SureShot, soda fountains, gear pumps or pill counters. I could not confirm whether bar optics follow the pouring-measure limits quoted above.
- No independent test of an HX711 coffee scale's accuracy found. My ±1 g comes from the datasheet and should be checked with a known weight.
- No force figure found for pressing a syrup pump. Measure it on a kitchen scale before choosing an arm.
- No percent-per-hour drift figure found for silicone pump tube.
- No product found that uses resistor codes to identify bottles, or a moisture strip in a drinks machine.
- No taste-threshold study found for iced milk coffee.

## Sources

| # | Title | URL | Type | Opened |
|---|---|---|---|---|
| 1 | Critical Reliability Issues of Common Type Alcohol-Based Handrub Dispensers (2020) | https://pmc.ncbi.nlm.nih.gov/articles/PMC7310242 | Paper | Yes, full text through Europe PMC |
| 2 | The state of hand rub dispensers in healthcare settings (2024) | https://aricjournal.biomedcentral.com/articles/10.1186/s13756-024-01470-w | Paper; some authors work for a hand-rub maker | Yes, full text through Europe PMC |
| 3 | DFRobot peristaltic pump test | https://www.dfrobot.com/blog-23157.html | Vendor test | Yes |
| 4 | Adafruit peristaltic pump | https://www.adafruit.com/product/1150 | Retailer | Yes |
| 5 | Monin 0.25 oz syrup pump | https://www.webstaurantstore.com/monin-25-oz-syrup-pump/544P230.html | Retailer | Yes |
| 6 | Opentrons OT-2 pipettes | https://docs.opentrons.com/ot-2/pipettes/ | Official | Yes |
| 7 | Karpova Lab syringe pump | https://karpova-lab.github.io/syringe-pump/v4.0 | Official project page | Yes |
| 8 | Micropump guide to gear pump repeatability | https://www.michael-smith-engineers.co.uk/mse/uploads/resources/useful-info/Positive-Displacement-Pumping-Guides/Micropump-guide-to-gear-pump-repeatability.pdf | Vendor guide | Yes |
| 9 | US 8534497 valve-time dispensing | https://patents.google.com/patent/US8534497B2/en | Patent | Yes |
| 10 | DFRobot flow sensor SEN0217 | https://dfrobot.com/product-1517.html | Retailer | Yes |
| 11 | Packaged goods tolerances, Bromley | https://www.bromley.gov.uk/leaflet/122651/7/709/d | Official | Yes |
| 12 | US 6834779 dispensing canister | https://patents.google.com/patent/US6834779B2/en | Patent | Yes |
| 13 | TAL220F load cell | https://cdn.shopify.com/s/files/1/0761/6561/1847/files/TAL220F.pdf | Datasheet | Yes |
| 14 | HX711 | https://e2e.ti.com/cfs-file/__key/communityserver-discussions-components-files/73/HX711.pdf | Datasheet | Yes |
| 15 | 24 hours of HX711 data (2023) | https://newscrewdriver.com/2023/07/13/observations-on-24-hours-of-hx711-data | Hobby blog | Yes |
| 16 | SparkFun TAL221 500 g load cell | https://www.sparkfun.com/mini-load-cell-500g-straight-bar-tal221.html | Retailer | Yes |
| 17 | SparkFun HX711 board | https://www.sparkfun.com/sparkfun-load-cell-amplifier-hx711.html | Retailer | Yes |
| 18 | shotStopper, AcaiaArduinoBLE | https://github.com/tatemazer/AcaiaArduinoBLE | Repository | Yes, source file read |
| 19 | Decent de1app, device_scale.tcl | https://github.com/decentespresso/de1app | Repository | Yes, source file read |
| 20 | La Marzocco Brew by Weight | https://support-iot.lamarzocco.com/brew-by-weight/ | Official | Yes |
| 21 | Effect of Basket Geometry on Drip Brewed Coffee (2019) | https://pages.uoregon.edu/chendon/coffee_literature/old_literature/2019%20J.%20Food%20Sci.,%20%20Basket%20geometry%20from%20sensory%20--%20no%20control%20for%20concentration.pdf | Paper | Yes |
| 22 | SureShot IntelliShot manual | https://argo.webstaurantstore.com/documents/pdf/93b110pct_intellishot_manual.pdf | Official manual | Yes |
| 23 | SureShot FlexoShot listing | https://www.webstaurantstore.com/sureshot-solutions-ac110-v2sst-flexoshot-2-0-1-tank-dairy-dispenser-120v/93B110SST.html | Retailer | Yes |
| 24 | SKMCD1P/C1 cream dispenser maintenance | https://merc.partstown.com/devicemodelresources/content/78/11258 | Service document | Yes |
| 25 | Capacity Serving Measures Regulations 2006 | https://legislation.gov.uk/uksi/2006/1264/schedule/1/made?view=plain | Regulation | Yes |
| 26 | Corob D300 manual | https://www.manualslib.com/manual/3064327/Corob-D300.html | Official manual | Yes |
| 27 | Pololu lever switch | https://www.pololu.com/product/1528 | Retailer | Yes |
| 28 | Adafruit hall sensor | https://www.adafruit.com/product/158 | Retailer | Yes |
| 29 | Adafruit PN532 reader | https://www.adafruit.com/products/364 | Retailer | Yes |
| 30 | Adafruit NTAG213 micro tag | https://www.adafruit.com/products/2800 | Retailer | Yes |
| 31 | Adafruit water detection sensor | https://www.adafruit.com/product/4965 | Retailer | Yes |
| 32 | US 7912579 cup detection | https://patents.google.com/patent/US7912579B2/en | Patent | Yes |
| 33 | Standex tank position sensing | https://pr.mono.ipros.com/en/standex/product/detail/2001683214/ | Vendor page, machine-translated | Yes |
| 34 | RFID and Coca-Cola dispensers (2009) | https://www.rfidjournal.com/?p=81795 | News | Yes |
| 35 | Waveshare ST servo memory map | https://docs.waveshare.com/Memory_Map_Explanation/ST_Servo_Memory_Map_Explanation | Official | Yes |
| 36 | LeRobot pull request 4447 | https://github.com/huggingface/lerobot/pull/4447 | Repository discussion | Yes |
| 37 | NeuralActuator (2026) | https://arxiv.org/html/2607.11734 | Preprint | Yes, first part |
| 38 | Klipper TMC drivers | https://www.klipper3d.org/TMC_Drivers.html | Official | Yes |
| 39 | Klipper forum, sensorless homing | https://klipper.discourse.group/t/klipper-sensorless-homing-false-triggers-repeatability-and-why-one-working-threshold-isnt-tuned-corexy-tmc5160/26260 | Forum | Yes |
| 40 | KSAT on Consumer Reports tests (2024) | https://ksat.com/news/local/2024/03/05/3-baby-formula-makers-didnt-work-well-in-consumer-reports-tests | News | Yes |
| 41 | Baby Brezza response | https://babybrezza.com/pages/consumer-reports-article | Company | Yes |
| 42 | Baby Brezza class action (2026) | https://www.fox6now.com/news/baby-brezza-hit-class-action-lawsuit-over-alleged-formula-dispenser-defect | News | Snippet only |
| 43 | Milkshot specification | https://www.fridgefreezerdirect.co.uk/mwdownloads/download/link/id/9889 | Vendor | Snippet only |
| 44 | Hamilton 1000 µL channel specifications | https://www.laboratory-equipment.com/media/asset-library/a/p/application-note-1000-ul-channels-pipetting-specifications-hamilton-robotics.pdf | Vendor | Snippet only |
| 45 | Standardized test method for handrub dispensers (2023) | https://acta.uni-obuda.hu/Bansaghi_Haidegger_137.pdf | Paper | Yes, by second reader |
| 46 | Directive 2014/32/EU Annex X | https://www.legislation.gov.uk/eudr/2014/32/annex/X | Regulation | Yes, by second reader |
| 47 | Adafruit 1 kg load cell | https://www.adafruit.com/product/4540 | Retailer | Yes, by second reader |

## Second-reader check

Checked 2026-12-24 by opening the cited pages again, redoing the arithmetic and looking for second sources.

| Id | Verdict | What changed |
|---|---|---|
| measuring-01 | Confirmed | Numbers match. Added that 9 of 22 pumps barely lost anything, and a 2023 follow-up in which some halved after 5 minutes. |
| measuring-02 | Corrected | Numbers match, but the conclusion was too kind. The two steady pumps lost 96% and 52% after 8 hours idle. |
| measuring-03 | Corrected | Numbers match. The study does not record idle time, so "after a long rest" is now marked as inference. Added the cost in wasted liquid. |
| measuring-04 | Corrected | The 7 to 11% shortfall was measured after the built-in calibration, not before. The vendor did not test its suggested fix. |
| measuring-05 | Confirmed | Arithmetic checks. Added that two lost presses (−45%) is a realistic case. |
| measuring-06 | Confirmed | Datasheet figures match. Noted that ±1 g covers the metal bar only. |
| measuring-07 | Corrected | Prices match, but the priced 500 g cell is too small for a 530 g load. A 1 kg cell is $3.95, so $8.90 in total. Controller board not included. |
| measuring-08 | Corrected | The 5 g limit applies to the new head start, not to the miss alone. |
| measuring-09 | Confirmed | Numbers match. The code credits a video for them. |
| measuring-10 | Corrected | Four test shots per product, not two. The 72 hours, new tubes and temperatures match. |
| measuring-11 | Corrected | The 2006 regulations were revoked in 2016. The current rule has the same numbers. |
| measuring-12 | Corrected | Numbers match, but the coffees also differed in basket and grind, so it is weak evidence for "±10% is fine". |
| measuring-13 | Confirmed | No change. |
| measuring-14 | Corrected | One of the three improved designs managed only 3.4%. These are the patent owner's own tests. |
| measuring-15 | Confirmed | Added that only the gripper was tested, by one person. |
| measuring-16 | Confirmed | No change. |
| measuring-17 | Confirmed | No change. Prices rechecked. |
| measuring-18 | Corrected | ±10% holds only if primed. ±1 to 2 g is scale error before drips and overshoot. One scale cannot spot the wrong bottle. Priming waste is not needed with a scale. |
