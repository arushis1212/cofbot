# Can a printed placemat really tell a blind robot where everything is?

Research date: 2026-12-24.

Labels: **snippet only** = seen in search results, page not opened. **My estimate** = my own arithmetic or judgement. **Forum** = hands-on experience, not a controlled test.

## Short answer

A printed mat can show a person where things go. It cannot hold them there, and holding is the part a blind robot needs.

Printing is the easy problem. An unchecked printer can be off by about 3 mm across 300 mm, but a ruler finds that in a minute. Humidity moves paper by well under 1 mm. The harder errors are a person setting a bottle down by eye (several millimetres), the sheet sliding, and the cheap robot arm itself (about 3.6 mm for a typical arm, more once bending is counted).

So keep the mat as the map, and make each spot a shallow tapered pocket on a rigid base that is bolted to the robot. Then teach the robot each spot by touch instead of trusting the drawing. Give every press and pour a wide sloped entrance. The rule to remember: **a slope forgives about as much error as it is wide.** Slopes about 10 mm wide would cover a typical budget arm. A loose one (the worst tenth) could still miss at the extreme.

## What the evidence says

### 1. The print is a small, fixable error

- **Office laser printers.** A patent on correcting printers says typical print engines are only good to about ±1%. Its test page asked for 8.000 inches and got 7.970 one way and 8.004 the other. That page was off by 0.4% and 0.05%, so 1% is a limit, not a typical result. Over 300 mm those are about 1.1 mm and 0.15 mm (my estimate). The two directions were wrong by different amounts, so both must be checked. [US5815187](https://patents.google.com/patent/US5815187). This is a 1990s source (granted 1998, now expired) from a company selling the fix, and I found no modern independent test.
- **What 1% means.** On a 300 mm (12 in) distance, 3 mm (my estimate).
- **Large-format printers do better.** HP specifies ±0.1% or ±0.2 mm, whichever is greater, for the DesignJet T1300, an older model. That holds only on its matte film, at 23 °C and 50 to 60% humidity. [HP datasheet](https://images10.newegg.com/UploadFilesForNewegg/itemintelligence/HP/4AA4_1671ENW1403932308887.pdf). An HP manual calls polyester film about ten times more stable than paper (snippet only, [manual copy](https://www.manualowl.com/m/Hewlett-Packard/DesignJet-T2500/Manual/574686?page=197)). I found no accuracy figure for copy shops.
- **The big mistakes are settings.** Home sewers report needing 102% or 103% to get a true test square, usually because of "fit to page" (forum, snippet only, [example](https://oliverands.com/community/forums/topic/trouble-printing-pdf-pattern-to-scale)).

**How to check it.** Print at "actual size". Put a 250 mm line along each edge and both diagonals on the drawing. Measure each with a steel ruler. Unequal edges mean stretch; unequal diagonals mean skew. A 0.5 mm reading error over 250 mm is 0.2% (my estimate).

### 2. Humidity is smaller than most people fear

Paper swells more across the grain than along it.

- **Across the grain:** 0.48% to 0.54% when humidity rose from 10% to 90%, for papers from different tree species. The ratio between directions can reach seven to one. [Review, 2018](https://link.springer.com/article/10.1007/s10853-017-1358-1), read as an [open copy](https://d-nb.info/1148066837/34).
- **Along the grain:** 0.035% to 0.056% per 15 points of humidity for ordinary wood-pulp printing papers. Rag papers were in the same range. A vegetable parchment, included as an extreme, moved 0.217%. [National Bureau of Standards, 1934](https://nvlpubs.nist.gov/nistpubs/jres/13/jresv13n5p609_A2b.pdf)
- **In a kitchen:** a 30-point swing moves a 300 mm distance about 0.6 mm across the grain, or 0.2 to 0.3 mm along it (my estimate from those figures).

One textbook chapter gives coefficients about ten times larger, labelled "per % RH". [Keller, 2018](https://ippta.co/wp-content/uploads/2025/07/BPaperandWaterChapter8.pdf). Its own graphs plot moisture *in the paper*, not in the air. I think the label is wrong, so I did not use it.

These figures assume a flat sheet. A spill will cockle paper, and curl lifts edges. For a wet kitchen that matters more than slow swelling.

### 3. People are good to a few millimetres by eye

I found no study of the exact task: setting a bottle on a printed outline. Two proxies point the same way.

- **Tabletop placing.** In a 2025 study with 29 people analysed, volunteers moved a 3D-printed cylinder, 11 cm wide with a cloth base, to steer a virtual cube onto a target frame seen through a headset. Most kept it on the table, but they did not have to. Median error was 1.95 to 2.02 mm in the simpler tasks and 4.84 mm when more had to be matched at once. [Paper](https://arxiv.org/html/2511.11962). By definition half the results were worse than the median. The headset's own error is mixed in, so this is a rough guide.
- **Marks versus a frame.** A radiotherapy study repositioned ten patients. Setup scatter was 2.4 to 3.5 mm (one standard deviation) per direction, and skin marks were less reliable than a rigid indexed frame. [Open-access article](https://pmc.ncbi.nlm.nih.gov/articles/PMC5723461). Bodies are soft, so this shows direction, not size.

My planning value is 4 mm for a careful person using an outline. A hurried one could easily do worse. A pocket replaces that judgement with a gap you choose, about 0.3 to 0.5 mm.

### 4. Shapes that put things back in the same place

| Method | Repeatability found | Can you print it? | Use here |
|---|---|---|---|
| Kinematic coupling (three balls in three V-grooves) | About 10 microns, printed by four common processes ([MIT thesis, 2018](https://dspace.mit.edu/handle/1721.1/119096?show=full)) | Yes | Overkill for cups; useful for a removable tray |
| Lego-style studs | Accuracy about 10 microns, repeatability about 1 micron, on a hobby-class ABS printer ([MIT thesis](https://dspace.mit.edu/handle/1721.1/112559?show=full)) | Yes | Good for modules; hard to clean |
| 3-2-1 stops (floor, long side, short side) | 3 to 5 microns in precision use ([Slocum review](https://web.mit.edu/course/2/2.70/Reading%20Materials/Kinematic%20coupling%20review%20article.pdf)) | Yes | Good, but something must push the object home |
| Pins in holes | 0.057 mm on an industrial robot wrist; 0.41 mm after damage ([MIT thesis chapter](https://pergatory.mit.edu/kinematiccouplings/documents/Theses/willoughby_thesis/Chapter_4.htm)) | Yes | Mat to base; expect wear |
| Sloped wall and lead-in guides | Seats from up to 7 mm off-centre, or up to 20° twisted, but not both at once ([2026 paper](https://arxiv.org/pdf/2603.04760)) | Yes, it was printed | **Best for every robot contact** |
| Simple tapered pocket | No kitchen figure found; the gap sets the play | Yes | **Best for every container** |
| Magnets, twist locks, dovetails | No trustworthy figure found | Yes | Magnets for holding down, not for locating |

**The tool-changer paper is the most useful find.** Its slope was 7 mm wide at 45°. All five tries worked at 7 mm off and all five failed at 8 mm. Those tries were by hand. An industrial robot with no force control matched them, with three tries per step. The authors say the tolerance equals the slope width. Twist and offset together shrink it. A commercial changer of similar size managed ±3 mm. The test had limits: plastic parts, straight pushes only, no tool attached, no wear test, and an industrial arm far stiffer than a hobby one. A weak arm must also have enough push to slide down the slope. [Same paper](https://arxiv.org/pdf/2603.04760)

Laboratory couplings beat this project's needs by a hundredfold. The plain sloped pocket is enough.

### 5. Which grid to borrow

| System | Key facts | Fit for a coffee mat |
|---|---|---|
| **Gridfinity** | 42 mm squares, 41.5 mm feet, so 0.5 mm total play. Sloped foot steps in 2.95 mm per side. Magnets 6 x 2 mm. The project below says Gridfinity is MIT licensed. [Source code](https://github.com/kennetek/gridfinity-rebuilt-openscad), [specification site](https://gridfinity.xyz/specification/) | **Best starting point.** Already a tapered pocket, lies flat, free to use |
| openGrid | 28 mm squares, CC-BY 4.0 ([docs](https://github.com/openGrid-3D/openGrid-docs)). Three units equal two Gridfinity units, 84 mm ([guide](https://www.snapmaker.com/blog/3d-printed-organizers/)) | Good second choice; snaps hold but trap spills |
| Multiboard | Restrictive non-commercial licence ([guide](https://www.snapmaker.com/blog/3d-printed-organizers/)) | Avoid if you might sell it |
| Honeycomb wall | About 40.88 mm spacing (snippet only, [remix](https://www.printables.com/model/926144-honeycomb-storage-wall-improved-hex-inserts)) | Made for walls |
| Optical breadboard | M6 holes every 25 mm (snippet only, [Thorlabs](https://www.thorlabs.com/catalogpages/obsolete/2019/PBG11105.pdf)) | Superb and rigid, but heavy; needs screws |
| Workbench dog holes | 20 mm holes every 96 mm; owners measured 19.85 to 20.15 mm (forum, snippet only, [thread](https://festoolownersgroup.com/threads/what-size-holes-are-drilled-in-the-mft-top.14272)) | Good idea for the bench under the mat |
| Lego | 8 mm grid (snippet only, [reference](https://brickfact.com/blog/guidebooks/lego-brick-dimensions)) | Good for a first mock-up |
| Opentrons deck | Named slots; code says "A1", not a coordinate ([docs](https://docs.opentrons.com/python-api/deck-slots/)) | Copy the naming idea |

An 80 mm mug base sits well on a 2 x 2 Gridfinity foot, which is 83.5 mm across. A 6 x 8 grid is 252 x 336 mm and would fit on an A3 sheet (my estimates). Open grid cells collect milk, so print a smooth top and hide the grid feet underneath.

### 6. What existing robot mats get right

- **Dobot Magician** is the closest precedent. Its arm sits at a marked place on a calibration board. There are two separate routines. To fix the base angle, the user brings a pen tip onto one printed line. To fix the two arm-joint sensors, the user touches two printed points 80 mm apart. It also homes itself, after which the first joint should read 0°. These are occasional repairs, not a daily check. [User guide](https://download.dobot.cc/product-manual/dobot-magician/pdf/en/dobot-magician-user-guideV1.5.1.pdf)
- **Cubetto** uses 15 cm squares and moves exactly one square per command ([manual](https://primotoys.com/cubetto-user-manual/)). Lesson: make the target huge compared with the error.
- **FIRST LEGO League** aligns the mat to a wall and suggests taping its edges. Models click onto marked spots with reclosable fasteners. It also warns that tournament tables will differ from practice ones. [Rule book](https://education.theiet.org/media/wmjh0dci/fll-robot-game-rule-book.pdf)
- **Ozobot and Cricut** let the machine read the paper. Ozobot wants lines about 5 mm wide and fresh calibration on each new surface (snippet only, [guide](https://shop.ozobot.com/cdn/shop/files/Evo_Color_Code_Guide.pdf)). Cricut reads printed registration marks ([help page](https://help.cricut.com/hc/en-us/articles/360009424974-Calibrating-your-machine-for-Print-Then-Cut), snippet only).
- **SO-101 mats** are loose. Seeed sells an 800 x 140 mm positioning mat for $6.80, meant to space two arms, not objects ([shop](https://www.seeedstudio.com/Bimanual-Robot-Positioning-Mat-800-140mm-p-7022.html)). Seeed's guide accepts 1 to 2 cm of mismatch ([guide](https://wiki.seeedstudio.com/robotics/soarm_sim2real_vla_chapter_8/)). The guide gives no reason. It concerns matching a real bench to a simulated one for a camera-guided arm. My reading is that a blind robot has no such allowance.
- **PrototypeBench (2026)** pins 3D-printed task fixtures to a 450 x 450 mm tray, holds movable objects with recessed magnets, and swapped trays 180 times out of 180. It gives no measured placement accuracy, only the motor's theoretical step size and a 0.05 mm software arrival limit. [Paper](https://arxiv.org/html/2612.13404)

### 7. The tolerance budget

The test: press a pump head 300 mm from the robot's reference mark. Values are "nearly always within" limits, sideways, in millimetres. All totals are my arithmetic.

| Error | A. Plain paper, unchecked | B. Checked paper, pucks stuck on, taped | C. Rigid base bolted to the robot | D. C plus taught spots and daily touch check | E. D with a precise stepper arm |
|---|---|---|---|---|---|
| Print or layout scale | 3.0 | 0.9 | 0.5 | 0.2 | 0.2 |
| Humidity | 0.6 | 0.6 | 0 | 0 | 0 |
| Sheet sliding | 2.0 | 1.0 | 0 | 0 | 0 |
| Sticking the puck on | 0 | 1.0 | 0 | 0 | 0 |
| Placing the container | 4.0 | 0.5 | 0.5 | 0.5 | 0.5 |
| Container and pump-head wobble | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 |
| Robot repeatability | 3.6 | 3.6 | 3.6 | 3.6 | 0.3 |
| Arm sag, sideways effect | 2.0 | 2.0 | 2.0 | 0.7 | 0.5 |
| **Worst case (add them all)** | **16.2** | **10.6** | **7.6** | **6.0** | **2.5** |
| **Likely (root-sum-square)** | **6.9** | **4.6** | **4.3** | **3.8** | **1.3** |

Root-sum-square means squaring each error, adding them, and taking the square root. It reflects that errors rarely all point the same way.

**Where the values come from.** Print is ±1% (patent above). Placing is my estimate from section 3. The 0.5 mm pocket gap and rigid-base value follow a desktop printing tolerance of ±0.15 to ±0.5 mm ([guide](https://www.snapmaker.com/blog/3d-printing-tolerances)). Sliding, sticking, wobble and sag are my estimates and need testing.

The robot value, 3.6 mm, is the median 95% sideways error across 280 SO-100 and SO-101 arms when each target is approached from one side. One arm in ten was worse than 7.0 mm. From any side the median is 9.2 mm. This is an analysis by an AI-run company posted on GitHub, not a bench test, and it calls itself a lower bound: it leaves out bending, screws and printed links. [Issue 181](https://github.com/TheRobotStudio/SO-ARM100/issues/181). The figure was worked out for points 13 to 25 cm from the base, 3 cm above the table. I rebuilt the arm's geometry from the published model and got about the same (3.0 to 3.5 mm) at 300 mm (second-reader estimate).

**Three things this table leaves out** (second-reader check):

- **Teaching has error too.** A taught spot is only as good as the touches behind it. Teach with one touch and column D's likely error is 5.3 mm, worse than column C. Average three touches and it is 4.4 mm, about the same as C. Average ten and it is 4.0 mm. The gain from teaching is real only if you average many touches.
- **Pressing bends the arm.** The SO-101 frame alone bent 7.5 mm under 300 g at full stretch ([test page](https://github.com/roboninecom/SO-ARM102/blob/main/docs/specifications.md)). A pump press can need several times that force. The 2 mm "sag" row covers an unloaded arm only.
- **Reach.** With the gripper pointing straight down, an SO-101 reaches about 276 mm from its base centre at 100 mm height, and 230 mm at 150 mm (second-reader estimate from the published model). So a straight-down press on a tall pump at 300 mm is out of reach. Move stations to 200 mm or tilt the presser.

Column E uses 0.3 mm because Dobot lists 0.2 mm for its stepper arm ([guide](https://download.dobot.cc/product-manual/dobot-magician/pdf/en/dobot-magician-user-guideV1.5.1.pdf)).

**How to read it.** I assume a press stays safe if it lands within a quarter of the head's width: 6 mm on a 25 mm head, 10 mm on a 40 mm head (my estimate).

- Plain paper fails on a small head and is marginal on a large one.
- Pucks give the biggest gain. Placement drops from the largest error to almost nothing.
- After that the arm dominates: about 70% of the squared likely error in column C and 88% in D. As a share of the worst case it is 47% and 60%. A perfect print would move column C only from 4.30 to 4.27 mm.
- For a loose arm (7.0 mm), column C becomes 11.0 mm worst case and 7.4 mm likely.
- Approaching from any side raises C to 13.2 mm worst case and 9.5 mm likely. Always arriving from the same side is free.

Twist matters too. A mat turned by 1° moves a spot 300 mm away by 5.2 mm (my estimate).

### 8. How blind machines find zero

- **Small switches** are excellent. The makers of a popular microswitch probe claim a 0.01 mm standard deviation and a range better than 0.025 mm ([Klicky](https://github.com/GarthSnyder/Klicky-Probe)). That is on a 3D printer's rigid frame, with no test data shown. Klipper printer software touches ten times and treats a spread above 0.025 mm as not good enough ([docs](https://www.klipper3d.org/Probe_Calibrate.html)).
- **Sensorless homing**, bumping a stop and feeling the motor strain, is free but drifts. One 2026 user saw one axis of a Voron 2.4 slide from 0.00 to 0.60 mm over a warm day, then recover on cooling (forum, no data table, [Klipper thread](https://klipper.discourse.group/t/klipper-sensorless-homing-false-triggers-repeatability-and-why-one-working-threshold-isnt-tuned-corexy-tmc5160/26260)).
- **Magnetic encoders** in servo joints remember their angle, so an arm like the SO-101 needs no homing at power-up. They do not see bending or loose screws beyond the joint ([issue 181](https://github.com/TheRobotStudio/SO-ARM100/issues/181)).

**A daily touch check (my design).** Put two printed posts at far corners of the base, each on a small switch. The arm approaches each post slowly, from the same directions every time, and touches it three times. One post reveals a shift. Two posts reveal a twist. The check can never be finer than the arm's own repeatability, and for a budget arm that is coarse. Comparing three touches today with three touches from setup carries about 2.9 mm of noise by itself (3.6 mm x the square root of 2/3, second-reader estimate). So on a servo arm, ignore changes under about 3 mm; "correcting" them would add error. Stop and ask for help above that. Ten touches each time cuts the noise to about 1.6 mm. A stepper arm could correct shifts of about 0.5 mm.

### 9. Making leftover error harmless

- **Sloped cup on the presser.** For a budget arm, aim for 10 mm of slope all round. That covers column C's 7.6 mm worst case for a typical arm, though not the 11.0 mm of a loose one. The same group that produced the 3.6 mm figure simulated a camera-guided part-seating job. A 3 mm entrance worked for 72% of tries on the median arm, and 5 mm for 94%. No physical arm was tested ([holdcheck](https://github.com/CyberNative-AI/holdcheck)). A 40 mm head would need a cup about 60 mm across.
- **Or a wide flat pad.** Simplest, but it does not re-centre, and an off-centre push tilts the pump.
- **Springy mounting.** A printed flexible gripper finger absorbed about 7 mm of misalignment while plugging in connectors, helped by a search movement. Some variants buckled or broke at 2 to 4.5 mm ([paper](https://arxiv.org/pdf/2307.15589)).
- **Funnel at the mug.** A fixed funnel or wide mouth makes a 5 mm miss irrelevant.
- **Best of all, don't move the arm.** If the outlet always hangs over the mug, only the pressing spot matters.

### 10. Knowing which mat is loaded

| Method | Facts | Verdict |
|---|---|---|
| NFC sticker | Stickers read at 2 to 4 cm; reader $11.99 ([manual](https://shillehtek.com/blogs/shillehtek-product-manuals/pn532-nfc-rfid-reader-writer-module-v3-manual)) | **Best.** Can also tag each container. Says *which*, never *where* |
| Printed pattern and infrared sensor | Works best at 5 mm; $3.95 each ([Pololu](https://www.pololu.com/product/4240)). Four marks give 16 codes | Cheap; spills can fool it |
| Magnet code | Four magnet spots and sensors, 16 codes; no source found | Sealed and washable |
| Key shape | A notch that fits only one way | **Use as well.** Stops a backwards mat, needs no electronics |

## Numbers to design with

| What | Value | Range | Source |
|---|---|---|---|
| Unchecked office print | ±1% limit | 3 mm over 300 mm; the patent's own test page was 0.05% to 0.4% off | [Patent](https://patents.google.com/patent/US5815187) |
| Large-format print on film | ±0.1% or ±0.2 mm | Ideal conditions | [HP](https://images10.newegg.com/UploadFilesForNewegg/itemintelligence/HP/4AA4_1671ENW1403932308887.pdf) |
| Paper swelling across the grain | about 0.006% to 0.007% per humidity point | 0.6 mm per 300 mm per 30 points | [Review](https://d-nb.info/1148066837/34), my arithmetic |
| Hand placement by eye | plan 4 mm | 2 to 5 mm medians in proxy | [Study](https://arxiv.org/html/2511.11962), my estimate |
| Gap in a printed pocket | 0.3 to 0.5 mm | Test on your printer | [Guide](https://www.snapmaker.com/blog/3d-printing-tolerances) |
| Forgiveness of a 45° slope | equal to slope width | 7 mm tested | [Paper](https://arxiv.org/pdf/2603.04760) |
| SO-100/101 sideways error, median arm | 3.6 mm | 7.0 mm for the worst tenth; 9.2 mm from any side | [Issue 181](https://github.com/TheRobotStudio/SO-ARM100/issues/181) |
| Frame bend, 300 g at full stretch | 7.5 mm | 3.4 to 3.9 mm on SO-ARM102 | [Test page](https://github.com/roboninecom/SO-ARM102/blob/main/docs/specifications.md) |
| Gridfinity unit and foot | 42 / 41.5 mm | 0.5 mm total play | [Code](https://github.com/kennetek/gridfinity-rebuilt-openscad) |
| Slope on robot contacts | 10 mm | 5 mm with a stepper arm | My estimate |

## Evidence against

- **The map is not the weak link, so a better map does not fix much.** With pucks in place, a budget arm causes most of the error.
- **Even lab robots with rigid slots re-check.** Opentrons recommends a position check before every run on its OT-2, to correct "minor, millimeter-scale variations" ([docs](https://docs.opentrons.com/ot-2/calibration/labware-offsets/)). A never-changing environment still changes.
- **Homing drifts and locators wear.** See sections 4 and 8.
- **A mat cannot report a missing mug.** Correct position is not proof of presence. Each pocket needs a switch or weight sensor.
- **Teaching may beat mapping.** Recording each spot by touch, averaged over many touches, removes print scale and steady sag together. The robot then hardly needs the drawing.

## What this means for a coffee robot

1. Keep the placemat idea, but make it a rigid, printed or cut base with the robot bolted to it. The robot's marked spot matters most, because every error there is copied to every station.
2. Put each container in a keyed, tapered puck so it fits one way only. Gridfinity feet are a free head start.
3. Use paper for the first afternoon: test layout and reach, then stick pucks on.
4. Teach positions by touch, averaging about ten touches. Always approach from the same side.
5. Put slopes on everything the robot meets: 10 mm for a servo arm, about 5 mm for a stepper arm.
6. Keep stations close, about 200 mm. Halving reach roughly halves scale and twist errors, and a straight-down press at 300 mm is beyond an SO-101 for tall pumps.
7. Add a presence switch under the mug, an NFC tag on the mat and a two-post touch check each morning.
8. Position does not control the amount dispensed. The pump or measured chamber must do that.

**Cheapest useful experiment.** Place a bottle 30 times on an outline and 30 times in a puck, with ordinary people in a hurry. Measure the spread. That fills the largest gap below.

## Gaps

- No direct study of people placing containers on a printed outline.
- No modern independent test of home or copy-shop print scale.
- No bench measurement of SO-101 repeatability at all, and none while pressing down. The second reader searched too.
- Sliding, sag and pump-head wobble in the budget are my estimates.
- No measured figure for printed magnets, twist locks or dovetails, and no useful self-centring figure for charging docks.
- No evidence that a mat like this has been tested wet and sticky for months.
- I could not open the Gridfinity and openGrid Printables pages. Licences come from project repositories.

## Sources

| # | Title | URL | Type | Opened |
|---|---|---|---|---|
| 1 | Improving dimensional accuracy of laser printers | https://patents.google.com/patent/US5815187 | patent | yes |
| 2 | HP DesignJet datasheet 4AA4-1671ENW | https://images10.newegg.com/UploadFilesForNewegg/itemintelligence/HP/4AA4_1671ENW1403932308887.pdf | datasheet | yes |
| 3 | HP DesignJet T2500 guide, p. 197 | https://www.manualowl.com/m/Hewlett-Packard/DesignJet-T2500/Manual/574686?page=197 | official (copy) | no |
| 4 | Trouble printing PDF pattern to scale | https://oliverands.com/community/forums/topic/trouble-printing-pdf-pattern-to-scale | forum | no |
| 5 | Factors affecting the hygroexpansion of paper | https://d-nb.info/1148066837/34 | paper | yes |
| 6 | Paper properties and register in offset lithography (1934) | https://nvlpubs.nist.gov/nistpubs/jres/13/jresv13n5p609_A2b.pdf | paper | yes |
| 7 | Paper Drying in the Manufacturing Process (Keller) | https://ippta.co/wp-content/uploads/2025/07/BPaperandWaterChapter8.pdf | other (book chapter) | yes |
| 8 | Hand and tangible interaction in mixed reality | https://arxiv.org/html/2511.11962 | paper | yes |
| 9 | Setup accuracy of a stereotactic body localizer | https://pmc.ncbi.nlm.nih.gov/articles/PMC5723461 | paper | yes (abstract and methods, via Europe PMC) |
| 10 | Printed Maxwell couplings (Penny) | https://dspace.mit.edu/handle/1721.1/119096?show=full | paper | abstract |
| 11 | Lego-like printed couplings | https://dspace.mit.edu/handle/1721.1/112559?show=full | paper | abstract |
| 12 | Kinematic couplings review (Slocum) | https://web.mit.edu/course/2/2.70/Reading%20Materials/Kinematic%20coupling%20review%20article.pdf | paper | yes |
| 13 | Robot wrist couplings, chapter 4 (Willoughby) | https://pergatory.mit.edu/kinematiccouplings/documents/Theses/willoughby_thesis/Chapter_4.htm | paper | yes |
| 14 | Self-aligning tool changer | https://arxiv.org/pdf/2603.04760 | paper | yes |
| 15 | Structured compliance in a finray gripper | https://arxiv.org/pdf/2307.15589 | paper | yes |
| 16 | Gridfinity Rebuilt | https://github.com/kennetek/gridfinity-rebuilt-openscad | repo | yes |
| 17 | Gridfinity specification | https://gridfinity.xyz/specification/ | official | yes |
| 18 | openGrid docs | https://github.com/openGrid-3D/openGrid-docs | repo | yes |
| 19 | 3D printed organization guide | https://www.snapmaker.com/blog/3d-printed-organizers/ | other (vendor blog) | yes |
| 20 | 3D printing tolerances | https://www.snapmaker.com/blog/3d-printing-tolerances | other (vendor blog) | yes |
| 21 | Opentrons deck slots | https://docs.opentrons.com/python-api/deck-slots/ | official | yes |
| 22 | Opentrons labware offsets | https://docs.opentrons.com/ot-2/calibration/labware-offsets/ | official | yes |
| 23 | Dobot Magician User Guide 1.5.1 | https://download.dobot.cc/product-manual/dobot-magician/pdf/en/dobot-magician-user-guideV1.5.1.pdf | official | yes |
| 24 | Cubetto manual | https://primotoys.com/cubetto-user-manual/ | official | yes |
| 25 | FIRST LEGO League rule book | https://education.theiet.org/media/wmjh0dci/fll-robot-game-rule-book.pdf | official | yes |
| 26 | Seeed positioning mat | https://www.seeedstudio.com/Bimanual-Robot-Positioning-Mat-800-140mm-p-7022.html | retailer | yes |
| 27 | Seeed SO-ARM workspace guide | https://wiki.seeedstudio.com/robotics/soarm_sim2real_vla_chapter_8/ | official | yes |
| 28 | PrototypeBench | https://arxiv.org/html/2612.13404 | paper | yes |
| 29 | SO-101 repeatability, issue 181 | https://github.com/TheRobotStudio/SO-ARM100/issues/181 | forum | yes |
| 30 | SO-ARM102 specifications | https://github.com/roboninecom/SO-ARM102/blob/main/docs/specifications.md | repo | yes |
| 31 | Klicky probe | https://github.com/GarthSnyder/Klicky-Probe | repo | yes |
| 32 | Klipper probe calibration | https://www.klipper3d.org/Probe_Calibrate.html | official | yes |
| 33 | Klipper sensorless homing thread, 2026 | https://klipper.discourse.group/t/klipper-sensorless-homing-false-triggers-repeatability-and-why-one-working-threshold-isnt-tuned-corexy-tmc5160/26260 | forum | yes |
| 34 | PN532 reader manual | https://shillehtek.com/blogs/shillehtek-product-manuals/pn532-nfc-rfid-reader-writer-module-v3-manual | retailer | yes |
| 35 | Pololu QTR-MD-01A | https://www.pololu.com/product/4240 | retailer | yes |
| 36 | Ozobot Evo code guide | https://shop.ozobot.com/cdn/shop/files/Evo_Color_Code_Guide.pdf | official | no |
| 37 | Cricut Print Then Cut calibration | https://help.cricut.com/hc/en-us/articles/360009424974-Calibrating-your-machine-for-Print-Then-Cut | official | no |
| 38 | Honeycomb wall remix | https://www.printables.com/model/926144-honeycomb-storage-wall-improved-hex-inserts | other | no |
| 39 | Thorlabs breadboard sheet | https://www.thorlabs.com/catalogpages/obsolete/2019/PBG11105.pdf | datasheet | no |
| 40 | Dog-hole sizes thread | https://festoolownersgroup.com/threads/what-size-holes-are-drilled-in-the-mft-top.14272 | forum | no |
| 41 | Lego dimensions | https://brickfact.com/blog/guidebooks/lego-brick-dimensions | other | no |
| 42 | holdcheck method and tables (behind issue 181) | https://github.com/CyberNative-AI/holdcheck | repo | yes (second reader) |

## Second-reader check

Checked 2026-12-24. I opened the cited source for every claim and redid the arithmetic.

| ID | Verdict | What changed |
|---|---|---|
| placemat-01 | Confirmed | 7 mm and 8 mm results are right. Added limits: hand tests, stiff robot, twist and offset not both at once. |
| placemat-02 | Corrected | The 280 arms are SO-100 and SO-101 mixed. Added that one in ten was worse than 7.0 mm. |
| placemat-03 | Corrected | The sums are right. The table covers a typical arm only, leaves out teaching error and pressing force, and 300 mm is out of reach for a straight-down press on a tall pump. |
| placemat-04 | Corrected | The 70% is a share of squared error; it is 47% of the worst case. The 4 mm and 0.5 mm placement values are estimates. The conclusion holds. |
| placemat-05 | Confirmed | Added that the test page itself was only 0.05% to 0.4% off, so 1% is a limit. |
| placemat-06 | Confirmed | The two values come from different tree species. The 0.6 mm sum is right. |
| placemat-07 | Confirmed | The model is the DesignJet T1300, an older printer. |
| placemat-08 | Corrected | People were not required to keep the cylinder on the table. Numbers are right. |
| placemat-09 | Confirmed | Dimensions checked in the source code. The official Printables licence page would not open. |
| placemat-10 | Confirmed | Abstract only; it does not name the four processes. |
| placemat-11 | Confirmed | Applies to the OT-2. The newer Flex lets offsets be reused. |
| placemat-12 | Corrected | Two routines had been merged. The two points 80 mm apart fix the arm-joint sensors, not the base angle. |
| placemat-13 | Corrected | The probe figure is a maker's claim on a printer. On a servo arm the touch check cannot see shifts under about 3 mm, so the "correct under 2 mm" rule was wrong and is replaced. |
| placemat-14 | Confirmed | One axis, one machine, no data table; it recovered on cooling. |
| placemat-15 | Confirmed | No change. |
| placemat-16 | Confirmed | It does give theoretical motor figures, but no measured accuracy. |
| placemat-17 | Corrected | The guide does not say cameras are the reason. That was the first reader's inference. |
| placemat-18 | Confirmed | A vendor blog, not a test. The same page suggests 0.1 to 0.2 mm for a snug sliding fit. |
