# 18. Can a home 3D printer be the first test robot?

Checked 24 December 2026. Nothing here has been built or tested by the author of these notes. "Snippet only" means I saw the fact in a search result but could not open the page. "My estimate" means my own arithmetic or judgement.

## Short answer

**Yes, for short bottles and gentle pumps, and only after a 30-minute test on a kitchen scale.**

- **Printer: Elegoo Neptune 4 Pro.** A price tracker showed it at $239 and in stock at Elegoo's US store on 24 December 2026 [1]. MatterHackers listed it as unavailable [27], and Elegoo's shop would not load, so check stock before paying. It has 265 mm of height, two vertical motors with a screw each [2][27], and settings you can edit as plain text.
- **Maximum pump force to attempt: 20 N (about 2 kg, 4.5 lb).** Try 30 N on the scale only, never on a bottle. I still found no measured downward force for any of the printers asked about.
- **What gives first is probably not the motor.** The likely failures are the crossbar lifting, the head twisting, or the bed sinking.
- **The homing problem has a free fix.** Let the printer find zero on an empty bed **with its steel print sheet on**, rise to the top, and stop. Then the person puts the bottles in and presses continue. That is the project's pause-and-continue idea, used on day one.
- **Cheaper choice: Creality Ender-3 V3 SE, $169, in stock** [3][4]. It has a documented weakness for this job: one of its two screws can lift 5 to 10 mm out of its seat [5].

### Five-step conversion

1. **Print first.** Use it as a normal printer to make the bottle holders and a clip-on presser. Save a copy of its settings file.
2. **Weigh the push.** Home the cold printer first, with the bed empty, the steel sheet on and the presser off. Rise to the top. Only then fit the presser and put the kitchen scale on the bed. Move down until it nearly touches, then step down 0.5 mm at a time to 5, 10, 15, then 20 N (0.5, 1, 1.5, 2 kg). Watch both ends of the crossbar with a ruler. Stop if either end rises 1 mm, if anything clicks, or if zero has moved afterwards.
3. **Change the start-up.** Home with the bed empty and the steel sheet on, rise to 255 mm, then pause. The Neptune's bed sensor only sees metal. With the sheet missing or a plastic tray in the way, the head can drive into the bed [26].
4. **Then load.** During that pause, clamp a tray to the bed, stand the bottles in it and fit the presser. Send no front-to-back moves after this. Take everything off before homing again.
5. **Run one pump, then two around one mug.** Press 50 times and log grams each time.

## What the evidence says

### 1. How hard can one push?

No measured figure turned up for an Ender 3, V3 SE, Bambu, Prusa or Sovol. Several searches found only nearby evidence:

| Evidence | Figure | How good is it? |
|---|---|---|
| Klipper's manual, on pushing a printer head onto a scale | says most printers should tolerate at least 1 kg (10 N) | Official, but advice, not a test [6] |
| Klipper's default safety cut-out for a force-sensing head | 2 kg (20 N) | Official. Set to protect the head [6] |
| A V3 SE owner's working settings | same 2 kg cut-out | One owner [7] |
| Shapeoko 3 router pushed onto a shipping scale | motor skipped near 27 lb (12 kg, 120 N) | Snippet only; a stiffer machine, not a printer [8] |
| LulzBot Mini factory check | about 15 N to start the axis moving down, 55 N up | Snippet only; this is friction, not push [9] |
| Ender 3 with a second motor, lifting | 22.5 lb (100 N) at 0.34 A per motor | One owner; lifting, not pushing [10] |

So the motors look strong enough. The 20 N limit comes from the first three rows, which protect the head and frame. It is a cautious starting point, not a proven ceiling. File 06 planned on 30 N; I would lower that until the scale test is done.

### 2. What gives first?

When the head pushes down, the bottle pushes the crossbar up. At first the crossbar's own weight absorbs this. After that, the screws and nuts must hold it down.

- **Screw lifting out.** On the Creality V3 KE and SE, the screw without a motor sits in its bearing with nothing clamping it. Owners report 5 to 10 mm of lift. Fixes that worked: a printed bracket over the screw's collar, or reseating the top coupling [5].
- **Bent parts.** One V3 SE drove its head into the bed and kept pushing. The owner reported a twisted crossbar, a cracked nozzle and a broken fan [11].
- **Head twisting on its rail.** Another V3 SE owner's motor ground against a hard surface. A reply blamed similar trouble on loose bearings that let the head shift [12].
- **Coupling separating.** One aftermarket coupling is sold as coming apart in a crash on purpose [13]. Avoid that type here.
- **Slack in the nuts.** A third-party guide to the Neptune 4 says the screw-nut bolts should stay slightly loose, because tightening them fully jams the axis [26]. So expect a small upward jump before the push takes hold.
- **Bed sinking.** Push near the middle, never on a corner (my judgement).

