# Does the fixed-mug layout work, and what should drive it?

Checked 2026-12-24. "Snippet only" means I saw the fact in a search result but could not open the page. "My estimate" means my own arithmetic, with the inputs shown. "Reach" means the distance from the centre of the pump to the point where liquid falls.

## Short answer

- **File 06's sketch does not work as drawn.** The mug and the turning post both need the centre. The post must hang from a bridge above the mug, or move off-centre. Off-centre, every bottle needs a different spout length.
- **A fixed mug itself is fine.** Bottles in an arc with spouts pointing in do fit. On paper you need about 68, 78 or 90 mm of reach for bottles 70, 90 or 115 mm wide. **The pump decides whether this works.** The 80 mm long-spout pump I first relied on has a 5,000-piece minimum, so you cannot buy one. Of the pumps file 14 looked at, the small 28 mm-neck syrup pumps reach only about 55 to 58 mm, which suits bottles no wider than about 50 mm on one deck. The larger 38 mm-neck sauce pumps reach about 95 mm, and the TableCraft 663 about 130 mm; those suit wide bottles but give 15 to 30 mL a press. The 1.5 L creamer bottle with its own pump (about 48 mm reach) misses the mug. All these reaches are scaled from photos, not published, and I did not re-measure them. The 38 mm-neck pumps come in sixes ($7.79 to $9.99 each).
- **For two to four stations: drop the moving presser (layout E).** Fix the mug on its scale, put the bottles in an arc, and give each bottle its own small motor and crank. Nothing travels. My estimate is $111 to $155 in robot parts, before the metal frame, and still the cheapest option at every count up to four. Four stations at the smallest reach only fit with round bottles of 90 mm or less. With square ones, plan on three.
- **For six or more: turn the bottles (layout C).** One fixed presser, one fixed mug and one turntable. This is better proven than I first wrote. THE QUBE, a German bar machine that sold for about €8,000, works this way with 12 bottles. One hobby build was made twice and abandoned because its dispensers were unreliable, and another (HardWino, 6 slots) has no reported result. All of them use upside-down bottles with bar dispensers, not hand pumps. The rail that moves the mug (layout D) has more examples and is the fallback.
- **The crossover is about five or six stations if each bottle uses a servo**, much as file 06 said. The gap is too small to call. With a motor and screw on each bottle it drops to two or three.
- **Main reason it could fail:** the pump, not the robot. Spouts are too short or not sold singly, pump heads swivel, spouts drip, and a hobby servo's advertised strength is a seller's claim.
- **The press must travel further than 25 mm.** File 14 scales about 37 mm of stroke for a 7.4 mL syrup pump and up to about 50 mm for larger ones. A 12.5 mm crank cannot finish that press.

## What the evidence says

### 1. Who moved what

