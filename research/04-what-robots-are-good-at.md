# What robots are good at: pouring, picking, pushing and squeezing

Research date: 24 December 2026. "My estimate" marks our own arithmetic. "Snippet only" marks something seen in search results but not opened.

## Short answer

The hunch is half right, and the useful half is stronger than expected.

- **Pouring: right about blind robots, wrong about robots in general.** With a scale or force sensor under the cup, a robot reached about 4 ml average error on its practice cup and 4 to 12 ml on new ones. People scored 12 ml in the same study, but they were told to watch an on-screen gauge and not the cup, so it was not a fair race. With cameras alone, errors of 13 to 38 ml are typical. We found no published test of a pour with no sensing at all.
- **Picking: right about unknown objects, wrong about known objects in known places.** One system fell from 95% on objects it had models of to 52% on new ones. In another study, replaying a recorded path with containers in their original spots worked 75 times out of 75.
- **Pushing: right about simplicity, wrong if it assumes strength.** A cheap printed arm can touch a button. It may not be able to push a stiff pump. At 200 mm reach, the common hobby servo gives about 5 N (1.1 lbf) continuously. Six bottle pumps in a packaging patent needed 21 to 55 N with water, and more with shampoo. That is beyond one hobby servo at that reach.
- **Squeezing: mostly wrong.** A robot can squeeze easily, but the amount that comes out is not repeatable. A sensor-guided robot squeezing wash bottles was still off by 6.5 ml on average, and by 15.9 ml using force alone.

The better rule is: **robots are good at going to the same place and making the same full movement. They are bad at judging an amount.** So the container should do the measuring, and the robot should only trigger it.

## What the evidence says

### 1. Pouring

