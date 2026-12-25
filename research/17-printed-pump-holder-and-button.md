# The printed holder that turns a pump bottle into a wide button

Research date: 2026-12-24.

Labels: **snippet only** = seen in search results, page not opened. **My estimate** = my own arithmetic or judgement. Nothing here has been built or tested. Second-reader fixes are listed at the end.

## Short answer

- **Drop the lever for the robot.** Use a wide cap that slides straight down over a fixed tube. A 21 N pump then needs about 23 to 26 N at the button, even when pushed 10 mm (0.4 in) off-centre, and only 22 mm of travel (my estimate). A 5:1 lever needs about 5 N but 110 mm of travel and an arm about 200 mm long.
- **These sizes suit a lotion-type pump, not a café syrup pump.** File 14 later scaled about 37 mm of stroke for a 7.4 ml syrup pump, against 22 mm here. For that pump the holder must be redrawn about 30 mm taller (my estimate). Choose the pump first, then print.
- **30 N is only just enough.** At 10 mm off-centre, a 30 N presser covers pumps up to about 24 N (my estimate). The same pump with a shampoo-thick liquid needs 28 N before friction, so a push 10 mm off-centre needs about 31 to 34 N and would stall. Choose a gentle pump, or build a 60 N presser.
- **Keep a 2:1 lever as a clip-on for people.** It brings 21 N down to about 12 N. The US accessibility limit for controls in public buildings is 5 lbf (22 N), which the plain cap can slightly exceed. It is a useful target, not a rule for a home gadget.
- **The idea is not new, and that helps.** Hospitals already use wall holders that grip a standard bottle, add a wide elbow lever and limit the stroke. One costs about 69 euros. An older Swiss-owned patent shows nearly the same insides. It is listed as lapsed since 2001. I found no printed, camera-free, robot-pressed version for drinks.
- **Hold the bottle by its neck, not its base.** Then bottle height does not affect the stop.
- **Print it in PETG, but print no living hinges or springs.** At a full year's 7,300 presses, a printed PETG hinge would last about six weeks if it folded as far as in the published test.

## What the evidence says

### 1. What already exists