| Build | What moves | Presser | Outcome |
|---|---|---|---|
| Barbot, BarBot (file 06) | glass on a rail | one, travels with the glass | works; sticky and thick liquids fail |
| [Barduino](https://hippie.cat/post/Project/arduino-cocktail-bar), 6 bottles, not listed before | glass on a 1,000 mm rail | second NEMA 17 turning a 200 mm screw | runs, but the maker calls it unfinished; [code](https://github.com/hippiiee/barduino) is public with no licence |
| [German forum build, 2017](https://www.mikrocontroller.net/topic/438551), 8 dispensers | carriage on a straight rail; the text does not say the glass rides on it | not described | about €500 spent; noisy frame |
| [OnlyMine](https://www.onlymine.de/cocktailmaschine-4-abschluss/), 12 bottles, 2014 to 2017, not listed before | **the bottles, on a carousel** | version 1 a servo; version 2 developed around a DC motor on an M8 threaded rod | the turning part is not what the maker blames. In version 1 dispensers often failed to refill; a tap after each dose fixed only about 90%. Version 2's dispensers still failed at random. Carousel dropped for tube pumps |
| [THE QUBE](http://www.theqube.de/de/machine.htm), 12 bottles, commercial, added by second reader | **the bottles, on a carousel** | one mechanism above the glass ([OnlyMine's description](https://www.onlymine.de/cocktail-maschine-1-das-flaschenkarussel/)) | sold as a bar machine, about €8,000 in 2014; the maker claims 60 or more cocktails an hour. I could not confirm it is still sold |
| [HardWino, 2016](https://hackaday.io/project/12937-hardwino-an-open-source-cocktail-maker), 6 slots, added by second reader | **the bottle holder**, turned by a NEMA 17; the page does not say the glass is still | one small linear motor presses each valve | code and print files posted, marked "in progress"; no result reported |
| [LattePi](https://courses.ece.cornell.edu/ece5990/ECE5725_Fall2023_Projects/4%20Friday%20December%208/4%20Latte%20Pi/Monday_eys29_kz273/index.html) (file 06) | mug on a turntable | none | drive wheels slipped until rubber bands were added; mug stops were hand-tuned |
| [MIT class machine, 2018](https://fab.cba.mit.edu/classes/863.18/Architecture/people/dalma/assets/views/week11.html), 4 bottles | bottles were meant to turn | **one servo per bottle**, each turning a valve a quarter turn, not pressing a pump | the turning motor burned out on its second run; the four servos were kept |

So "every proven build moved the glass" is nearly right, but not quite. OnlyMine moved the bottles, twice, and so did THE QUBE and HardWino.

**Starbucks also describes a fixed cup.** Its [patent US 12,459,802](https://patents.google.com/patent/US12459802B2/en) puts hand-pump bottles side by side. A second bottle can sit behind the first with its pump head turned, preferably by 15 to 45 degrees, so both reach the same area. An actuator presses the head down or lifts the bottle up. It says the cup need not move relative to the pump head. It gives no overall sizes. The angled heads are in the description, not in the claims. File 12 covers the legal side; a lawyer should look before any commercial use.

**Paint shops use carousels.** [One patent](https://patents.google.com/patent/US4792236) shows twelve colour canisters on a turning plate, though each has its own hand-worked pump, and the one motor only drives the stirrers. This supports the turning part, not the shared presser.

**OTTO, which file 06 could not open.** It costs about $1,500. A small linear actuator with 25.4 mm of travel sits directly above a hand pipette and rides with it. The head floats on springs, and a switch trips if it hits something. The belt axis had 0.32 mm of error when reversing ([paper, full text](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC7424513/fullTextXML)). The lesson is to put the push directly over the pump, and to add a spring and a switch.

### 2. Geometry: reach and number of stations

My estimate throughout. Assumptions: mug 100 mm outside and 85 mm inside, 10 mm gap between mug and bottle, 10 mm between bottles, liquid landing 15 mm inside the rim, everything standing on one deck.

Reach = half the bottle width + 10 + 50 − 27.5.

| Bottle width | Smallest reach | Ring radius | Round bottles on a half circle | Square bottles on a half circle |
|---|---|---|---|---|
| 70 mm | 68 mm | 95 mm | 4 | 4 need 78 mm |
| 90 mm | 78 mm | 105 mm | 4 | 3; a fourth needs 105 mm |
| 115 mm | 90 mm | 118 mm (122 mm for three square ones) | 3; a fourth needs 98 mm | 3 need 95 mm; a fourth needs 140 mm |

**Turned round, for pumps you can buy:** widest round bottle on one deck = 2 × (reach − 32.5).

| Pump (reach from file 14, scaled from photos) | Reach | Widest bottle, one deck | Widest bottle, on a shelf above the rim |
|---|---|---|---|
| Coffee-mate 1.5 L pump | 48 mm | 31 mm, so it misses | 66 mm, still misses its own 109 mm bottle |
| Monin P240, TableCraft 66128 (7.4 mL) | 55 to 58 mm | 45 to 51 mm | 80 to 86 mm |
| Torani 1/2 oz (15 mL), Choice 1 oz (30 mL) | 94 to 95 mm | 123 to 125 mm | not needed |
| TableCraft 663 (30 mL, spout does not move) | about 130 mm | 193 mm | not needed |

If a spout is longer than the smallest reach, just move that bottle further out.

**What the mug stands on must be small.** The bottle fronts are 60 mm from the mug's centre. Anything at bottle level, such as the scale, must fit inside a 120 mm circle between the bottles. Many kitchen scales are wider than that (my judgement; measure yours). Use a small load cell, put the scale below the deck, or move the bottles out. The mug's handle must point at the open front.

**Checking file 06's numbers.** At its 130 mm radius, a spout needs 87.5 mm to touch the rim and 102.5 mm to land safely. But 130 mm is bigger than needed. An 80 mm bottle can sit at 100 mm and needs only about 73 mm.

**Six stations** need three-quarters of a circle: 83 mm reach for round 90 mm bottles, or 117 mm for square ones. That also closes off the side where a hand takes the mug.

**What each layout needs, using 90 mm bottles:**

| Layout | Reach | Size or travel at 2 / 3 / 4 / 6 stations |
|---|---|---|
| A: row, fixed mug, tubes | end bottle's tube 89 / 118 / 156 / 244 mm | presser travel 100 / 200 / 300 / 500 mm |
| B: arc, turning presser hung over the mug | 78 mm | about 300 mm across for up to 4 round bottles |
| C: turntable, spouts facing out | 78 mm at any count | platter 190 / 205 / 231 / 290 mm for round bottles; 367 mm for six square ones |
| D: row, moving mug | 78 mm at any count | same travel as A |
| E: arc, one motor per bottle | 78 mm | same as B, with no travel |

With 115 mm bottles, layout C needs a 292 mm platter for four and 365 mm for six (round). Six square ones need about 464 mm.

**Can you buy that reach?** One maker lists spouts of [20, 40, 60 or 80 mm](https://www.skycospack.com/product/long-nozzle-pumps/long-nozzle-28-410-white-color-ribbed-lotion-dispenser-pump-for-medical-use.html) with 2 or 4 mL per press. **The minimum order is 5,000 pieces and no price is shown, so it is not a part you can buy for a prototype.** It is also titled "for medical use". It does not say where the length is measured from, or whether the pump is food-safe. A second search found no single-piece seller of an 80 mm spout. Shops selling syrup pumps do not publish spout length, so use the scaled figures in the table above and measure before printing.

**A trick that shortens the reach.** With the small 28 mm-neck pumps, this or narrow bottles is the only way to land in the mug. Put the bottles on a shelf higher than the mug's rim. The mug can then tuck under the shelf, and reach falls to about half the bottle width plus 15 mm: 50, 60 or 73 mm. The cost is a fall of roughly 240 mm, which will splash.

### 3. Layout B: where can the post go?

One arm swinging round one post always presses on a circle centred on that post. That leaves two choices.

- **Overhead, on the mug's centre line.** Hang the pivot from a bridge that stands outside the bottles, about 300 to 350 mm wide. The spouts all match. But the bearing sees a twisting load of about 3.2 N·m (30 N × 105 mm), and grease or dust sits directly above an open drink.
- **Behind the mug.** Put the post 80 mm from the mug's centre. The arm grows to 175, 185 or 198 mm for the three bottle widths, and the spouts no longer match. Three 90 mm bottles need 96, 78 and 96 mm. Four need 116, 83, 83 and 116 mm.

The second choice breaks the "identical, robot-friendly dispenser" idea. The first is buildable, but gains nothing over E at four stations.

### 4. Layout C: what happens at 30 N?

All my estimate, assuming a full 1.5 L bottle weighs about 1.75 kg.

- **The bottle does not tip.** Pressing straight down on the pump is inside the bottle's base. A full 115 mm bottle tips only if pressed about 90 mm off-centre, and an empty one at about 60 mm. For a 70 mm bottle the limits are about 50 and 37 mm.
- **The platter is the weak part.** With round bottles, 30 N lands 88 mm (four bottles) or 125 mm (six) from the centre. That is 2.6 to 3.8 N·m, or up to 5 N·m for six square bottles. A 12 inch steel turntable bearing is rated for 1,000 lb and costs [$14.86](https://www.wwhardware.com/triangle-flat-lazy-susan-bearing-12-round-with-detent-tr12d) for a version with a click stop, or $16 to $19 for a plain one (snippet only). That rating is for a balanced load. It is a flat ring 305 mm across, about as wide as the platter, with a middle of about 160 mm (6 5/16 in) that the seller labels only "center". So a press 88 to 125 mm from the centre lands on or near the ring and should tip it little (my inference). A thin platter can still flex. **A fixed roller under the platter at the press point** is cheap insurance, and it becomes necessary with a smaller bearing.
- **Motor.** Turning four full 115 mm bottles one place in 1.5 s takes about 0.19 N·m, and six about 0.34 N·m, for the bottles alone. I plan on roughly double, 0.4 to 0.5 and 0.7 to 0.9 N·m, for the platter, friction and sloshing. A NEMA 17 then needs a belt reduction of about 5 to 1 (untested). An [Arduino forum thread](https://forum.arduino.cc/index.php?topic=425099.5&wap=) about a 20 kg, 12-bottle carousel also says direct drive will not work and advises slow starts. It suggests much more gearing than I do: about 100 to 1, for example a 5 to 1 belt feeding a 20 to 1 gearbox.
- **Position is easy.** At 5 to 1, one motor step moves the spout tip about 0.9 mm.

### 5. Do short tubes on spouts cause trouble?

Yes, but not for the reason in file 03. That backflow came from joining seven tubes into one. Separate tubes avoid it. A shared trough brings the mixing problem back.

- **Lost first dose.** A 4 mm bore tube holds 0.63 mL per 50 mm (my estimate). Layout A's tubes would hold about 1.1 to 3.1 mL. If one drains between drinks, a 7.4 mL syrup press could lose up to about 40%.
- **Drips.** In a closed-top tube, water does [not drain below about 6 mm bore](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC6148043/fullTextXML). A pump with a good valve is similar to a closed top. Milk and syrup have not been checked, and a knock or a leaky valve lets liquid out.
- **Side load.** The pump head moves 13 to 22 mm on each press for lotion pumps (file 07), and about 17 to 50 mm for food pumps (file 14, scaled from photos), so a tube fixed at the mug end pulls on it.
- **Cleaning.** Every tube is another wet part to wash or replace.

A known fix is a narrowed tip or a small spring valve at the outlet, both described in patents (snippet only). Choose a pump whose own spout is long enough first, and use a tube only for milk.

### 6. How much will it bend?

My estimate from standard beam formulas, 30 N load. Steel 200 GPa and aluminium 70 GPa are textbook values. The 2020 profile stiffness is [6,531 mm⁴](https://www.aluxprofile.com/aluminium-slot-profile-2020-v-slot/a3663?m=4257), close to a second maker's 6,826 mm⁴ (snippet only). MGN12 is treated as a plain 12 × 8 mm bar.

| Part | Arm, 130 mm | Arm, 200 mm | Held both ends, 300 mm | Both ends, 400 mm | Both ends, 600 mm |
|---|---|---|---|---|---|
| Two 8 mm rods | 0.27 mm | 1.0 mm | 0.21 mm | 0.50 mm | 1.7 mm |
| 2020 extrusion | 0.05 mm | 0.18 mm | 0.04 mm | 0.09 mm | 0.30 mm |
| MGN12 rail alone | 0.21 mm | 0.78 mm | 0.16 mm | 0.39 mm | 1.3 mm |

**The arm is not the problem. The post and the printed joint are.**
- A 300 mm post made of two 8 mm rods lets a 130 mm arm drop about 1.9 mm, and a 200 mm arm about 4.5 mm. A 2020 post gives about 0.3 and 0.8 mm.
- Printed PLA measured [2.06 to 2.15 GPa](https://www.ebi.ac.uk/europepmc/webservices/rest/PMC8746243/fullTextXML) in one study, about 1/30 of aluminium. A whole 130 mm arm printed as a flat 6 mm plate, about 45 mm wide, would drop about 13 mm. The same arm 20 mm deep gives about 0.4 mm. These are for the arm itself, not only the joint.
- RepRap's guide calls 8 mm rods [unfit for one-ended beds](https://reprap.org/wiki/Mechanical_Rigidity) and says 400 mm spans bend noticeably.

Bending costs travel, not accuracy. If the pump is pressed to its own hard stop with 3 to 5 mm to spare, the dose stays the same.

### 7. Parts cost

My totals in US dollars. They exclude pumps, bottles, shipping and tax. **They also leave out the 2020 metal frame in every layout**, so the real totals are higher.

- **Unit prices:** NEMA 17 motor [$11.50](https://www.v1e.com/products/nema-17-76oz-in-steppers), 200 mm screw and nut [$7.99](https://www.v1e.com/products/300mm-leadscrew-and-nut), coupler $2.99, ESP32 board $3.99 and 24 V power supply $23.49 (same shop; the 200 mm screw was out of stock on 2026-12-24); motor driver [$6.24](https://www.3djake.com/bigtreetech/stepper-motor-driver?sai=9875); MGN12 rail with carriage [$20 to $32 for 200 to 600 mm](https://www.robotdigg.com/product/766); 25 kg·cm servo about $17 (snippet only, an eBay price; other sellers ask $30 to $49).
- **Allowances I assumed:** $30 for prints, screws and scale; $5 per servo station for printed parts, plus $10 for a servo power supply; $21 for belt, pulleys and idler on a rail; $3 per tube; $5 for D's moving cable; $25 for the platter, roller and frame; $15 for a bridge.

| Layout | 2 | 3 | 4 | 6 |
|---|---|---|---|---|
| A: rail, fixed mug, tubes | $171 | $178 | $185 | $195 |
| B: arc, overhead turning presser | $161 | $161 | $161 | needs 83 mm or more reach |
| C: turntable, one presser | $171 | $171 | $171 | $171 |
| D: rail moves the mug | $170 | $174 | $178 | $182 |
| E: servo and crank per bottle | **$111** | **$133** | **$155** | $199 |
| E: motor and screw per bottle | $155 | $204 | $253 | $351 |

Differences under about $30 mean nothing at this level of detail.

**Two corrections to layout E.** The servo version does not need the 24 V supply, because the board can run from the servo supply. That takes about $23 off: $88, $110, $132 and $176. At the other sellers' servo prices, add $13 to $32 a station. So E and C cost about the same at five to six stations, not clearly five.

### 8. Open designs nobody had listed

Barduino (code and write-up), OnlyMine (write-up only, no files found) and a [vial-filling carousel](https://github.com/Ray-Garraty/liquids-carousel-dispenser) (code only, no licence). A [two-carousel, 12-bottle plan](https://www.mikrocontroller.net/topic/371550) with one screw lift was posted in 2015; I found no finished version. CocktailBerry now has a [plug-in slot for a moving glass carriage](https://github.com/AndreWohnsland/CocktailBerry/blob/master/docs/hardware-extensions/carriages.md), but no built-in driver. HardWino posts code and print files for a six-slot turning bottle holder. I found no open design for a turntable that presses hand pumps, and no open rotary tool press to copy.

## Numbers to design with

| What | Value | Range | Source |
|---|---|---|---|
| Glass or mug opening | 85 mm | 16 oz glass is 92 mm (3 5/8 in) across the top | [Libbey listing](https://www.webstaurantstore.com/libbey-15642-16-oz-paneled-cooler-glass-case/55115642.html); mugs about 89 mm, snippet only |
| 1.5 L creamer bottle | about 117 × 119 mm, up to 267 mm tall | two-bottle box is 9.4 × 4.7 × 10.5 in; another listing says 9.2 in | [Community Coffee](https://business.communitycoffee.com/categories/condiments/crmr-cf-mate-liq-1.5ltr-wpump), halved |
| Spout reach you can buy in small numbers | about 55 mm (28 mm neck), 95 mm (38 mm neck), 130 mm (TableCraft 663) | about ±10% | file 14, scaled from photos. The 80 mm pump needs a 5,000-piece order |
| Pump stroke | 37 mm (7.4 mL syrup pump) | 17 to 50 mm | file 14, scaled from photos |
| Reach needed | 68 / 78 / 90 mm | bottles 70 / 90 / 115 mm | my estimate |
| Ring radius, layout E | 105 mm | 95 to 120 mm | my estimate |
| Press force | 30 N working, 60 N capable | lotion pumps need 21 to 55 N with water; no figure exists for syrup pumps | files 06, 07 and 14 |
| Crank force, 25 kg·cm servo | 82 N at stall with a 25 mm crank (50 mm travel); plan on about 40 N | 165 N at stall with a 12.5 mm crank, but only 25 mm travel | my estimate, at mid-stroke, 21 kg·cm at 5 V; torque is a seller's figure, snippet only |
| Spare press travel | 3 to 5 mm | covers frame bending | my estimate |
| Turntable drive | NEMA 17, 5 to 1 belt | 0.4 to 0.9 N·m needed | my estimate |
| Mug acceleration, layout D | 0.5 m/s² | 100 mm move in about 0.9 s | my estimate |

## Evidence against

1. **Moving the mug is the better-proven route.** At least three hobby builds clearly carried the glass on a rail (Barbot, BarBot, Barduino), LattePi turned the mug, and the commercial [CocktailAvenue](https://www.igus.eu/info/linear-guides-cocktail-mixing-device) carries the glass under nine bottles. Its reach never grows, its spouts all match, and extra stations only need more rail. My case against it is practical: the scale and its wires must travel, and a full drink can slosh.
2. **Layout E repeats the weakest part, and its servo is only just strong enough.** Reaching 60 N on a 25 mm crank takes about 73% of the servo's claimed stall strength. If the pump needs more than about 40 N, use a motor and screw. Four servos are four things to fail. File 06 notes that one user's servo held far less than its label claimed.
3. **Layout C is proven only with bar dispensers.** THE QUBE was sold commercially, but OnlyMine's hobby copy was rebuilt once and then given up, and nobody has shown it with hand pumps. It also swings 7 to 10.5 kg of liquid around, and idle spouts can drip in transit.
4. **A turntable is awkward with cold milk.** Milk needs a fridge and its own tube to the mug. That works because the mug stays still, but milk is then not a turntable station.
5. **Powered pumps avoid the whole question.** Soft tubes reach any fixed mug, so there is no reach limit and no press.

## What this means for the project

**Version 1, two to four stations: layout E.** It is also the purest form of the thesis, because nothing moves except the push.

Sketch in words:
- **Base:** one rigid board, about 400 × 320 mm (16 × 13 in).
- **Mug:** in a shallow pocket on the scale, on a stand that puts its rim 20 to 40 mm below the lowest spout position. The front stays open for a hand.
- **Bottles:** three pockets at the left, back and right, 90 degrees apart. Centres are at the pump's real reach plus 27.5 mm from the mug's centre, and never closer than half the bottle width plus 60 mm. For a 95 mm spout that is about 122 mm. The base board still fits: 2 × (122 + 45) = 334 mm wide. A fourth fits only if all are round and 90 mm or less, spaced 60 degrees apart.
- **Spouts:** about 95 mm reach (38 mm-neck sauce pump) on wide bottles, or about 55 mm on bottles under 50 mm wide. Each points at the mug and sits in a printed fork that stops it swivelling but lets it slide down with the pump head.
- **Press:** a 2020 frame crossing over each bottle and held at both ends. A servo turns a crank set 25 mm off-centre, which gives 50 mm of travel. That covers a 37 mm syrup pump with some clearance, but not the 48 to 50 mm ones; file 14 suggests 65 mm of travel for those, which calls for a motor and screw. A spring sits in the tip.
- **Rule:** one press at a time, then check the weight.
- **Milk:** separate, by a soft tube and its own pump or valve.

**Six or more, or the industrial version: layout C.** Use a 12 inch bearing and a platter of about 300 mm for round 90 mm bottles, or 370 mm for square ones. Drive it with a 5 to 1 belt and a zero switch. Run a fixed post up through the bearing's open middle, with a beam from there to a second post beyond the mug. The presser hangs from that beam, and a roller sits under the platter below it. If the turntable test fails, use D.

**Test before buying the rest:** one real food pump (file 14 suggests the TableCraft 66128 at $3.82 and the 663 at $24.89, both sold singly), one servo and crank, one kitchen scale. First measure reach, stroke and force by hand. Then do 50 presses, leave it overnight and weigh the first press. Watch for swivel and drips. This settles most of the risk for about $60 to $90 (my estimate, not itemised). Do not buy bottles or cut a frame until the reach is measured.

## Gaps

- No food pump maker checked publishes a reach for a bottle syrup pump. File 14's figures are scaled from photos.
- No price or quantity was worked out for the 2020 frame.
- No source gives syrup or creamer bottle diameters directly. The creamer figure is half a two-bottle box.
- No measured frame bending under a 30 N press. All of section 6 is calculation.
- No drip or first-dose test for a spout extension with milk or syrup.
- Botrista and Cornelius layouts: nothing useful found. YouTube and Printables are poorly covered by my search tools, so a video-only build could exist.
- Servo, bearing and 2020 frame prices are snippets or allowances.

## Sources

| # | Title | URL | Opened |
|---|---|---|---|
| 1 | OnlyMine cocktail machine, final part | https://www.onlymine.de/cocktailmaschine-4-abschluss/ | yes |
| 2 | OnlyMine bottle carousel, part 1 | https://www.onlymine.de/cocktail-maschine-1-das-flaschenkarussel/ | yes |
| 3 | Barduino write-up and code | https://hippie.cat/post/Project/arduino-cocktail-bar ; https://github.com/hippiiee/barduino | yes |
| 4 | Forum: linear cocktail machine, 2017 | https://www.mikrocontroller.net/topic/438551 | yes |
| 5 | Forum: two-carousel plan, 2015 | https://www.mikrocontroller.net/topic/371550 | yes |
| 6 | Arduino forum: sizing a carousel motor | https://forum.arduino.cc/index.php?topic=425099.5&wap= | yes |
| 7 | LattePi, Cornell | https://courses.ece.cornell.edu/ece5990/ECE5725_Fall2023_Projects/4%20Friday%20December%208/4%20Latte%20Pi/Monday_eys29_kz273/index.html | yes |
| 8 | MIT class drink machine, 2018 | https://fab.cba.mit.edu/classes/863.18/Architecture/people/dalma/assets/views/week11.html | yes |
| 9 | Starbucks patent US 12,459,802 | https://patents.google.com/patent/US12459802B2/en | yes, first part |
| 10 | Multi-canister paint tinter patent | https://patents.google.com/patent/US4792236 | yes |
| 11 | OTTO, Scientific Reports 2020 | https://www.ebi.ac.uk/europepmc/webservices/rest/PMC7424513/fullTextXML | yes, searched text |
| 12 | Tube draining study, 2018 | https://www.ebi.ac.uk/europepmc/webservices/rest/PMC6148043/fullTextXML | yes, searched text |
| 13 | Stiffness of printed PLA | https://www.ebi.ac.uk/europepmc/webservices/rest/PMC8746243/fullTextXML | yes, searched text |
| 14 | Long-nozzle pump listing (5,000-piece minimum) | https://www.skycospack.com/product/long-nozzle-pumps/long-nozzle-28-410-white-color-ribbed-lotion-dispenser-pump-for-medical-use.html | yes |
| 15 | 1.5 L creamer listing | https://business.communitycoffee.com/categories/condiments/crmr-cf-mate-liq-1.5ltr-wpump | yes |
| 16 | 16 oz glass listing | https://www.webstaurantstore.com/libbey-15642-16-oz-paneled-cooler-glass-case/55115642.html | yes |
| 17 | 2020 V-slot profile data | https://www.aluxprofile.com/aluminium-slot-profile-2020-v-slot/a3663?m=4257 | yes |
| 18 | 8020 20-2020 profile | https://8020.net/20-2020.html | no, snippet |
| 19 | RepRap rigidity guide | https://reprap.org/wiki/Mechanical_Rigidity | yes |
| 20 | V1 Engineering shop price data | https://www.v1e.com/products.json | yes |
| 21 | MGN12 rail prices | https://www.robotdigg.com/product/766 | yes |
| 22 | TMC2209 driver price | https://www.3djake.com/bigtreetech/stepper-motor-driver?sai=9875 | yes |
| 23 | 12 inch turntable bearing | https://www.woodcraft.com/products/triangle-flat-round-lazy-susan-12-5-16-t-capacity-1000-lbs | no, snippet |
| 24 | DS3225 servo listing | https://www.ebay.com/itm/123872582846 | no, snippet; search did not say which listing gave the price |
| 25 | Vial-filling carousel code | https://github.com/Ray-Garraty/liquids-carousel-dispenser | yes |
| 26 | CocktailBerry carriage guide | https://github.com/AndreWohnsland/CocktailBerry/blob/master/docs/hardware-extensions/carriages.md | yes, opening section |
| 27 | Earlier notes | files 03, 06, 07 and 12 in this folder | yes |
| 28 | THE QUBE, maker's page | http://www.theqube.de/de/machine.htm | yes, second reader |
| 29 | HardWino project | https://hackaday.io/project/12937-hardwino-an-open-source-cocktail-maker | yes, second reader |
| 30 | CocktailAvenue, igus case page | https://www.igus.eu/info/linear-guides-cocktail-mixing-device | yes, second reader |
| 31 | 12 inch turntable bearing, TR12D | https://www.wwhardware.com/triangle-flat-lazy-susan-bearing-12-round-with-detent-tr12d | yes, second reader |
| 32 | Real pump sizes | file 14 in this folder | yes, second reader |

## Second-reader check

Checked 2026-12-24. I reopened the cited pages and recalculated the layout, bending, force and cost sums with a script. Nothing here has been built.

| Claim | Verdict | What changed |
|---|---|---|
| An 80 mm spout is something you can buy | Contradicted | The listing has a 5,000-piece minimum and no price. The design now uses the pumps in file 14. |
| Bottles up to 90 mm work with a bought pump | Corrected | True only with a 38 mm-neck sauce pump or the 663. Small syrup pumps suit bottles up to about 50 mm on one deck. |
| A 12.5 mm crank (25 mm travel) is enough | Corrected | Syrup pumps move about 37 mm (file 14, photo-scaled). Now a 25 mm crank, 50 mm travel, and half the force: 82 N at stall. |
| The turntable has been built only once | Contradicted | THE QUBE was sold with a 12-bottle carousel. HardWino also turns its bottles. None uses hand pumps. |
| OnlyMine turned the bottles twice, then gave up | Confirmed | The 90% figure is for version 1 only. Version 2 still failed at random. |
| MIT machine used one servo per bottle | Confirmed, with a limit | The servos turned valves. They did not press pumps. |
| At least five builds moved the mug | Corrected | Three rail builds are clear, plus LattePi's turntable. The German thread does not say the glass rides. CocktailAvenue added. |
| Reach 68 / 78 / 90 mm; ring 95 / 105 / 118 mm | Confirmed | My sums give 67.5, 77.5 and 90 mm. |
| Square bottle and platter sizes | Corrected | Off by 1 to 4 mm: now 78, 105, 95, 140 and 117 mm reach; 367 and 464 mm platters. |
| Layouts A and B sizes, shelf trick | Confirmed | All sums match. |
| Scale fits under the mug | Missing | Added: only a 120 mm circle is free at bottle level, and the handle must face front. |
| Turntable needs 0.4 to 0.9 N·m | Corrected | The bottles alone need 0.19 to 0.34. The rest is margin, and the note now says so. |
| Arduino thread supports the gearing | Corrected | It suggests about 100 to 1, not 5 to 1. |
| The platter needs a roller | Corrected | With a 12 inch ring the press lands on or near the ring. The roller is insurance. |
| Metal bending table | Confirmed | Matches to within 0.02 mm. |
| Printed plate drops 13 mm | Corrected | That is a whole printed arm about 45 mm wide, not just the joint. |
| Parts cost table | Corrected | The sums match the inputs. But no frame is included, and layout E was charged for a 24 V supply it does not need. |
| Crossover is five, not six | Unsupported | It is five to six, inside the error. |
| Starbucks patent, OTTO, tube and PLA figures | Confirmed | The 15 to 45 degree angle is in the description, not the claims. Tube test used glass tubes and several liquids, not milk or syrup. |
| Servo strength 21 kg·cm at 5 V | Could not check | Sellers and datasheets disagree. Test yours. |
