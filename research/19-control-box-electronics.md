# 19. The control box: motors, scale, screen, lights, button and a real stop

Checked 24 December 2026. Prices are US list prices before tax and shipping. Nothing here has been built or tested. A second reader checked it the same day; see the table at the end.

## Short answer

**Do not make one chip do everything. Use one touch-screen board as the brain and give each motor its own small controller.**

- **Brain:** Waveshare ESP32-S3-Touch-LCD-5B, $38.79. It has a 5-inch touch screen, a clock chip, screw terminals, two isolated inputs and two switched outputs. It runs from 7 to 36 V.
- **Motors:** two Pololu Tic T500 controllers with connectors already soldered, $34.95 each. Each makes its own motor pulses, reads its own limit switches and refuses to move after a power loss until told to.
- **Scale:** Adafruit NAU7802 board ($5.95) and 1 kg load cell ($3.95).
- **Stop:** a red button on a yellow-lidded box drops a relay that cuts 12 V to the motors only. The screen stays on. Releasing the button does nothing until a separate "motor power" button is pressed.
- **Finger protection:** a spring and switch in the presser tip, with a low motor current as backup. Do not rely on stall sensing.
- **Power:** one 12 V, 5 A (60 W) Class 2 adapter.
- **Cost:** $311 of priced parts, plus about $60 for wire, fuses and small items (my estimate). Call it **$370 before shipping**.

**Measure your pump before buying the press motor.** The 35 N finger limit used below only suits a gentle pump. File 14 found no published force for syrup, sauce or creamer pumps and uses 60 N as a working figure. A pump that needs more than about 28 N would trip the finger switch on ordinary presses.

It needs almost no soldering, but it does need Arduino code. I found no published project using exactly this set, so bench-test it first.

**This changes earlier advice in one place.** Files 05 and 06 lean towards a 2 mm-lead screw for the presser. For the finger-trap reasons below, I would use an **8 mm-lead** screw with the current turned down.

## What the evidence says

### 1. Comparing the options