I found no owner report of a Neptune 4 Pro used as a press. Two motors should hold both screws better than one motor and a belt, but that is my inference.

### 3. Which printer?

| Printer | Price and stock | Height | Custom moves and homing | Verdict |
|---|---|---|---|---|
| **Elegoo Neptune 4 Pro** | $239, in stock per tracker, 24 Dec [1]; unavailable at MatterHackers, undated [27] | 265 mm [2][27] | Runs Klipper. An owner's copy of the factory file shows editable homing and low-level moves already switched on [14] | **Best fit** |
| Creality Ender-3 V3 SE | $169, in stock [3]; a sale price, was $199. The store estimates **shipping**, not delivery, on 24 to 26 Dec [4] | 250 mm [15] | Creality publishes the firmware [16]. Changing homing means rebuilding it, or adding a small computer for Klipper | Budget choice, with a screw bracket |
| Bambu Lab A1 | $259, in stock, 24 Dec [17] | not checked | Pausing works, but owners say many commands are undocumented (snippet only) | Good printer, awkward robot |
| Sovol SV06 Plus ACE | $299 to $349 (snippets only; $299 was a launch sale, and the maker's page showed $329). Stock not confirmed: snippets conflict | 350 mm (snippet); one of Sovol's files allows 352, but the one in its FactoryConfig folder says 252 and looks like the smaller SV06 ACE [18] | Open files, two vertical motors, finer screws, a force sensor in the head [18] | **Best on paper. Buy if it returns** |
| Elegoo Neptune 4 Plus | $279 in an undated listing (snippet only) | 385 mm (snippet only) | Klipper | Check stock; solves the height problem |

Elegoo's and Sovol's own shops refused my page requests, so confirm stock before paying. The Neptune 4 Pro has no Wi-Fi [26]: you need a network cable from the printer to your router to edit its settings and see the Continue button. Its two vertical motors share one driver in the factory file [14], so the printer cannot correct one side on its own. The factory file for the Neptune came from an owner's repository and may differ from what ships today. Once it works, do not press the update button in its web page: the same third-party guide says that can wipe Elegoo's settings [26].

### 4. Running it cold and safely

- **Cold moves are fine.** Klipper only blocks the plastic feeder below a set temperature, 170 °C by default [19]. Sideways and vertical moves are not blocked. Send no heating commands and no E moves.
- **Leave the hot end in place and plugged in.** Clip the presser to the metal carriage, with its foot about 25 mm below the nozzle, so the push bypasses the nozzle. Unplugging the temperature sensor is likely to trigger a fault (my judgement).
- **The clip-on presser must be off during homing**, because it hangs below the nozzle and the bed sensor. HistoEnder users also take fittings off before homing (file 06).
- **Two traps in the Neptune's factory file** [14]. At power-up it tells itself the head is at X110, Y110, Z0, wherever it really is, so its limits mean nothing until it homes. Its normal PAUSE command also moves the plastic feeder, which should fail when cold. Use `BASE_PAUSE` and `BASE_RESUME` instead. For the same reason, continue from the web page, not from the printer's own touchscreen, which probably calls the normal versions (my inference).
- **Always start with `G28`.** Because of that false position, a move sent straight after power-up or after the motors are switched off can drive the head into the top or the bed without an error. Never run `PRESS` on its own.
- **Use the power switch to abort with bottles on the bed.** The normal cancel command is written to slide the bed as well [14].

**Neptune (Klipper), no wiring changes.** Add these to the settings file. Coordinates are examples.

**Work out LOW before you press anything.** LOW is the nozzle height at the bottom of the press:

> LOW = height of the unpressed pump top + 25 mm presser − pump stroke

For a 220 mm pump top and a 17 mm stroke, LOW = 228. Start 10 mm higher and creep down 1 mm at a time. Too low a number rams the pump against its hard stop, and nothing in this code will notice.

```
[respond]

[gcode_macro ASK]
gcode:
  M117 {params.MSG}
  RESPOND TYPE=command MSG="action:prompt_begin Your turn"
  RESPOND TYPE=command MSG="action:prompt_text {params.MSG}"
  RESPOND TYPE=command MSG="action:prompt_button Continue|GO|primary"
  RESPOND TYPE=command MSG="action:prompt_show"
  BASE_PAUSE

[gcode_macro GO]
gcode:
  RESPOND TYPE=command MSG="action:prompt_end"
  BASE_RESUME

[gcode_macro PRESS]
gcode:
  {% set x = params.X|float %}
  {% set low = params.LOW|float %}
  {% if low < 205 %}   ; a last-resort floor, NOT a safe value
    { action_raise_error("Too low") }
  {% endif %}
  G90
  G0 Z255 F900        ; rise first
  G0 X{x} F6000       ; then travel
  G1 Z{low} F600      ; press at 10 mm/s
  G4 P500             ; hold 0.5 s
  G0 Z255 F900        ; release
```

The recipe file:

```
G28                    ; bed EMPTY, steel sheet ON, presser OFF
G90
G0 Z255 F900
G0 Y110 F3000          ; bed stays here from now on
ASK MSG="Fit presser, bottles and mug"
PRESS X=40 LOW=228     ; example: 220 mm pump top, 17 mm stroke
ASK MSG="Read the scale, then continue"
```

**Later upgrade: zero at the top.** Fit a switch at the top of the frame. The factory file's own notes mention pin PB12 for a top switch [14]; check the board before wiring.

```
[stepper_z]            ; change these lines only
endstop_pin: ^PB12
position_endstop: 265
position_max: 265
position_min: 150      ; soft floor
homing_positive_dir: true

[homing_override]      ; delete [safe_z_home]; Klipper refuses both
axes: xyz
gcode:
  G28 Z                ; up first
  G28 X Y
```

The `^PB12` line expects a switch that opens when pressed; the factory notes say to add `!` for the other type [14]. With these numbers the printer searches only about 170 mm upward, so raise the head by hand first if it is low. The last line, `G28 X Y`, slides the bed through its full travel, so still load bottles after homing.

Also delete the start-up block that fakes the position. This change stops normal printing, so keep the original file.

**Ender-3 V3 SE (Marlin), from the memory card:**

```
G28                ; bed EMPTY, presser OFF
M211 S1            ; soft limits on
G90
G0 Z240 F300
G0 Y110 F3000
M0                 ; load bottles, then press the knob
G0 X40 F3000
G1 Z213 F300       ; example: 205 mm pump top, 17 mm stroke; 5 mm/s is the factory limit
G4 P500
G0 Z240 F300
M0                 ; TAKE EVERYTHING OFF THE BED, then press the knob
```

**Danger at the end of the file.** Creality's published code finishes every memory-card job by moving the head to X0, sliding the bed to Y215 and switching the motors off. Choosing Stop on the screen also homes sideways and front-to-back first [16]. Either one moves a bed full of bottles. Clear the bed before the last knob press, and use the power switch, not Stop, in an emergency.

In Creality's published code, a knob press ends the `M0` wait, but the line that shows messages on the screen is switched off [16]. So it pauses silently. Put the words on a laptop or a card. The code also allows moves before homing, so never jog it after power-up with bottles in place.

### 5. Height and layout

My estimate for the Neptune: the code above travels at 255 mm. Less 25 mm for the presser and 10 mm clearance, that leaves **220 mm to the top of an unpressed pump**. (An earlier version said 230 mm, which left no gap at all when travelling at 255.) Less a 10 mm tray:

| Pump (sizes from file 14, scaled from photos) | Pump height above cap | Tallest bottle that fits |
|---|---|---|
| Monin 3 mL, 17 mm stroke | 56 mm | about 170 mm (6.7 in) |
| Monin 7.4 mL, 37 mm stroke | up to 87 mm | about 140 mm (5.5 in) |

Sum: 220 − 10 − pump height + 16 mm of neck inside the cap. Take 15 mm off for the V3 SE, which travels at 240 mm. A 750 mL Torani bottle is about 295 mm before its pump (snippet only; a second search found no figure), so **shop bottles do not fit; decant into short ones.**

Two 70 mm bottles beside an 80 mm mug need 220 mm of width, just inside the 225 mm bed. A 55 mm spout then lands about 20 mm inside the mug's rim (my estimate). A third station does not fit in that row.

**Bottles outside the frame:** beside it, no, because the head cannot pass the uprights. In front, only with an arm. At 100 mm out, 20 N puts 2 N·m of twist on the carriage (my estimate). Skip it. A board on the base in place of the bed would gain height, but the sensors and homing then need changing too.

### 6. Scale and pause

- **Start with no electronics.** A person reads a kitchen scale at each pause and types the number down.
- **Klipper can read a load cell in grams** and use it in a recipe [6]. Elegoo's published Klipper code includes the load-cell and HX711 (weighing chip) files [20]. I did not confirm they are on a shipped machine or find a spare pin.
- **Safer second step:** a separate small board that reads the scale and reports to a laptop.
- **The V3 SE has a weighing sensor under one bed corner**, but readings vary with position, and one owner found calibration needed about 2.7 kg [7]. Do not use it for doses.
- **On-screen prompts with buttons** are supported by Fluidd [21] and Mainsail 2.9.0 or later [22]. I did not confirm which version the Neptune ships with. `M117` is the fallback.

### 7. The two papers

- **OTTO (2020), read through Europe PMC** [23]. It is a purpose-built $1,500 machine, not a converted printer. A small motor with a built-in screw, 25.4 mm stroke, presses the pipette button. The head floats on springs, and a switch at the top detects an obstruction; the software then backs off and tells the user. It gives **no force figure**. Bent or badly seated tips caused failures, and long-term wear was untested. **Copy the spring-and-switch head.**
- **The 2026 RSC review: still not read.** The publisher refused every attempt and Europe PMC has no copy. A search summary says it sorts projects into three types: changing the extruder, swapping it for a tool, and stripping the printer for parts [24]. I cannot say whether it reports forces.

One drink example exists: DeBrew (2015) turned a delta printer into a pour-over robot [25]. It poured and did not press pumps.

### 8. Against a purpose-built two-axis rail

| | Printer | Two-axis rail |
|---|---|---|
| Cost | $239, or $169 | $80–150 motion parts (file 06) plus about $370 control box (file 19): **$450–520** |
| Time (my estimate) | 1 day, including printing parts | 3 to 6 days |
| Skills | edit a text file | wiring, squaring a frame, firmware |
| Force | 20 N until tested | aim for 60 N |
| Bottle height | about 140–170 mm | whatever you build |
| Afterwards | still a printer | is version 1's frame |

## Numbers to design with

| What | Value | Range | Source |
|---|---|---|---|
| Maximum pump force to attempt | 20 N | start at 5 N; 30 N scale test only | My judgement from [6][7]; no direct test |
| Neptune 4 Pro height | 265 mm | file allows 268 | [2][14][27] |
| Neptune vertical speed limit | 20 mm/s | press at 10 | [14], one source |
| V3 SE vertical speed limit | 5 mm/s | none | [16], one source |
| Time per press, 17 mm stroke, with 10 mm clearance | about 5 s on the Neptune | about 11 s on the V3 SE | My estimate from the code above: 27 mm down, 0.5 s hold, 27 mm up (Neptune 10 down, 15 up; V3 SE 5 mm/s). Sideways travel is extra |
| Top of unpressed pump | 220 mm or less | 205 mm on V3 SE | My estimate, for the travel heights in the code |
| LOW (nozzle height at full press) | pump top + 25 − stroke | 228 for a 220 mm top and 17 mm stroke | My estimate; measure your own pump |
| Ordinary 4 mL pump force | 21 N | 21 to 55 N | File 07 |

## Evidence against

- **The force limit sits right on the pump force.** The one ordinary pump with good data needs 21 N at 90% of its stroke, already above 20 N. No syrup pump has a published force (file 14). Press each pump on a kitchen scale by hand before buying more.
- **The wide button cap adds load.** File 17 estimates 23 to 26 N at the button for a 21 N pump. Go without the cap at first and press the pump head directly.
- **A stall is silent.** The printer will not know it lost position. Home again, bed empty, after any click.
- **It has no real emergency stop or finger guard.** Keep hands out while it moves, and a hand near the power switch. Do not leave it running alone. On the V3 SE, the screen's Stop also moves the bed [16].
- **Syrup and printers do not mix.** Keep a drip tray under everything, and do not print plastic around open drinks.
- **It may be a detour.** For two to four bottles, file 15 prefers a fixed motor per bottle, with nothing travelling.

## What this means for the project

**Buy the printer because you need one to make parts. Using it as a robot is then nearly free.**

This stage **can** prove:
- a map and fixed spots are enough, with no camera;
- the pause, message and continue loop;
- how even each press is, in grams;
- whether bottles returned by a person still line up.

It **cannot** prove:
- full-size bottles, strong pumps or milk handling;
- speed, months of wear, or unattended safety;
- that a robot beats a simple motor on each bottle.

**Better idea to consider:** treat this as a one-week test with a clear exit. If the scale test cannot reach 20 N with under 1 mm of lift, stop. Keep the printer for parts and go straight to one fixed motor per bottle (file 15).

## Gaps

- No measured downward force for any named printer. The kitchen-scale test would be new, useful data.
- The RSC review's full text.
- No example of a printer pressing drink pumps.
- Direct shop confirmation of Elegoo and Sovol stock.
- The code above has not been run. Try it with an empty bed first.

## Sources

"Yes" means I opened the page or file.

| # | Source | URL | Opened |
|---|---|---|---|
| 1 | Tinkersignal, Neptune 4 Pro price | https://www.tinkersignal.com/price-tracker/elegoo/neptune-4-pro/ | Yes |
| 2 | 3DJake, Neptune 4 Pro specs | https://www.3djake.com/elegoo/neptune-4-pro | Yes |
| 3 | Tinkersignal, V3 SE price | https://www.tinkersignal.com/price-tracker/creality/ender-3-v3-se/ | Yes |
| 4 | Creality store | https://store.creality.com/products/ender-3-v3-se-3d-printer | Yes |
| 5 | Creality forum, loose screw | https://forum.creality.com/t/loose-z-axis-lead-screw-on-non-motorized-side-v3-ke/12833 | Yes |
| 6 | Klipper load cell manual | https://www.klipper3d.org/Load_Cell.html | Yes, as the GitHub source file |
| 7 | V3 SE strain-gauge project | https://github.com/fedor655/ender3-v3se-straingauge-probe | Yes |
| 8 | Shapeoko forum scale test | https://forum.shapeoko.com/viewtopic.php?t=7446 | No, snippet |
| 9 | LulzBot axis test | https://download.lulzbot.com/Mini/2.0.0/production_docs/Adjustable_friction_z_bearing_test | No, unreadable; snippet |
| 10 | Ender 3 lifting test | https://gist.github.com/cellularmitosis/966fd8c61166506246e81d3ab78b9bdd | Yes |
| 11 | Creality forum, head into bed | https://forum.creality.com/t/printhead-slammed-into-printbed/30753 | Yes |
| 12 | Creality forum, axis does not stop | https://forum.creality.com/t/ender-3-v3-se-cr-touch-triggers-but-z-axis-does-not-stop/53841 | Yes |
| 13 | TH3D coupling | https://www.th3dstudio.com/?p=5546 | Yes |
| 14 | Neptune 4 Pro original settings, owner's copy | https://github.com/sharpmonk/Neptune4Pro | Yes |
| 15 | MatterHackers, V3 SE specs | https://www.matterhackers.com/store/l/creality-ender-3-v3-se-3d-printer/sk/M5EYNWU0 | Yes |
| 16 | Creality V3 SE firmware | https://github.com/CrealityOfficial/Ender-3V3-SE | Yes |
| 17 | Tinkersignal, Bambu A1 price | https://www.tinkersignal.com/price-tracker/bambu-lab/a1/ | Yes |
| 18 | Sovol SV06 Plus ACE files | https://github.com/Sovol3d/SV06-ACE-PLUS | Yes |
| 19 | Klipper settings reference | https://www.klipper3d.org/Config_Reference.html | Yes, in part |
| 20 | Elegoo Neptune 4 code | https://github.com/elegooofficial/Neptune4 | Yes |
| 21 | Fluidd macro prompts | https://github.com/fluidd-core/fluidd/blob/develop/docs/docs/features/macros.md | Yes |
| 22 | Mainsail macro prompts | https://docs.mainsail.xyz/features/macro-prompts/ | Yes |
| 23 | OTTO, Scientific Reports 2020 | https://www.ebi.ac.uk/europepmc/webservices/rest/PMC7424513/fullTextXML | Yes |
| 24 | Hacking 3D printers as laboratory robots, 2026 | https://pubs.rsc.org/en/content/articlelanding/2026/dd/d5dd00451a | No, refused; search summary |
| 25 | DeBrew, 3ders | https://www.3ders.org/articles/20150126-turn-your-3d-printer-into-a-coffee-brewing-robot.html | Yes |
| 26 | Printer-hub, Neptune 4 known issues (August 2026) | https://printer-hub.com/posts/elegoo-neptune-4-known-issues | Yes |
| 27 | MatterHackers, Neptune 4 Pro specs | https://www.matterhackers.com/store/l/elegoo-neptune-4-pro-3d-printer/sk/M5NCRLV1 | Yes, second reader |

Snippet-only facts and where they surfaced: Sovol and Amazon stock (https://www.sovol3d.com/products/sovol-sv06-plus-ace-3d-printer); Neptune 4 Plus price (https://us.elegoo.com/collections/neptune-series-fdm-printers) and height (https://3dprinting.com/products/elegoo-neptune-4-plus/); Bambu commands (https://forum.bambulab.com/t/bambu-lab-please-document-custom-gcode/9809); Torani bottle height (https://www.amazon.com/Torani-Cheesecake-Syrup-750-ml/dp/B000AXQHZ4). Klipper's refusal to combine the two homing sections is in its code (https://github.com/Klipper3d/klipper/blob/master/klippy/extras/safe_z_home.py).

Figures marked "file 06", "07", "14", "15", "17" and "19" come from the other notes in this folder and were not re-checked here.

## Second-reader check

Checked 24 December 2026 by opening the cited pages and the printers' published files. No code was run and nothing was tested on a printer.

| Claim | Verdict | What changed |
|---|---|---|
| Neptune 4 Pro is $239 and in stock | Confirmed on the tracker only | Elegoo's shop refused again. MatterHackers lists it as unavailable (undated). Warning added |
| Neptune 4 Pro: 265 mm, two vertical motors and screws | Confirmed, two shops | Added that both motors share one driver in the factory file |
| V3 SE: "delivery 24 to 26 Dec" | Corrected | The store says estimated **shipping**. $169 is a sale price, was $199 |
| Clamp the tray, then home | Contradicted | The bed sensor only sees metal. Steps reordered: home with the steel sheet on and the bed empty, then fit the tray |
| Example press to Z205 | Corrected | With the pump tops then listed, it would have gone about 33 mm (Neptune) or 18 mm (V3 SE) past the end of a 17 mm stroke. Now 228 (Neptune) and 213 (V3 SE), with a formula |
| Pump top at 230 mm (215 on V3 SE) | Corrected | Left no clearance at the code's own travel height. Now 220 and 205 mm; bottles about 170 and 140 mm |
| V3 SE program ends safely at `M0` | Contradicted | Creality's code then slides the bed to Y215 and cuts the motors. Stop homes first. Warnings added |
| 3.9 s per press | Corrected | Ignored the 10 mm clearance. About 5 s (Neptune) and 11 s (V3 SE) |
| Sovol factory file allows 352 mm | Corrected | One file says 352; the FactoryConfig one says 252 |
| Sovol is about $299 and out of stock | Could not check | Snippets show $299 to $349 and conflicting stock |
| Klipper: 1 kg should be tolerated; 2 kg default cut-out | Confirmed | None. Neither is a test of steady pushing |
| 20 N maximum pump force | Unsupported by any test | Kept as a cautious judgement. No measured figure found on a second search |
| V3 KE/SE screw lifts 5 to 10 mm | Confirmed | The figure is one KE owner's; two others report the same fault on an SE |
| Factory file: false start position, `BASE_PAUSE`, 20 mm/s, PB12 note | Confirmed | Added: always home first, avoid the touchscreen, switch type for PB12 |
| V3 SE: 5 mm/s limit, knob ends `M0`, screen message off | Confirmed in the published code | None. Shipped firmware may differ |
| Neptune conversion needs "no wiring changes" | Corrected | It has no Wi-Fi, so a network cable is needed |
| Bambu A1 is $259 and in stock | Confirmed on the tracker | None |
| OTTO: $1,500, 25.4 mm stroke, spring head, no force figure | Confirmed | None |

Not re-checked: the Shapeoko test (the forum refused the connection), the LulzBot figures, the RSC review, DeBrew, and the figures taken from other notes.