| Design | How it works | Ratio, material, licence | Problems or limits |
|---|---|---|---|
| [Schülke arm-lever dispenser](https://www.praxisdienst.com/en/Veterinary/Hygiene/Disinfectants/Accessories/Schuelke+Armbar+Dispenser+500ml+silver.html) | Wall-mounted. Elbow lever presses a replaceable pump. Stroke settings give 0.75 to 1.5 ml | Ratio not given. Aluminium body, stainless steel lever, dishwasher and autoclave safe. 69.29 euros before tax | Made for the brand's own bottles; sold for disinfectant and wash lotion, not food |
| [HygoClean arm-lever dispenser](https://datasheets.weidinger.eu/en/wl50676) | Wall-mounted plastic holder for 0.5 and 1 litre "Euro" bottles, three stroke settings, adapter for the smaller bottle | Ratio not given | Not tied to one brand. Sold for soap, disinfectant and lotion, not food |
| [US patent 5263611](https://patents.google.com/patent/US5263611A/en) (Innovapack, Switzerland) | A lower part clamps the pump's neck piece. An upper part guides the moving head with slight play. The lever hits a slot end, giving about 1.5 ml. The spout passes through an opening in a splash shield; the lever arms pass through two slots | Ratio not given | The main claim is a holder for soft refill pouches; the pump parts are one example. Describes one-handed bottle change with some neck types. Lapsed in 2001 for unpaid fees, per Google Patents |
| [US patent 5826755](https://patents.google.com/patent/US5826755A/en) | Lever snaps into notches on a wall holder, front or back. A screw stop shortens the stroke | Ratio not given | Uses a rubber bulb pump whose nozzle is lifted, not pressed. Not a clip-on for a bottle pump. Lapsed in 2006 |
| [Roman, UCLA 2022](https://ar5iv.labs.arxiv.org/html/2205.07437) | Printed rack and gear squeezes a sanitiser pump, driven by the robot's gripper | Fixed on with screws. PLA is the only plastic named | Rack can pull out. No force or success rate measured |
| [Forearm lever for pump bottles](https://technical.ly/startups/got-a-3d-printer-these-simple-designs-can-help-reduce-the-spread-of-covid-19/) (Thingiverse, by "hairyfacedhooman") | Printed lever for large pump tops, first made for people with arthritis or weak wrists | Ratio, material and licence not stated in the article; model page would not open | Unknown |
| [Wall caddy with string and pedal](https://hackaday.com/2020/07/31/sanitizer-dispenser-does-it-hands-free) (2020) | String pulls the spout down | Printed caddy; licence not stated | Pulls on the spout, so the load is off-centre (my reading) |
| [Rail presser](https://hackaday.com/2020/07/17/this-soap-dispenser-will-crush-your-germs) (2020) | Screw-driven carriage presses the pump | Files shared; licence not stated | Two extra rods were added to support the pressing arm |
| [Berkeley student presser](https://edg.berkeley.edu/wp-content/uploads/2020/12/2020Fall_ME102B_yoonhoward.pdf) (2020) | Servo arm on a pump | Cardboard mount | The push-back broke the mount, not the motor. The final design was drawn, not built |
| [Hong Kong PolyU dispenser](https://libguides.lb.polyu.edu.hk/i-Space/HandSanitiserDispenser) | Servo in a printed case that grips a 31 mm bottle ring | Plastic not named | Ring must be redrawn for other bottles |
| [Automatic Soap Dispenser](https://github.com/Isopod00/Automatic-Soap-Dispenser) | Small servo in a height-adjustable printed case | MIT licence | Force not stated |

Printed "stroke limiter" rings for soap pumps also exist on Printables: a [clip for an 8.15 mm shaft](https://www.printables.com/model/409671-soap-pump-travel-limiter) and a set of stackable 2 mm rings (both snippet only).

Makers Making Change does have a [bottle stabiliser](https://github.com/makersmakingchange/Bottle-Stabilizer). The [first 18 of its 212 listed devices](https://www.makersmakingchange.com/s/assistive-devices) held no pump aid, and I could not search the rest.

**Pattern:** no source stated a lever ratio. The commercial products use a lever because an elbow presses them. A robot does not need one.

### 2. Three button types compared

For a 21 N, 22 mm pump ([patent test, pump A](https://patents.google.com/patent/US11660627B2/en), from file 07). All results are my estimates.

| | Straight cap | 2:1 lever | 4:1 lever | 5:1 lever |
|---|---|---|---|---|
| Force at the button, no friction | 21 N | 10.5 N | 5.3 N | 4.2 N |
| Force with friction | 23 to 26 N at 10 mm off-centre | about 12 N | about 6 N | about 5 N |
| Travel at the button | 22 mm | 44 mm | 88 mm | 110 mm |
| Arm length, pump 40 to 50 mm from the pivot | none | 80 to 100 mm | 160 to 200 mm | 200 to 250 mm |
| Swing of the arm | none | 25 to 32° | 25 to 32° | 25 to 32° |
| Sideways rub on the pump head | almost none | 1.2 to 1.5 mm | 1.2 to 1.5 mm | 1.2 to 1.5 mm |

**About the 21 N.** It was read at 90% of the stroke. The patent gives the test speed as 200 mm per minute in its results but 200 mm per second in its method. If the slow figure is right, a robot pressing in under a second could need more force, above all with thick liquid. Measure at your real speed.

Lever friction assumes 85% efficiency, which is a guess to be tested. No lever saves work. It swaps force for distance, and it adds a pivot that wears and collects syrup.

### 3. Stopping tilt and jamming

The famous 2:1 rule says the push may be no further off-centre than twice the guide's length ([igus](https://www.igus.com/company/linear-guides-the-2-1-rule-ca)). It is really a friction rule. The limit is 1 ÷ (2 × friction), so 0.25 friction gives 2:1. Pushing harder never frees a jam ([Machine Design](https://www.machinedesign.com/motion-control/linear-bearings-understanding-21-ratio-and-how-overcome-stick-slip-phenomenon), [PBC Linear paper](https://wiki.opensourceecology.org/images/e/e5/Linearguideproblemsolving.pdf)). Both come from bearing sellers, but the maths is simple and I checked it. They advise doubling the friction you expect.

Printed PETG on PETG measured 0.13 to 0.21 static friction, and PLA 0.12 to 0.38 ([2020 study, abstract](https://api.crossref.org/works/10.1177/1464420720978997)). So plan on 0.2 and design for 0.4. A [2024 test](https://tribology.rs/journals/2024/2024-1/9-1546.pdf) of dry printed PETG on steel gives about 0.27 to 0.29 (my arithmetic from its forces). So 0.4 is a sensible design value, not an overcautious one.

Button force = pump force ÷ (1 − 2 × friction × offset ÷ overlap). For a 21 N pump pushed 10 mm off-centre (my estimate):

| Overlap of cap and tube | Friction 0.2 | Friction 0.4 | Jams at this offset, friction 0.4 |
|---|---|---|---|
| 30 mm | 24.2 N | 28.6 N | 38 mm |
| **45 mm** | **23.0 N** | **25.5 N** | **56 mm** |

With 45 mm of overlap, no push on a 60 mm wide button can truly jam it at 0.4 friction, because the edge is only 30 mm from the centre. **But a weak presser can still stall there.** At 0.4 friction, a push at the edge needs 45 N, and a push 20 mm off needs 33 N. A 30 N presser must land within about 17 mm of the centre (my estimate). Sticky syrup could raise friction above 0.4. A 0.4 mm gap lets the cap lean about 0.5°, which drops one edge by about 0.3 mm. That is small enough not to matter.

A PETG test on one printer needed a 15.2 mm hole for a sliding fit on a 15 mm metal bushing, so 0.2 mm oversize ([source](https://rsmith.mijnweb.site/3d-printing/drill-bushings-in-3d-printed-parts.html)). On a part this big, start with a 0.4 mm gap in diameter and adjust.

### 4. Fitting different pump heads

- **Let the cap rest on the head. Do not glue or clamp it.** The pump's own spring lifts the cap, which weighs about 50 g (0.5 N) (my estimate). Side pushes go into the tube, not the pump stem. The robot also cannot lift the bottle by the cap.
- **Use a swappable insert.** Its flat centre presses the head. A fork straddles the spout with about 1 mm each side. Only this small part is redrawn for a new pump.
- **Give the spout an open slot in both tube and cap.** The slot must not guide the spout. Two ribs on the tube stop the cap turning. The fork then stops the head turning. This matters because one common syrup pump [locks when pushed and twisted clockwise](https://www.webstaurantstore.com/tablecraft-66128-coffee-syrup-pump-25-oz/80866128.html).
- **The spout must reach past the cap.** With a 60 mm cap, the spout tip needs to be more than about 35 mm from the pump's centre. File 14 puts it at about 44 mm for a lotion pump and 55 to 58 mm for small syrup pumps, so both should clear. Measure before printing.

### 5. The hard stop and smaller doses

The top rim of the fixed tube is the stop. The underside of the cap lands on it. The path is presser, cap, tube, neck plate, posts, foot, table.

One correction to the brief: the pump's own 21 N always goes through its neck. The holder cannot avoid that. It can support the neck from below, and it can take all the *extra* push. With a presser that stalls at 60 N, that is about 39 N kept off the pump (my estimate).

Set the stop about 1 mm before the pump bottoms out, at 21 of 22 mm. The patent weighed its 4.3 ml doses at full stroke, pressed by hand. If dose follows stroke, 21 mm gives about 4.1 ml (my estimate). Every 1 mm of stop error is about 0.2 ml.

**Stop rings are proven in metal.** Server's steel syrup pump uses collars to set portions [from 1/8 oz to 1 oz in 1/8 oz steps](https://www.webstaurantstore.com/server-82100-syrup-pump-1-oz/71882100.html), about 3.7 to 30 ml. The elbow dispensers do the same. But a fixed height error hurts small doses more. With 0.5 mm of error, a full press is out by about 2% and a half press by about 5% (my estimate). Prime with full presses, then fit the ring. No source gave the accuracy of a shortened stroke.

### 6. Holding and swapping the bottle

- **Grip the neck.** A U-shaped plate slides under the pump's screw collar. Round, square and tapered bodies then need no special holder. The patent above clamps at the same place.
- **Support the base with a wedge or screw pad**, so the plate is not carrying the bottle's weight.
- **It will tip without a latch.** A 0.5 kg holder on an 84 mm foot tips from a sideways push of only about 1 N at 200 mm height (my estimate, with no bottle; a full bottle adds weight and helps). A straight push inside the foot does not tip it.
- **Foot:** a Gridfinity 2 × 2 (83.5 mm square, sloped, 0.5 mm play, from file 10), with two rear tongues under fixed lips and one front latch. Magnets help but should not be the only hold.
- **Swap:** lift off cap, slide bottle out of the fork, slide the new one in, replace cap. Under 10 seconds looks possible, but I found no timed test.

### 7. Will plastic last?

Two drinks a day at 5 to 10 presses is 3,650 to 7,300 presses a year. Five years is at most 36,500.

| Evidence | Finding |
|---|---|
| [PETG and PLA pulled repeatedly, 2024](https://www.mdpi.com/2073-4360/16/13/1868) | PETG at 10.2 MPa peak lasted 79,000 to 193,000 cycles. PLA at 16.2 MPa lasted 38,000 to 49,000. At 15.3 MPa PETG lasted only 17,000 to 41,000. All printed flat and pulled along the layers |
| [PLA design rule, Sheffield](https://eprints.whiterose.ac.uk/158161/1/PLA_Notch_Fatigue_Accpeted%20Manuscript_LS.pdf) | Allow 10% of strength at 2 million cycles. That works out at about 21% at 36,500 cycles, or 9 to 11 MPa (my estimate). For PLA only, not PETG |
| [PETG by line direction, 2025](https://www.mdpi.com/2073-4360/17/15/2075) | 22.5 MPa with the printed lines across the pull, 50.4 MPa along it. The paper does not clearly say this is layer-to-layer strength |
| [Older Prusa PETG datasheet, quoted in a paper](https://espace2.etsmtl.ca/32374/1/83%20-%20Weibull%20analysis%20of%20the%20effect%20of%20d.pdf) | 30 MPa upward through layers, 47 to 50 MPa in the flat. The paper's own PETG layer bonds, on an Ender 3 V2, rose from 34 MPa at 240 °C to 47 MPa at 260 °C |
| [Printed living hinges, 2016](https://utw10945.utweb.utexas.edu/sites/default/files/2016/188-Balderrama-Armendariz.pdf) | PLA broke at 163 folds on average, PETG at 857, PP averaged about 1.07 million. Five samples each, worked by a servo with 180° of rotation |
| [PETG creep, 2025](https://www.mdpi.com/2073-4360/17/15/2075) | At half its strength for 5 hours, slow stretch was about 5% of the springy stretch, and about double that by 20 hours |
| [PLA creep, 2022](https://dergipark.org.tr/tr/download/article-file/2454183) | Tripling the load from 5 to 15 MPa roughly tripled creep in 3 hours. So did warming from 25 to 40 °C. Temperature mattered most |

**So keep every part under 3 MPa (my rule).** That is about a third of the 10.2 MPa that PETG survived. No test here covers repeated pulling *between* layers, which is the weak direction. A [review](https://encyclopedia.pub/entry/40954) says PETG with lines across the pull did worst in the one fatigue study it found. So lay out prints so the load never peels layers apart, the two posts included.

In normal use a 20 × 10 mm lever arm sees about 1 to 1.5 MPa standing on edge, or 2 to 3 MPa lying flat. A 5 mm thick button sees about 2 to 3 MPa under 60 N (my estimates). **The hard stop is the worst case for a lever.** Once the cap lands, the arm takes the whole push. With 60 N at the end, the 100 mm arm reaches 4.5 MPa on edge or 9 MPa flat, and a 250 mm arm 18 or 36 MPa (my estimates). That is one more reason to keep the robot off the lever. Presses are too short for creep to matter. Creep does matter in anything always under tension, so use steel screws and springs, not printed clips under constant load.

Wear is the least known. Sliding totals only about 320 m a year (my estimate). I found no wear test for PETG on PETG.

### 8. Keeping it clean

- **Make the cap an umbrella.** Its skirt goes *outside* the tube, so drips run off instead of into the gap.
- Keep the spout tip well outside the skirt, so drips miss the slot. The Swiss patent also passes its spout through an opening in a shield.
- Printed layers hold germs even after washing (file 11). Nothing printed should touch the drink. Make the cap lift off without tools and wash it by hand; PLA softens near 50 °C.
- Leave the bottom of the tube open so spills drain out.

## Numbers to design with

| What | Value | Range | Source |
|---|---|---|---|
| Pump force, water, lotion pump | 21 N at 90% stroke | 15 to 55 N | [Patent test](https://patents.google.com/patent/US11660627B2/en), plus a trade guide in file 07 |
| Pump stroke, lotion pump | 22 mm | 13.5 to 22 mm | Same patent; trade guide says 12 to 16 mm |
| Pump stroke, 7.4 ml syrup pump | about 37 mm | 33 to 40 mm | File 14, scaled from photos |
| Friction, printed PETG | 0.2, design at 0.4 | 0.13 to 0.21 on PETG; about 0.27 to 0.29 on steel | [One study](https://api.crossref.org/works/10.1177/1464420720978997) and [a second](https://tribology.rs/journals/2024/2024-1/9-1546.pdf); a figure of 0.16 is snippet only |
| Guide overlap | 45 mm | 30 mm minimum | My estimate from the binding rule |
| Button force limit | 27 N at 10 mm off | 23 to 26 N expected; 26 to 33 N at 20 mm off | My estimate |
| Accessibility limit, public buildings | 22 N (5 lbf) | none | [US Access Board](https://www.access-board.gov/ada/guides/chapter-3-operable-parts/) |
| Stress limit | 3 MPa | tests survive about 10 MPa along the layers | Two fatigue sources above; none across layers |
| Presses per year | 7,300 | 3,650 to 7,300 | Arithmetic |

## Evidence against

- **The robot may not need this at all.** One small motor per dispenser removes the moving presser (file 06).
- **A bought elbow dispenser may beat a printed holder.** It is washable and already stops the stroke. Its weakness here is a soap pump with a dose under 2 ml. Both dispensers in the table also hang on a wall, so a table version needs an upright board.
- **The guide makes it tall.** The neck plate and cap add about 104 mm (8 + 96) to the height of the bottle's neck. The foot and screw pad add perhaps 10 mm more. Under the 200 mm limit in file 06, the neck can be only about 85 mm high (my estimate).
- **A syrup pump makes it taller still.** A 36 mm press with the same 45 mm overlap needs a tube of about 85 mm and a button about 126 mm above the plate. That leaves only about 55 mm for the neck, so in practice it needs a taller frame (my estimate).
- **On bottle size:** A 750 ml syrup bottle will not fit. Use a squat bottle or a taller frame.
- **The force is for a lotion pump.** I found no measured force for a café syrup pump.
- **30 N has almost no margin**, and none for a push more than 17 mm off-centre. Sticky syrup in the gap could use up what is left.

## What this means for the project

1. Say "a printed adapter that makes any bottle robot-ready", not "a new pump holder". The new part is the standard button and foot, the same for every bottle.
2. Fix three things for all containers: button height, button width and foot. The robot then needs one motion.
3. Pick the pump, measure its stroke and force, and only then set the holder's sizes. Consider buying one elbow dispenser and taking it apart before drawing anything.
4. Print the straight cap first, in PETG. Add the 2:1 lever only for people.
5. Raise the presser target to 60 N stall, as file 06 suggests.

### One-page specification (first prototype, all my estimates unless sourced above)

For a lotion-type pump with about 22 mm of stroke. **Do not print it for a 7.4 ml syrup pump**, which moves about 37 mm.

| Item | Value |
|---|---|
| Foot | 83.5 mm square Gridfinity 2 × 2, two rear tongues, front latch. One corner cut off so it fits only one way |
| Clamp | U-shaped neck plate, 8 mm thick, on two posts. One plate for 28 mm necks, one for 38 mm. Screw pad under the bottle |
| Fixed tube | 52 mm outside, 3 mm wall, 70 mm tall above the neck plate, two ribs, 14 mm spout slot |
| Cap | 60 mm wide, 5 mm top, 2 mm raised rim, 66 mm skirt outside the tube, 0.4 mm gap |
| Button height | Top of neck plate + 96 mm at rest. Adjust the screw pad and insert so it is the same on every station |
| Overlap | 45 mm at rest, 66 mm when pressed |
| Stroke | 21 mm to the stop, for a 22 mm pump |
| Pump allowed | Up to 22 N, measured with the real drink at the real speed |
| Most force at the button | 27 N at 10 mm off-centre; up to 34 N at 20 mm. A 30 N presser must land within about 15 mm |
| Stop | Tube rim. Clip-on rings, 2 to 11 mm tall, for smaller doses |
| Spout guide | Fork in the insert, 1 mm gap each side. Cap ribs stop twist |
| Human version | Clip-on 2:1 lever, 100 mm arm, steel pin, about 12 N |
| Material | PETG. Steel screws and pin. No printed springs or living hinges |
| Print direction | Cap upside down, button face on the bed. Tube upright. Lever on its side, so lines run along the arm and the 20 mm depth takes the load. Posts lying down, or use steel rods |
| Pinch point | The skirt closes to about 4 mm above the neck plate. Keep fingers out, or add a guard ring |

**The test that proves or breaks it.** Put the holder on a kitchen scale. Press at 0, 10 and 20 mm off-centre, 50 times each. Record peak force and weigh each dose. Many kitchen scales stop at 5 kg (about 49 N) and show no peak, so film the display and do not press a 60 N motor into the stop on one. Read the force before the cap lands, because after that you are measuring the motor. Then run 7,300 presses, about 8 hours at 4 seconds each, and repeat. That moves about 30 litres, so let the spout drain back into the bottle.

It **fails** if any of these happen:
- more than 27 N is needed at 10 mm off-centre, or more than 34 N at 20 mm;
- the average dose moves by more than 3%;
- the spout tip turns more than 2 mm;
- the gap grows by more than 0.2 mm, or any crack appears;
- a bottle swap takes more than 10 seconds.

Repeat 100 presses with syrup wiped into the gap. That is the test I would expect to break it first.

## Gaps

- Printables, Thingiverse mirrors, MakerWorld and Cults3D refused to open, so most printed designs could not be checked for licence, ratio or user complaints.
- One mirror of an Instructables page was blocked by this session's safety settings, so the string-and-pedal design rests on Hackaday's summary.
- No HardwareX paper on a printed pump lever turned up in my searches.
- No press-force figures for people with arthritis were found that I could open.
- Spout reach, head width and stroke for real food pumps are now in file 14, but mostly scaled from photos. Measure them.
- No force for any syrup pump, and no force at a robot's pressing speed.
- No repeated-load test of PETG between layers.
- No PETG-on-PETG wear data and no fatigue test of a whole printed pump lever.
- Friction with dried syrup is unknown.

## Sources

| Source | Type | Opened |
|---|---|---|
| https://patents.google.com/patent/US11660627B2/en | Patent, six-pump test | Yes |
| https://patents.google.com/patent/US5263611A/en | Patent | Yes |
| https://patents.google.com/patent/US5826755A/en | Patent | Yes |
| https://www.praxisdienst.com/en/Veterinary/Hygiene/Disinfectants/Accessories/Schuelke+Armbar+Dispenser+500ml+silver.html | Retailer | Yes |
| https://datasheets.weidinger.eu/en/wl50676 | Datasheet | Yes |
| https://ar5iv.labs.arxiv.org/html/2205.07437 | Paper | Yes |
| https://technical.ly/startups/got-a-3d-printer-these-simple-designs-can-help-reduce-the-spread-of-covid-19/ | News | Yes |
| https://hackaday.com/2020/07/31/sanitizer-dispenser-does-it-hands-free | Blog | Yes |
| https://hackaday.com/2020/07/17/this-soap-dispenser-will-crush-your-germs | Blog | Yes |
| https://edg.berkeley.edu/wp-content/uploads/2020/12/2020Fall_ME102B_yoonhoward.pdf | Student report | Yes |
| https://libguides.lb.polyu.edu.hk/i-Space/HandSanitiserDispenser | University guide | Yes |
| https://github.com/Isopod00/Automatic-Soap-Dispenser | Code repository | Yes |
| https://github.com/makersmakingchange/Bottle-Stabilizer | Code repository | Yes |
| https://www.makersmakingchange.com/s/assistive-devices | Device library | Yes, first page |
| https://www.printables.com/model/409671-soap-pump-travel-limiter | Model page | Snippet only |
| https://www.igus.com/company/linear-guides-the-2-1-rule-ca | Bearing maker | Yes |
| https://www.machinedesign.com/motion-control/linear-bearings-understanding-21-ratio-and-how-overcome-stick-slip-phenomenon | Trade article by a bearing maker | Yes |
| https://wiki.opensourceecology.org/images/e/e5/Linearguideproblemsolving.pdf | Bearing maker paper, 2010 | Yes |
| https://api.crossref.org/works/10.1177/1464420720978997 | Study, abstract only | Yes |
| https://rsmith.mijnweb.site/3d-printing/drill-bushings-in-3d-printed-parts.html | Hobby test (page has moved here) | Yes, second reader |
| https://tribology.rs/journals/2024/2024-1/9-1546.pdf | Study, 2024 | Yes, second reader |
| https://encyclopedia.pub/entry/40954 | Review of printed-plastic fatigue | Yes, second reader |
| https://www.mdpi.com/2073-4360/16/13/1868 | Study, 2024 | Yes |
| https://www.mdpi.com/2073-4360/17/15/2075 | Study, 2025 | Yes, most of it |
| https://eprints.whiterose.ac.uk/158161/1/PLA_Notch_Fatigue_Accpeted%20Manuscript_LS.pdf | Study | Yes |
| https://espace2.etsmtl.ca/32374/1/83%20-%20Weibull%20analysis%20of%20the%20effect%20of%20d.pdf | Study | Yes |
| https://utw10945.utweb.utexas.edu/sites/default/files/2016/188-Balderrama-Armendariz.pdf | Study, 2016 | Yes |
| https://dergipark.org.tr/tr/download/article-file/2454183 | Study, 2022, in Turkish | Yes |
| https://www.webstaurantstore.com/server-82100-syrup-pump-1-oz/71882100.html | Retailer | Yes |
| https://www.webstaurantstore.com/tablecraft-66128-coffee-syrup-pump-25-oz/80866128.html | Retailer | Yes |
| https://www.access-board.gov/ada/guides/chapter-3-operable-parts/ | US government guide | Yes |

## Second-reader check

Done 2026-12-24. Each claim was checked against its cited page, and every sum was redone. "Corrected" means the text above changed or a caution was added.

| # | Claim | Verdict | What changed |
|---|---|---|---|
| 1 | Pump A needs 21 N with water and 28 N with shampoo, over a 22 mm stroke | confirmed | Added that force was read at 90% of stroke, and that the patent contradicts itself on test speed. |
| 2 | The holder's 21 mm press suits the project's pump | corrected | It suits a lotion pump. File 14 scales a 7.4 ml syrup pump at about 37 mm, so the holder would need to be about 30 mm taller. |
| 3 | 23 to 26 N at 10 mm off-centre; a 30 N presser covers pumps up to about 24 N | confirmed | The formula and sums are right. |
| 4 | No push on the 60 mm button can jam it | corrected | True as pure jamming at 0.4 friction. But an edge push needs 45 N, so a 30 N presser stalls beyond about 17 mm. |
| 5 | The 2:1 rule is really a friction limit, 1 ÷ (2 × friction) | confirmed | Two of the three sources tie it to friction, and the white paper gives the sum. The igus page gives only the ratio. |
| 6 | Printed PETG friction is 0.13 to 0.21 | confirmed | It is static friction, from one abstract. A second study gives about 0.27 to 0.29 on steel, which supports designing at 0.4. |
| 7 | Lever forces, travel, arm length and swing | confirmed | Sums are right. The 85% efficiency is still a guess. |
| 8 | A lever arm sees 2 to 3.5 MPa | corrected | About 1 to 3 MPa in normal use. Pushing on after the hard stop gives 4.5 to 9 MPa at 60 N on the 2:1 arm, over the note's own limit. |
| 9 | PETG lasted 79,000 to 193,000 cycles at 10.2 MPa | confirmed | Added that parts were printed flat and pulled along the layers. It says nothing about load between layers. |
| 10 | PLA design rule gives about 21% of strength at 36,500 cycles | confirmed | The slope of 5.5 and the sum are right. Marked as PLA only. |
| 11 | PETG is 22.5 MPa "across the layers" | corrected | The paper says lines across the pull. It does not clearly say between layers. |
| 12 | PETG hinge fails at 857 folds, about six weeks | confirmed | Mean of five samples, 733 to 960. |
| 13 | US patent 5263611: neck clamp, guided head, 1.5 ml stop | corrected | Those parts are right. The shield's slots are for the lever arms, and the spout uses a separate opening. It is mainly about refill pouches, and it has lapsed. |
| 14 | US patent 5826755: clip-on lever | corrected | The lever snaps into a wall holder. It does not clip onto a bottle pump. |
| 15 | Elbow dispensers: price, dose, bottles | corrected | 69.29 euros and 0.75 to 1.5 ml are right. Both are wall-mounted. The HygoClean takes ordinary Euro bottles, not one brand's. |
| 16 | The holder leaves about 95 mm for the bottle's neck | corrected | The sum left out the foot. About 85 mm. |
| 17 | 5 lbf accessibility limit | corrected | The number is right. It covers controls in public buildings, not home products. |
| 18 | Syrup pumps: collars in 1/8 oz steps; push-and-twist lock | confirmed | Both pages say so. |

**Not checked:** the Thingiverse lever and Printables ring pages (blocked for the first reader too), the trade guide's 15 to 25 N, and file 14's photo-scaled sizes.

**Most useful thing the first pass missed:** the pump decides the holder. Buy and measure the real pump before printing anything.