| Option | Motors and scale together? | Main problem | Verdict |
|---|---|---|---|
| A. FluidNC plus second board | Motors yes. I found no load-cell driver in its [source tree](https://github.com/bdring/FluidNC) | Two programs on two boards must agree with each other | Good for drawing and cutting machines, awkward here |
| B1. ESPHome on one ESP32 | Has both parts, but weak motor timing | See below | Fine for screens and sensors, not for the presser |
| B2. ESP32 with custom code and plug-in drivers | Yes, using hardware-timed pulses | More wiring and more to get wrong | Cheapest capable option; second choice |
| **B3. ESP32 screen board plus motor controllers** | Yes, the jobs are separate | Costs about $70 for motor control | **Recommended** |
| C. Klipper on a Raspberry Pi | Yes, best proven load-cell support | Three layers of software; printer habits | Best if measuring force becomes the main goal |
| D. Marlin | I found no HX711, NAU7802 or load-cell file in its [source tree](https://github.com/MarlinFirmware/Marlin) | Would need custom firmware | No |
| E. Arduino with CNC shield | Possible with custom code | No screen or clock; loose stacked wiring | No |
| F. CocktailBerry on a Raspberry Pi | Scale yes, stepper basic | Built for pumps, see section 2 | Borrow ideas, or use later |

**Why ESPHome is risky for motors.** Its [A4988 driver code](https://github.com/esphome/esphome/blob/dev/esphome/components/a4988/a4988.cpp) makes at most one step each time the main program loop goes round. Anything slow in that loop, such as redrawing a screen, delays the step (my reading of the code; I did not measure it). Its own manual says most steppers cannot step properly [above 250 steps a second](https://esphome.io/components/stepper/).

**Custom code avoids this.** The [FastAccelStepper](https://github.com/gin66/FastAccelStepper) library uses the ESP32's timing hardware, up to 200,000 steps a second, with nothing to call from the main loop. The Tic moves the job off the chip altogether, at up to [50,000 steps a second](https://www.pololu.com/product/3134).

**Klipper is the serious alternative.** It reads HX711 and HX717 chips and can stop a homing move on force ([docs](https://www.klipper3d.org/Load_Cell.html)). But its force safety limit is described only for homing and probing moves, not every move. A Pi with 2 GB of memory now costs [$67.50 (Pi 4) or $77.50 (Pi 5)](https://www.omgubuntu.co.uk/2026/10/raspberry-pi-2gb-costs-how-much-now) after an October 2026 rise. Screen, motor board and scale are extra.

**Working open examples:**

- [OpenTrickler](https://github.com/eamars/OpenTrickler-RP2040-Controller) is the closest match I found, and was updated this week. It weighs out powder with two stepper motors, reads a scale, shows a screen, asks the person to remove the cup, and starts again when the cup is back. It runs on a Raspberry Pi Pico W or a Waveshare ESP32-S3-Pico. But it reads a finished lab balance, not a bare load cell.
- [Prusa's printer firmware](https://github.com/prusa3d/Prusa-Firmware-Buddy) has load-cell code beside its motor code.
- **Coffeebot is not a touch-screen example.** The [article](https://circuitdigest.com/news/coffeebot-turns-an-aeropress-into-a-one-button-coffee-machine-with-an-esp32-s3-and-esphome) mentions no screen. It uses an ESP32-S3 with ESPHome, two servos and a 12 V actuator, with no stepper motor or load cell. Its safety ideas are worth copying: a hardwired kill switch, a separate abort button, a fuse, outputs off at start-up, and time limits.

### 2. Can CocktailBerry press a pump a counted number of times?

**Yes, with a custom add-on, but not out of the box.**

- Its built-in stepper type turns millilitres into a run time, then into steps at one fixed speed ([code](https://github.com/AndreWohnsland/CocktailBerry/blob/master/src/machine/dispensers/stepper.py)). The delay setting works out to about 250 steps a second. I saw no ramp-up, limit switch or idea of a "press".
- A [custom dispenser](https://github.com/AndreWohnsland/CocktailBerry/blob/master/docs/hardware-extensions/dispensers.md) is one Python file. It would need: grams per press; the number of presses (amount divided by grams per press, rounded); a down-and-up move; a check of the top switch; and a progress report about every 0.1 s so that cancel works quickly.
- Moving between pumps needs a second add-on. The [carriage docs](https://github.com/AndreWohnsland/CocktailBerry/blob/master/docs/hardware-extensions/carriages.md) say no working driver ships with it.
- HX711 and NAU7802 scales are [built in](https://github.com/AndreWohnsland/CocktailBerry/blob/master/docs/hardware-extensions/scales.md).
- Its stop is software, so the relay circuit below is still needed.

It is well maintained (version 5.0.1, 12 December 2026). A Pi running it with the same two Tics on USB would be a sound version 2.

### 3. The stop circuit

**Cut the motor supply, not the whole box.** Smoothieware's [emergency-stop guide](https://smoothieware.github.io/Webif-pack/documentation/web/html/emergencystop.html) recommends a relay or contactor in the motor supply, with the button switching only the relay's coil. Normally closed contacts mean a broken wire also stops the machine. Logic power stays separate.

**Letting go of the button must not restart anything.** IEC 60204-1 says resetting the stop may only permit a restart, not cause one ([Pilz](https://www.pilz.com/en-INT/support/faq/standards/articles/180045), snippet only).

Three layers prevent self-restart:

1. The relay holds itself on through its own contact. A power cut or the stop button drops it, and it stays off until someone presses the motor-power button.
2. The Tic sees "low voltage" and releases the motor. In I²C mode it then blocks motion until it gets an "exit safe start" command, which Pololu says to send [only after a user action](https://www.pololu.com/docs/0J71/5.4).
3. The program always starts on an idle screen and must find zero again.

**Keep the Tics' brains awake.** Feed each Tic's USB socket with 5 V from a small 12 V-to-USB adapter. Pololu says USB [powers the logic when motor power is off](https://www.pololu.com/docs/0J71/5.8). Without this, two dead chips could drag down the data wires that the touch screen and scale also use (my judgement, not tested).

**Tick "Never sleep" on both Tics.** By default a Tic [goes to sleep](https://www.pololu.com/docs/0J71/6) when motor power is off and its USB connection is idle. A plain USB power adapter may look idle to it (my inference, not tested). A sleeping Tic may not answer the screen board.

**A second setting to change.** The Tic's default response to a lost connection is to slow down and hold. Pololu warns that this can allow an unexpected move afterwards. Choose "Halt and hold", which marks the position as unknown. Leave the 1-second command timeout on.

**Does the presser hold or drop?**

| Screw | Slope | When power is cut | Finger trapped underneath? |
|---|---|---|---|
| 2 mm lead | about 5° | Stays put | **Stays trapped** |
| 8 mm lead | about 20° | Can turn backwards. Heavy printer beds [drop](https://forum.duet3d.com/post/157377) | Pressure may partly ease, not guaranteed |

Slopes are my estimate for a 7 mm mean thread diameter. A screw maker's [worked example](https://roton.com/screw-university/screw-actions/screw-backdriving-efficiency) shows 8° locking itself and 20° not locking, with 52% back-drive efficiency.

An unpowered NEMA 17 still resists turning a little: [1.2 to 2.5 N·cm](https://people.ece.cornell.edu/land/courses/ece4760/FinalProjects/f2017/kmv48_rp625/kmv48_rp625/kmv48_rp625/NEMA17steppermotor.pdf) on one maker's range. On an 8 mm screw that holds back roughly 18 to 38 N (my estimate: 2π × torque ÷ (0.008 m × 0.52)). So:

- A light presser under about 1 kg (2.2 lb) should not fall. Test this with the power off.
- A trapped finger may still feel up to about 38 N. **Fit a hand knob on the motor's rear shaft** so anyone can wind it up without power. The listed motor has one.

### 4. Catching a stall or a finger at 30 to 50 N

| Method | Cost | Can it hold a 30 to 50 N limit? |
|---|---|---|
| Driver stall sensing | Free with some drivers | **No.** It needs tuning and shifts with motor temperature and current, and fails [below about 10 rpm](https://www.klipper3d.org/TMC_Drivers.html). The presser would run near 75 rpm, so drift is the real problem, not speed. The T500 does not list this feature |
| Low motor current | Free | Rough cap only. Useful backup on an 8 mm screw |
| **Spring and switch in the tip** | about $5 (my estimate) | **Yes, best fit.** The spring sets the force, not software |
| Load cell in the presser | about $10 (cell and amplifier) | Yes, and it gives a reading, but it needs fast sampling and good code |

**How the spring tip works.** The pusher sits on a spring already squeezed to about 35 N. Below that, it acts as a solid rod. Above it, the pusher slides back and opens a switch. Wire that switch to the Tic's "forward limit". The Tic then [stops abruptly and marks its position as unknown](https://www.pololu.com/docs/0J71/5.5), blocks only downward motion and [still allows upward motion](https://www.pololu.com/docs/0J71/4.14). The screen program is not involved in the stop. The program should then back off at least 10 mm and **find the top switch again before the next press**, because the position can no longer be trusted.

**Spring size** (my arithmetic). At 2 N per mm, 35 N needs the spring squeezed 17.5 mm before it starts. With 10 mm of slide it must take 27.5 mm in all, and it pushes back with 55 N at the end of that slide.

**Why it beats a load cell for safety** (my estimate). At 10 mm/s, a load cell read 10 times a second lets the presser travel 1 mm between readings. Against something stiff (say 50 N per mm) that adds 50 N. At 80 readings a second it adds about 6 N. A soft 2 N/mm spring adds only 2 N per mm of overtravel. Klipper's manual gives a real warning of the same kind: a 100 g setting [could peak at 350 g](https://www.klipper3d.org/Load_Cell.html).

**The motor can crush if left at full current.** Estimated push at 0.5 A is at most about 67 N on an 8 mm screw and 150 N on a 2 mm screw (0.44 N·m motor at 1.68 A, 65% and 37% efficiency). One real test points the same way: two motors on screws with 8 mm of travel per turn [lifted 22.5 lb at about 0.34 A each](https://gist.github.com/cellularmitosis/966fd8c61166506246e81d3ab78b9bdd), or 50 N per motor. That is why I prefer the 8 mm screw at about 0.5 A.

**It may also push too little.** A [maker's test](https://ooznest.co.uk/wp-content/uploads/2018/07/NEMA17-Linear-Actuator-Test-Data.pdf) of a similar motor and screw stalled at about 60 N with the driver at 1.25 A, moving at 33 mm/s. That is only about 19% efficiency (file 06). At that rate 0.5 A would give only about 20 N, which would neither press the pump nor trip the spring. So treat 0.5 A as a starting point with a range of roughly 20 to 67 N. Raise it one step at a time until the tip trips reliably. The Tic T500 has [fixed current steps](https://www.pololu.com/docs/0J71/6): 343, 495, 634, 762 and 880 mA are the useful ones.

### 5. Screen, lamps, button and box

- **Letter height.** One control-room guide sets [16 minutes of arc](https://arxiv.org/pdf/2312.12579) as the minimum, and a handbook gives 20 to 22 for assured reading (snippet only). At 2 m (6.6 ft) that is **9 mm at minimum and 12 to 13 mm (0.5 in) for comfort** (my arithmetic).
- **What fits.** A 5-inch screen is about 110 × 64 mm. At 12 mm letters it holds about **three lines of 12 characters** (my estimate). Use a short headline for across the room and small text for close up. It will need a large custom font.
- **Lamps.** Adafruit's [12 V tower light](https://www.adafruit.com/product/2993) is 340 mm tall with red, yellow and green sections and a buzzer. Each section switches to ground, which suits the screen board's outputs (up to [450 mA each](https://docs.waveshare.com/ESP32-S3-Touch-LCD-5)). Adafruit gives about 50 mA per section and says red and yellow cannot be lit together. The board has only two outputs, so red and the buzzer stay unconnected. No splash rating is given, so mount it up high. Always pair colour with words.
- **Continue button.** A 30 mm green button rated IP65 costs [$5.75](https://www.automationdirect.com/pn/GCX3102). Adafruit's 60 mm lit button ($5.95) is bigger, but its page says it is [not waterproof](https://www.adafruit.com/product/1192).
- **Box rating.** IP54 means splash resistant and IP65 means it resists low-pressure jets (snippet only). Aim for **IP65 parts and treat the finished box as splash-resistant only**, because every hole you cut lowers the rating. Keep it above counter level with cables entering from below. The bare screen board needs a clear cover or gasket.

### 6. Power and fuses

| Load | Estimate |
|---|---|
| Two motors, worst case at 1.5 A setting | 15 W (2 phases × 1.5² × 1.65 Ω, twice) |
| Screen board | 2.25 to 2.75 W ([5 V at 450 mA](https://docs.waveshare.com/ESP32-S3-Touch-LCD-5); the [circuit drawing](https://files.waveshare.com/wiki/ESP32-S3-Touch-LCD-5/ESP32-S3-Touch-LCD-5-Sch.pdf) says close to 550 mA) |
| Lamps, relay, sensors | 3 W allowance (lamps are about 0.6 W per lit section: 50 mA at 12 V) |
| **Total** | **about 21 W, or 1.7 A at 12 V** |

- A 12 V, 5 A supply is 60 W, inside the 100 VA and 60 V Class 2 cap in file 11, with plenty spare.
- Use **a 3 A fuse for the motor branch and a 2 A fuse for the screen branch** (my estimate).
- **"Class II" is not "Class 2".** Shops use Class II for double insulation. Look for "Class 2" or "LPS" on the label.
- I chose 12 V over 24 V because the adapter and lamps are easy to buy and the presser moves slowly.

## Numbers to design with

| What | Value | Range | Source |
|---|---|---|---|
| Press force wanted | 15 to 30 N, **gentle pumps only** | File 14's working figure is 60 N; lotion pumps measured 21 to 75 N | Files 06 and 14 |
| Spring tip trips at | 35 N | 33 to 40 N, check on a kitchen scale | My estimate |
| Presser speed | 10 mm/s | 5 to 15 | My estimate |
| Presser motor current | 0.5 A to start (the Tic sets 495 mA) | 0.35 to 0.88 A, tune until the tip trips | My estimate plus [one test](https://gist.github.com/cellularmitosis/966fd8c61166506246e81d3ab78b9bdd) |
| Tic T500 supply and current | 4.5 to 35 V, 1.5 A per phase | uncooled | [Pololu](https://www.pololu.com/product/3134) (one source) |
| Scale reading rate | 10 per second for weighing | 10 to 320 | [SparkFun library](https://github.com/sparkfun/SparkFun_Qwiic_Scale_NAU7802_Arduino_Library) and ESPHome code |
| Scale address | 0x2A, fixed | one per bus | [SparkFun](https://www.sparkfun.com/sparkfun-qwiic-scale-nau7802.html), [Adafruit](https://learn.adafruit.com/adafruit-nau7802-24-bit-adc-stemma-qt-qwiic) |
| Addresses already used by the screen board | 0x20 to 0x27, 0x30 to 0x3F, 0x5D, and 0x51 (clock) | avoid | [Waveshare](https://docs.waveshare.com/ESP32-S3-Touch-LCD-5); its list omits the clock, which is in its [sample code](https://github.com/waveshareteam/ESP32-S3-Touch-LCD-5) |
| Tic address | 14 (0x0E) as delivered | set the second to 15 | [Pololu](https://www.pololu.com/docs/0J71/4.6) |
| Data wire speed | 100 kHz or less | Waveshare's samples use 400 kHz | [Pololu](https://www.pololu.com/docs/0J71/4.6) |
| Letter height at 2 m | 12 mm | 9 to 13 mm | My arithmetic |
| Presser weight, moving part | under 1 kg | must not fall unpowered | My estimate |

### Wiring in plain words

Unplug before touching any wire. Never unplug a motor from a live controller.

| Step | Connect |
|---|---|
| 1 | The 12 V adapter plugs into the box and splits into two fused branches: motors (3 A) and everything else (2 A). |
| 2 | **Motor branch:** fuse, then relay contact 1, then the power terminals of both Tics. |
| 3 | **Stop loop**, fed from the other branch: 12 V goes through the red stop button (normally closed), then the yellow motor-power button (normally open), then the relay coil to ground. Relay contact 2 sits in parallel with the yellow button, so the relay holds itself on. Put a diode across the coil, with its stripe towards +12 V. This relay has a manual test button that can close the contacts by hand and defeat the stop, so keep it inside the closed box. |
| 4 | **Screen board:** 12 V to its 7 to 36 V terminal. The 12 V-to-USB adapter shares this branch and feeds both Tics' USB sockets. |
| 5 | **Data:** four wires from the screen board (3.3 V, ground, SDA, SCL) to the scale board. Take ground, SDA and SCL, but not 3.3 V, on to both Tics. Keep these short. Give the second Tic a different address. In the Tic software, turn off its own pull-ups on SCL and SDA; the screen board already has them. Set the data speed to 100 kHz. |
| 6 | **Presser Tic:** motor to its four terminals. Top switch to TX as the reverse limit. Spring-tip switch to RX as the forward limit. Use normally closed contacts, wired from the pin to ground, and tick "Active high" for both pins. Then a broken wire also stops the motor. Needs Tic firmware 1.06 or later. |
| 7 | **Second Tic:** motor, plus home and end switches on TX and RX. Enter 350 mA, that motor's limit; the Tic will use its 343 mA step. |
| 8 | **Load cell:** four wires to the scale board's screw terminals. |
| 9 | **Lamps:** brown to 12 V, yellow to output 0, green to output 1. |
| 10 | **Inputs:** join the board's DI_COM terminal to ground. Wire the continue button between 12 V (screen branch) and input 0. Wire input 1 to the motor supply after the relay, so the screen can say "motor power is off". Do not leave DI_COM empty: that mode is for plain switches only, and input 1 carries 12 V. |
| 11 | Fit the coin cell (the holder takes a **CR927**, an unusual size) so the clock survives a power cut. If the clock is ever wrong, the program should treat all opened food as expired. |

### Parts and prices (24 December 2026)

| Part | Shop | Price | Stock |
|---|---|---|---|
| [5-inch screen board, 5B](https://www.waveshare.com/esp32-s3-touch-lcd-5.htm?sku=28151) | Waveshare | $38.79 | Not shown |
| [Tic T500, soldered](https://www.pololu.com/product/3134) × 2 | Pololu | $69.90 | "Rationed", backorder allowed |
| [Press motor, 8 mm lead, 200 mm screw, rear shaft](https://oyostepper.com/goods-625-Nema-17-Dual-Shaft-External-Linear-Stepper-Motor-48mm-Stack-168A-Lead-8mm031496-Length-200mm-Rear-Shaft-Length-13mm.html) | OYO Stepper | $56.41 | Not shown. The drawing shows a flanged nut, but the page does not say it is included. Ask first |
| [Second motor, NEMA 17](https://www.adafruit.com/product/324) | Adafruit | $14.00 | In stock |
| [NAU7802 scale board](https://www.adafruit.com/product/4538) | Adafruit | $5.95 | In stock |
| [1 kg load cell](https://www.adafruit.com/product/4540) | Adafruit | $3.95 | In stock |
| [Roller switch](https://www.pololu.com/product/1404) × 4 | Pololu | $10.04 | Backorder allowed |
| [Tower light](https://www.adafruit.com/product/2993) | Adafruit | $27.50 | 57 |
| [Green continue button](https://www.automationdirect.com/pn/GCX3102) | AutomationDirect | $5.75 | 972 |
| [Red stop button, IP65](https://www.automationdirect.com/pn/GCX3131) | AutomationDirect | $12.00 | 574 |
| [Yellow-lid button box](https://www.automationdirect.com/pn/SA101SL) | AutomationDirect | $9.50 | 214 |
| [Yellow motor-power button](https://www.automationdirect.com/pn/GCX3103) | AutomationDirect | $5.75 | 133 |
| [12 V relay](https://www.automationdirect.com/pn/782-2C-12D) and [socket](https://www.automationdirect.com/pn/782-2C-SKT) | AutomationDirect | $12.50 | 441; 1,956 |
| [12 V 5 A adapter, sold as UL, Class 2](https://www.bestledstrip.com/12-vdc-5amp-desktop-power-adapter-for-led-strip-light/) | Best LED Strip | $17.50 | Not shown |
| [Barrel jack to screw terminals](https://www.adafruit.com/product/368) | Adafruit | $2.00 | Out of stock; DigiKey also lists it |
| [Weatherproof box, IP66, 125 × 175 × 75 mm](https://www.adafruit.com/product/905) | Adafruit | $19.95 | 11 |
| **Priced parts** | | **$311.49** | |
| Fuses, holders, wire, lever connectors, cable glands, spring, diode, coin cell, knob, 12 V-to-USB adapter and cables | any | $60 | My estimate, not priced |
| **Total** | | **about $370** | |

**The box is probably too small. Do not buy it until you have laid the parts out.** The screen board alone is 127.7 × 87.5 mm (shop page; the documents page says 112.4 × 75.1 mm, so measure yours). The relay in its socket stands about 67 mm tall ([29.2](https://cdn.automationdirect.com/static/drawings/782-2C-SKT.pdf) + [37.8 mm](https://cdn.automationdirect.com/static/drawings/782-2C-12D.pdf)) inside a box 70 mm deep, so it cannot stand behind the screen. Each button reaches [45 mm](https://cdn.automationdirect.com/static/drawings/GCX3102.pdf) behind the panel. A larger box is safer (my judgement).

These parts come from six shops, so shipping will be a real extra cost.

**Cheaper:** replace the Tics with plug-in drivers and FastAccelStepper. That saves perhaps $50 (my estimate) but adds wiring, soldering risk and code.

### Skills needed, honestly

- **Easy to learn:** screw terminals, crimping, using a multimeter, loading Arduino libraries, calibrating the scale.
- **Harder:** the self-holding relay loop, laying out a readable screen in code, and writing a program that moves step by step without freezing.
- **Get help with:** checking the stop circuit before first power-up. Ask someone with electronics experience.
- **Soldering:** almost none; most parts use terminals or plugs. The roller switches and diode may need a joint or push-on connectors.

Build in this order: stop circuit with a lamp in place of the motors; one Tic from its free desktop software over USB; scale; screen; then all together.

## Evidence against

- **Simpler could be better.** Coffeebot makes coffee with timers, no scale and no screen in the write-up. A version 0 with one motor would teach more per dollar.
- **The exact combination is unproven.** Two Tics, a scale and a touch panel share one data bus. Motor noise or long wires could cause dropouts. Fallback: control the Tics by serial.
- **The Tics are "rationed".** Pololu's own lead-screw motors showed as out of stock, so supply is not certain.
- **8 mm screws have a real downside.** A heavy presser could fall. EU machine rules in file 11 say parts must not fall. This works only if the moving part is light.
- **The stop is not certified.** It has one relay, and a welded contact would go unnoticed. That is reasonable for a low-force hobby machine at home, not for the drive-up version.
- **The adapter's Class 2 claim comes from the seller.** Pololu's [$40.33 adapter](https://www.pololu.com/product/1468) links to a UL file for Class 2 units, but it is being phased out.

## What this means for the project

1. **Build this box as a separate first milestone.** Success means: the stop works 20 times out of 20, a pulled plug never causes movement, and the tip trips at 35 N on a kitchen scale.
2. **Design the presser around the spring tip from the start.** Leave about 10 mm of slide in the pusher. First measure the real pump on a kitchen scale. If it needs more than about 28 N, 35 N is the wrong limit: pick a gentler pump or use a guard that keeps fingers out.
3. **Use the 8 mm screw, low current, a light carriage and a hand knob.** If tests show it sags, use a 2 mm screw, but then the knob and automatic back-off become essential.
4. **Do not use ESPHome, FluidNC or Marlin for the presser.** Read OpenTrickler's code for the weigh, prompt and continue pattern.
5. **For the industrial version, start again.** Use a certified safety relay and an industrial controller.

## Gaps

- No measured force data for a spring-and-switch tip on a pump presser. The 35 N setting is a design choice to be tested.
- No tested example of two Tics, a NAU7802 and this Waveshare board together.
- ~~No published current for the tower light.~~ Closed by the second reader: Adafruit says about 50 mA per section, well below 450 mA.
- Mostly closed by the second reader: Pololu says the Tic can [connect directly to 3.3 V boards](https://www.pololu.com/docs/0J71/4.6), and its 5 V pull-ups can be turned off. Still untested: the Tic pauses the shared data wires for up to 1.5 ms at a time, which could make the touch screen feel slow.
- DC contact ratings for the stop button and relay were not on the pages I opened. The stop button carries only the coil current, and the relay is listed as 15 A without a DC figure.
- Pololu says [any control pin can be a limit switch](https://www.pololu.com/docs/0J71/4.14), and I²C uses only SCL and SDA, so both should work at once. No page shows that exact pairing. Check it in the free software first.
- Whether a Tic fed by a plain USB adapter sleeps when motor power is off. Turn on "Never sleep" and test it.
- The relay's coil current and 12 V DC contact rating are still not found. The motor current is under 2 A.
- DigiKey pages could not be opened, and I did not check Amazon prices.
- Mug and container switches would need an extra input board. Many common ones use addresses 0x20 to 0x27, which clash with the screen board.

## Sources

| # | Source | Type | Opened? |
|---|---|---|---|
| 1 | [Klipper load cell](https://www.klipper3d.org/Load_Cell.html); [TMC drivers](https://www.klipper3d.org/TMC_Drivers.html) | Official docs | Yes |
| 2 | [Coffeebot, CircuitDigest, 12 Dec 2026](https://circuitdigest.com/news/coffeebot-turns-an-aeropress-into-a-one-button-coffee-machine-with-an-esp32-s3-and-esphome) | News | Yes; maker's own site did not load |
| 3 | [CocktailBerry](https://github.com/AndreWohnsland/CocktailBerry) dispenser, scale, carriage docs and stepper code | Repo | Yes |
| 4 | [FluidNC](https://github.com/bdring/FluidNC); [Marlin](https://github.com/MarlinFirmware/Marlin) | Repo file lists | Yes; FluidNC wiki did not load |
| 5 | ESPHome [stepper](https://esphome.io/components/stepper/), [HX711](https://esphome.io/components/sensor/hx711/), [A4988 code](https://github.com/esphome/esphome/blob/dev/esphome/components/a4988/a4988.cpp) | Official | Yes |
| 6 | [FastAccelStepper](https://github.com/gin66/FastAccelStepper) | Repo | Yes |
| 7 | [OpenTrickler controller](https://github.com/eamars/OpenTrickler-RP2040-Controller) | Repo | Yes |
| 8 | [Prusa firmware](https://github.com/prusa3d/Prusa-Firmware-Buddy) | Repo file list | Yes |
| 9 | Pololu Tic guide: [errors](https://www.pololu.com/docs/0J71/5.4), [limits](https://www.pololu.com/docs/0J71/4.14), [homing](https://www.pololu.com/docs/0J71/5.6), [pins](https://www.pololu.com/docs/0J71/5.5), [5 V](https://www.pololu.com/docs/0J71/5.8) | Manufacturer | Yes |
| 10 | [Waveshare docs](https://docs.waveshare.com/ESP32-S3-Touch-LCD-5) and [shop page](https://www.waveshare.com/esp32-s3-touch-lcd-5.htm?sku=28151) | Manufacturer | Yes |
| 11 | [Smoothieware emergency stop](https://smoothieware.github.io/Webif-pack/documentation/web/html/emergencystop.html) | Project docs | Yes |
| 12 | [Pilz on stop reset](https://www.pilz.com/en-INT/support/faq/standards/articles/180045) | Safety maker | No, snippet |
| 13 | [Roton back-driving](https://roton.com/screw-university/screw-actions/screw-backdriving-efficiency) | Screw maker | Yes |
| 14 | [Duet forum on dropping beds](https://forum.duet3d.com/post/157377) | Forum | Yes |
| 15 | [NEMA 17 sheet with detent torque](https://people.ece.cornell.edu/land/courses/ece4760/FinalProjects/f2017/kmv48_rp625/kmv48_rp625/kmv48_rp625/NEMA17steppermotor.pdf) | Maker's data sheet | Yes |
| 16 | [Ender 3 lift test](https://gist.github.com/cellularmitosis/966fd8c61166506246e81d3ab78b9bdd) | One hobbyist | Yes |
| 17 | [Control system style guide](https://arxiv.org/pdf/2312.12579) | Technical guide | Yes |
| 18 | [Raspberry Pi prices, Oct 2026](https://www.omgubuntu.co.uk/2026/10/raspberry-pi-2gb-costs-how-much-now) | News | Yes |
| 19 | [IP rating explainer](https://www.essentracomponents.com/en-us/news/product-resources/locks-and-latches-ip-and-nema-ratings) | Manufacturer | No, snippet |
| 20 | Shop pages in the parts table | Retail | Yes |

## Second-reader check

Checked 24 December 2026 by reopening the cited pages, the full Pololu Tic guide, Waveshare's circuit drawing and sample code, and the makers' drawings. The overall plan holds. The main risks are the 35 N limit, the Tic settings and the box size.

| Claim | Verdict | What changed |
|---|---|---|
| The presser needs only 15 to 30 N, so a 35 N trip works | Contradicted by file 14 | Now marked as suitable for gentle pumps only. File 14 uses 60 N and warns some pumps go higher. |
| 0.5 A pushes about 67 N on the 8 mm screw | Corrected | Arithmetic is right, but it is the best case. A maker's test implies as little as 20 N. Range and current steps added. |
| Feeding USB power keeps the Tics awake when motor power is off | Corrected | USB does power them, but the default setting lets them sleep. "Never sleep" added. The effect with a plain adapter is untested. |
| The finger switch stops the motor and the program then backs off | Corrected | The stop is confirmed. The Tic also marks its position unknown, so it must find the top again. Citation moved to the right page. |
| Continue button to input 0, motor supply to input 1 | Corrected | Both share one common terminal, which must go to ground for this wiring. The first version did not say so. |
| Switches on TX and RX, normally closed | Corrected | Right pins. Added the "Active high" setting and the firmware version. |
| Used addresses are 0x20 to 0x27, 0x30 to 0x3F and 0x5D | Corrected | Matches Waveshare's list, but the clock at 0x51 was missing. No clash with the scale (0x2A) or Tics (14 and 15). |
| The 5 V and 3.3 V data wires may not match | Corrected | Pololu supports a direct connection to 3.3 V boards. Added: turn off the Tic's pull-ups and run at 100 kHz. |
| No published current for the tower light | Contradicted | The cited page says about 50 mA per section. It also says red and yellow cannot be lit together. |
| The parts fit the 125 × 175 × 75 mm box, tightly | Unsupported | The relay in its socket is about 67 mm tall in a 70 mm space. Now a warning not to buy yet. |
| Screen board uses 2.25 W | Corrected | The circuit drawing says nearer 2.75 W. The total stays near 1.7 A. |
| Screen board is $38.79, 7 to 36 V, with two 450 mA outputs | Confirmed | None. The page also shows a $39.99 list price, with $38.79 for 1 to 9 units. |
| Tic T500 is $34.95, 4.5 to 35 V, 1.5 A, "rationed" | Confirmed | None. |
| Parts add up to $311.49 | Confirmed | The sum is right, and every price I reopened matched. The $60 for small parts is still a guess. |
| Button, stop button, box and relay work together | Confirmed | All use 22 mm holes. The stop has one normally closed contact and the others one normally open. Added a warning about the relay's test button. |
| Cutting power leaves 18 to 38 N of holding force | Confirmed as an estimate | The 1.2 to 2.5 N·cm figures and arithmetic are right, but they come from another maker's motors. |
| A 12 V, 5 A Class 2 adapter is enough | Confirmed | The seller states UL and Class 2. I did not find an independent listing. |
| Pi prices, CocktailBerry 5.0.1, Coffeebot parts, Klipper limits, ESPHome step limit | Confirmed | None. |
| Resetting a stop must not restart the machine (Pilz) | Could not check | The page refused to load. It stays "snippet only". |
| Smallest readable letter is 16 minutes of arc | Could not check | The document would not open as text. The arithmetic (9.3 mm at 2 m) is right. |
