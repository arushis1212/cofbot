# Is "no cameras, no AI, if the world is fixed" a proven principle?

Research date: 2026-12-24. "Blind" here means the robot has no camera and does not look for objects. It goes to stored positions.

Labels used: **snippet only** = seen in search results, page not opened. **My estimate** = my own arithmetic or judgement, not a sourced fact.

## Short answer

Yes, with one correction. Going blind to a known spot is one of the oldest and best-tested ideas in automation. The first factory robot patent works this way, and so do today's lab pipetting robots. Whole industries have redesigned their packaging so that simple machines could handle it.

The correction is that the systems that work well are rarely fully senseless. They skip the camera for finding things, then add small, cheap checks that a step really happened: is the tip on, is there liquid, is the right container in the slot. The most common gap in cheap blind robots is that a step fails and nobody is told.

So the better rule is: **fix the position, shape the object, and check the result.** A printed placemat does only a third of that. It shows where things go, but it does not hold them there.

## What the evidence says

### 1. Early robots were blind to the world, not to themselves

- George Devol's patent for the first programmable robot arm was filed in December 1954 and granted in June 1961. A person moved the head through the job, positions were recorded on a magnetic drum, and the machine replayed them. [Patent US 2,988,237](https://patents.google.com/patent/US2988237A/en)
- It was not sensorless. An encoder reported where the head was, and the machine moved until that matched the stored code. The patent also describes reading a magnetic code to confirm the right pallet. [Same patent](https://patents.google.com/patent/US2988237A/en)
- The first unit installed on an assembly line, in 1961, unloaded a die-casting press at a General Motors plant in New Jersey. [The Henry Ford](https://www.thehenryford.org/collections/explore/artifact/183434)
- Fixtures do the other half of the work. The "3-2-1" method uses six contact points: three under the part, two on one side, one on the end. A clamp then holds the part against them. [Carr Lane](https://www.carrlane.com/engineering-resources/fixture-design-principles/locating-clamping-principles)
- The same guide suggests making the holder's tolerance 20% to 50% of the part's tolerance, spreading contact points far apart, and leaving room for dirt. [Carr Lane](https://www.carrlane.com/engineering-resources/fixture-design-principles/locating-clamping-principles)

**Taught positions beat calculated positions.** Industrial robots are very repeatable but not very accurate, so they return to a taught point better than they reach a point typed in from a map ([Robot calibration](https://en.wikipedia.org/wiki/Robot_calibration), snippet only). A Boeing robotics fellow's 2025 talk at NIST asked why ordinary off-the-shelf robots seem stuck at about 1 mm absolute accuracy. [NIST slides](https://www.nist.gov/document/01-phil-freeman-keynotepdf) This matters for the placemat: giving the robot the same map is weaker than teaching it each spot once.

**What share of robots use vision today?** I found no credible current figure.

- The best real survey is old. Vision-guided robots were about 6.3% of robot sales in North America in 2004, about 611 units, in a survey for the Robotic Industries Association. [Automation World, 2005](https://www.automationworld.com/products/control/news/13303451/robot-vision-largely-untapped-sidebar)
- One market-report site says over 72% of newly installed systems have some vision, with no method or source given. [Industry Research](https://www.industryresearch.biz/market-reports/vision-guided-robotics-market-119938) Similar sites give figures from 38% to 74% (snippet only). I would not use any of them.

### 2. What researchers call the idea

| Name | Who and when | Core result |
|---|---|---|
| Sensorless manipulation | Michael Erdmann and Matthew Mason, 1988 | Tilting a tray in a planned order can bring some flat parts to one known orientation with no sensors. Real-robot results were mixed. [CMU](https://publications.ri.cmu.edu/an-exploration-of-sensorless-manipulation) |
| Orienting parts without sensors | Ken Goldberg, 1993 | Proved that a plan of blind squeezes exists for any flat polygon-shaped part, up to symmetry. Two different robots performed as predicted in almost all trials. [Algorithmica paper](https://goldberg.berkeley.edu/Orienting-Polygonal-Parts-without-Sensors-Algorithmica-1993.pdf) |
| RISC robotics (reduced intricacy in sensing and control) | John Canny and Ken Goldberg, 1994 | Argued for simple grippers and light beams plus smart planning, instead of complex hands and cameras. It was a conjecture, not a proof. (Abstract, snippet only; [cited here](https://goldberg.berkeley.edu/pubs/SoCG-Turing-Mfg-Goldberg-Jun-2013.pdf)) |
| Remote center compliance | Paul Watson at Draper Laboratory, filed 1976, granted 1978 | A springy wrist lets a slightly misaligned peg slide into its hole instead of jamming. [Overview](https://en.wikipedia.org/wiki/Remote_center_compliance) |
| Design for assembly | Geoffrey Boothroyd and Peter Dewhurst, 1980s | Redesign the product so assembly is easy. IBM's Proprinter had 32 parts and a 170-second assembly time. A rival Epson printer had 152 parts and 1,866 seconds. [DFMA paper](https://www.dfma.com/forum/2014pdf/MeekerDewhurstPaper.pdf) |

Goldberg's result fits the "good at squeezing" hunch neatly: closing two flat jaws is itself a way to line a part up. His conditions were strict, though. The part had to be rigid, flat, alone, already between the jaws, and nearly frictionless. The few failures came from pushing too short a distance or from parts that did not match their drawing. [Paper](https://goldberg.berkeley.edu/Orienting-Polygonal-Parts-without-Sensors-Algorithmica-1993.pdf)

### 3. Industries that changed the object

| Case | What was standardised, by whom, when | What it unlocked |
|---|---|---|
| Electronic parts on tape | EIA-481 (revision C, 2003): 4.0 mm sprocket-hole pitch. In 8 and 12 mm tape a part may shift at most 0.5 mm and turn at most 20 degrees. Revision C has been superseded; revision F (2021) is listed as current and was not read. [Standard, revision C](https://community.nxp.com/pwmxy87654/attachments/pwmxy87654/kinetis/37830/1/EIA-481/2003.pdf) | A current Yamaha machine is rated at up to 115,000 parts per hour in its high-production mode. Its ±0.025 to ±0.035 mm accuracy is quoted for a separate high-accuracy mode, so the two figures should not be claimed together. Both assume ideal conditions. [Yamaha](https://global.yamaha-motor.com/business/smt/mounter/yrm20/spec/) |
| Lab microplates | Work began in 1995 because plates varied even within one vendor's catalog. ANSI/SBS 1-2004 (now ANSI/SLAS): 127.76 x 85.48 mm, ±0.25 mm near corners, ±0.5 mm elsewhere. [Standard](https://slas.org/SLAS/assets/File/public/standards/ANSI_SLAS_1-2004_FootprintDimensions.pdf) | One slot shape for many vendors. Opentrons Flex has 12 slots in this format. [Opentrons](https://docs.opentrons.com/flex/system-description/specs/) |
| Shipping containers | US lengths set in 1961, ISO approval three years later, full set by 1970. [NY Review](https://www.nybooks.com/articles/2006/08/10/shipping-news/) Corner fittings are in ISO 1161, helped by Keith Tantlinger's royalty-free twistlock patent. [Twistlock](https://en.wikipedia.org/wiki/Twistlock) | Loading cost of $5.83 a ton for loose cargo on a medium-sized ship of the time, against $0.158 on the Ideal-X in 1956, about 37 times less. A crane moved a 20-ton box every three minutes. [NY Review](https://www.nybooks.com/articles/2006/08/10/shipping-news/) |
| CNC tool holders | Caterpillar's V-flange, 1970s: one groove for the changer to grab, one taper that self-centers. [Big Daishowa](https://www.bigdaishowa.com/en/node/1632) Later ASME B5.50. | Tool swaps in 1.6 seconds on Haas VF-SS machines. [Trade article](https://fabricatingandmetalworking.com/vmcs-offer-superior-speed-ultra-fast-tool-changer/) |
| Warehouse bins | AutoStore's own bin: 649 x 449 mm outside, 30 kg (66 lb) limit. [Kardex](https://www.kardex.com/en-au/cubic-bin-storage) A company standard, not a public one. | Seller claims 99.7% average uptime. [Kardex](https://www.kardex.com/en-au/cubic-bin-storage) Up to 650 bins an hour per workstation. [AutoStore](https://www.autostoresystem.com/faq/general) |
| 3D printer filament | 1.75 mm by market habit. Common claim ±0.05 mm; Prusa promises ±0.02 mm. [Prusa](https://blog.prusa3d.com/launching-prusament-the-best-filament-that-you-can-inspect-yourself_8810/) | The printer doses plastic by length alone. ±0.05 mm can mean up to 11.4% spread in volume. [Prusa](https://blog.prusa3d.com/launching-prusament-the-best-filament-that-you-can-inspect-yourself_8810/) |
| Coffee pods | Keurig's sealed cup, patented 1994, sold from 1998. The brewer just pierces it and pushes water through. [K-Cup](https://en.wikipedia.org/wiki/K-Cup) | $3.6 billion of pod sales in fiscal 2014. [K-Cup](https://en.wikipedia.org/wiki/K-Cup) |

Two lessons stand out. First, each object gained a **feature made for the machine**: a hole, a flange, a groove, a corner. A mark on a mat is not a feature like that. Second, the coffee pod shows that a pre-measured container can make coffee with no arm, camera or AI. That supports the thesis and also competes with the arm.

**Pharmacy is a mixed case.** At one Japanese hospital, errors caught before leaving the pharmacy fell from 0.204% to 0.044% of orders after dispensing robots and barcode checks arrived. The counting robot checked its own work with a camera or a scale, and the authors credit that for fewer wrong counts. It was a single-site before-and-after study. [Study](https://pmc.ncbi.nlm.nih.gov/articles/PMC9526262)

### 4. Lab liquid robots: the closest relative

These machines already use the placemat idea. The deck has numbered slots, every container has a digital definition, and the robot goes where the map says.

- **How it knows where things are.** On the Opentrons OT-2, a person jogs the pipette to engraved points on the deck, then the robot measures the tip length and the pipette's offset. [Opentrons](https://docs.opentrons.com/ot-2/calibration/robot-calibration/) Containers are described in data files. [Opentrons](https://docs.opentrons.com/ot-2/labware/)
- **The map is not enough on its own.** Opentrons recommends a position check before every run, to correct millimeter-scale differences. A saved correction is valid only for the same container in the same slot. [Opentrons](https://docs.opentrons.com/ot-2/calibration/labware-offsets/)
- **Do they need cameras?** Not to find positions. The OT-2 has a built-in 2-megapixel camera for still and video images of the deck, but its calibration steps do not use it. [Opentrons](https://docs.opentrons.com/ot-2/system-description/robot/) The Opentrons Flex has one too, but it is off by default and documented for watching and recording. No positioning use is described. [Opentrons](https://docs.opentrons.com/flex/opentrons-app/camera/) Hamilton's brochure offers a camera only for picking bacterial colonies, which grow in random places. [Hamilton](https://www.ld.ru/catalog/images/hamilton/MR-0805-03_STAR_LINE_web.pdf)
- **What they sense instead.** The Flex uses touch sensing for calibration, pressure to find liquid, and a light gate on the tip-ejector mechanism to confirm a tip was picked up or dropped. On multi-channel pipettes only two channels can sense liquid. [Opentrons](https://docs.opentrons.com/flex/system-description/pipettes/) Hamilton detects liquid level, clots and empty wells, and reads barcodes to confirm the right item is in the right place. [Hamilton](https://www.ld.ru/catalog/images/hamilton/MR-0805-03_STAR_LINE_web.pdf) Tecan confirms tip pickup and ejection. [Tecan sheet](https://www.richmondscientific.com/wp-content/uploads/2023/06/Product-specifications-Tecan-Freedom-EVO-2-150-Base-2111000042.pdf)

### 5. What a structured world costs

- A design firm's guide puts the arm and controller at 30% to 40% of a cell's installed cost, fixtures and part presentation at 10% to 15%, tooling at 10% to 20%, and controls and programming at 25% to 35%. It gives no method, and its second table differs. [LA NPDT, updated 2026](https://lanpdt.com/tech-talk-episode-19/)
- A trade article puts dedicated fixtures at 10% to 20% of an assembly system's cost, with long lead times and a new fixture for each new product. [Assembly Magazine](https://www.assemblymag.com/articles/94170-flexible-fixtures-for-automated-assembly)
- MIT researchers say slightly under 10% of US manufacturers use industrial robots, partly because integration is costly and reprogramming is hard. [MIT Sloan](https://mitsloan.mit.edu/ideas-made-to-matter/how-companies-can-pursue-positive-sum-automation)

**Tesla, 2018.** Elon Musk called excessive automation a mistake, and the company scrapped a complex conveyor network. Output reached 2,020 Model 3s in the last week of the first quarter, against a target of 2,500. Musk also blamed too much new technology at once. [Fortune](https://fortune.com/2018/04/13/tesla-elon-musk-robot-human-model-3/) One robot struggled to pick up a fluffy mat and sometimes misplaced it, **even though it had a vision system**. The mat turned out to be unnecessary. [Futurism](https://futurism.com/fluff-caused-teslas-model-3-delays) A camera did not rescue a robot-hostile object. The better fix was to remove the task.

### 6. When blind works, and how it fails

Conditions, drawn from the cases above:

1. The object is held in place, not just marked.
2. The object is rigid and consistent from unit to unit.
3. The robot returns to taught points, and is re-taught after being moved.
4. The gap allowed is larger than all the errors added together.
5. Something gives a little: a funnel, a chamfer, a springy wrist.
6. The step can be confirmed.
7. Supplies are refilled the same way every time.

Typical failures:

- **Silent failure.** A 2026 preprint says low-cost liquid robots such as the OT-2 usually run without checking aspiration, so partial dispenses, bubbles and missing tips can go unnoticed. The robot reports that a command finished, not that it worked. [AEGIS, arXiv](https://arxiv.org/abs/2607.15620) The authors' fix was to **add a camera and AI**, which counts against the thesis. But it was a poor fix for clear liquid: in live runs it caught only 1 of 20 partial dispenses of water. [Full text, version 2](https://arxiv.org/html/2607.15620v2) That failure is one a scale could catch (my inference; the paper did not test one).
- **Bad seating.** Tecan's checklist for misalignment starts with the carrier in the wrong place, a part not locked, or labware not seated. Next come a past collision and badly taught custom containers. [Tecan](https://www.tecan.com/knowledge-portal/troubleshooting-a-misaligned-flexible-channel-arm-fca)
- **Bad parts.** An ammunition machine running 1,000 parts a minute jammed up to four times a day, for up to 30 minutes each, because incoming parts were bent, dirty or out of size. The cure was mechanical sorting **plus three cameras** at the entrance. [Assembly Magazine](https://www.assemblymag.com/articles/86770-we-fed-it-bowl-maker-takes-a-bullet)

## Numbers to design with

| What | Value | Range or condition | Source |
|---|---|---|---|
| Lab robot position, Hamilton STAR | 0.1 mm | All axes, maker's claim, older brochure | [Hamilton](https://www.ld.ru/catalog/images/hamilton/MR-0805-03_STAR_LINE_web.pdf) |
| Lab robot position, Tecan Freedom EVO | ±0.4 mm | Pipetting arm; gripper arm ±0.3 to ±0.5 mm. The sheet calls this "precision of movement", not accuracy | [Tecan sheet](https://www.richmondscientific.com/wp-content/uploads/2023/06/Product-specifications-Tecan-Freedom-EVO-2-150-Base-2111000042.pdf) |
| Opentrons Flex gantry | 0.1 mm | Described as precision; no repeatability test given | [Opentrons](https://docs.opentrons.com/flex/system-description/robot/) |
| OT-2 dose at 1,000 µL (1 mL) | ±0.7% accuracy, ±0.15% repeatability | At 100 µL: ±2% and ±1% | [Opentrons](https://docs.opentrons.com/ot-2/pipettes/) |
| OT-2 dose at 1 µL | ±15% accuracy, ±5% repeatability | Small doses are far worse | [Opentrons](https://docs.opentrons.com/ot-2/pipettes/) |
| Container footprint tolerance | ±0.25 mm at corners | ±0.5 mm along sides | [ANSI/SLAS 1-2004](https://slas.org/SLAS/assets/File/public/standards/ANSI_SLAS_1-2004_FootprintDimensions.pdf) |
| Holder tolerance | 20% to 50% of the part's | Rule of thumb | [Carr Lane](https://www.carrlane.com/engineering-resources/fixture-design-principles/locating-clamping-principles) |
| Factory robot absolute accuracy | About 1 mm | Off-the-shelf arms, not hobby arms | [Boeing at NIST](https://www.nist.gov/document/01-phil-freeman-keynotepdf) |
| Mat twisted by 1 degree | 5.2 mm (0.2 in) error at 300 mm (12 in) reach | 300 x sin(1 degree) | My estimate |
| Combined position error, one direction, **no mat twist** | 4.7 mm likely, 8 mm worst case | Assumes arm ±3, mug placement ±3, mat ±2 mm. Root of (9+9+4), then plain sum | My estimate; measure the real arm |
| Same, **with** a 1 degree mat twist at 300 mm | 7.0 mm likely, 13.2 mm worst case | Adds 5.2 mm. If both directions are at their limit at once, the 8 mm worst case becomes 11.3 mm even without twist | My estimate |
| Hobby arm (SO-ARM 101), side-to-side tip error from base-joint play | ±2.96 mm | Calculated, not measured, by the makers of a rival arm | [SO-ARM 102 specs](https://github.com/roboninecom/SO-ARM-102/blob/main/docs/specifications.md) |
| Hobby arm (SO-ARM 101), frame bend under 300 g (0.66 lb) at full reach | 7.5 mm | PLA frame with dummy servos in three joints; same rival maker | [SO-ARM 102 specs](https://github.com/roboninecom/SO-ARM-102/blob/main/docs/specifications.md) |
| Best 3D-printed arm found (Forte) | 0.5 mm repeatability | Research prototype, cable and belt drive, under $215 in materials, authors' own test. Repeatability, not accuracy | [Forte paper](https://arxiv.org/html/2507.15693v1) |
| Whole-drink success, 8 steps | 92% at 99% per step; 99.2% at 99.9% | 0.99^8 and 0.999^8 | My estimate |

## Evidence against

- **The fastest "blind" example uses cameras.** Tape packaging gets the part roughly in place. The machine then uses cameras to check how each part was picked up, and to catch missing or flipped ones. [Yamaha](https://global.yamaha-motor.com/business/smt/mounter/yrm20/) The tape allows up to 0.5 mm of movement, while placement in high-accuracy mode is within ±0.035 mm. Good packaging made vision easy, not unnecessary.
- **Theory has limits.** Sensorless tray-tilting worked only for some shapes, with mixed real results. Goldberg also notes that some flat parts cannot be held by one common type of modular fixture, and that modelling real part tolerances was still an open problem in 2013. [Goldberg 2013](https://goldberg.berkeley.edu/pubs/SoCG-Turing-Mfg-Goldberg-Jun-2013.pdf)
- **A home is not a factory cell.** People move mugs, spill milk and refill badly. None of the successful cases above ran unattended in a kitchen with a 3D-printed arm.
- **The closest coffee example never poured coffee.** A 2025 Madrid university project had an industrial ABB arm load a home pod machine and press its button. Cups and capsules sat on 3D-printed platforms at preset spacings, and the paper describes no camera in the coffee station. That supports the placemat idea. But no real coffee was poured, because the flexible 3D-printed gripper would bend under a full cup and spill. [Paper](https://revistas.udc.gal/index.php/JA_CEA/article/download/12274/9058/47694) The lesson is the one already in the concept: the full mug should not move.
- **The cost moves, it does not vanish.** It goes into fixtures, containers, refilling and setup.
- **Standards can become lock-in.** Keurig's 2014 brewer blocked unlicensed pods and drew lawsuits and backlash. [K-Cup](https://en.wikipedia.org/wiki/K-Cup)
- **If nothing moves, an arm may be pointless.** Pod machines suggest a fixed pump over a fixed mug could be simpler. The arm earns its place only if it does several different jobs.

## What this means for a coffee robot

These are my conclusions, not sourced facts.

1. **Turn the placemat into a tray.** Print shallow sockets with sloped walls and one-way keys, so each container drops into place and fits only its own spot. This matters because a 1 degree twist alone adds 5.2 mm at 300 mm. Keep the printed map on top for people.
2. **Attach the robot to the same tray.** If base and containers share one rigid plate, a bumped tray moves everything together.
3. **Teach, do not calculate.** Move the arm to each spot once and save it. Add one reference peg to touch at start-up, and re-teach if it misses.
4. **Design targets that forgive.** Use wide pump tops and an open mug. If a mug opening is 80 mm (3.1 in) wide, a 10 mm stream has about 35 mm of slack, far more than the 13 mm worst case above, twist included. A button or pump top should be at least about 30 mm (1.2 in) wide unless the tray removes the twist and mug-placement errors. (Corrected: the earlier 20 mm figure left out twist and errors in two directions at once.)
5. **Let the container measure, not the arm.** This answers the "how do you control the measurements" question. A pump that gives a fixed dose per full stroke only needs the arm to press all the way to a hard stop. Count strokes. Lab robots separate moving from metering in the same way.
6. **Weigh the mug.** One cheap scale under the mug confirms that it is there, that milk arrived, and how much. It would catch most silent failures without a camera. An empty milk bottle is the obvious case.
7. **Stop on doubt.** If the weight does not change as expected, stop and say so.
8. **Start with iced coffee.** A blind miss spills cold milk, not near-boiling water.

Claim the thesis as "no camera needed to find things", not "no sensing needed".

## Gaps

- No credible current figure for the share of industrial robots with vision.
- No measured failure rate per step for a camera-free lab robot in normal use.
- No good number for changeover time in a fixtured robot cell.
- I did not find who set the 1.75 mm filament size, or a public standard for pharmacy canisters.
- The 1994 RISC paper and Daniel Whitney's 1982 paper on compliant assembly were not readable, so I give no clearance figures from them.
- I did not research "mechanical intelligence" as a term.
- I could not confirm whether AutoStore robots carry cameras.
- The loading-cost comparison covers loading only. It leaves out ships, cranes and boxes.
- The Hamilton and Tecan sheets are maker claims hosted by resellers, and may be out of date.
- No independent measurement of a stock hobby arm's repeatability was found. The ±3 mm arm figure is a placeholder. A rival maker's calculated ±2.96 mm for base-joint play alone suggests it may be optimistic, especially when the arm pushes on something.
- The Madrid coffee paper reports no success rate or position error.

## Sources

| # | Title | URL | Type | Opened |
|---|---|---|---|---|
| 1 | Devol, Programmed Article Transfer, US 2,988,237 | https://patents.google.com/patent/US2988237A/en | Patent | Yes (first part) |
| 2 | First Unimate robot, The Henry Ford | https://www.thehenryford.org/collections/explore/artifact/183434 | Museum | Yes |
| 3 | Locating and clamping principles, Carr Lane | https://www.carrlane.com/engineering-resources/fixture-design-principles/locating-clamping-principles | Maker guide | Yes |
| 4 | Absolute Accuracy and Robot Calibration, Boeing at NIST, 2025 | https://www.nist.gov/document/01-phil-freeman-keynotepdf | Talk slides | Yes |
| 5 | Robot vision largely untapped, 2005 | https://www.automationworld.com/products/control/news/13303451/robot-vision-largely-untapped-sidebar | News of a survey | Yes |
| 6 | Vision guided robotics market | https://www.industryresearch.biz/market-reports/vision-guided-robotics-market-119938 | Market report, weak | Yes |
| 7 | Erdmann and Mason, 1988 | https://publications.ri.cmu.edu/an-exploration-of-sensorless-manipulation | Paper abstract | Yes |
| 8 | Goldberg, 1993 | https://goldberg.berkeley.edu/Orienting-Polygonal-Parts-without-Sensors-Algorithmica-1993.pdf | Paper | Yes |
| 9 | Goldberg, 2013 keynote abstract | https://goldberg.berkeley.edu/pubs/SoCG-Turing-Mfg-Goldberg-Jun-2013.pdf | Paper | Yes |
| 10 | Remote center compliance | https://en.wikipedia.org/wiki/Remote_center_compliance | Encyclopedia | Yes |
| 11 | Meeker and Dewhurst, DFMA paper, 2014 | https://www.dfma.com/forum/2014pdf/MeekerDewhurstPaper.pdf | Paper | Yes |
| 12 | ANSI/EIA-481-C, 2003 | https://community.nxp.com/pwmxy87654/attachments/pwmxy87654/kinetis/37830/1/EIA-481/2003.pdf | Standard | Yes |
| 13 | Yamaha YRM20 specifications | https://global.yamaha-motor.com/business/smt/mounter/yrm20/spec/ | Datasheet | Yes |
| 14 | Yamaha YRM20 overview | https://global.yamaha-motor.com/business/smt/mounter/yrm20/ | Maker page | Yes |
| 15 | ANSI/SLAS 1-2004 (R2012) | https://slas.org/SLAS/assets/File/public/standards/ANSI_SLAS_1-2004_FootprintDimensions.pdf | Standard | Yes |
| 16 | Shipping News, New York Review of Books, 2006 | https://www.nybooks.com/articles/2006/08/10/shipping-news/ | Book review | Yes |
| 17 | Twistlock | https://en.wikipedia.org/wiki/Twistlock | Encyclopedia | Yes |
| 18 | CAT tool holders explained, Big Daishowa | https://www.bigdaishowa.com/en/node/1632 | Maker article | Yes |
| 19 | Haas VF-SS tool changer | https://fabricatingandmetalworking.com/vmcs-offer-superior-speed-ultra-fast-tool-changer/ | Trade news | Yes |
| 20 | Cubic bin storage, Kardex | https://www.kardex.com/en-au/cubic-bin-storage | Seller page | Yes |
| 21 | AutoStore general FAQ | https://www.autostoresystem.com/faq/general | Maker page | Yes |
| 22 | Launching Prusament | https://blog.prusa3d.com/launching-prusament-the-best-filament-that-you-can-inspect-yourself_8810/ | Maker blog | Yes |
| 23 | K-Cup | https://en.wikipedia.org/wiki/K-Cup | Encyclopedia | Yes (first part) |
| 24 | Robotic dispensing safety study, Japan, 2022 | https://pmc.ncbi.nlm.nih.gov/articles/PMC9526262 | Paper | Yes |
| 25 | OT-2 robot calibration | https://docs.opentrons.com/ot-2/calibration/robot-calibration/ | Official docs | Yes |
| 26 | OT-2 labware offsets | https://docs.opentrons.com/ot-2/calibration/labware-offsets/ | Official docs | Yes |
| 27 | OT-2 labware | https://docs.opentrons.com/ot-2/labware/ | Official docs | Yes |
| 28 | OT-2 pipettes | https://docs.opentrons.com/ot-2/pipettes/ | Official docs | Yes |
| 29 | Flex robot description | https://docs.opentrons.com/flex/system-description/robot/ | Official docs | Yes |
| 30 | Flex specifications | https://docs.opentrons.com/flex/system-description/specs/ | Official docs | Yes |
| 31 | Flex pipettes | https://docs.opentrons.com/flex/system-description/pipettes/ | Official docs | Yes |
| 32 | Flex camera | https://docs.opentrons.com/flex/opentrons-app/camera/ | Official docs | Yes |
| 33 | Hamilton Microlab STAR Line brochure | https://www.ld.ru/catalog/images/hamilton/MR-0805-03_STAR_LINE_web.pdf | Brochure, reseller copy | Yes |
| 34 | Tecan Freedom EVO specifications | https://www.richmondscientific.com/wp-content/uploads/2023/06/Product-specifications-Tecan-Freedom-EVO-2-150-Base-2111000042.pdf | Datasheet, reseller copy | Yes |
| 35 | Tecan misaligned arm guide | https://www.tecan.com/knowledge-portal/troubleshooting-a-misaligned-flexible-channel-arm-fca | Official docs | Yes |
| 36 | Robot cell design and costs, LA NPDT | https://lanpdt.com/tech-talk-episode-19/ | Company guide | Yes |
| 37 | Flexible fixtures for automated assembly | https://www.assemblymag.com/articles/94170-flexible-fixtures-for-automated-assembly | Trade press | Yes |
| 38 | Positive-sum automation, MIT Sloan | https://mitsloan.mit.edu/ideas-made-to-matter/how-companies-can-pursue-positive-sum-automation | University news | Yes |
| 39 | Tesla and automation, Fortune, 2018 | https://fortune.com/2018/04/13/tesla-elon-musk-robot-human-model-3/ | News | Yes |
| 40 | Tesla fluff robot, Futurism, 2018 | https://futurism.com/fluff-caused-teslas-model-3-delays | News | Yes |
| 41 | AEGIS, arXiv 2607.15620, 2026 | https://arxiv.org/abs/2607.15620 | Preprint abstract | Yes |
| 42 | Bowl maker takes a bullet | https://www.assemblymag.com/articles/86770-we-fed-it-bowl-maker-takes-a-bullet | Trade press | Yes |
| 44 | Espresso macchiato, por favore, ABB arm coffee station, 2025 | https://revistas.udc.gal/index.php/JA_CEA/article/download/12274/9058/47694 | Paper | Yes |
| 45 | SO-ARM 102 specifications | https://github.com/roboninecom/SO-ARM-102/blob/main/docs/specifications.md | Maker test data | Yes |
| 46 | Forte 3D-printed arm, arXiv 2507.15693, 2025 | https://arxiv.org/html/2507.15693v1 | Preprint | Yes |
| 47 | OT-2 robot description | https://docs.opentrons.com/ot-2/system-description/robot/ | Official docs | Yes |
| 48 | AEGIS full text, version 2 | https://arxiv.org/html/2607.15620v2 | Preprint | Yes (searched, not read in full) |
| 43 | Robot calibration | https://en.wikipedia.org/wiki/Robot_calibration | Encyclopedia | No, snippet only |

## Second-reader check

Checked 2026-12-24. Each source below was opened again. The main conclusion holds: blind positioning is proven, as long as objects are physically held and results are checked.

| ID | Verdict | What changed |
|---|---|---|
| blind-robots-01 | confirmed | No change. The page mentions no camera. The robot does have one, now noted in section 4. |
| blind-robots-02 | confirmed | No change. |
| blind-robots-03 | confirmed | Added that the light gate watches the tip-ejector mechanism, and that only two channels of a multi-channel pipette sense liquid. |
| blind-robots-04 | confirmed | Wording holds. Added what was missing: the paper's fix is a camera plus AI, and live it caught 1 of 20 partial dispenses of water. |
| blind-robots-05 | confirmed | No change. The patent says the pallet-code reading is described but not claimed. |
| blind-robots-06 | confirmed | No change. The paper assumes zero friction between part and jaws. "Almost all trials" is the author's phrase; no count is given. |
| blind-robots-07 | corrected | Speed and accuracy come from two different machine modes. They are now stated separately. The accuracy is on the specification page, not the linked overview. |
| blind-robots-08 | confirmed | Added that revision C is superseded by revision F (2021). |
| blind-robots-09 | confirmed | No change. |
| blind-robots-10 | confirmed | Clarified that $5.83 is for a medium-sized ship of the period. It is a book review of Marc Levinson's The Box, not a primary source. |
| blind-robots-11 | corrected | Tecan's sheet says "precision of movement", not accuracy. Hamilton's brochure uses both words for 0.1 mm. |
| blind-robots-12 | confirmed | No change. These are single-channel figures from two different pipettes (P1000 and P20). The 8-channel model is worse, at ±20% and ±10% for 1 microliter. |
| blind-robots-13 | corrected | Arithmetic is right, but the 8 mm total left out the 5.2 mm twist. With it: 7.0 mm likely, 13.2 mm worst case. Button advice raised from 20 mm to about 30 mm. The Carr Lane link does not support these numbers; they are an estimate. |
| blind-robots-14 | confirmed | No change. It is one fixture maker's guide. |
| blind-robots-15 | confirmed | No change to the facts. Another account of the same call says the mat made no difference to cabin noise ([incident report](https://incidentdatabase.ai/reports/428)). One anecdote cannot prove the general point. |
| blind-robots-16 | confirmed | No change. The article is from 2009. A mechanical gauge also rejected out-of-round parts. |
| blind-robots-17 | confirmed | No change. A new search also found no credible current figure. |
| blind-robots-18 | confirmed | No change. The page's second table gives 25% to 35% for the arm and 10% to 20% for fixtures. |

**Added evidence**

- A close match for the coffee idea exists: an ABB arm, 3D-printed cup and capsule platforms, preset spacings, and no camera described. It pressed the button but never poured real coffee, because the printed gripper would bend under a full cup. [Paper](https://revistas.udc.gal/index.php/JA_CEA/article/download/12274/9058/47694)
- The low-cost arm matters more than the map. A rival maker calculates ±2.96 mm of tip error from base-joint play on the SO-ARM 101, and measured 7.5 mm of frame bend under 300 g. [Specs](https://github.com/roboninecom/SO-ARM-102/blob/main/docs/specifications.md)
- A 3D-printed arm can do better: the Forte research prototype reports 0.5 mm repeatability. [Paper](https://arxiv.org/html/2507.15693v1)

Not rechecked: the sources for pharmacy, AutoStore, filament, tool holders, coffee pods, Boeing, DFMA and MIT statements, which were not on the claims list.
