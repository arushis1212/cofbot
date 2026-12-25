# Open-source non-arm machines and DIY drink robots worth borrowing from

Checked 2026-12-24. "Snippet only" means I saw the fact in a search result but did not open the page. "My estimate" means my own arithmetic, shown. "Blind" means no camera: the machine finds a zero point, then trusts its map.

## Short answer

- **The idea already works for cocktails.** At least three machines run blind along a row of bottles and press a measuring valve at each stop. The best match, Barbot, uses two motors for nine bottles, and its files are open. Its recipe is literally "go to this position, press this many times, hold this long."
- **I found nobody who has published the exact version proposed here**: one moving presser working several syrup or lotion pumps. Single motorised pumps exist. This is a gap in what I could find, not proof that it is new.
- **Finding the spot is easy. Pushing without bending is harder, and measuring the dose is the hardest.** A cheap motor and screw lands within about 0.15 mm, or about 0.02 mm if it always arrives from the same side. The failures people report are weak mounts, stalled motors, sticky valves, thick liquids and uncalibrated timing.
- **Simplest first robot:** one rail and one screw-driven presser (two motors), with a scale under the mug. A cheap 3D printer can do this job for roughly US$170–200, with some awkward limits.
- **One catch in the concept:** the cocktail rails move the glass to the bottles. If the mug never moves, the liquid must come to it. That favours dispensers in an arc with spouts pointing at the mug.

## What the evidence says

### 1. The closest existing machines