| System | Sensing | Reported error | Trials |
|---|---|---|---|
| [Schenck and Fox, 2017](https://ar5iv.labs.arxiv.org/html/1610.02610) | Camera | 38 ml average, on 100 to 300 ml targets, 25 s per pour | 30 |
| [Do and Burgard, 2018](https://arxiv.org/pdf/1810.03303) | Depth camera, liquid height | A few mm of height. Worst sets equal 13 to 31 ml depending on cup | 290 |
| [Huang and Sun, 2019](https://ar5iv.labs.arxiv.org/html/1906.12264) | Force sensor under cup | 3.7 ml pouring from the training cup, 4 to 12 ml pouring from five new containers. Syrup 15.7 ml | 15 each |
| [Same task, people](https://ar5iv.labs.arxiv.org/html/1906.12264) | Watched an on-screen volume display, told not to watch the cup | 12.4 ml average | 40 (4 people) |
| [Huang and others, 2020](https://ar5iv.labs.arxiv.org/html/2011.10150) | Force sensor | 51 to 56 ml on two unfamiliar bottles, down to 14 to 16 ml after 36 to 54 practice pours | 15 each |
| [Pouring by Feel, 2023](https://ar5iv.labs.arxiv.org/html/2310.18473) | Arm joint forces and touch | 7.8 ml typical error (RMSE) with both; 64 ml with touch alone | 12 each |
| [FlowVLA, 2026](https://arxiv.org/html/2610.29692) | Cameras, force, learned model | 13.1 g average. Only 54% of attempts finished and landed within 10% of target | See paper |

Three lessons:

- **Weight beats sight.** The best results come from systems that feel the liquid's weight.
- **Shape matters.** The same robot went from about 4 ml to over 50 ml of error when [the bottle changed](https://ar5iv.labs.arxiv.org/html/2011.10150). A never-changing container removes much of that problem.
- **Speed is not the issue.** That robot poured in [2.8 to 7.6 s, against 3.2 to 8.7 s for people](https://ar5iv.labs.arxiv.org/html/2011.10150).

Spills are poorly reported. None of the papers we read gives a spill count.

### 2. Picking

| Situation | Success | Source |
|---|---|---|
| Known objects, robot matches a stored model | 95% (80 trials) | [Dex-Net 2.0](https://ar5iv.labs.arxiv.org/html/1703.09312) |
| New objects, same model-matching method | 52% (50 trials) | [Dex-Net 2.0](https://ar5iv.labs.arxiv.org/html/1703.09312) |
| New objects, learned method | 80% (50 trials) | [Dex-Net 2.0](https://ar5iv.labs.arxiv.org/html/1703.09312) |
| Over 300 new objects in bins | 93.3% per attempt; people using the same gripper type got 93.9% | [AnyGrasp](https://ar5iv.labs.arxiv.org/html/2212.08333) |
| Known containers in their original layout, recorded path replayed | 100% (75 of 75) | [FlowVLA controls](https://arxiv.org/html/2610.29692) |

The last row is the best evidence we found for the placemat idea. The arm followed a recorded path to containers that had not moved, and every pick, pour motion and return worked. But the *amount* was still poor. Even with a calibrated force sensor in the robot's wrist, [only 58% of pours were within 10% of target](https://arxiv.org/html/2610.29692). In a fixed layout, moving was solved and measuring was not. The sensor was in the wrist, where arm motion and sloshing disturb the reading. This is not evidence against a scale under the mug.

Caution: 75 out of 75 only shows that the true rate is probably above 96% (my estimate, 95% confidence). It was a research robot with human-like hands, not a hobby arm. The paper does not state outright that vision was off during replay, although only force triggered the stop.

### 3. Pushing buttons, and how strong a cheap arm is

**Success rates**

- A 2010 robot facing lifts it had never seen [pressed the right button in 13 of 14 trials](https://cs.stanford.edu/groups/manips/publications/pdfs/Klingbeil_2010_ICRA.pdf). It assumed buttons at least 19 mm wide, from US accessibility guidelines, and its camera-to-arm calibration error averaged 0.7 mm.
- A 2025 delivery robot completed [41 of 44 lift rides at one site and 22 of 25 at another](https://www.frontiersin.org/journals/robotics-and-ai/articles/10.3389/frobt.2025.1546894/full). It pushes in a straight line until it feels force. That paper cites other work at 96% for the press alone.
- A learned model on an SO-101 hobby arm managed "press the button N times" in [0 to 20% of trials](https://arxiv.org/html/2605.20774v1). There were only 5 trials per model, and the main problem was losing count. Ordinary code does not lose count.

Most of the difficulty in these studies is *finding* the button. A fixed map removes that. We found no study plotting press success against millimetres of offset.

**Force arithmetic**

Force at the fingertip is servo torque divided by distance from the joint. One kg·cm is 9.81 N·cm. The table assumes one shoulder servo does the pushing, and it ignores the arm's own weight.

| STS3215 version and rating | 100 mm | 200 mm | 300 mm |
|---|---|---|---|
| 12 V, stall, [30 kg·cm](https://docs.waveshare.com/ST3215_Servo) | 29.4 N | 14.7 N | 9.8 N |
| 12 V, moving load that held in [a bench test, 15 kg·cm](https://robonine.com/testing-of-feetech-sts3215-servomotor-backlash-repeatability-and-torque/) | 14.7 N | 7.4 N | 4.9 N |
| 12 V, rated (continuous), [10 kg·cm](https://docs.waveshare.com/ST3215_Servo) | 9.8 N | 4.9 N | 3.3 N |
| 7.4 V, stall, [19.5 kg·cm](https://docs.waveshare.com/ST3215_Servo) | 19.1 N | 9.6 N | 6.4 N |
| 7.4 V, rated, [5 kg·cm](https://docs.waveshare.com/ST3215_Servo) | 4.9 N | 2.5 N | 1.6 N |

(My estimate from the cited torques. 4.45 N is 1 lbf.) Worked example: 10 kg·cm x 9.81 = 98 N·cm; 98 / 20 cm = 4.9 N.

Stall torque is not usable torque. In the bench test, [a load of 20 kg·cm tripped overload protection after a few cycles](https://robonine.com/testing-of-feetech-sts3215-servomotor-backlash-repeatability-and-torque/), which temporarily limited torque. In a separate stall test at about 35 kg·cm, a trip cut torque to about 20%. The article gives no percentage for the 20 kg·cm case.

The arm's own weight matters too. Using part weights and lengths in the [published SO-101 model](https://github.com/TheRobotStudio/SO-ARM100/blob/main/Simulation/SO101/so101_new_calib.urdf), holding the arm straight out needs about 8.8 kg·cm at the shoulder (my estimate). That is nearly the whole 12 V continuous rating and more than the 7.4 V one. When pushing *down*, this weight helps, by about 2 N at full stretch. When lifting, it hurts.

**What a pump needs.** A granted packaging patent [measured six shampoo-style bottle pumps](https://patents.google.com/patent/US11660627B2/en) at 90% of full stroke:

| Liquid | Peak force, five of the six pumps | Stiffest pump | Average dose, all six |
|---|---|---|---|
| Water | 21 to 31 N | 55 N | 3.2 to 4.4 ml |
| Shampoo | 28 to 41 N | 66 N | 2.3 to 4.2 ml |
| Conditioner | 29 to 35 N | 75 N | 2.5 to 4.0 ml |

These are the patent owner's own tests, and the document gives two different test speeds. One supplier separately lists [15 to 35 N as typical for lotion pumps](https://www.greenyardpack.com/product/lotion-pump-for-personal-care-and-cosmetics/). Water is the closest match to milk.

Pressing 21 N at 200 mm takes about 43 kg·cm, and 31 N takes about 63 kg·cm (my estimate). Both are well past the 30 kg·cm stall limit of the 12 V servo. Even at 100 mm, 21 N needs 21 kg·cm, more than the load that tripped the servo in the bench test. **One hobby servo should not be expected to press an ordinary shop pump directly.** The arm's own weight adds a little when pushing down, but not enough.

An earlier version of these notes used a [nasal-spray patent](https://patents.google.com/patent/US8062264B2/en) (15 to 30 N typical, 10 to 45 N broad). That figure is a deliberate threshold on the device's finger lever, set to stop accidental sprays. It is not the force of the pump inside.

### 4. Squeezing

**By robot**

- With force and camera feedback, a robot squeezing 250 and 500 ml wash bottles missed 40 and 80 ml targets by [6.5 ml on average. With force control alone it missed by 15.9 ml, or 25.4 ml on the 40 ml target](https://arxiv.org/html/2611.07235). On the 80 ml target, force alone did slightly better (6.4 ml against 8.2 ml), so the camera's gain came entirely from the small target. There were 120 trials per method.
- Repeat squeezes under the same conditions varied by [about 3 to 4 ml (standard deviation)](https://arxiv.org/html/2611.07235). The bigger problem was a steady offset, which calibration can partly fix.
- A sauce-drawing robot found that [how far the bottle wall moves is a poor guide to how much comes out](https://arxiv.org/html/2311.12185). It had to sense fluid thickness and fill level first. Honey would not come out at all.

**Bottle to bottle.** A machine test of 78 eye-drop bottles needed [4.2 to 15.7 N for the first drop, a 3.7-fold range](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC6501172/fullTextXML).

**What changes the amount**

| Factor | Evidence |
|---|---|
| Fill level | Some eye-drop products showed [marked changes in force and drop size with remaining liquid and tilt](https://www.jstage.jst.go.jp/article/jjdi/27/2/27_31/_article/). Three of eleven products varied by [12 to 22% during use](https://www.jstage.jst.go.jp/article/jjphcs2001/30/1/30_1_13/_article/-char/en) |
| Thickness of liquid | Sauce flow [depends strongly on viscosity](https://arxiv.org/html/2311.12185) |
| Trapped air | Air in the bottle compresses and pushes product out. Air expansion at altitude can make a pack [ooze by itself](https://patents.google.com/patent/WO1992021589A1/en) |
| Temperature | No direct measurement found. It should matter, because it changes both viscosity and air pressure (my inference) |

**A piston pump is better, but not perfect.** In the [six-pump patent tests](https://patents.google.com/patent/US11660627B2/en), average dose varied by only about ±0.1 to 0.2 ml with water, or roughly 2 to 5%. The figures are averages over ten strokes, so single strokes may vary more.

A [study of hand-rub dispensers](https://acta.uni-obuda.hu/Bansaghi_Haidegger_137.pdf) shows what can go wrong. It mixed plastic pump bottles with wall-mounted units, some of them battery powered:

- One battery-powered, touch-free unit gave half its normal dose after a 5-minute rest. This was not a hand pump. More than 20% loss after 16 hours appeared in 5 of 16 test cases, linked mainly to 3 dispensers.
- The first three doses from a new plastic pump bottle were small.
- Doses fell, rose or stayed level as the bottle emptied, depending on design.
- Two dispensers both labelled 1.5 ml differed by 48%. At least one was battery powered.

A coffee robot rests overnight, so the first morning dose is worth testing. This study does not show how big the loss is for a bottle pump.

### 5. The AI route in late 2026

All results below are the companies' own unless noted.

| System | What it did | Reported result | Human involved? |
|---|---|---|---|
| [Physical Intelligence π*0.6](https://arxiv.org/html/2511.14759v2) (Nov 2025) | Double espresso on a commercial machine, two arms, three cameras | In the "90%+ range" within a 200 s limit; ran 13 hours straight. No trial count, and no count of failures or human help during the 13 hours | This task used 414 robot runs and 429 human-correction episodes for training |
| [π0.7](https://arxiv.org/html/2604.15483) (Apr 2026) | Matched the espresso specialist with one general model | No number in the text; unseen tasks 60 to 80% | Not stated |
| [π1](https://finance.biggo.com/news/cc4cdd55-18f4-401b-a070-497178486a94) (16 Dec 2026) | Adjusts grind from the machine's timer | 2.1 s average error in extraction time, against 11.4 s before. No drink success rate found | Not stated |
| [Figure 01](https://newatlas.com/robotics/figure-humanoid-learning-tasks-autonomously) (Jan 2024) | Loaded a pod and pressed a Keurig button | Demo only. The cup was already in place | Said to be autonomous |
| [Gemini Robotics 2](https://www.eesel.ai/blog/gemini-robotics-2) (2026, secondary source) | No drink task found | 74% general pick and place, 90% precise insertion, 32 to 92% on hand skills | Trial counts not given |
| [1X NEO](https://www.1x.tech/order) | $20,000, or $499 a month | No coffee result found. In a 2025 press test, [fetching water took over a minute and a person drove every task](https://decrypt.co/346648) | Yes, remotely |
| [Tesla Optimus](https://notateslaapp.com/news/4866/tesla-officially-begins-optimus-robot-production) | Early production; outside sales planned for around end of 2027 | No coffee result found | Not stated |

Learned robots *can* now make espresso repeatedly. It is wrong to say they cannot. The best non-coffee result we found is a napkin-folding system with [99.4% success over 24 hours and no human help](https://epoch.ai/publications/where-autonomy-works-evaluating-robot-capabilities-in-2026). On hobby hardware the picture is much weaker: on an SO-101, the best of four models averaged [56% over 80 trials](https://arxiv.org/html/2606.08881).

Fixed-layout coffee kiosks are the closest commercial relative of the placemat idea. One maker claims [54 s a cup, 0.3% errors and ±0.8 g weight variation](https://www.manilatimes.net/2026/06/17/tmt-newswire/pr-newswire/man-vs-machine-7th-gen-cofe-robotic-cafe-outperforms-elite-baristas-in-historic-live-showdown/2367606). That is a company press release about a three-cup contest, so treat it as marketing.

### 6. How reliable is reliable enough?

If every step must work, multiply the step success rates (my estimate; assumes independent steps and no retries).

| Success per step | 5 steps | 6 steps | 8 steps |
|---|---|---|---|
| 90% | 59.0% | 53.1% | 43.0% |
| 95% | 77.4% | 73.5% | 66.3% |
| 99% | 95.1% | 94.1% | 92.3% |
| 99.9% | 99.5% | 99.4% | 99.2% |
| 99.99% | 99.95% | 99.94% | 99.92% |

Now assume two drinks a day, or 730 a year:

- 90% per drink means about 73 failed drinks a year, or one every five days.
- 99.4% means about 4 a year.
- One failure a year needs 99.86% per drink. That is 99.97% per step for five steps, or 99.98% for eight.

Ordinary coffee machines are not perfect either. In a 2019 Australian survey, [average brand reliability was 82%](https://choice.com.au/home-and-living/kitchen/coffee-machines/articles/espresso-machine-reliability), based on owners' experience over several years. That is a share of machines, not of cups, so it cannot be compared directly with the numbers above.

Two cheap ways to win: use fewer steps, and check each step so it can be retried. If a 95% step can detect failure and try once more, it becomes 99.75% (1 - 0.05 x 0.05, my estimate).

### 7. Repeatability versus accuracy

**Repeatability** is returning to the same spot each time. **Accuracy** is going to the spot the map says. Think of darts: a tight cluster in the wrong place is repeatable but not accurate.

The clearest example is an industrial arm, the ABB IRB 120. It repeats to 0.010 mm, yet before calibration it missed commanded positions by [2.6 mm on average and 6.3 mm at worst](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC6210369/fullTextXML). Calibration cut that to 0.21 mm.

| Cheap arm or part | Repeatability or slop | Source |
|---|---|---|
| Two-servo-per-joint arm, STS3215, about $1,000 robot | 0.72 mm (full width of a ±3σ band, 15 approaches), one direction, one position. Two motors per joint cancel slop; an ordinary SO-101 has one. Price excludes the computer | [AhaRobot](https://arxiv.org/html/2503.10070v2) |
| LoCoBot arm, Dynamixel servos | 0.33 to 0.58 mm, no load | [PyRobot](https://ar5iv.labs.arxiv.org/html/1906.08236) |
| Forte, 3D-printed, stepper motors, about $212 in materials | 0.47 mm | [Forte](https://arxiv.org/html/2507.15693v1) |
| One STS3215 joint, slop at 100 mm | 1.1 mm unloaded, 2.3 mm under a light load of about 3 N. Two linked servos: 1.2 mm loaded | [HardwareX study](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC13087586/fullTextXML) |
| Second STS3215 test | 0.87°, against a 0.5° specification | [Bench test](https://robonine.com/testing-of-feetech-sts3215-servomotor-backlash-repeatability-and-torque/) |

Slop grows with reach. The loaded 1.30° becomes about 4.5 mm at 200 mm and 6.8 mm at 300 mm, for one joint (my estimate). Always approaching from the same side hides much of it. Harder pushes will add bending: an SO-101 frame printed in PLA [sagged 7.5 mm under 300 g at full reach](https://raw.githubusercontent.com/roboninecom/SO-ARM-102/main/docs/specifications.md) in a test by the makers of a rival design.

For a placemat this means:

1. **Teach the spots; do not only type in coordinates.** Move the arm to each spot by hand and save it. That uses repeatability, the arm's strong side.
2. **Printed marks locate things for people; pockets locate them for robots.** A raised socket holds a container far better than an ink outline.
3. **Re-teach after moving or rebuilding the arm.**

## Numbers to design with

| What | Value | Range | Source |
|---|---|---|---|
| Continuous push, 12 V STS3215, 200 mm | 4.9 N (1.1 lbf) | 3.3 N at 300 mm to 9.8 N at 100 mm | My estimate from [Waveshare](https://docs.waveshare.com/ST3215_Servo) |
| Continuous push, 7.4 V STS3215, 200 mm | 2.5 N (0.55 lbf) | 1.6 to 4.9 N | My estimate, same source |
| Force to allow for a bottle pump, thin liquid | 21 to 31 N | 15 to 55 N | [Six-pump tests](https://patents.google.com/patent/US11660627B2/en); [supplier range](https://www.greenyardpack.com/product/lotion-pump-for-personal-care-and-cosmetics/); measure the real pump |
| Slop, one loaded STS3215 joint | 2.3 mm at 100 mm | 4.5 mm at 200 mm, 6.8 mm at 300 mm | [HardwareX study](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC13087586/fullTextXML), scaled by me |
| Press target width | 30 mm or more | 19 mm was the smallest assumed in one lift study | My estimate: two-sided slop plus a taught-position margin |
| Guide funnel on sockets | 5 to 10 mm of catch each side | - | My estimate from the slop figures |
| Error, pour with weight sensing | 4 to 12 ml | 3.7 to 16 ml | [Huang](https://ar5iv.labs.arxiv.org/html/1906.12264) |
| Error, pour with camera only | 38 ml | 13 to 38 ml | [Schenck](https://ar5iv.labs.arxiv.org/html/1610.02610), [Do](https://arxiv.org/pdf/1810.03303) |
| Error, robot squeeze | 6.5 ml sensed | 15.9 ml with force only | [Squeeze study](https://arxiv.org/html/2611.07235) |
| Step reliability goal | 99.97% | 99.7% allows about one failure a month | My estimate, 5 steps, 2 drinks a day |
| Test runs needed | 300 clean runs show 99% | About 2,200 show 99.86% | My estimate, 95% confidence |

## Evidence against

**Against the claim that robots are bad at pouring.** A robot with a force sensor [scored better than people on the same cup](https://ar5iv.labs.arxiv.org/html/1906.12264), 3.7 ml to 12.4 ml. The people had to watch a screen instead of the cup, so this shows the robot is good, not that it is better than a person pouring normally. The sensor can be a scale under the mug, and needs no camera or AI. In a 150 ml pour of milk, 4 ml is under 3%, which few people would notice (my estimate).

**Against the claim that robots are bad at picking.** With known parts in fixed places, picking worked every time in one 75-trial control.

**Against the claim that squeezing is easy.** It scored no better than sensor-guided pouring in the studies we found, and it changes as the bottle empties.

**Against needing no sensing at all.** The fixed-layout test moved perfectly and still missed the amount. Without any check, a robot will also press happily on an empty bottle, or pump milk where no mug is standing. A map cannot reveal a missing mug.

**Against needing an arm at all.** If nothing moves and every action is a push, one small motor per dispenser could be stronger, cheaper and more reliable than an arm. This is our inference, but it follows from the force table.

**In favour of AI.** Learned robots now make espresso at above 90% by the company's own account, and are improving quickly. Their advantage is handling change. The controlled-environment idea gives that up in exchange for reliability and cost.

## What this means for a coffee robot

1. **Restate the thesis.** The robot is good at repeated full strokes. The container must turn one full stroke into one fixed amount.
2. **Do not squeeze to measure.** Use a piston pump, a fixed-size chamber or a timed motor pump. If squeezing is used, let it fill a small chamber that overflows back into the bottle.
3. **Always press to a hard stop.** A full stroke does not depend on the arm's exact position. A half stroke does.
4. **Do not plan on the arm pressing a shop pump directly.** A 5-to-1 lever turns a 21 N pump into a 4.2 N push, but a pump stroke of about 20 mm then needs about 100 mm of travel (my estimate). The better choices are a custom low-force pump, a valve that lets gravity do the work, or a small motor on each dispenser that the robot only switches on. Keep presses close to the base and push downward.
5. **Clamp the base and socket the containers,** or the push will move them.
6. **Put a small scale under the mug.** It answers three questions: is the mug there, did the dose arrive, and how much was it? This is the smallest addition that fixes the measurement problem without a camera.
7. **Prime after rest.** Expect the first dose after a night to be short. Check it by weight and top up.
8. **Keep it to five steps or fewer,** and check each one.
9. **Start with iced coffee.** Thin, cold liquids avoid scald risk. Re-test the dose with real milk and concentrate, not only water.
10. **First experiment:** before building an arm, put each candidate pump on a kitchen scale. Record 50 full strokes, then the first stroke after 5 minutes, after 16 hours, and at one-quarter full. Measure the force by pressing it against a scale.

## Gaps

- No published accuracy for a pour with no sensing at all.
- No proper repeatability or accuracy test of a complete SO-100 or SO-101 arm. A buyer's guide lists 2 to 4 mm with no method (snippet only).
- No curve of button-press success against position error.
- No measured force for cafe syrup pumps. Shampoo-style pumps are covered by [one patent's tests](https://patents.google.com/patent/US11660627B2/en). ASTM D6534 is the test method (snippet only).
- No measured overnight dose loss for an upright bottle pump holding milk or coffee.
- No controlled study of temperature on squeezed volume.
- No study of people squeezing kitchen bottles to a target.
- Exact espresso percentages for π*0.6 appear only in a chart; the text says "90%+ range".
- Physical Intelligence's own web pages blocked our reader. The π1 figures come from secondary articles, which disagree on tasks per hour (9.8 and [30.6](https://note.com/kagawatomo/n/nc227c30c44c0?hl=en)). A reported 96.4% autonomy over a warehouse shift is snippet only.
- Hardware cost of the espresso robot was not found.
- The per-step arithmetic assumes steps fail independently. Real failures often come together, such as a bumped mat.

## Sources

| # | Title | URL | Type | Opened |
|---|---|---|---|---|
| 1 | Visual Closed-Loop Control for Pouring Liquids | https://ar5iv.labs.arxiv.org/html/1610.02610 | Paper | Yes |
| 2 | Accurate Pouring with an Autonomous Robot Using an RGB-D Camera | https://arxiv.org/pdf/1810.03303 | Paper | Yes |
| 3 | Accurate Robotic Pouring for Serving Drinks | https://ar5iv.labs.arxiv.org/html/1906.12264 | Paper | Yes |
| 4 | Robot Gaining Accurate Pouring Skills | https://ar5iv.labs.arxiv.org/html/2011.10150 | Paper | Yes |
| 5 | Pouring by Feel | https://ar5iv.labs.arxiv.org/html/2310.18473 | Paper | Yes |
| 6 | FlowVLA | https://arxiv.org/html/2610.29692 | Paper | Yes |
| 7 | Dex-Net 2.0 | https://ar5iv.labs.arxiv.org/html/1703.09312 | Paper | Yes |
| 8 | AnyGrasp | https://ar5iv.labs.arxiv.org/html/2212.08333 | Paper | Yes |
| 9 | Autonomous Operation of Novel Elevators (Klingbeil, 2010) | https://cs.stanford.edu/groups/manips/publications/pdfs/Klingbeil_2010_ICRA.pdf | Paper | Yes |
| 10 | Autonomous transport services with doors and elevators | https://www.frontiersin.org/journals/robotics-and-ai/articles/10.3389/frobt.2025.1546894/full | Paper | Yes |
| 11 | VLA-REPLICA benchmark on SO-101 | https://arxiv.org/html/2605.20774v1 | Paper | Yes |
| 12 | Benchmarking VLA Models on SO-101 | https://arxiv.org/html/2606.08881 | Paper | Yes |
| 13 | ST3215 Servo documentation | https://docs.waveshare.com/ST3215_Servo | Datasheet | Yes |
| 14 | STS3215 backlash, repeatability and torque test | https://robonine.com/testing-of-feetech-sts3215-servomotor-backlash-repeatability-and-torque/ | Independent bench test | Yes |
| 15 | Test stand for backlash in low-cost servos (HardwareX) | https://www.ebi.ac.uk/europepmc/webservices/rest/PMC13087586/fullTextXML | Paper | Yes |
| 16 | SO-ARM100 and SO-101 repository, robot model | https://github.com/TheRobotStudio/SO-ARM100/blob/main/Simulation/SO101/so101_new_calib.urdf | Repository | Yes |
| 17 | AhaRobot | https://arxiv.org/html/2503.10070v2 | Paper | Yes |
| 18 | PyRobot (LoCoBot) | https://ar5iv.labs.arxiv.org/html/1906.08236 | Paper | Yes |
| 19 | Forte: Strong, Accurate, and Low-Cost Robot Manipulator | https://arxiv.org/html/2507.15693v1 | Paper | Yes |
| 20 | Self-Calibration of an Industrial Robot | https://www.ebi.ac.uk/europepmc/webservices/rest/PMC6210369/fullTextXML | Paper | Yes |
| 21 | Force-Vision Control for Deformable Bottle Manipulation | https://arxiv.org/html/2611.07235 | Paper | Yes |
| 22 | Kitchen Artist | https://arxiv.org/html/2311.12185 | Paper | Yes |
| 23 | Squeezing Force among Eyedropper Bottles | https://www.ebi.ac.uk/europepmc/webservices/rest/PMC6501172/fullTextXML | Paper | Yes |
| 24 | Glaucoma eye-drop squeezing force and drop volume | https://www.jstage.jst.go.jp/article/jjdi/27/2/27_31/_article/ | Paper | Abstract only |
| 25 | Eye-drop volume across eleven products | https://www.jstage.jst.go.jp/article/jjphcs2001/30/1/30_1_13/_article/-char/en | Paper | Abstract only |
| 26 | Squeeze bottle with air check valve | https://patents.google.com/patent/WO1992021589A1/en | Patent | Yes |
| 27 | Test Method for Handrub Dispensers | https://acta.uni-obuda.hu/Bansaghi_Haidegger_137.pdf | Paper | Yes |
| 28 | Fluid dispensing device | https://patents.google.com/patent/US8062264B2/en | Patent | Yes |
| 29 | π*0.6: a VLA That Learns From Experience | https://arxiv.org/html/2511.14759v2 | Paper, company-run | Yes |
| 30 | π0.7 | https://arxiv.org/html/2604.15483 | Paper, company-run | Yes |
| 31 | π1 news report | https://finance.biggo.com/news/cc4cdd55-18f4-401b-a070-497178486a94 | News | Yes |
| 32 | π1 explainer | https://note.com/kagawatomo/n/nc227c30c44c0?hl=en | Blog | Yes |
| 33 | Figure humanoid learning tasks | https://newatlas.com/robotics/figure-humanoid-learning-tasks-autonomously | News | Yes |
| 34 | Gemini Robotics 2 numbers | https://www.eesel.ai/blog/gemini-robotics-2 | Blog | Yes |
| 35 | Order NEO | https://www.1x.tech/order | Official | Yes |
| 36 | 1X NEO test coverage | https://decrypt.co/346648 | News | Yes |
| 37 | Tesla begins Optimus production | https://notateslaapp.com/news/4866/tesla-officially-begins-optimus-robot-production | News | Yes |
| 38 | Where autonomy works (Epoch AI) | https://epoch.ai/publications/where-autonomy-works-evaluating-robot-capabilities-in-2026 | Research report | Yes |
| 39 | COFE+ press release | https://www.manilatimes.net/2026/06/17/tmt-newswire/pr-newswire/man-vs-machine-7th-gen-cofe-robotic-cafe-outperforms-elite-baristas-in-historic-live-showdown/2367606 | Press release | Yes |
| 40 | CHOICE coffee machine reliability, 2019 | https://choice.com.au/home-and-living/kitchen/coffee-machines/articles/espresso-machine-reliability | Consumer survey | Yes |
| 41 | Recyclable pump dispenser, with force and dose tests of six pumps | https://patents.google.com/patent/US11660627B2/en | Granted patent | Yes, by second reader |
| 42 | Lotion pump product page | https://www.greenyardpack.com/product/lotion-pump-for-personal-care-and-cosmetics/ | Supplier page | Yes, by second reader |
| 43 | SO-ARM 102 specifications, with SO-101 comparison | https://raw.githubusercontent.com/roboninecom/SO-ARM-102/main/docs/specifications.md | Rival maker's test | Yes, by second reader |

## Second-reader check

Checked 24 December 2026. All 18 claims were compared with their cited sources, and the arithmetic was redone. The SO-101 arm-weight estimate (8.8 kg·cm) was also recomputed from the published model and matches.

| Id | Verdict | What changed |
|---|---|---|
| robot-skills-01 | Corrected | Numbers right. The sensor was in the robot's wrist, not under the cup, so it does not count against a scale under the mug |
| robot-skills-02 | Corrected | Numbers right. People had to watch a screen, not the cup, so "beats people" is not a fair claim |
| robot-skills-03 | Confirmed | None |
| robot-skills-04 | Confirmed | None |
| robot-skills-05 | Confirmed | None |
| robot-skills-06 | Corrected | Nasal-spray figure replaced by measured bottle pumps: 21 to 31 N with water for five of six, 55 N for the sixth. The claim that no lotion-type figure exists was wrong |
| robot-skills-07 | Confirmed | Added that force alone was slightly better on the 80 ml target |
| robot-skills-08 | Confirmed | None. The known objects were 8 printed shapes |
| robot-skills-09 | Confirmed | None |
| robot-skills-10 | Confirmed | Added that the load was light, about 3 N |
| robot-skills-11 | Confirmed | None. "Teach the spots" is our inference, not the paper's |
| robot-skills-12 | Corrected | Price excludes the computer. The arm uses two motors per joint to cancel slop, so the figure does not carry over to an SO-101 |
| robot-skills-13 | Corrected | Company's own figure. No trial count, and nothing on failures or human help during the 13 hours |
| robot-skills-14 | Confirmed | None |
| robot-skills-15 | Confirmed | None. It is our arithmetic, not from the linked paper |
| robot-skills-16 | Corrected | The unit that lost half its dose was battery powered and touch-free, not a hand pump |
| robot-skills-17 | Confirmed | Notes now say 19 mm was an assumption, not a measurement of the buttons |
| robot-skills-18 | Corrected | The cut to 20% torque came from a separate stall test at about 35 kg·cm |
