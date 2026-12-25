# The apartment version: pausing, asking for help, and carrying on safely

Research date: 24 December 2026. Labels used: "snippet only" means a search result was seen but the page was not opened. "My estimate" means our own arithmetic, shown in full.

## Short answer

- **The pause already exists.** 3D printer software has a one-line command that stops the machine, shows a message on a small screen and waits for a click. A printer control board with a screen and click knob is the easiest route to "screen, light, button, three motors".
- **A better idea than several pauses: ask once, at the start.** One checklist, one press, then no more requests. In a home study of automatic coffee machines, 64% of the bad moments people reported were the machine asking them to do something.
- **There is a hidden trap.** Marlin, the most common free printer software, switches the motors off after 120 seconds without movement by default, and this can happen while it waits for a person. A robot with no camera would then no longer be sure where it is. One setting fixes it.
- **Yellow is a sensible colour, but not the textbook one.** On factory help lights, yellow means "I need help". In the international machine colour code, yellow means "something is abnormal" and blue means "a person must act".
- **Do not warm the milk.** It melts ice for no benefit. A splash of hot water on the coffee powder is enough.
- **The apartment version will probably not save time.** A published instant iced latte recipe lists 1 minute of preparation and 1 minute of making, and its own introduction says the drink takes under a minute. The apartment robot is a demonstration of the thesis, not a labour saver.

## What the evidence says

### 1. Machines that already pause and ask