**Barbot (2017, GPL-3.0).** A belt moves the glass along a rail; a strong hobby servo pushes up on bar measures under upside-down bottles.
- It holds up to 9 bottles, using one NEMA 17 motor, one Hitec HS-7955TG servo and one end switch ([repo](https://github.com/sidlauskaslukas/barbot)).
- An order looks like `X-4995,F2 H2500 W3000,...,H`: go to position -4995, pour twice, hold 2.5 s, wait 3 s, go home ([repo](https://github.com/sidlauskaslukas/barbot)). That is the "same map" idea in one line of text.
- Dosing is by whole presses of a measuring chamber. Sources disagree on its size: 40 ml in the repo, 20 ml on the [project page](https://projecthub.arduino.cc/sidlauskas/5b3b3cca-c257-4ed9-8d48-22def8adbec3), 50 ml on [Hackaday](https://hackaday.com/2017/08/31/open-source-barbot-needs-only-two-motors).
- What went wrong: the maker says thick drinks do not work, sugary ones glue the valve shut within hours, and fizzy bottles need an air hole ([repo](https://github.com/sidlauskaslukas/barbot)).

**BarBot (2018, MIT licence).** A redesign meant to survive a crowded bar.
- It swaps the servo for a motor and lead screw, and runs on the Arduino Mega, RAMPS board and A4988 drivers used in many 3D printers ([repo](https://github.com/MachineryEnchantress/BarBot)).
- Recipes sit on a memory card as text files. Each ingredient has a coordinate, a hold time and a wait time ([ingredients.json, code](https://github.com/cnov20/BarBot)). Do not copy the stored hold times (2.3–2.6 s) as they stand: the code subtracts 2.25 s, so the presser really pauses at full depth for only 0.05–0.35 s.
- The builder removed the touchscreen and wireless for reliability, avoided pumps and hoses so that only familiar bar parts need nightly cleaning, and moved the drive parts out from under the spouts ([repo](https://github.com/MachineryEnchantress/BarBot)).
- Its measuring is crude. The code divides the recipe amount by 20 and drops the remainder, so 30 ml becomes one press ([code](https://github.com/cnov20/BarBot)). The builder also uses hold time to give part-shots.
- It is slow. My estimate from the code: the presser moves 3,000 steps at up to 1,000 steps per second, about 3.3 s each way. Add up to 0.35 s hold and 2.3–3.0 s refill, and each press takes about 9–10 s. A 140 ml drink (7 presses) takes about 62 s of pressing, or about 73 s with the sideways moves.

**The Inebriator (2012, not open).** A trolley moves under nine bottles and an arm rises to press each valve. A weight sensor checks that a glass is there. Mixers come from a cooler, pushed by nitrogen gas ([Hackaday](https://hackaday.com/2012/08/28/inebriator-servers-up-all-the-cocktails)). The makers declined to release a parts list or code ([Make](https://makezine.com/article/technology/arduino/the-inebriator-cocktail-machine), snippet only).

**Barobot (2014, files public).** A carriage moves the glass between gravity valves; magnets mark the bottle spots. It took about 40 s for a four-ingredient drink. Reported trouble: thick and fizzy liquids, slow refill with syrups, one tester needing manual calibration, and a warning about milk and cream build-up ([Hackaday and comments](https://hackaday.com/2014/05/20/barobot-serves-cocktails-while-using-open-design-the-right-way)).

**BarBot v3 at NYC Resistor (2009).** One station presses a spray-bottle cap with a servo and cam, which is very near the cosmetics-pump idea. A leaking fitting also sprayed rye over the electronics ([IEEE Spectrum](https://spectrum.ieee.org/barbot-the-automated-bartender)).

**Coffeebot (December 2026).** The nearest coffee example. Two tiny servos press the buttons of a normal hot-water dispenser, and a 12 V linear actuator presses an AeroPress. Everything runs on timers: a 16 s grind for about 22 g, a 250 g pour, and roughly three minutes overall. The maker warns that these timings will not transfer to other equipment, and lists a load cell only as a future idea. Loading, capping and rinsing are still manual ([CircuitDigest](https://circuitdigest.com/news/coffeebot-turns-an-aeropress-into-a-one-button-coffee-machine-with-an-esp32-s3-and-esphome)).

**LattePi (Cornell student project, 2023).** Missed on the first pass, and the closest match to the instant-coffee idea. A mug rides a turntable past four servo-turned salt shakers (matcha, instant coffee, cocoa, sugar) and small pumps. The instant coffee and matcha would not fall out until sugar was mixed in. Powder sometimes missed the mug because travel was timed, so they added a funnel. Drinks came out weak ([report](https://courses.ece.cornell.edu/ece5990/ECE5725_Fall2023_Projects/4%20Friday%20December%208/4%20Latte%20Pi/Monday_eys29_kz273/index.html)).

**A soap-pump presser that was built (2020).** A stepper-driven rail, like a printer's vertical axis, pushes a lever onto one soap pump, with two extra rods to steady it. Files were shared ([Hackaday](https://hackaday.com/2020/07/17/this-soap-dispenser-will-crush-your-germs)). No force is given.

**A single pump presser (2020).** A Berkeley student used a "20 kg" servo to press a sanitiser pump. The servo was strong enough, but the push-back broke the cardboard mount. No force was measured, so this shows that the mount must carry the push, not how stiff a proper frame has to be. The redesign used a rack and pinion in a rigid frame, and was drawn but not built ([report PDF](https://edg.berkeley.edu/wp-content/uploads/2020/12/2020Fall_ME102B_yoonhoward.pdf)).

### 2. How the pump-and-hose crowd measures

Many DIY drink machines skip pressing and give each liquid its own small pump.
- **CocktailBerry** (GPL-3.0, updated this week) is the live software project. It handles recipes, cleaning programs, scales, moving carriages and custom dispensers ([repo](https://github.com/AndreWohnsland/CocktailBerry)). Its screens and recipe logic look reusable.
- **Bartendro** uses GPL-2.0 code and CC BY-SA 3.0 circuit designs. Its last code push was in 2024 ([repo](https://github.com/partyrobotics/bartendro)).
- **Hector 9000** (MIT) is the best measuring lesson. Air pushes liquid through 12 hoses, a servo and cam pinches each hose, and a load cell weighs what lands. One builder reported pinch valves that would not fully close, and the makers say the printed parts fit tightly ([project](https://hackaday.io/project/161585-hector-9000)).
- A commercial robot barista, Oli, also claims to dose syrup by mass, to ±0.5 g, but it uses cameras to check the cup ([company page](https://olirobotics.com/)).

### 3. Open gantry machines, and what they prove about working blind

| Machine | Licence | Cost | Accuracy found | Downward force | What it proves |
|---|---|---|---|---|---|
| [Jubilee](https://github.com/machineagency/jubilee) | CC BY 4.0, certified open hardware | about $1,350 without tools | no figure found | the project says non-loadbearing use only | one machine can swap tools from fixed parking spots |
| [Science Jubilee](https://github.com/machineagency/science-jubilee) | MIT code | about [$2,000](https://www.cei.washington.edu/?p=26370) | no figure found | same limit | lab work from a deck map |
| [Opentrons OT-2](https://opentrons.com/products/ot-2-robot) | code Apache-2.0; hardware only partly open | from $15,950 | 5% precision at 1 µl | not found | closest professional "placemat": a fixed deck with numbered slots |
| [FarmBot Genesis](https://genesis.farm.bot/v1.8/assembly/intro/high-level-overview) | says 100% open; exact licence not confirmed | [$5,995](https://farm.bot/products/farmbot-genesis-v1-8.json) | [claims](https://farm.bot/pages/genesis) millimetre seed placement | not found | four NEMA 17 motors with encoders repeat positions outdoors |
| [MPCNC](https://docs.v1e.com/mpcnc/intro/) | CC BY-SA footer | $301 kit, under $450 total | no figure given | not given | a mostly printed gantry can be tough enough to cut material |
| [Voron](https://github.com/VoronDesign/Voron-0) | GPL-3.0 | [$400–800](https://slice-lab.com/en/guide-voron) for V0, snippet only | not found | not found | good printer, poor fit: the V0 is only [120 mm](https://www.matterhackers.com/store/l/ldo-motors-voron-01-3d-printer-kit/sk/MQQT6Y2H) wide |
| [Sidekick](https://pmc.ncbi.nlm.nih.gov/articles/PMC9168727/) (small two-motor arm) | open | $710 total, about $151 for motion | centred over each well within 1.0 mm | not designed to push | a mostly printed arm runs blind using two switches |

**Is the OT-2 open hardware?** Only partly. The [hardware repo](https://github.com/Opentrons/ot2) has circuit boards, wiring, the deck drawing and scale models, and it asks people to write in for missing files. It has not been updated since 2020. The OT-2 has a camera, but Opentrons describes it as there for [future or custom use](https://opentrons.com/products/ot-2-robot), so normal work does not depend on vision.

### 4. Can a cheap printer be the robot?

Yes for moving and pressing. I found no example that presses drink pumps.
- **HistoEnder** adds two printed parts to an Ender 3 and dips slides into jars at fixed spots using simple movement files. It costs €190, of which €150 was the printer at 2022 prices, and turns back into a printer in under a minute ([repo](https://github.com/Ponz91/HistoEnder), [paper](https://pmc.ncbi.nlm.nih.gov/articles/PMC9636191/)). Its users mark the holder's position with tape, slow the bed so loose jars do not spill, and take the fittings off before each homing move. A printed guide helps align the jar holder, the bed fits only eight jars, and vertical motion is slow ([specs](https://www.wevolver.com/specs/histoender-a-3d-printer-based-histological-slide-autostainer-that-retains-3d-printer-functions)).
- **3D Cal** turns an Ender 3 into a presser. It reads positions and depths from a spreadsheet file and pressed about 1,200 points per sensor in about two hours. Force was not measured ([paper](https://arxiv.org/html/2511.03078v1)).
- An **Ender 3 syringe pump set** cost about €170. Ten 10 µl doses averaged 10.4 mg, ±0.3 mg ([paper](https://pmc.ncbi.nlm.nih.gov/articles/PMC9123459/)).

**How hard can it push?** I found no measured *downward* figure for an Ender 3. One owner did measure *lifting*: an Ender 3 with a second vertical motor added raised 22.5 lb (about 100 N) and stalled at 25 lb, with only about 0.34 A per motor ([test](https://gist.github.com/cellularmitosis/966fd8c61166506246e81d3ab78b9bdd)). That is about 50 N per motor at roughly 40% of rated current. A similar motor and screw, a NEMA 17 with an 8 mm-per-turn screw, stalled at about 60 N (13 lbf) while moving 33 mm/s ([Ooznest test](https://ooznest.co.uk/wp-content/uploads/2018/07/NEMA17-Linear-Actuator-Test-Data.pdf)). Another hobby rig with the same screw pitch peaked at about 12 kgf (118 N) ([log](https://hackaday.io/project/176110/log/186639)). An open syringe pump with a NEMA 17 reached 200 N against a fixed stop ([PLOS ONE](https://journals.plos.org/plosone/doi?id=10.1371/journal.pone.0107216)).

My estimate for a stock Ender 3 is **about 60 N at stall, so plan on 30 N**:
- Force = 2π × torque × efficiency ÷ distance per turn.
- Shops list the motor at 0.4 N·m (snippet only). Working backwards, Ooznest's test implies about 19% efficiency.
- So 2π × 0.4 × 0.19 ÷ 0.008 ≈ 60 N. I halve it for safety.
- The lifting test suggests 60 N is a cautious guess for the motor, not a ceiling. The 19% figure also includes torque lost to speed in Ooznest's fast test; the slower hobby rig implies nearer 48%.
- The frame may flex before the motor stalls. On older models the crossbar is lifted from one side.
- Pressing down is not the same as lifting. It pulls the screw up out of its coupling instead of pushing it into the motor (my judgement, not tested). Keep the 30 N plan until a kitchen scale says otherwise.

**Awkward limits:**
- Marlin's stock Ender 3 settings cap vertical speed at 5 mm/s, with 235 × 235 mm travel and 250 mm height ([config](https://github.com/MarlinFirmware/Configurations/tree/release-2.1.2/config/examples/Creality/Ender-3/CrealityV1)). A 25 mm press is 5 s down and 5 s up (my estimate).
- Tall bottles will not fit. 250 mm less 25 mm for the presser leaves about 225 mm to the top of an unpressed pump, before any tray or clearance. Plan on 200 mm (my estimate). The stroke does not need subtracting, because it goes down from that point.
- The bed slides back and forth. Lock it and use only the side-to-side axis, or liquids will slosh.
- Homing normally drives the head down to the bed. With dispensers in place it would hit them. Move the vertical zero switch to the top (my judgement).

An Ender 3 V3 SE is advertised at US$169, offer ending 31 December 2026, against a $199 list price, but the page's own stock data says out of stock (checked 24 December 2026). It has two synced vertical axes ([MatterHackers](https://www.matterhackers.com/store/l/creality-ender-3-v3-se-3d-printer/sk/M5EYNWU0)). Treat $170–200 as the likely price and check stock.

### 5. Electronics and software to reuse

A 3D printer file is already a recipe file: go here, press, wait, go home.

```
G28            ; find zero (vertical switch must be at the TOP)
G0 X40 F6000   ; go to the milk spot
G1 Z60 F300    ; press down
G4 P400        ; hold 0.4 s
G0 Z95         ; release
```

- **Klipper** (GPL-3.0) is the best fit once a scale is added. It can read a [load cell](https://www.klipper3d.org/Load_Cell.html) in grams, and can stop a motor early [when a switch triggers](https://github.com/Klipper3d/klipper/blob/master/docs/G-Codes.md). It needs a small computer beside the board.
- **FluidNC** runs on a cheap ESP32, takes a plain text description of the machine, and serves its own web page ([repo](https://github.com/bdring/FluidNC)). This is probably the least fuss for a two-motor build.
- **Marlin** (GPL-3.0) is on most cheap printers already. Heating safeguards only block the plastic feeder, and [M302](https://marlinfw.org/docs/gcode/M302.html) lifts that. **GRBL** still works but was last updated in 2024 ([repo](https://github.com/gnea/grbl)).
- **Finding zero:** an ordinary limit switch is good to about 0.1 mm ([Klipper](https://www.klipper3d.org/Endstop_Phase.html)). Sensorless homing saves a wire but needs [tuning](https://www.klipper3d.org/TMC_Drivers.html) (snippet only). Use switches first.
- **Noise:** one phone-app test measured about 74 dB for an A4988 driver in coarse steps, 45 dB in fine steps, and 35 dB for a quiet TMC2208 ([test](https://www.the-diy-life.com/tmc2208-vs-a4988-stepper-motor-driver-sound-level-comparison/)).

## Numbers to design with

### Pressers (target: 15–50 N through 10–40 mm)

| Presser | Force | Speed | Cost | Noise | Source |
|---|---|---|---|---|---|
| NEMA 17 + 8 mm-lead screw | stalls near 60 N; plan 30 N | 33 mm/s in test | about $25–40 (my estimate) | depends on driver, 35–74 dB | [Ooznest](https://ooznest.co.uk/wp-content/uploads/2018/07/NEMA17-Linear-Actuator-Test-Data.pdf) |
| Same with 2 mm-lead screw | 4× before friction, nearer 2× after it; plan 60 N until tested (my estimate) | about ¼ | similar | same | arithmetic. The [200 N](https://journals.plos.org/plosone/doi?id=10.1371/journal.pone.0107216) syringe pump used a much finer [M5 rod](https://www.appropedia.org/Open-source_syringe_pump), 0.8 mm per turn, and that push damaged some printed parts |
| MG996R servo, 25 mm lever | 43 N stall on paper; plan 20 N at most (my estimate: 1.08 N·m ÷ 0.025 m). One user's "15 kg·cm" MG996R [could not hold 6.45 kg·cm](https://forum.arduino.cc/t/solved-servo-motor-stall-torque-problem/628856), so test yours | 0.18 s per 60°, unloaded | [A$8.66](https://core-electronics.com.au/mg996r-metal-gear-servo-11-kg-cm.html.md) | not found | torque 11 kg·cm at 6 V, same page |
| MG996R + rack, 12 mm-radius gear | 90 N stall; plan 45 N; 38 mm per half turn (my estimate) | about 0.5 s unloaded | servo plus printed gears | not found | same servo data |
| MG996R + cam, 12.5 mm offset | 86 N at mid-stroke stall; exactly 25 mm every time (my estimate) | about 0.5 s unloaded | servo plus printed cam | not found | same; cam use shown in [Spectrum](https://spectrum.ieee.org/barbot-the-automated-bartender) |
| Hitec HS-7955TG, 25 mm lever | 94 N stall (my estimate) | 0.15 s per 60° | [$139.99](https://hitecrcd.com/products/servos/digital/coreless/hs-7955tg/product) | not found | 24 kg·cm at 6 V |
| Actuonix L16, 150:1 | 200 N max | 4 mm/s at 175 N; 8 mm/s unloaded | $100 (snippet only) | 60 dB at 45 cm | [datasheet](https://cdn.robotshop.com/media/F/Fir/RB-Fir-111/pdf/ActuonixL16Datasheet.pdf); 0.5 mm repeatability, 20% duty limit |
| Pololu GF01, 50 mm | 8.1 kgf (79 N) | 6–8.6 mm/s | [$79.95](https://www.pololu.com/product/4490) | 55 dB or less | same page |

### Other figures

| What | Value | Range or note | Source |
|---|---|---|---|
| Screw actuator position error | 0.075 mm average | no load, six passes. Arriving from opposite sides differs by about 0.15 mm; from the same side, 0.02 mm or less | [Ooznest](https://ooznest.co.uk/wp-content/uploads/2018/07/NEMA17-Linear-Actuator-Test-Data.pdf) |
| Limit switch accuracy | 0.1 mm | typical | [Klipper](https://www.klipper3d.org/Endstop_Phase.html) |
| Bottle spacing on Barbot rail | about 100 mm | my estimate: 495 steps × 0.2 mm, if full-stepping | [code](https://github.com/cnov20/BarBot) |
| Hold and refill wait, bar measures | 2.3–2.6 s and 2.3–3.0 s | stored values, all nine ingredients. For BarBot subtract 2.25 s from the hold; the servo-driven Barbot uses the full hold | [ingredients.json](https://github.com/cnov20/BarBot) |
| Force-stop overshoot | set 100 g, may peak at 350 g | example in docs | [Klipper](https://www.klipper3d.org/Load_Cell.html) |
| Energy per press | 1.25 J | 50 N × 25 mm, my estimate | arithmetic |

### Which robot shape?

Costs are my rough estimates for motion parts and electronics unless linked. "Force" assumes a screw presser.

| Shape | Motors | Rough cost | Printable | Force | Speed | Footprint | Adding a dispenser |
|---|---|---|---|---|---|---|---|
| **Sliding rail, one presser** | 2 | $80–150 | brackets yes; buy rail and screw | best: supported at both ends | medium | long and thin | about 80–100 mm more rail |
| **Turret, dispensers in an arc** | 2 | $70–130 | mostly | fair: a 130 mm arm at 50 N puts 6.5 N·m on the post | fast, short moves | compact, round | free until the arc is full, about 7 |
| Gantry | 3 | [$301 kit](https://docs.v1e.com/mpcnc/intro/) or [$169 printer](https://www.matterhackers.com/store/l/creality-ender-3-v3-se-3d-printer/sk/M5EYNWU0) | partly | fair to good | medium | large | free until the bed is full |
| SCARA or linked arm | 3 | [$151 for two axes](https://pmc.ncbi.nlm.nih.gov/articles/PMC9168727/), plus presser | mostly | weak: long arms bend | fast | compact | free within reach |
| Full arm | 5–6 | several hundred dollars | mostly | weakest per dollar | medium | medium | free within reach |
| **One servo per dispenser** | 1 each | about $10–15 each | mostly | 20–45 N each | fastest: can overlap | smallest | one more servo, no travel |

Arc check (my estimate): dispensers 80 mm wide on a 270° arc of 130 mm radius: 0.75 × 2π × 130 ÷ 80 ≈ 7.

## Evidence against

1. **Pressing is not the common answer for syrups.** The syrup machines I found use a small powered pump per liquid. [One example](https://www.instructables.com/Build-Your-Own-Syrup-Dispenser-Machine/) (snippet only). That removes the robot altogether.
2. **For a few ingredients, a moving robot may cost more than it saves.** Two motors, a rail and a frame compete with a handful of roughly $6 servos. A Hackaday reader made the same point about [Barbot](https://hackaday.com/2017/08/31/open-source-barbot-needs-only-two-motors). My estimate: the moving presser starts to pay off at around six or more dispensers.
3. **Blind position does not mean known dose.** Coffeebot and BarBot rely on timing, and their makers had to tune it. Machines that take measuring seriously, such as Hector 9000 and Oli, weigh the drink.
4. **"No camera" should not become "no sensors".** The Inebriator, Barobot, Hector 9000 and FarmBot all use some feedback: weight, magnets or encoders.
5. **Milk is the hard ingredient.** Sugary drinks already stick bar valves, and a former bartender singled out milk and cream. None of these builds shows a proven milk routine.
6. **Pushing hard is outside the comfort zone** of the elegant lab machines. Jubilee says so directly.
7. **Marked spots only work if things cannot shift.** A flat printed mat shows where things go but does not hold them. HistoEnder needed an alignment guide even with jars in a holder.

## What this means for a coffee robot

**Best combination to borrow**
- From **Barbot/BarBot**: the two-motor layout, the position-press-hold-wait recipe, no hoses, and drive parts kept away from drips.
- From **3D printers**: motors, driver board, limit switches and movement files.
- From **Hector 9000**: a scale under the mug.
- From **Opentrons**: a rigid deck with numbered slots instead of a flat mat. Make the placemat a printed tray with pockets that grip each base.
- From **Coffeebot**: press the buttons of an existing hot-water machine later, instead of building a heater. Add its kill switch, abort button and time limits.

**Three test stages**
1. **One presser, one pump, one kitchen scale.** Press 50 times and log grams. This answers the measuring question before any robot exists. Use a rigid frame.
2. **Borrowed or cheap printer as the robot.** Lock the bed, use a line of two or three short dispensers, and run it from a movement file.
3. **Purpose-built arc.** Mug fixed in the middle on a scale, spouts pointing inward, presser on a turning post. For three or four ingredients, test one servo per dispenser against it.

**Design rules**
- Give the presser at least 60 N, and ask no more than 30 N of any dispenser.
- Always press to a hard stop, so the container sets the dose and the robot only has to push far enough.
- Use a wide, dished button, about 30 mm across, so a 2–3 mm placement error does not matter (my estimate).
- Put a spring in the presser tip so errors in height do not crush anything.
- Check "mug present" by weight before every press.

## Gaps

- No measured downward force for any Ender-type printer; one lifting test exists ([test](https://gist.github.com/cellularmitosis/966fd8c61166506246e81d3ab78b9bdd)). Test with a kitchen scale under the head.
- No published blind rail or gantry pressing several syrup or lotion pumps. My searches covered GitHub, Hackaday, Instructables and the general web. YouTube and Reddit are poorly indexed by the tools I had, so a video-only build could exist.
- No long-run failure counts for any DIY drink robot, and no dose accuracy figures for Barbot, BarBot, Barobot or Hector 9000.
- Barobot's current status and licence are unclear. Copies of its code survive on [GitHub](https://github.com/scottyspcb/barobot).
- FarmBot's exact hardware licence, Jubilee's measured repeatability, and the OT-2's pressing force were not found.
- A 2026 journal review of 3D printers hacked into lab robots ([RSC](https://pubs.rsc.org/en/content/articlehtml/2026/dd/d5dd00451a)) and the OTTO robot paper, which presses a pipette button from above ([Scientific Reports](https://www.nature.com/articles/s41598-020-70465-5)), look very relevant but would not open.
- Servo noise, and prices for small parts, are not sourced.

## Sources

| # | Title | URL | Type | Opened |
|---|---|---|---|---|
| 1 | Barbot repository | https://github.com/sidlauskaslukas/barbot | repo | yes |
| 2 | BarBot repository (original and copy) | https://github.com/MachineryEnchantress/BarBot and https://github.com/cnov20/BarBot | repo | yes |
| 3 | Barbot project page | https://projecthub.arduino.cc/sidlauskas/5b3b3cca-c257-4ed9-8d48-22def8adbec3 | official | yes |
| 4 | Open Source Barbot Needs Only Two Motors | https://hackaday.com/2017/08/31/open-source-barbot-needs-only-two-motors | news, comments | yes |
| 5 | Inebriator, Hackaday | https://hackaday.com/2012/08/28/inebriator-servers-up-all-the-cocktails | news | yes |
| 6 | Inebriator, Make | https://makezine.com/article/technology/arduino/the-inebriator-cocktail-machine | news | no, snippet |
| 7 | Barobot, Hackaday | https://hackaday.com/2014/05/20/barobot-serves-cocktails-while-using-open-design-the-right-way | news, comments | yes |
| 8 | Barobot code copy | https://github.com/scottyspcb/barobot | repo | yes |
| 9 | BarBot v3, IEEE Spectrum | https://spectrum.ieee.org/barbot-the-automated-bartender | news | yes |
| 10 | Coffeebot, CircuitDigest | https://circuitdigest.com/news/coffeebot-turns-an-aeropress-into-a-one-button-coffee-machine-with-an-esp32-s3-and-esphome | news | yes |
| 11 | Swipe to Squeeze, UC Berkeley student report | https://edg.berkeley.edu/wp-content/uploads/2020/12/2020Fall_ME102B_yoonhoward.pdf | other | yes |
| 12 | CocktailBerry | https://github.com/AndreWohnsland/CocktailBerry | repo | yes |
| 13 | Bartendro | https://github.com/partyrobotics/bartendro | repo | yes |
| 14 | Hector 9000 | https://hackaday.io/project/161585-hector-9000 | project page | yes |
| 15 | Oli Robotics | https://olirobotics.com/ | official (company claim) | yes |
| 16 | Jubilee | https://github.com/machineagency/jubilee | repo | yes |
| 17 | Science Jubilee | https://github.com/machineagency/science-jubilee | repo | metadata only |
| 18 | Recruiting robots for materials discovery | https://www.cei.washington.edu/?p=26370 | news | yes |
| 19 | OT-2 product page | https://opentrons.com/products/ot-2-robot | official | yes |
| 20 | OT-2 hardware repository | https://github.com/Opentrons/ot2 | repo | yes |
| 21 | FarmBot overview, product page, price data | https://genesis.farm.bot/v1.8/assembly/intro/high-level-overview ; https://farm.bot/pages/genesis ; https://farm.bot/products/farmbot-genesis-v1-8.json | official | yes |
| 22 | MPCNC intro | https://docs.v1e.com/mpcnc/intro/ | official | yes |
| 23 | Voron V0 licence; kit page; cost guide | https://github.com/VoronDesign/Voron-0 ; https://www.matterhackers.com/store/l/ldo-motors-voron-01-3d-printer-kit/sk/MQQT6Y2H ; https://slice-lab.com/en/guide-voron | repo, retailer, other | metadata only; yes; no, snippet |
| 24 | Sidekick, HardwareX 2022 | https://pmc.ncbi.nlm.nih.gov/articles/PMC9168727/ | paper | yes |
| 25 | HistoEnder repository and specs | https://github.com/Ponz91/HistoEnder ; https://www.wevolver.com/specs/histoender-a-3d-printer-based-histological-slide-autostainer-that-retains-3d-printer-functions | repo, other | yes |
| 26 | 3D Cal | https://arxiv.org/html/2511.03078v1 | paper (preprint) | yes |
| 27 | Ender 3 syringe pumps, HardwareX 2021 | https://pmc.ncbi.nlm.nih.gov/articles/PMC9123459/ | paper | yes |
| 28 | Ooznest actuator test data | https://ooznest.co.uk/wp-content/uploads/2018/07/NEMA17-Linear-Actuator-Test-Data.pdf | datasheet | yes |
| 29 | Open-Source Syringe Pump Library, PLOS ONE 2014 | https://journals.plos.org/plosone/doi?id=10.1371/journal.pone.0107216 | paper | yes |
| 30 | Marlin Ender 3 configuration | https://github.com/MarlinFirmware/Configurations/tree/release-2.1.2/config/examples/Creality/Ender-3/CrealityV1 | repo | yes |
| 31 | Ender 3 V3 SE price | https://www.matterhackers.com/store/l/creality-ender-3-v3-se-3d-printer/sk/M5EYNWU0 | retailer | yes |
| 32 | Klipper: load cell, endstop phase, G-codes | https://www.klipper3d.org/Load_Cell.html ; https://www.klipper3d.org/Endstop_Phase.html ; https://github.com/Klipper3d/klipper/blob/master/docs/G-Codes.md | official | yes |
| 33 | Klipper TMC drivers | https://www.klipper3d.org/TMC_Drivers.html | official | no, snippet |
| 34 | FluidNC; GRBL | https://github.com/bdring/FluidNC ; https://github.com/gnea/grbl | repo | yes; metadata only |
| 35 | Marlin M302 | https://marlinfw.org/docs/gcode/M302.html | official | yes |
| 36 | Driver noise comparison | https://www.the-diy-life.com/tmc2208-vs-a4988-stepper-motor-driver-sound-level-comparison/ | other (hobby test) | yes |
| 37 | MG996R listing | https://core-electronics.com.au/mg996r-metal-gear-servo-11-kg-cm.html.md | retailer | yes |
| 38 | Hitec HS-7955TG | https://hitecrcd.com/products/servos/digital/coreless/hs-7955tg/product | official | yes |
| 39 | Actuonix L16 datasheet | https://cdn.robotshop.com/media/F/Fir/RB-Fir-111/pdf/ActuonixL16Datasheet.pdf | datasheet | yes |
| 40 | Pololu GF01 actuator | https://www.pololu.com/product/4490 | retailer | yes |
| 41 | Syrup dispenser build | https://www.instructables.com/Build-Your-Own-Syrup-Dispenser-Machine/ | other | no, snippet |
| 42 | Hacking 3D printers as laboratory robots (RSC 2026) | https://pubs.rsc.org/en/content/articlehtml/2026/dd/d5dd00451a | paper | no, blocked |
| 43 | OTTO, Scientific Reports 2020 | https://www.nature.com/articles/s41598-020-70465-5 | paper | no, unavailable |
| 44 | Ender 3 (dual) Z-axis lifting strength vs motor current | https://gist.github.com/cellularmitosis/966fd8c61166506246e81d3ab78b9bdd | other (hobby test) | yes, second reader |
| 45 | Peak force test, 8 mm screw | https://hackaday.io/project/176110/log/186639 | other (hobby test) | yes, second reader |
| 46 | LattePi, Cornell ECE 5725 | https://courses.ece.cornell.edu/ece5990/ECE5725_Fall2023_Projects/4%20Friday%20December%208/4%20Latte%20Pi/Monday_eys29_kz273/index.html | other (student report) | yes, second reader |
| 47 | This Soap Dispenser Will Crush Your Germs | https://hackaday.com/2020/07/17/this-soap-dispenser-will-crush-your-germs | news | yes, second reader |
| 48 | HistoEnder paper, HardwareX 2022 | https://pmc.ncbi.nlm.nih.gov/articles/PMC9636191/ | paper | yes, second reader |
| 49 | Open-source syringe pump build page | https://www.appropedia.org/Open-source_syringe_pump | other | yes, second reader |
| 50 | MG996R stall torque thread | https://forum.arduino.cc/t/solved-servo-motor-stall-torque-problem/628856 | other (one user) | yes, second reader |

## Second-reader check

Done 2026-12-24. Every claim was checked against the page it cites. "Corrected" means the text above was changed or a caution was added.

| Id | Verdict | What changed |
|---|---|---|
| 01 | confirmed | Nothing. The parts list and firmware match, and no camera is listed. |
| 02 | corrected | The stored hold times are not the real ones. The code subtracts 2.25 s, leaving 0.05–0.35 s at full depth. |
| 03 | corrected | 9–10 s per press. A 140 ml drink is about 62 s of pressing, or 73 s with sideways moves. |
| 04 | confirmed | Nothing. The maker names liqueur as too thick, and also advises washing before use. |
| 05 | corrected | 60 N is a stall figure, so it covers 15–30 N with a safety margin, not 50 N. The 0.075 mm is an average error; opposite directions differ by about 0.15 mm. |
| 06 | confirmed | Added that the pump used a fine 0.8 mm thread and that the push damaged some printed parts. |
| 07 | corrected | The arithmetic holds, but a measured Ender 3 figure does exist: about 100 N lifted with two motors at low current. The 30 N plan stays, because pressing down is still untested. |
| 08 | corrected | Speed and travel confirmed, and Klipper's Ender 3 file agrees. The height sum subtracted the stroke by mistake; 200 mm stays as a cautious limit. |
| 09 | confirmed | Added that €150 of the €190 was the printer at 2022 prices, and that fittings come off before homing. |
| 10 | corrected | The price is right, but the page lists the printer as out of stock. |
| 11 | confirmed | Nothing. The article also gives a 2-minute steep and a 34 s press. |
| 12 | corrected | A cardboard mount broke. That is about mount strength, not frame stiffness, and no force was measured. |
| 13 | corrected | One builder, not several, reported valves that did not close. |
| 14 | confirmed | Nothing. |
| 15 | confirmed | Nothing. "Poor base for pressing" is our inference from "non-loadbearing". |
| 16 | confirmed | Main files date from 2018; the last upload of any kind was October 2020. |
| 17 | corrected | The arithmetic holds, but the torque is a seller's figure. One user found a similar servo far weaker. |
| 18 | confirmed | Nothing. "Hard stop is safer" is our inference. The documentation's example is a nozzle hitting a printer bed, not a soft pump. |

**Most useful thing the first pass missed:** LattePi. It tried to drop instant coffee from a servo-turned shaker, and the powder would not fall without added sugar. Plain instant coffee needs a positive push, such as an auger or a measuring drawer, or it should be a liquid concentrate.
