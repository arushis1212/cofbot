# Which open-source, 3D-printable robot arms are worth borrowing from?

Checked 24 December 2026. "My estimate" marks my own arithmetic. "Snippet only" marks something seen in a search result but not on the opened page. GitHub's "open items" count includes pull requests as well as issues.

## Short answer

- **Do not copy a whole arm. Borrow parts of several.** The job is to swing to about five fixed spots and push straight down. That needs two motions, not six.
- **Best starting idea: the printed SCARA.** It swings flat and pushes down with a motor-driven screw. The swing motors do not have to fight the pushing force. How To Mechatronics' version is the clearest model ([build page](https://howtomechatronics.com/projects/scara-robot-how-to-build-your-own-arduino-based-robot/)).
- **SO-101 is the best arm to learn on, but too weak and springy for this push.** It is cheap, current, well supported and runs from plain Python. At 200 mm (8 in) out, its 7.4 V shoulder motor stalls at roughly 10 N (2.2 lbf), my estimate. The low end of the job is 15 N.
- **The thesis gets real support.** One SO-101 made 100 out of 100 scripted tool pick-ups at one known position, with no learned AI policy ([project](https://github.com/chaseab/so101-toolchanger)). The put-backs went 99 out of 100: a false temperature reading stopped one, and the run was resumed. But the builder's own analysis says simple "teach a pose, replay it" was not accurate enough. It needed position feedback from the motors and funnel-shaped guides ([design notes](https://github.com/chaseab/so101-toolchanger/blob/main/docs/DESIGN_v4.md)).
- **Licences matter if this is ever sold.** AR4, EEZYbotARM and Arctos have non-commercial terms. SO-101, Moveo, PAROL6, Faze4, Thor and OpenArm allow selling, some only if design changes are shared.

## What the evidence says

### 1. The field, checked on GitHub

| Arm | Stars | Last push | Open items | Hardware licence |
|---|---|---|---|---|
| [SO-100 / SO-101](https://github.com/TheRobotStudio/SO-ARM100) | 8,660 | 20 Nov 2026 | 99 (69 are issues) | Apache-2.0 |
| [SO-ARM102](https://github.com/roboninecom/SO-ARM102) (missed in the brief) | 459 | 22 Dec 2026 | 5 | CERN-OHL-P-2.0 |
| [Koch v1.1](https://github.com/jess-moss/koch-v1-1) | 738 | 17 Sep 2024 | 11 | Apache-2.0 |
| [Original Koch arm](https://github.com/AlexanderKoch-Koch/low_cost_robot) | 3,436 | 21 Sep 2024 | 24 | MIT |
| [PAROL6](https://github.com/Source-Robotics/PAROL6-Desktop-robot-arm) | 3,750 | 1 Dec 2026 | 0 | CERN-OHL-S-2.0 |
| [Faze4](https://github.com/Source-Robotics/Faze4-Robotic-arm) | 946 | 10 Nov 2026 | 0 | CERN-OHL-S-2.0 |
| [AR4](https://github.com/Annin-Robotics/ar4-hmi) | 55 (software repo) | 29 Nov 2026 | 0 | Custom, non-commercial |
| [Thor](https://github.com/AngelLM/Thor) | 1,697 | 9 May 2025 | 5 | CC BY-SA 4.0 |
| [BCN3D Moveo](https://github.com/BCN3D/BCN3D-Moveo) | 2,049 | 1 Mar 2022 | 48 | MIT |
| [OpenArm hardware](https://github.com/enactic/openarm_hardware) | 550 (main repo 3,801) | 9 Sep 2026 | 3 | CERN-OHL-S-2.0 |
| [MeArm](https://github.com/MeArm/MeArm) | 231 | 3 Jul 2026 | 1 | CC BY-SA 3.0 |
| [Community Robot Arm](https://github.com/20sffactory/community_robot_arm) (missed) | 217 | 26 May 2022 | 6 | CC BY 4.0 (firmware GPL-3.0) |
| [EvoArm](https://github.com/AliShug/EvoArm) (missed) | 170 | 10 Oct 2019 | not checked | CC BY-SA 3.0 named, but it links to CC BY 3.0 |
| [Arctos GUI](https://github.com/Arctos-Robotics/arctosgui) | 37 | 1 Mar 2025 | 1 | None stated in repo; see section 7 |
| [EEZYbotARM control software](https://github.com/meisben/easyEEZYbotARM) (third party) | 122 | 23 Oct 2023 | 1 | MIT (software only) |

How To Mechatronics' SCARA and PyBot publish through their own pages. I found no official GitHub repository for either.

### 2. What each arm can do

Most "repeatability" figures are makers' claims with no test method given. That matters more than the decimal places.

| Arm | Axes and motors | Reach | Payload | Repeatability, and who says so | Cost, print and bed | Straight-down press? |
|---|---|---|---|---|---|---|
| SO-101 | 5 + gripper, bus servos | 441 mm | 150 g | No official figure. 3.6 mm typical from the same side, 9.2 mm from any side (outside analysis of 280 arms) | $121.94 parts; 8 to 16 h (snippet only); 220 x 220 mm | Poor |
| SO-ARM102 | 5 + gripper, stronger servos | 483 mm | 300 g | About 0.1 mm (maker) | $388 for a pair; about 29.5 h for the working arm; 180 x 180 mm | Poor to fair |
| Koch | 5 to 6, Dynamixel servos | not found | not found | not found | $258 for one arm | Poor |
| PAROL6 | 6, steppers with metal gearboxes | 408 mm | 0.5 to 1 kg | 0.1 mm (maker) | Current price not found; split parts for small beds | Fair |
| AR4 MK5 | 6, closed-loop steppers, aluminium frame | 629 mm | 1.9 kg | 0.25 mm (seller page); 0.2 mm (another) | About $1,888 before covers; mostly not printed | Good, but overkill |
| Thor | 6, steppers | 625 mm tall | 750 g with gripper | not found | Under €350 (maker, undated) | Fair to poor |
| Moveo | 5, steppers | not found | not found | not found | not found | Unknown |
| Faze4 | 6, steppers, printed gearboxes | not stated | not stated | not stated | $1,000 to $1,500; about 961 parts; 250 x 210 x 200 mm | Overkill |
| Arctos | 6, steppers | 600 mm | 0.5 kg (2023) or 2 kg (seller) | not found | $452 kit without prints; 3 kg PLA; 200 x 200 mm | Unproven |
| OpenArm 2.0 | 7 per arm | not found | 4.1 kg for one minute | not found | $6,500 for two arms | Strong, wildly overkill |
| EEZYbotARM MK2 | 3 + gripper, hobby servos | not found | tiny; one coder advises about 5 g | not found | Three big hobby servos plus one small | Right shape, weak motors |
| How To Mechatronics SCARA | 4, NEMA 17 steppers | About 365 mm (228 + 136.5 mm links, read from [copies of his code](https://github.com/MemphisOmar/Scara-arm-with-GUI/blob/main/p3.ino)) | Author never tested it | not stated | About 120 h; fits an Ender 3 size bed | Good principle |
| PyBot SCARA | 3 + gripper, NEMA 17 | 240 mm | about 150 g | 0.4 mm in the spec, 0.2 mm in the text | not stated | Good principle |

Sources: [SO-ARM102 test page](https://github.com/roboninecom/SO-ARM102/blob/main/docs/specifications.md) for both SO arms; [280-arm analysis](https://github.com/TheRobotStudio/SO-ARM100/issues/181); [SO-101 parts list](https://github.com/TheRobotStudio/SO-ARM100); [SO-ARM102 print table](https://github.com/roboninecom/SO-ARM102/blob/main/docs/printing.md); [Koch parts](https://github.com/AlexanderKoch-Koch/low_cost_robot); [PAROL6 specifications](https://github.com/Source-Robotics/PAROL-docs/blob/main/docs/03-technical-data/specifications.md); AR4 from [Bots n' Beans](https://botsnbeans.com/build-a-bot/annin-ar4/) and [Anton Robots](https://antonrobots.com/annin-robotics-ar4-mk5/); [Thor](https://github.com/AngelLM/Thor); [Faze4](https://github.com/Source-Robotics/Faze4-Robotic-arm); Arctos from [Hackaday, 2023](https://hackaday.com/2023/05/08/arctos-robotics-build-a-robot-arm-out-of-3d-printer-spares), [RobotShop](https://www.robotshop.com/products/arctos-robotics-arctos-6-axis-diy-robotic-arm-hardware-v2-open-loop-kit-complete-non-printed-components-arduino-ros-ai-robotics-projects) and [The Bot Scout](https://www.thebotscout.com/buying-guide/3d-printed-robot-arm/); [OpenArm payload](https://docs.openarm.dev/hardware/openarm-2.0/general) and [price](https://github.com/enactic/openarm); [EEZYbotARM MK2 mirror](https://harktech.co.uk/m/thingiverse/1454048) and [software warning](https://github.com/meisben/easyEEZYbotARM); [How To Mechatronics](https://howtomechatronics.com/projects/scara-robot-how-to-build-your-own-arduino-based-robot/); [PyBot](https://hackaday.io/project/175419-pybot-scara-robotic-arm-3d-printed-python).

The EEZYbotARM figure is advice from the author of third-party control software, not a test.

Two research arms deserve a mention because someone did measure them:

- **Forte**, a printed six-axis arm: $212.40 each in a batch of 25, 467 mm reach, stable to 0.63 kg. A dial gauge showed 0.467 mm average deviation ([paper](https://arxiv.org/html/2507.15693v1)). I found no design files linked.
- **A printed SCARA** in PETG with two 100 mm links, tested with dial gauges 30 times at each of five points. The summary says 0.05 to 0.3 mm repeatability. The paper's own results table says 0.44 to 0.47 mm, because it adds a steady offset of about 0.2 mm to a scatter of about 0.25 mm. Allow about 0.5 mm. Its 4 mm-pitch screw has a calculated thrust of 37.7 N, but the paper's own formula and motor figure give a far higher number (about 500 N), and no push was measured. Treat it as unreliable. Its suction cup could not hold 5 N ([paper](https://www.mdpi.com/2571-5577/9/6/122)).
- **EduSCARA**, a printed SCARA driven by hobby servos, with open design files (CC BY 4.0). It costs about £112 and reaches 225 mm. The authors rate it at 100 g and ±3.5 mm repeatability, or ±5.5 mm when loaded. A force gauge needed about 12 N to pull its powered up-down axis out of place, and the authors say that is far beyond what the arm structure can safely support ([paper](https://pmc.ncbi.nlm.nih.gov/articles/PMC13014973/)). **The SCARA shape does not make an arm strong. The motors, rods and frame do.**

### 3. SO-101 in detail

**Motors.** Six Feetech STS3215 smart servos. The parts list gives 16.5 kg·cm of stall torque at 6 V for the normal version and 30 kg·cm for the 12 V version ([parts list](https://github.com/TheRobotStudio/SO-ARM100)). Stall torque is the point where the motor gives up. The continuous rating is far lower: 5 kg·cm for the 7.4 V version and 10 kg·cm for the 12 V version ([Waveshare](https://docs.waveshare.com/ST3215_Servo), [spec summary](https://actuatorlist.com/actuators/feetech-sts3215-c001)).

**Position sensing.** 4,096 steps per turn, or 0.088° each ([bench test](https://robonine.com/testing-of-feetech-sts3215-servomotor-backlash-repeatability-and-torque/)). That is fine. The looseness around it is the problem.

**Looseness.** The same bench test, on the 12 V version, measured about 0.87° of play against a 0.5° specification. It found ±0.17° repeatability on a 100 mm lever. Under load the servo sat 1.8° to 2.6° away from its target.

**Whole-arm accuracy.** The best figures come from an outside analysis of published recordings, not a bench test. Across 280 arms, the 95% sideways error had a median of 3.6 mm when targets were always approached from the same side. It was 9.2 mm when approached from any side ([issue 181](https://github.com/TheRobotStudio/SO-ARM100/issues/181)). It counts servo error only, so the real error at the tool is larger. The analysis was written by an AI agent for a small company, and nobody has checked it independently. **Always arriving from the same direction is a free improvement.**

**Sag.** Default control settings are deliberately soft. LeRobot writes a stiffness setting of 16 at every connection ([source code](https://github.com/huggingface/lerobot/blob/main/src/lerobot/robots/so_follower/config_so_follower.py)). On one real arm, asking the shoulder to rise 2° at that setting produced no movement. Raising the setting to 40 cut the leftover error from 2.6° to 0.7° ([test](https://github.com/machinekind/so-arm101/pull/47)). On the related SO-ARM102, tip sag at full stretch fell from about 50 mm to about 5 mm after tuning ([test page](https://github.com/roboninecom/SO-ARM102/blob/main/docs/specifications.md)).

**Heat and overload.** On the 12 V servo, a steady 15 kg·cm settled at 48 °C for over an hour. Continuous swinging reached 71 °C and overheated. Moving a 2 kg load on a 100 mm lever tripped protection after several cycles. In a separate stall test, a trip cut torque to about 20% ([bench test](https://robonine.com/testing-of-feetech-sts3215-servomotor-backlash-repeatability-and-torque/)). A LeRobot maintainer blamed one dead gripper servo on being overloaded too long ([issue 2819](https://github.com/huggingface/lerobot/issues/2819)).

**Calibration.** You put every joint mid-range, press Enter, then move each joint through its full travel ([guide](https://huggingface.co/docs/lerobot/so101)). This makes joint readings consistent. It does not locate the arm on a placemat. That needs a separate step, such as touching a fixed peg.

**No AI needed.** The LeRobot code has a `send_action` function that simply writes goal positions to the motors ([source](https://github.com/huggingface/lerobot/blob/main/src/lerobot/robots/so_follower/so_follower.py)). The tool-changer project ran stored paths from a scripted controller with no learned policy. It did not use `send_action`. It wrote to the servos directly and kept correcting from the joint sensors. Its logged supply was about 11 V, so it was not running the cheaper servo at its rated voltage.

### 4. Arms that keep the tool level

Pumps like to be pushed straight along their own axis. A tilted push wastes force sideways, makes the plunger rub and can tip the bottle.

- **SCARA.** The arm swings in a flat plane and a separate screw does the up and down. The tool is level by construction.
- **Parallel linkage.** Extra rods form parallelograms that hold the wrist level. EEZYbotARM MK2 copies the linkage of ABB's IRB 460 palletising robot at one-seventh scale ([mirror page](https://harktech.co.uk/m/thingiverse/1454048)). EvoArm says its wrist joint stays level by design ([README](https://github.com/AliShug/EvoArm)). Florin Tobler's stepper arm, the parent of the Community Robot Arm, also keeps its gripper level ([Thingiverse](https://www.thingiverse.com/thing:1718984), snippet only).
- **Commercial cousins.** uArm Swift Pro and Dobot Magician both list 500 g, 320 mm reach and 0.2 mm repeatability (snippet only).
- **Six-axis arms and SO-101.** Level only if software coordinates several joints. Sag in any of them tilts the tool.

**The catch:** a parallel linkage fixes tilt, not strength. Its shoulder and elbow motors still carry the pushing force. Only the SCARA layout moves that force onto a screw.

### 5. What happens at 20 to 50 newtons?

I found no published test of any of the arms in the tables above pressing down with 20 to 50 N. The nearest is the EduSCARA force-gauge test in section 2, at about 12 N. The rest of this section is my estimate from sourced torque and stiffness figures.

**Force the SO-101 shoulder can make.** Force = torque ÷ horizontal distance.

| Shoulder servo condition | Torque | At 150 mm | At 200 mm | At 300 mm |
|---|---|---|---|---|
| 7.4 V, continuous rating (5 kg·cm) | 0.49 N·m | 3.3 N | 2.5 N | 1.6 N |
| 7.4 V, stalled (19.5 kg·cm) | 1.91 N·m | 13 N | 9.6 N | 6.4 N |
| 12 V, continuous rating (10 kg·cm) | 0.98 N·m | 6.5 N | 4.9 N | 3.3 N |
| 12 V, held for over an hour in a bench test (15 kg·cm) | 1.47 N·m | 9.8 N | 7.4 N | 4.9 N |
| 12 V, stalled (30 kg·cm) | 2.94 N·m | 20 N | 15 N | 9.8 N |

A 20 N push at 200 mm needs 4.0 N·m. A 50 N push needs 10 N·m. Both are beyond stall. The table ignores the arm's own weight, which adds roughly 2 N when pushing down. That does not change the answer.

**How far it bends.** The tool-changer model puts vertical stiffness at the tool at 0.26 N per mm, at LeRobot's soft setting ([design notes](https://github.com/chaseab/so101-toolchanger/blob/main/docs/DESIGN_v4.md)). A 15 N push would need the arm to aim about 58 mm (15 ÷ 0.26) past contact. That is a modelled figure for one arm position, not a measurement, and a stiffer setting would reduce it. The printed frame alone, tested with dummy servos, bends 7.5 mm under 300 g at full stretch ([test page](https://github.com/roboninecom/SO-ARM102/blob/main/docs/specifications.md)).

**What gives first, by type:**

- **Servo arms:** the shoulder servo sags, then trips its overload protection or cooks.
- **Six-axis stepper arms:** motors skip steps silently. PAROL6 has no joint encoders, and its manual says the only cure is to home again ([drives page](https://github.com/Source-Robotics/PAROL-docs/blob/main/docs/03-technical-data/drives-and-ratios.md)). It also has no brakes, so it falls when power goes.
- **SCARA:** the frame. The How To Mechatronics author reports a flexing plastic base, some joint play and belt slack ([build page](https://howtomechatronics.com/projects/scara-robot-how-to-build-your-own-arduino-based-robot/)). The screw itself has margin: a 0.3 N·m motor on an 8 mm-per-turn screw at 30% efficiency gives about 70 N (my estimate). The torque and efficiency are my assumptions. The 8 mm per turn is worked out from copies of the author's code, not stated on his page. This is what the screw can push, not what the plastic arm can take.
- **All of them:** the base tips. The robot would tip backwards over the rear edge of its base. With 100 mm of footing on each side of the post, a 50 N push at 200 mm acts 300 mm from that edge and makes 15 N·m. A 3 kg robot resists only about 3 N·m, so it starts to lift at a push of about 10 N (my estimate). Robot and pumps must be fixed to one rigid board.

For scale, a small factory SCARA, Epson's T3-B, is specified for 83 N of downward force with ±0.02 mm repeatability ([Epson](https://epson.com/For-Work/Robots/SCARA/Epson-T3-B-All-in-One-SCARA-Robot/p/RT3B-401SS)).

### 6. Ranking for this job

| Rank | Design | Take this idea |
|---|---|---|
| 1 | Printed SCARA (How To Mechatronics, PyBot) | Lead screw and guide rods for the push; belt-reduced swing; limit switches to find zero |
| 2 | Tobler / Community Robot Arm | Level linkage with heavy motors in the base; permissive CAD licence for the community version |
| 3 | SO-101 / SO-ARM102 | $14 smart servo that reports position and load; Python control; low-force test rig. The swing joint does not carry the push, so one of these servos could do the swing |
| 4 | PAROL6 | Metal planetary gearboxes, tapered bearings, homing sensors, excellent manual |
| 5 | AR4 | Encoders on steppers and an aluminium frame. Learn from it, do not copy it |
| 6 | OpenArm | Enough force, far too much robot |
| 7 | EEZYbotARM MK2 / MK3, MeArm, EvoArm | Study the parallelogram; the motors are too small |
| 8 | Thor, Moveo, Faze4, Arctos, Koch | Nothing this job needs that the others lack |

One more to borrow from: the [SO-101 tool changer](https://github.com/chaseab/so101-toolchanger). Its funnels, pins and V-shaped seats let a sloppy arm finish in an exact place.

### 7. Licences (not legal advice)

| Can you remix and sell? | Projects |
|---|---|
| Yes, keep notices | SO-101 and Koch v1.1 (Apache-2.0); Moveo (MIT); SO-ARM102 hardware (CERN-OHL-P); Community Robot Arm CAD (CC BY 4.0) |
| Yes, but share design changes under the same terms | PAROL6, Faze4, OpenArm (CERN-OHL-S); Thor and MeArm (CC BY-SA); tool changer (CERN-OHL-W) |
| No, non-commercial | AR4 bars selling derivatives and even redistributing design files ([licence](https://github.com/Annin-Robotics/ar4-hmi/blob/main/LICENSE.txt)); EEZYbotARM [MK2](https://harktech.co.uk/m/thingiverse/1454048) and [MK3](https://harktech.co.uk/m/thingiverse/2838859) (CC BY-NC, seen on a mirror) |
| No, and no remixing either | Arctos, listed as CC BY-NC-ND ([Electromaker](https://www.electromaker.io/project/view/arctos-3d-printed-robotic-arm)). Its plans were a paid download in 2023 |
| Unclear, ask first | How To Mechatronics SCARA; PyBot; uArm hardware; Tobler's original |

PAROL6 changed from GPL-3.0 to CERN-OHL-S-2.0 on 4 November 2026 ([README](https://github.com/Source-Robotics/PAROL6-Desktop-robot-arm)). Older articles are out of date.

## Numbers to design with

| What | Value | Range or note | Source |
|---|---|---|---|
| SO-101 parts, one arm | $121.94 | Excludes plastic and shipping | [Parts list](https://github.com/TheRobotStudio/SO-ARM100) |
| SO-101 reach / payload | 441 mm / 150 g | Published by a maker of a rival arm | [Test page](https://github.com/roboninecom/SO-ARM102/blob/main/docs/specifications.md) |
| SO-101 placement error, same-side approach | 3.6 mm median | 1.8 to 7.0 mm (p10 to p90) | [Issue 181](https://github.com/TheRobotStudio/SO-ARM100/issues/181) |
| SO-101 placement error, any approach | 9.2 mm median | 6.6 to 16.1 mm | [Issue 181](https://github.com/TheRobotStudio/SO-ARM100/issues/181) |
| STS3215 play | 0.87° | 0.57° on another unit; spec 0.5° | [Bench test](https://robonine.com/testing-of-feetech-sts3215-servomotor-backlash-repeatability-and-torque/) |
| STS3215 repeatability | ±0.17° | About ±0.6 mm at 200 mm (my estimate) | [Bench test](https://robonine.com/testing-of-feetech-sts3215-servomotor-backlash-repeatability-and-torque/) |
| SO-101 vertical stiffness at tool | 0.26 N/mm | Modelled, soft default setting | [Design notes](https://github.com/chaseab/so101-toolchanger/blob/main/docs/DESIGN_v4.md) |
| Safe SO-101 push at 200 mm | 2.5 to 5 N | 7.4 V rated to 12 V rated; about 7 N held for an hour in one bench test | My estimate, section 5 |
| Printed SCARA repeatability, steppers | about 0.5 mm | 0.44 to 0.47 mm in the results table; the summary says 0.05 to 0.3 mm. 200 mm reach | [Paper](https://www.mdpi.com/2571-5577/9/6/122) |
| Printed SCARA repeatability, hobby servos | ±3.5 mm | ±5.5 mm with a 100 g load; 225 mm reach | [EduSCARA](https://pmc.ncbi.nlm.nih.gov/articles/PMC13014973/) |
| Screw push, NEMA 17 | about 70 N | 8 mm-per-turn screw; 0.3 N·m; 30% efficiency | My estimate |
| Tipping load on base | 15 N·m | 50 N at 200 mm, about the rear edge, 100 mm footing. A loose 3 kg robot lifts at about 10 N | My estimate |
| Guide funnel to allow for | ±3 to 4 mm with feedback; up to 17 mm without | SO-101, worst direction, modelled | [Design notes](https://github.com/chaseab/so101-toolchanger/blob/main/docs/DESIGN_v4.md) |

## Evidence against

- **"Same map, so no sensors" is too strong.** No camera is fine. No feedback is not. The tool-changer analysis modelled plain replay as up to 10 mm off vertically. Its fix was to keep reading the joint sensors. Stepper robots without encoders can lose their place silently.
- **The best supporting example still had a camera attached.** The motion used taught paths and motor sensors, but the setup recorded video and checked that the camera image was valid ([runner notes](https://github.com/chaseab/so101-toolchanger/blob/main/swap/RUNNER.md)). It was also one arm, one position and 100 cycles, not thousands. The run was in two parts, because a false temperature reading stopped it at cycle 87.
- **"Good at pushing buttons" is only half true.** Cheap arms are good at reaching a button and poor at pushing hard. Light payload ratings of 150 to 500 g equal only 1.5 to 5 N.
- **An arm may be the wrong answer.** Five fixed pumps could each have a cheap motor of their own. That removes swinging, positioning error and tipping. An arm earns its place only if one presser must serve many stations, or if the show matters.
- **Durability is unproven.** The servo maker's life test, as reported second-hand, is 100,000 cycles at one-fifth of stall torque ([article](https://www.ay-robots.com/blog/en/servo-wear-and-arm-maintenance)). Pressing near stall is far harsher.

## What this means for a coffee robot

**Suggested mash-up: a two-motion "swing and press" robot.**

1. **Swing:** one rotating post with a short arm, about 200 mm. A single smart servo from the SO-101 family is a sensible first try, supported by proper bearings. Its play could be about 3 mm at 200 mm (my estimate), so always arrive from the same side. EduSCARA, which swings on hobby servos, measured ±3.5 mm. If the first test is too loose, use a belt-reduced stepper instead.
2. **Press:** a NEMA 17 motor turning a lead screw between two or more steel rods, as in the printed SCARA. Choose a finer 2 mm screw for more force and less risk of dropping when power is off.
3. **Self-centring:** a cone or cup on the press foot and a matching dome on every pump. Allow at least ±4 mm.
4. **One rigid board:** bolt the robot and stations to the same base. A paper placemat can show the map, but cannot hold the forces.
5. **Homing:** a limit switch on each motion, checked before every drink, as PAROL6 and the SCARA do.
6. **Measure with the container, not the robot.** Use pumps with a hard bottom stop. The robot pushes slightly past the stop with limited force. The pump sets the dose, so a few millimetres of robot error should not change the drink.

**If the goal is learning first,** build one SO-101 follower for about $122 plus plastic. Use it with stations that need under about 5 N, or give each station a lever. A 4:1 lever turns a 20 N, 10 mm press into a 5 N, 40 mm press, before friction.

**A good first test** costs little: put a kitchen scale under a pump, press it by hand and note the force. If it is above 10 N, skip the SO-101 for pressing.

## Gaps

- No published test found of any of these arms pressing 15 to 50 N, or doing it thousands of times. The closest is EduSCARA's 12 N force-gauge test.
- No primary measurement of SO-101 repeatability with a dial gauge. The 280-arm figure is an outside analysis posted in a GitHub issue. I did not reproduce it.
- PAROL6 price, print time and test method for its 0.1 mm claim: not found. The shop blocked access.
- AR4 figures come from resellers because the maker's site blocked access. Prices differ between about $1,888 and $1,999 (the second, snippet only).
- Reach and payload for Moveo, EEZYbotARM, Faze4, Koch and Community Robot Arm: not found in sources I could open.
- Thingiverse, Printables and Cults3D blocked access. EEZYbotARM's licence was read on a mirror, and How To Mechatronics' licence is unknown.
- SO-101 print time is snippet only.
- uArm and Dobot figures are snippet only. A retailer marks the uArm Swift Pro as discontinued, but I found no maker statement.

## Sources

| # | Title | URL | Type | Opened |
|---|---|---|---|---|
| 1 | SO-ARM100 / SO-101 repository | https://github.com/TheRobotStudio/SO-ARM100 | repo | yes |
| 2 | SO-101 expected repeatability, issue 181 | https://github.com/TheRobotStudio/SO-ARM100/issues/181 | forum | yes |
| 3 | STS3215 bench test, Robonine | https://robonine.com/testing-of-feetech-sts3215-servomotor-backlash-repeatability-and-torque/ | other (vendor test) | yes |
| 4 | SO-ARM102 specifications and tests | https://github.com/roboninecom/SO-ARM102/blob/main/docs/specifications.md | repo | yes |
| 5 | SO-ARM102 printing guide | https://github.com/roboninecom/SO-ARM102/blob/main/docs/printing.md | repo | yes |
| 6 | LeRobot SO-101 guide | https://huggingface.co/docs/lerobot/so101 | official | yes |
| 7 | LeRobot follower code | https://github.com/huggingface/lerobot/blob/main/src/lerobot/robots/so_follower/so_follower.py | repo | yes |
| 8 | LeRobot follower settings | https://github.com/huggingface/lerobot/blob/main/src/lerobot/robots/so_follower/config_so_follower.py | repo | yes |
| 9 | LeRobot issue 2819, failed servo | https://github.com/huggingface/lerobot/issues/2819 | forum | yes |
| 10 | Servo stiffness test, pull request 47 | https://github.com/machinekind/so-arm101/pull/47 | repo | yes |
| 11 | SO-101 tool changer | https://github.com/chaseab/so101-toolchanger | repo | yes |
| 12 | Tool changer error budget | https://github.com/chaseab/so101-toolchanger/blob/main/docs/DESIGN_v4.md | repo | yes |
| 13 | Tool changer runner notes | https://github.com/chaseab/so101-toolchanger/blob/main/swap/RUNNER.md | repo | yes |
| 14 | STS3215 spec summary | https://actuatorlist.com/actuators/feetech-sts3215-c001 | other | yes |
| 15 | Servo wear article | https://www.ay-robots.com/blog/en/servo-wear-and-arm-maintenance | other | yes |
| 16 | How To Mechatronics SCARA | https://howtomechatronics.com/projects/scara-robot-how-to-build-your-own-arduino-based-robot/ | official | yes (first 100,000 characters) |
| 17 | PyBot SCARA | https://hackaday.io/project/175419-pybot-scara-robotic-arm-3d-printed-python | official | yes |
| 18 | Printed SCARA study | https://www.mdpi.com/2571-5577/9/6/122 | paper | yes (first 100,000 characters) |
| 19 | Forte arm | https://arxiv.org/html/2507.15693v1 | paper | yes |
| 20 | PAROL6 repository | https://github.com/Source-Robotics/PAROL6-Desktop-robot-arm | repo | yes |
| 21 | PAROL6 specifications | https://github.com/Source-Robotics/PAROL-docs/blob/main/docs/03-technical-data/specifications.md | official | yes |
| 22 | PAROL6 drives and ratios | https://github.com/Source-Robotics/PAROL-docs/blob/main/docs/03-technical-data/drives-and-ratios.md | official | yes |
| 23 | Faze4 repository | https://github.com/Source-Robotics/Faze4-Robotic-arm | repo | yes |
| 24 | AR4 licence | https://github.com/Annin-Robotics/ar4-hmi/blob/main/LICENSE.txt | official | yes |
| 25 | AR4 guide, Bots n' Beans | https://botsnbeans.com/build-a-bot/annin-ar4/ | retailer | yes |
| 26 | AR4 MK5, Anton Robots | https://antonrobots.com/annin-robotics-ar4-mk5/ | retailer | yes |
| 27 | Thor repository | https://github.com/AngelLM/Thor | repo | yes |
| 28 | BCN3D Moveo repository | https://github.com/BCN3D/BCN3D-Moveo | repo | yes |
| 29 | OpenArm repository | https://github.com/enactic/openarm | repo | yes |
| 30 | OpenArm 2.0 payload | https://docs.openarm.dev/hardware/openarm-2.0/general | official | yes |
| 31 | OpenArm hardware repository | https://github.com/enactic/openarm_hardware | repo | yes |
| 32 | Original Koch arm | https://github.com/AlexanderKoch-Koch/low_cost_robot | repo | yes |
| 33 | Koch v1.1 | https://github.com/jess-moss/koch-v1-1 | repo | yes (metadata only) |
| 34 | MeArm | https://github.com/MeArm/MeArm | repo | yes |
| 35 | Community Robot Arm | https://github.com/20sffactory/community_robot_arm | repo | yes |
| 36 | EvoArm | https://github.com/AliShug/EvoArm | repo | yes |
| 37 | EEZYbotARM MK2 mirror | https://harktech.co.uk/m/thingiverse/1454048 | retailer | yes |
| 38 | EEZYbotARM MK3 mirror | https://harktech.co.uk/m/thingiverse/2838859 | retailer | yes |
| 39 | EEZYbotARM software | https://github.com/meisben/easyEEZYbotARM | repo | yes |
| 40 | Arctos on Hackaday, 2023 | https://hackaday.com/2023/05/08/arctos-robotics-build-a-robot-arm-out-of-3d-printer-spares | news | yes |
| 41 | Arctos on Electromaker | https://www.electromaker.io/project/view/arctos-3d-printed-robotic-arm | other | yes |
| 42 | Arctos kit, RobotShop | https://www.robotshop.com/products/arctos-robotics-arctos-6-axis-diy-robotic-arm-hardware-v2-open-loop-kit-complete-non-printed-components-arduino-ros-ai-robotics-projects | retailer | yes |
| 43 | Printed arm buying guide | https://www.thebotscout.com/buying-guide/3d-printed-robot-arm/ | other | yes |
| 44 | Arctos GUI repository | https://github.com/Arctos-Robotics/arctosgui | repo | yes (metadata only) |
| 45 | Epson T3-B SCARA | https://epson.com/For-Work/Robots/SCARA/Epson-T3-B-All-in-One-SCARA-Robot/p/RT3B-401SS | official | yes |
| 46 | Tobler RobotArm | https://www.thingiverse.com/thing:1718984 | official | no, snippet only |
| 47 | uArm Swift specifications | https://www.mouser.com/datasheet/2/813/uArm-Swift-Specifications-en-1223866.pdf | datasheet | no, snippet only |
| 48 | Dobot Magician | https://dobot-robots.com/products/education/magician.html | official | no, snippet only |
| 49 | SO-101 setup guide (print time) | https://roboticscenter.ai/hardware/so-101/setup | retailer | no, snippet only |
| 50 | EduSCARA printed SCARA, HardwareX 2026 | https://pmc.ncbi.nlm.nih.gov/articles/PMC13014973/ | paper | yes, by second reader |
| 51 | ST3215 servo ratings, Waveshare | https://docs.waveshare.com/ST3215_Servo | manufacturer page | yes, by second reader |
| 52 | Tool changer raw trial data | https://github.com/chaseab/so101-toolchanger/tree/main/data | repo | yes, by second reader |
| 53 | Copy of the How To Mechatronics SCARA code | https://github.com/MemphisOmar/Scara-arm-with-GUI/blob/main/p3.ino | repo | yes, by second reader |

## Second-reader check

Checked 24 December 2026. All 18 claims were compared with their cited sources, and the estimates were recalculated.

| Id | Verdict | What changed |
|---|---|---|
| open-source-arms-01 | Corrected | Arithmetic right. Added the 12 V continuous rating, 10 kg·cm or 4.9 N, which the notes had missed. "Safe push" lowered from 2.5 to 7 N to 2.5 to 5 N |
| open-source-arms-02 | Confirmed | Added the reach, about 365 mm, from copies of the author's code |
| open-source-arms-03 | Confirmed | Added that put-backs were 99 of 100 and that the run was stopped once by a false temperature reading |
| open-source-arms-04 | Confirmed | None. These are modelled figures, and the project says no whole-arm repeatability had been measured |
| open-source-arms-05 | Confirmed | Added that it is a lower bound and that an AI agent wrote the analysis |
| open-source-arms-06 | Confirmed | Added that it is modelled for one arm position |
| open-source-arms-07 | Confirmed | Fixed a nearby line: the cut to about 20% torque came from a separate stall test, not the 2 kg test |
| open-source-arms-08 | Confirmed | None. The star count was 8,661 when rechecked |
| open-source-arms-09 | Confirmed | Added that the tool-changer project wrote to the servos directly instead |
| open-source-arms-10 | Confirmed | None |
| open-source-arms-11 | Confirmed | None. The licence is still seen only on a mirror |
| open-source-arms-12 | Confirmed | None |
| open-source-arms-13 | Confirmed | None. The firmware stays under GPL-3.0 |
| open-source-arms-14 | Corrected | 0.05 to 0.3 mm is the paper's summary figure. Its results table gives 0.44 to 0.47 mm, which includes a steady offset. The 37.7 N thrust does not follow from the paper's own formula and inputs |
| open-source-arms-15 | Corrected | Arithmetic right, but the torque and efficiency are assumptions, and the figure covers the screw, not the frame |
| open-source-arms-16 | Corrected | The load must be measured from the base's rear edge: 15 N·m, not 10. The advice to fix everything to one board is stronger |
| open-source-arms-17 | Corrected | The bending test compared bare frames with dummy servos, in different plastics (PLA against a carbon-fibre blend) |
| open-source-arms-18 | Confirmed | None. One arm, with each joint tested alone |

New evidence added: EduSCARA, a printed SCARA with a force-gauge test.