**Marlin (most hobby 3D printers).** The latest release found was 2.1.3, dated 26 November 2026 ([releases](https://github.com/MarlinFirmware/Marlin/releases)).

| Command | Exact form | What it does | Needs |
|---|---|---|---|
| [M0 or M1](https://marlinfw.org/docs/gcode/M000-M001.html) | `M0 [P<ms>][S<sec>][string]` | Finishes the last move, shows the text, waits for a click. M1 is an old alias. | A screen controller, or the `EMERGENCY_PARSER` option, which lets a connected computer send M108 to continue. The page says the command is ignored without either. |
| [M117](https://marlinfw.org/docs/gcode/M117.html) | `M117 [string]` | Shows a status message, does not wait | Screen controller |
| [M150](https://marlinfw.org/docs/gcode/M150.html) | `M150 [R][U][B][W][P]...`, each 0 to 255 | Sets light colour. U is green. Yellow is red plus green. | A supported colour light, switched on in the settings |
| [M300](https://marlinfw.org/docs/gcode/M300.html) | `M300 [P<ms>][S<Hz>]` | Beeps | Buzzer; the `SPEAKER` option for real tones |
| [M226](https://marlinfw.org/docs/gcode/M226.html) | `M226 P<pin>[S<state>]` | Waits until a switch reaches a chosen state | `DIRECT_PIN_CONTROL` option |
| [M600](https://marlinfw.org/docs/gcode/M600.html) | `M600 [B<beeps>][X][Y][Z]...` | Parks, beeps, waits for a filament swap, resumes | `ADVANCED_PAUSE_FEATURE` and a screen. Made for plastic filament, so M0 suits a drink better. |

M226 is the gem here. It lets the robot wait for a real event (the cup landing on its switch), not only for a person's promise that it happened.

**Limits found in Marlin's own files:**

- If M0 is given a time (P or S), the wait expires and the machine carries on by itself ([M0 page](https://marlinfw.org/docs/gcode/M000-M001.html)). Never use a time here.
- The default motor timeout is 120 seconds ([settings file](https://github.com/MarlinFirmware/Marlin/blob/bugfix-2.1.x/Marlin/Configuration_adv.h)). The M0 wait does not ask for an exception to it ([M0 code](https://github.com/MarlinFirmware/Marlin/blob/bugfix-2.1.x/Marlin/src/gcode/lcd/M0_M1.cpp), [main code](https://github.com/MarlinFirmware/Marlin/blob/bugfix-2.1.x/Marlin/src/MarlinCore.cpp)). This is our reading of the code, not a bench test. `M84 S0` turns the timeout off ([M84 page](https://marlinfw.org/docs/gcode/M018.html)). The 2.1.3 release has the same defaults. A second setting, `HOME_AFTER_DEACTIVATE`, makes Marlin demand a new homing run after the motors have been off, but it is also off by default ([settings](https://github.com/MarlinFirmware/Marlin/blob/bugfix-2.1.x/Marlin/Configuration.h)).
- The ready-made settings for an Ender-3 with an SKR Mini E3 V3 board have the screen, speaker and M600 on. Colour lights and M226 are off ([example settings](https://github.com/MarlinFirmware/Configurations/tree/import-2.1.x/config/examples/Creality/Ender-3)). A beginner must therefore change two or three lines and rebuild the software once.
- The M226 code waits forever, shows no message, and does not switch on the chip's internal pull-up ([M226 code](https://github.com/MarlinFirmware/Marlin/blob/bugfix-2.1.x/Marlin/src/gcode/control/M226.cpp)). The switch needs a small resistor or an input that already has one, and the script needs an M117 message first. M226 also refuses "protected" pins, which include the X, Y and Z home-switch pins in use ([protected pin list](https://github.com/MarlinFirmware/Marlin/blob/bugfix-2.1.x/Marlin/src/pins/sensitive_pins.h)). The cup switches therefore need a spare input. On the SKR Mini E3 V3 the filament-sensor socket (PC15) looks like the natural one, from reading the code and not tested. A closed switch proves that something is pressing it, not that it is the right cup.

**Klipper.** `PAUSE` remembers the position and `RESUME [VELOCITY=<value>]` returns to it. `M117 <message>` shows text and `SET_LED LED=<name> RED= GREEN= BLUE=` uses values from 0 to 1 ([commands](https://www.klipper3d.org/G-Codes.html)). A `[gcode_button]` section runs commands when a button is pressed ([settings](https://www.klipper3d.org/Config_Reference.html)). It has the same trap: after 600 idle seconds the default is to switch the motors off ([settings](https://www.klipper3d.org/Config_Reference.html)). It also needs a separate small Linux computer such as a Raspberry Pi ([FAQ](https://www.klipper3d.org/FAQ.html)). That is more than this project needs.

**GRBL and FluidNC (small milling machines).** M0 pauses, and a "cycle start" signal, which can be a real button, resumes ([Grbl commands](https://github.com/gnea/grbl/blob/master/doc/markdown/commands.md)). Both offer a "safety door" input. In FluidNC, opening the door stops motion quickly, and closing it does not restart anything until cycle start is pressed ([FluidNC code](https://github.com/bdring/FluidNC/blob/main/FluidNC/src/Control.cpp)). That is the behaviour to copy. M1, the "optional stop", is accepted by FluidNC but does nothing yet ([FluidNC code](https://github.com/bdring/FluidNC/blob/main/FluidNC/src/GCode.cpp)).

**Opentrons (laboratory liquid robots).** `pause(msg=None)` stops until a person resumes it in the app or on the touchscreen. The company's documentation says there is no safe way for a protocol to resume itself. There is also a `door_closed` check ([Opentrons reference](https://docs.opentrons.com/v2/new_protocol_api.html)).

### 2. What the colours mean

- **Factory help lights ("andon").** Green is normal, yellow is a request for help, red is stopped or about to stop ([Velaction](http://www.velaction.com/lean-andon/)). This supports the original idea.
- **International machine code (IEC 60073 and IEC 60204-1).** Red is danger, yellow is abnormal, green is normal, blue is a required action by a person, white is neutral ([VIOX summary](https://viox.com/iec-60073-color-code-push-button-indicator/), [Industrial Monitor Direct](https://industrialmonitordirect.com/blogs/knowledgebase/industrial-pilot-light-color-coding-iec-nfpa-79-standards-reference)). These are seller summaries. The standards themselves are paid documents and were not opened.
- **US code (NFPA 79).** The same second source lists yellow as caution and blue as "anything not covered by the others", so blue is less clear in the US.
- **Useful detail.** For push buttons, as opposed to lights, yellow covers restarting an interrupted automatic cycle ([VIOX summary](https://viox.com/iec-60073-color-code-push-button-indicator/)). A yellow "continue" button beside a yellow light is consistent.
- **Not by colour alone.** The same guide recommends adding position, symbols and labels for people with colour-blindness. The screen text and a beep do this job.

**Thermomix, the closest home appliance.** The app shows one step at a time, and a green arrow moves to the next. The scale opens inside the step to show what to add and how much. To start cooking, the person must also turn the speed dial ([Cookidoo tutorial](https://cookidoo.thermomix.com/foundation/tutorials/en-US/courses/how-to-cook/cook-thermomix)). So "I have read this" and "start the motor" are two separate actions. (The tutorial is for the older TM6 model.) The newer TM7 also checks for itself: the knife will not run unless the lid is detected in the right position, and the lid locks above speed 2 ([TM7 manual](https://assets.vorwerk.com/content/dam/general/zendesk-guide/manuals/tm7_2025-04/user%20manual_TM7_11012_V1.0_GB.pdf)).

### 3. What goes wrong at a hand-off

People make mistakes when interrupted, even making coffee.

- In one experiment, 22 students made instant coffee, 50 cups per session, over 26 sessions. Four students came back for a second session, and only people who had already made an error were invited back, so the rates are somewhat inflated. Cups made without interruption had none of the counted errors. Interruptions in the middle of a step gave a 4.0% error rate; interruptions between steps gave 0.9%. Half-made slips that the person caught were counted too. The mistakes included adding sugar twice or forgetting it ([Botvinick and Bylsma 2005](https://www.interruptions.net/literature/Botvinick-PB&R05.pdf)).
- In a computer task with 300 people, interruptions averaging 2.8 seconds roughly doubled order mistakes, from 2.0% to 4.3% ([Altmann and others](https://www.interruptions.net/literature/Altmann-JExpPsycholGen14.pdf)).

Our inference, not a finding of these studies: ask only between finished stages, and never trust the button press alone. Both studies interrupted the person who was doing the task. Here the robot pauses and does not forget its step; the person who may slip is the one called away from something else.

| Failure | Cheapest check without a camera | Honest limit |
|---|---|---|
| Item missing or not seated | A small switch under each spot. Wire all of them in a chain so one signal means "everything is home". | Does not say which item is missing |
| Item in the wrong place or turned | Shape: a pocket that accepts only that container, one way round | Must be designed into the container |
| Wrong item returned | Different base shapes first; magnets in different positions read by hall sensors ([$2.00 each](https://www.adafruit.com/product/158)); or an NFC tag ([reader $39.95](https://www.adafruit.com/product/364)) | NFC costs about as much as the whole control board |
| Right item, but empty | Weight sensor ([5 kg cell, $3.95](https://www.adafruit.com/product/4541), plus an amplifier board) | Needs calibrating; a leaning hand upsets it |
| Continue pressed too early | Ignore the press unless the switch chain is closed | A hand holding the cup also closes the switch |
| Hand still in the way | Wait, beep, flash, start slowly, then check the switches again. Better: a front door switch or needing the button held. | A delay reduces the risk but does not detect a hand |

Machine-safety rules for emergency stops point the same way: a reset may only permit a restart, never cause it ([ABB, summarising IEC 60204-1 clause 9.2.3.4](https://help.plc.abb.com/sf_emergencystop.html)). That clause covers emergency stops, not ordinary pauses to load an item, so using it here is our cautious extension and not a quoted requirement. Restarting by itself after a power cut is also something to prevent (ISO 12100, clause title only on the same page).

**Suggested hand-off, in order:**

1. Finish the stage, move the arm to a parked place away from the hand-off spot, stop.
2. Light yellow, two beeps, one short instruction naming one item and one spot number.
3. Wait for the switch chain. The screen changes to "Got it. Hands clear, then press."
4. Wait for the button. It must be released and pressed again, so a jammed button does nothing.
5. Flash and beep for 3 seconds (our choice, not a standard), then check the switches again.
6. Light green, first move slow.
7. Red only for real faults, such as an item missing after the press.

A Marlin sketch, untested. `<pin>` depends on the board.

```
M84 S0                        ; motors never switch off by themselves
G28                           ; find the home corner
M400                          ; finish all moves
M150 R255 U160 B0             ; yellow
M300 S880 P200                ; beep
M117 Put cup with ice on 1
M226 P<pin> S0                ; wait for the switch
M0 Hands clear, then click
M300 S880 P200
G4 S3                         ; three-second warning
M226 P<pin> S0                ; still there?
M150 R0 U255 B0               ; green
```

[M400](https://marlinfw.org/docs/gcode/M400.html) and [G4](https://marlinfw.org/docs/gcode/G004.html) are the standard "finish moves" and "wait" commands.

### 4. Control hardware in late 2026

| Part | Price | Source |
|---|---|---|
| Arduino Uno R4 Minima | $20.00 | [SparkFun](https://www.sparkfun.com/arduino-uno-r4-minima.html) |
| Raspberry Pi Pico 2 | from $5 | [Raspberry Pi](https://www.raspberrypi.com/products/raspberry-pi-pico-2/) |
| ESP32 Feather board | $19.95 | Adafruit, snippet only. Unbranded boards cost less; not priced here. |
| CNC shield V3, no drivers | 79 SEK | [Electrokit](https://www.electrokit.com/en/product/cnc-shield-for-arduino-uno-2/) |
| A4988 motor driver | $8.95 each | [Pololu](https://www.pololu.com/product/1182) |
| 16x2 text screen | $9.95 | [Adafruit](https://www.adafruit.com/product/181) |
| 30 mm lit arcade button | $2.50 | [Adafruit](https://www.adafruit.com/product/3489) |
| 8-light colour strip | $5.95 | [Adafruit](https://www.adafruit.com/product/1426) |
| SKR Mini E3 V3 (four quiet drivers built in) | $52.58 before tax, back in stock 11 January | [3DJake](https://www.3djake.com/bigtreetech/skr-mini-e3) |
| Same board, maker's store | $33.98 to $43.99, partly sold out | Snippet only |
| Ender-3 screen with click knob | $21 to $27 | Snippet only |
| Whole Ender-3 S1 printer | $175 (list $329), page data showed 1 unit left on 24 December | [Creality store](https://store.creality.com/collections/creality-all-3d-printers) |

**Route A, loose parts:** 20.00 + 3 x 8.95 + 9.95 + 2.50 + 5.95 = **$65.25** plus the shield, so roughly $73 with it (my estimate from the prices above). Cheaper unbranded drivers would lower this. It needs a breadboard, many wires and self-written code.

**Route B, printer board:** 52.58 + 27.07 + 5.95 + 2.50 = **$88.10** (my estimate; the screen price is snippet only). At the 3DJake price it costs about $15 more than Route A with its shield. At the maker's own store price ($33.98 to $43.99, snippet only) it would be about $69 to $80, so the two routes may cost nearly the same. The screen already has a click knob, so the extra button is optional. The board has the drivers and the sockets for screen, lights and switches ([pin file](https://github.com/MarlinFirmware/Marlin/blob/bugfix-2.1.x/Marlin/src/pins/stm32g0/pins_BTT_SKR_MINI_E3_V3_0.h)). That file sets a limit of 7 lights without an extra power converter, so use 7 of the 8 on the strip.

**Route C, a complete printer:** about $175 with frame, motors and power supply. This may be the cheapest way to get everything at once, and the easiest for a beginner, but other brands were not compared. Several older Ender-3 models were sold out in the official store, and the store page's own data showed only 1 Ender-3 S1 left, so do not plan around this price.

Route A and B totals leave out motors, power supply, frame, the home and cup switches, wiring, shipping and tax.

### 5. Which steps truly need a person

Counting for a cup built as the original idea describes (our own analysis):

| Request | Needed? | How to remove it from the middle of the run |
|---|---|---|
| Place cup | Yes | Start checklist |
| Add ice | Yes, robot cannot reach the freezer | Put it in the cup first |
| Bring cold milk | Yes, robot cannot reach the fridge | Pour one portion into a flask at the start |
| Warm milk in the microwave | **No** | Delete the step |
| Bring the small splash of hot water | Yes, if powder is used, because the robot has no heater | Add it to the start checklist, or use liquid concentrate and skip it |
| Return milk to the fridge | Yes, if a carton is used | Bring one portion only, so nothing goes back |
| Wash up | Yes | Once, at the end |

That is up to six or seven interruptions if done one by one. Grouped, it is **one visit at the start and one at the end**.

**Is warming ever useful?**

- Instant coffee: a small splash of hot water works. One roaster uses 20 g of water at about 200°F (93°C) per sachet, then cold milk and 8 oz of ice ([Partners Coffee](https://partnerscoffee.com/blogs/education/instant-iced-latte)). Cold water also works but takes about 5 minutes of stirring, according to one expert ([The Takeout](https://thetakeout.com/1880054/why-start-with-cold-water-instant-coffee)).
- Sugar: water near freezing can still hold about 179 g of sugar per 100 g ([table](https://chestofbooks.com/food/science/Experimental-Cookery/The-Solubility-Of-The-Sugars.html)). So the problem is slow dissolving, not lack of room. Liquid syrup avoids it.
- The cost of heat (my estimate, textbook heat values): warming 200 ml of milk by 56°C stores enough heat to melt about 135 g of extra ice (206 g x 3.9 x 56 / 334). The 20 g hot splash melts about 23 g (20 x 4.18 x 93 / 334). Warming only a spoonful or two of milk to dissolve the powder would cost little ice; the problem is warming the whole portion.

### 6. How people feel about machines that ask

- **Home machines.** People kept a diary while using their own automatic coffee makers. Of 89 bad moments, 57 (64%) came when the machine called for action. Filling the water tank alone was 36% ([Klapperich and others 2020](https://arxiv.org/pdf/2009.13919)).
- **Waiting.** In an earlier lab test described in the same paper, 20 people made two cups each way. The pad machine took 3:03 minutes and the manual way 11:22. Even so, 7 of 20 complained about waiting for the machine, and manual brewing was rated more positive overall. Manual brewing also caused more negative feelings, mostly from awkward tools.
- **Asking a busy person.** In an online game with 140 people, asking often did not put people off when they had free time. As they got busier, frequent requests lowered their help, though the pattern was uneven ([Nanavati and others 2021](https://hcrlab.cs.washington.edu/assets/pdfs/2021/nanavati2021modeling.pdf)). It was a simulated office, not a kitchen.
- **Time is not the main reason people want robots.** A study of US survey data found no link between how long a chore takes and wanting it automated. Low enjoyment mattered more ([Ray and others 2025](https://arxiv.org/pdf/2501.06348v3)).

**Time saved.** With the recipe above at about 1 to 2 minutes, and a person still fetching cup, ice, milk and powder, we estimate that 60 to 90 seconds of human work remains before washing up. No published timing of a semi-automatic drink helper was found.

### 7. Keeping milk cold without a fridge

- **The rule.** US guidance is no more than 2 hours out of the fridge, or 1 hour above 90°F (32°C) ([FDA](https://www.fda.gov/consumers/consumer-updates/are-you-storing-food-safely) for refrigerated food; [US Dairy](https://www.usdairy.com/news-articles/how-long-can-milk-sit-out) for milk by name).
- **Measured warming of 1 litre in a room at 19.3 to 22.6°C** ([Perrella, 2017](https://www.torontomu.ca/content/dam/occupational-public-health/PosterPDFs/2017/2017-marissa-perrella-milk-temperature.pdf)):

| Container | After 2 hours | After 4 hours |
|---|---|---|
| Ordinary carton | +7.7°C | +10.6°C |
| Foam-insulated jug | +2.9°C | +5.3°C |
| Vacuum flask | +0.7°C | +1.9°C |

- These were 1 litre containers (the foam jug held 1.5 litres). A small flask with one portion will warm faster than a full litre flask, and nobody measured it here.
- A follow-up in 52 Toronto coffee shops recommended a maximum of one hour in vacuum containers ([Mirza, 2018](https://www.torontomu.ca/content/dam/occupational-public-health/PosterPDFs/2018/2018-SundasMirza-MilkTempCoffeeShops.pdf)).
- **Small portions warm faster.** An open 250 ml cup at 22°C may go from 4 to 7°C in about 16 minutes (my estimate, simple cooling formula, heat loss of 8 W per square metre per degree). That is a quality matter for a short run, not a safety failure.
- **An even simpler choice.** Both studies favour sealed long-life (UHT) portions, which need no fridge until opened. They also suit a "squeeze and push" robot.

## Numbers to design with

| What | Value | Range | Source |
|---|---|---|---|
| Mid-run requests for help | 0 | 0 to 1 | Our design choice, from section 6 |
| Visits by the person | 2 | start and end | Our count, section 5 |
| Marlin motor-off timeout | 120 s default | set to 0 | [Settings file](https://github.com/MarlinFirmware/Marlin/blob/bugfix-2.1.x/Marlin/Configuration_adv.h) |
| Klipper motor-off timeout | 600 s default | adjustable | [Klipper](https://www.klipper3d.org/Config_Reference.html) |
| Warning before moving | 3 s | 2 to 5 s | Our choice, not a standard |
| Slow flash; fast flash | 0.4 to 0.8 Hz; 1.4 to 2.8 Hz | | [VIOX summary](https://viox.com/iec-60073-color-code-push-button-indicator/) |
| Errors after mid-step interruption | 4.0% | 0.9% between steps, 0% uninterrupted | [Botvinick](https://www.interruptions.net/literature/Botvinick-PB&R05.pdf) |
| Milk out of the fridge | 2 h maximum | 1 h above 32°C | [US Dairy](https://www.usdairy.com/news-articles/how-long-can-milk-sit-out) |
| Vacuum flask warming, 1 litre | +0.7°C in 2 h | +1.9°C in 4 h | [Perrella](https://www.torontomu.ca/content/dam/occupational-public-health/PosterPDFs/2017/2017-marissa-perrella-milk-temperature.pdf) |
| Hot water for one coffee | 20 g at 93°C | adjust to taste | [Partners](https://partnerscoffee.com/blogs/education/instant-iced-latte) |
| Control electronics | about $73 to $88 | without motors, power, frame, switches | My estimate, section 4 |

## Evidence against

- **The person does the hard parts.** Fetching, scooping ice and opening milk are the steps robots find difficult. If a person does them all, a sceptic can say the robot only does the easy half.
- **It is unlikely to save time**, and people disliked being called to serve a coffee machine more than any other single thing in the home study.
- **Automation can remove the pleasure.** The same research found people rated manual brewing more positively, despite it taking longer.
- **A person breaks the "nothing ever changes" rule.** Each hand-off is a moment when the controlled environment is no longer controlled. That is why switches and shaped pockets matter: they restore certainty without a camera.
- **"No AI" does not mean "no sensors".** Position switches are essential, not optional.
- **Printer software assumes a printer.** Some options are off, and it must be rebuilt once.

## What this means for the project

1. **Change the plan from "pause when stuck" to "load once, press once, walk away".** Keep the yellow light for exceptions, such as an item that is not home.
2. **Keep yellow, green and red**, and always pair them with words and a beep. If this ever becomes an industrial machine, use blue for "person needed".
3. **Delete the microwave step.** Use a small splash of hot water, or liquid coffee concentrate and syrup.
4. **Ice goes in the cup first**, so the cup arrives ready.
5. **Milk goes in a small vacuum flask or a sealed long-life portion.** Discard leftovers after 2 hours.
6. **Buy a complete printer, or a printer board with a knob screen.** Add one chained switch line and one light strip.
7. **Turn off the motor timeout, and find the home corner again after any long wait.** Turning on `HOME_AFTER_DEACTIVATE` adds a second safety net. For a robot that works from a map, this matters more than any other setting.
8. **For the thesis, one deliberate demonstration pause is still worth showing.** Moving a cup, seeing the robot refuse to continue, and putting it back would prove "certainty without a camera" very clearly.

## Gaps

- The paid text of IEC 60073, IEC 60204-1 and NFPA 79 was not read. Colour meanings come from seller summaries, and those differ in small ways.
- No official source was found for how long a small machine must warn before moving. The 3 seconds is our choice.
- The Marlin motor timeout during M0 is from reading the code. It should be tested on the bench.
- No study was found of a home helper that asks for help several times during a two-minute task.
- No measured warming data was found for a single 150 to 250 ml portion of milk, or for ice packs under a container.
- FluidNC's documentation site could not be reached, so its behaviour comes from its source code.
- Many shop pages blocked access. US prices for the printer screen and the maker's own board price are snippet only.
- Whether the Ender-3 S1's own screen and board work with these exact commands was not checked.
- NFC reading range near liquid or metal was not checked.

## Sources

| No. | Title | URL | Type | Opened |
|---|---|---|---|---|
| 1 | Marlin M0-M1 | https://marlinfw.org/docs/gcode/M000-M001.html | Official | Yes |
| 2 | Marlin M117 | https://marlinfw.org/docs/gcode/M117.html | Official | Yes |
| 3 | Marlin M150 | https://marlinfw.org/docs/gcode/M150.html | Official | Yes |
| 4 | Marlin M300 | https://marlinfw.org/docs/gcode/M300.html | Official | Yes |
| 5 | Marlin M226 | https://marlinfw.org/docs/gcode/M226.html | Official | Yes |
| 6 | Marlin M600 | https://marlinfw.org/docs/gcode/M600.html | Official | Yes |
| 7 | Marlin M18/M84, M400, G4 | https://marlinfw.org/docs/gcode/M018.html | Official | Yes |
| 8 | Marlin source code and settings | https://github.com/MarlinFirmware/Marlin | Repository | Yes |
| 9 | Marlin example settings, Ender-3 | https://github.com/MarlinFirmware/Configurations | Repository | Yes |
| 10 | Klipper commands | https://www.klipper3d.org/G-Codes.html | Official | Yes |
| 11 | Klipper settings | https://www.klipper3d.org/Config_Reference.html | Official | Yes |
| 12 | Klipper FAQ | https://www.klipper3d.org/FAQ.html | Official | Yes |
| 13 | Grbl commands | https://github.com/gnea/grbl/blob/master/doc/markdown/commands.md | Official | Yes |
| 14 | FluidNC source code | https://github.com/bdring/FluidNC | Repository | Yes |
| 15 | Opentrons Python reference | https://docs.opentrons.com/v2/new_protocol_api.html | Official | Yes |
| 16 | VIOX, IEC 60073 colour guide | https://viox.com/iec-60073-color-code-push-button-indicator/ | Seller summary | Yes |
| 17 | Industrial Monitor Direct, IEC and NFPA 79 | https://industrialmonitordirect.com/blogs/knowledgebase/industrial-pilot-light-color-coding-iec-nfpa-79-standards-reference | Seller summary | Yes |
| 18 | Velaction, Andon | http://www.velaction.com/lean-andon/ | Training firm | Yes |
| 19 | ABB, emergency stop block | https://help.plc.abb.com/sf_emergencystop.html | Official maker documentation | Yes |
| 20 | Cookidoo guided cooking tutorial | https://cookidoo.thermomix.com/foundation/tutorials/en-US/courses/how-to-cook/cook-thermomix | Official | Yes |
| 21 | Thermomix TM7 manual | https://assets.vorwerk.com/content/dam/general/zendesk-guide/manuals/tm7_2025-04/user%20manual_TM7_11012_V1.0_GB.pdf | Official | Yes |
| 22 | Botvinick and Bylsma 2005 | https://www.interruptions.net/literature/Botvinick-PB&R05.pdf | Paper | Yes |
| 23 | Altmann, Trafton and Hambrick 2014 | https://www.interruptions.net/literature/Altmann-JExpPsycholGen14.pdf | Paper | Yes |
| 24 | Klapperich, Uhde and Hassenzahl 2020 | https://arxiv.org/pdf/2009.13919 | Paper | Yes |
| 25 | Nanavati and others 2021 | https://hcrlab.cs.washington.edu/assets/pdfs/2021/nanavati2021modeling.pdf | Paper | Yes |
| 26 | Ray and others 2025 | https://arxiv.org/pdf/2501.06348v3 | Paper | Yes |
| 27 | FDA, storing food safely | https://www.fda.gov/consumers/consumer-updates/are-you-storing-food-safely | Official | Yes |
| 28 | US Dairy, milk sitting out | https://www.usdairy.com/news-articles/how-long-can-milk-sit-out | Industry body | Yes |
| 29 | Perrella 2017, milk cold-holding | https://www.torontomu.ca/content/dam/occupational-public-health/PosterPDFs/2017/2017-marissa-perrella-milk-temperature.pdf | Student research poster | Yes |
| 30 | Mirza 2018, Toronto coffee shops | https://www.torontomu.ca/content/dam/occupational-public-health/PosterPDFs/2018/2018-SundasMirza-MilkTempCoffeeShops.pdf | Student research poster | Yes |
| 31 | Partners Coffee, instant iced latte | https://partnerscoffee.com/blogs/education/instant-iced-latte | Retailer recipe | Yes |
| 32 | The Takeout, cold water and instant coffee | https://thetakeout.com/1880054/why-start-with-cold-water-instant-coffee | News | Yes |
| 33 | Solubility of the sugars | https://chestofbooks.com/food/science/Experimental-Cookery/The-Solubility-Of-The-Sugars.html | Textbook copy | Yes |
| 34 | Prices: SparkFun, Raspberry Pi, Adafruit, Pololu, Electrokit, 3DJake, Creality | Links in section 4 | Retailer | Yes |
| 35 | Prices: maker's SKR store, Ender-3 screens, ESP32 Feather | biqu.equipment, newegg.com, abra-electronics.com, adafruit.com | Retailer | Snippet only |

## Second-reader check

Checked 24 December 2026 by opening the cited pages, papers and source code again.

| Id | Verdict | What changed |
|---|---|---|
| human-help-1 | Confirmed | Nothing. 57 of 89, and 32 of 89 for the water tank, match the paper. |
| human-help-2 | Corrected | Added that M0 also works without a screen if `EMERGENCY_PARSER` is on. |
| human-help-3 | Confirmed | Source code read again, and the 2.1.3 release has the same defaults. Added `HOME_AFTER_DEACTIVATE`. Still not bench tested. |
| human-help-4 | Corrected | Added that M226 refuses home-switch pins, and that a closed switch does not identify the cup. |
| human-help-5 | Corrected | Error rates match. Added 26 sessions and the selective repeat sessions, and marked the design lesson as our inference. |
| human-help-6 | Confirmed | Nothing. |
| human-help-7 | Confirmed | Nothing. The paid standards are still unread. |
| human-help-8 | Corrected | The clause is about emergency stops. Its use for ordinary pauses is now marked as our extension. |
| human-help-9 | Corrected | Times and amounts match. Added that the recipe also says under a minute. The time-saving conclusion is our estimate. |
| human-help-10 | Confirmed | Added that manual brewing also caused more negative feelings. |
| human-help-11 | Corrected | Warming figures match. Added that a small flask was not tested, and gave the exact room temperatures. |
| human-help-12 | Confirmed | Nothing. US Dairy names milk; FDA gives the same rule for refrigerated food. |
| human-help-13 | Confirmed | Price and 11 January date seen again. The four drivers come from Marlin's board file, not the shop page. |
| human-help-14 | Corrected | Sums are right. Added the shield cost, missing items, and that Route B may cost about the same at the maker's own price. |
| human-help-15 | Corrected | $175 and in stock seen again, but the page data showed 1 unit left. Other brands were not compared. |
| human-help-16 | Confirmed | Arithmetic redone: 134.7 g and 23.3 g. Added that hot water is itself a human step. |
| human-help-17 | Confirmed | Added that the tutorial is for the TM6. |
| human-help-18 | Confirmed | Added that the pattern was uneven. |
