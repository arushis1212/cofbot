# Who has already tried to make products, packaging, kitchens or homes robot-friendly?

Research date: 24 December 2026. "Snippet only" means I saw the fact in a search result but did not open the page behind it. "My estimate" means my own arithmetic or judgement. Patent status is what Google Patents shows, which Google itself says is an assumption and not a legal conclusion.

## Short answer

- The idea is real and has been tried, sometimes at huge scale. The biggest success is one people do not think of as robotics: the coffee capsule. It is a sealed, pre-measured container of fixed shape that drops into one fixed spot and gets pierced.
- Japan's government ran a national "robot-friendly" programme from 2019. Its ready-made-meal arm reported 17 kinds of robot system in real factories by March 2025. It changed containers, crates and recipes as well as robots.
- The closest patent I found covers a robot-arm cocktail station. Its dispensers open when the arm touches them, each press releases a fixed dose, and the controller stores the position of every dispenser. It is listed as active until 2036. But those features are add-ons to a main claim that also needs shaking (plus muddling, blending or straining), a powered cap, and pouring into the glass. A robot that dispenses straight into a fixed mug, with no shaker and no pour, looks different on my reading. That is a question for a patent professional, not a conclusion.
- **Two research projects come closer to the idea than anything else here.** A 2026 University of Malta study redesigned a kitchen around a simple robot, with dispensers for hot water, dry ingredients and milk. A 2022 UCLA project 3D-printed add-ons that let a robot arm press pumps and sprays. Neither shows a finished, camera-free coffee robot (section 2).
- The strongest warning is that a map alone was not enough even for the best example. Opentrons' OT-2 lab robot uses fixed slots and a file describing every container, and users are still told to run a position check before every run. The fix is cheap, though: a person nudges the robot into line and it saves the correction. On the company's newer Flex robot, one check is saved and reused in any slot.
- Most kitchen robots I checked either use cameras or sensors, or never became ordinary consumer products. The ones that scaled left the arm out or moved into factories.

## What the evidence says

### 1. Japan's robot-friendly programme

**What it is.** The economy ministry (METI) and its research agency NEDO set up a task force in 2019 ([RFA guide, June 2026](https://robot-friendly.org/wp/wp-content/themes/robot-friendly/asset/pdf/guidance.pdf)). It covered four areas short of workers: building management, retail, food manufacturing and warehouses. The idea is that users change their workflow to suit the robot, so robots get cheaper and one design can be sold many times ([Impress Watch, 2022](https://www.watch.impress.co.jp/docs/news/1399031.html)).

**Food: what they did.** The Japan Ready-made Meal Association led a four-year project, fiscal 2021 to 2024. By March 2025 it reported 17 types of robot system built with a cumulative 51 food makers and 59 suppliers ([association release, March 2025](https://www.nsouzai-kyoukai.or.jp/wp-content/uploads/2025/03/0318.pdf)).

- A noodle-meal line that needed about 10 people was expected to need 5 fewer, saving about 20 million yen per line per year if fully used. These are the association's own figures, and the saving is a projection ([same release](https://www.nsouzai-kyoukai.or.jp/wp-content/uploads/2025/03/0318.pdf)).
- An early potato-salad robot handled about 250 packs an hour. It sensed contact with the food instead of using cameras, and its weighing error was about 10% on a 130 g portion ([Impress Watch](https://www.watch.impress.co.jp/docs/news/1399031.html)). A later convenience-store version claimed 0 to +6%, depending on the ingredient ([2023 project report](https://www.jara.jp/publications/search_report/2024/rpt-2024003/r5_report_rf_b101.pdf)).
- Custom systems cost 20 to 100 million yen each. The target was 5 million yen or less ([association slides, 2023](https://www.maff.go.jp/j/shokusan/kikaku/jizoku/attach/pdf/index-42.pdf)). In March 2025 getting under 5 million yen was still a goal, not a result ([Shokuhin Shimbun](https://shokuhin.net/118365/2025/03/31/ryutu/souzai/)).

**Food: what they did to containers.** Packaging maker Risupack was the container partner, and its containers were used across all seven steps of the line ([Risupack, March 2024](https://www.risupack.co.jp/risupack_contents/article/2752)). Its robot-friendly tray reportedly has bumps on the sides so stacked trays do not stick together and a robot can lift one at a time. It also has a wide mouth for easy filling, and a broad base for stability on the belt and for labels ([Nikkan Kogyo](https://www.nikkan.co.jp/articles/view/00745386), snippet only; the page would not open).

**Did they publish a container standard?** I found no published dimension standard for meal containers. For the crates, the fiscal 2023 study took the existing Japanese food-crate standard as its starting point and studied the barriers to wider use. It does not say a new crate was unnecessary, and crate work was still listed as a theme in the [March 2025 release](https://www.nsouzai-kyoukai.or.jp/wp-content/uploads/2025/03/0318.pdf). It named mutual use of each other's crates as the most beneficial option ([2023 project report](https://www.jara.jp/publications/search_report/2024/rpt-2024003/r5_report_rf_b101.pdf)). The same report asked for a cheaper robot with lower precision, on the grounds that a robot-friendly set-up does not need as much.

**Elevators and buildings.** This part did produce real standards. The Robot Friendly Asset Promotion Association (RFA), founded in 2022, lists documents covering elevators (B 0001), security doors (B 0002), physical environment classes (B 0003), managing several robots together (B 0004), shared floor and wall markers (B 0005) and disaster systems (B 0006) ([RFA publications](https://robot-friendly.org/publication/)). Results are mixed. A 2025 project report says altering elevator control panels was still expensive and slow, and that some robots which passed early tests failed on site ([Octa Robotics report](https://jara.jp/various/koubo/img/2024/facility_03.pdf)). The RFA says real installations are still to come ([guide, June 2026](https://robot-friendly.org/wp/wp-content/themes/robot-friendly/asset/pdf/guidance.pdf)).

**Retail.** Work ran from fiscal 2022 to 2024 on a shared database of product images and facts such as weight, so that store robots could recognise goods. The 2022 budget was 310 million yen ([Panasonic](https://news.panasonic.com/jp/press/jn221005-1)). Notice the direction: retail gave robots better information about products and did not reshape the products.

**Is it still running in 2026?** Partly. The RFA is active: in 2026 it issued two standards in January, a revised security-door standard in June and a robot-parking guideline in July. The October item is the English version of the June standard ([RFA publications](https://robot-friendly.org/publication/)). The four-year subsidised food project ended with fiscal 2024. The association planned maintenance guidelines for fiscal 2025 ([Shokuhin Shimbun](https://shokuhin.net/118365/2025/03/31/ryutu/souzai/)). I found no METI robot-friendly funding call for fiscal 2026, but METI's own pages refused access, so this is unconfirmed.

### 2. Academic guidelines

The clearest set comes from the Singapore University of Technology and Design. Its 2013 paper gives five principles: observability, accessibility, manipulability, activity and safety ([Mohan et al., ICED13](https://designsociety.org/download-publication/34954/Design+principles+for+robot+inclusive+spaces)). Three of its manipulation rules fit this project almost word for word:

- Anything a robot handles should have a shape, weight and material that is easy to reach, grasp, move and operate.
- Put it at a consistent height, within reach.
- Make it workable with one simple tool, with no wrist twist or finger skill.

For doors, the same paper asks for mechanisms that are easier to push, easier to grasp, or touch-free, and recommends automatic doors over fiddly handles. It argues for changing the space before adding sensors.

These are principles, not dimensions, and the case study is a hospital delivery robot. A 2024 follow-up simulated four cleaning robots in six layouts. It found that a more inclusive space improves access but does not always make the robot more efficient ([SUTD via EurekAlert](https://www.eurekalert.org/news-releases/1046689)). The hospital robot did not handle objects at all, so the paper did not test its handling rules.

**The closest match to this project: a robot-friendly kitchen, University of Malta, 2026** ([Aquilina, Saliba and Fabri](https://www.um.edu.mt/library/oar/bitstream/123456789/149435/1/Designing_homes_and_robots_for_co_existence_a_universal_approach_to_assisted_living_for_older_adults_2026.pdf), found by the second reader). The authors changed the kitchen so the robot could be simpler. They use making instant coffee as their example of breaking a task into steps.

- They replaced the kettle and other pouring jobs with dispensers for hot water, dry ingredients, milk and soap.
- They enlarged buttons, dispenser triggers and taps, resized jugs and containers to about 85 mm across, and chose cups without handles.
- Pressing buttons was easy, especially buttons on a flat, horizontal surface. Lining up with small objects was harder.
- Limits: a person drove the robot by remote control. Only part of the kitchen was built, the rest was simulated, and I saw no success rates. It supports the "change the environment" half of the thesis, not the "no camera, runs alone" half.

**3D-printed add-ons that make ordinary objects robot-friendly: Roman, UCLA, 2022** ([Li et al.](https://arxiv.org/pdf/2205.07437), found by the second reader). The team printed mechanisms for 14 objects or tasks, including a spray bottle, a cooking-oil spray and a hand-sanitiser pump.

- The authors say a pump is nearly impossible for an ordinary two-finger gripper working alone, because one part must hold the bottle while another presses. A holder fixed to the mat would solve that (my inference).
- The gripper uses magnets that grab from about 1 cm away. The authors note that a low-cost arm may be off by more than 5 mm.
- It had no sensing to find objects. A person handed the object over or typed in its position. An RFID tag told the robot which object it was holding.
- The magnetic gripper has its own motor, which drives the printed mechanism.

I found no published guide with dimensions for robot-friendly food or drink containers.

A home example is Kachaka, a Japanese robot that carries furniture. A pin on the robot rises into a slot under a purpose-made wheeled shelf. It cost about US$2,000 with one shelf. It still uses laser scanning and cameras to move around, and it can only carry furniture made for it ([IEEE Spectrum](https://spectrum.ieee.org/warehouse-robots-in-living-room)).

### 3. Kitchen robots with containers in fixed places

| Robot | Containers and docking | Cameras or sensing | What happened |
|---|---|---|---|
| Moley | An early demo had ingredients in containers in marked-out sections; a person measured and set up everything ([Digital Trends](https://www.digitaltrends.com/home/moley-robotics-robo-chef/)) | Patents describe fixed positions plus cameras, 3D sensing and calibration ([US9815191B2](https://patents.google.com/patent/US9815191B2/en)) | Offered at over $335,000 ([Digital Trends](https://www.digitaltrends.com/home/moley-robotics-kitchen-future-ces-2021/)). Current trading status not confirmed |
| Posha (was Nymble) | User chops food and loads separate containers. It began as an arm and changed course ([TechCrunch, 2025](https://techcrunch.com/2025/05/06/meet-posha-a-countertop-robot-that-cooks-your-meals-for-you)). Four ingredient containers and 20 spice pods ([Posha, 2026](https://www.posha.com/stories/what-a-cooking-robot-costs-in-2026---and-who-it-actually-suits)) | Yes, computer vision, for cooking progress | On sale; about $1,500 plus optional $14.95 a month |
| Else Labs Oliver | Automatic ingredient dispensing into one pot (snippet only) | Machine vision (snippet only) | Home version paused in favour of professional kitchens ([The Spoon](https://thespoon.tech/tag/else-labs)); I found nothing newer |
| Samsung Bot Chef | Arms helping at a counter | Unknown. Samsung did not say how much of the demo was scripted ([TechCrunch, 2020](https://techcrunch.com/2020/01/07/samsungs-knife-wielding-robotic-chef-is-all-flash/amp/)) | A concept; I found no product launch |
| Infinite Kitchen (Sweetgreen, now Wonder) | No arm. The bowl moves and turns under fixed dispensers; staff calibrate it each morning, refill it, and add herbs, avocado and fish by hand ([NBC New York](https://nbcnewyork.com/news/business/money-report/inside-sweetgreens-first-automated-location-and-the-salad-chains-plans-to-take-the-tech-nationwide/4450109)) | Not stated | Sale of its maker, Spyce, announced in November 2025 for $186.4 million: $100 million cash and $86.4 million in Wonder stock ([Yahoo Finance](https://finance.yahoo.com/news/sweetgreen-sells-spyce-wonder-186m-163347918.html)). Completed in late December 2025 ([Restaurant Business](https://www.restaurantbusinessonline.com/technology/sweetgreen-completes-sale-spyce-robotics-business-wonder)). In 32 Sweetgreen sites, about 500 bowls an hour claimed ([Fortune, June 2026](https://fortune.com/2026/06/09/marc-lore-robots-make-500-burrito-bowls-an-hour-a-human-can-make-45/)) |
| Hyphen | The bowl travels under the counter and stops beneath each ingredient container (snippet only) | Not stated | Chipotle has tested it since 2023; Cava put in up to $10 million in 2025 and expected tests in 2026 ([Restaurant Dive](https://www.restaurantdive.com/news/cava-chipotle-invest-hyphen-automated-makeline/757450/)) |
| Chef Robotics | Standard catering pans on scales (snippet only) | Yes; the newest model has three cameras (snippet only) | Moved from restaurants to factories; 100 million portions claimed by April 2026 ([TechCrunch](https://techcrunch.com/2026/04/17/chef-robotics-escaped-the-robot-cooking-graveyard-and-says-its-thriving-heres-why/)) |
| TechMagic | Stir-fry robot I-Robo 2; container details not found | Not found | Still adding sites in 2026, including Lawson stores (snippet only) |

The pattern (my reading): the machines that spread keep the ingredient still and move the cup, or they move into factories. The home robot arm is the version that has not spread.

### 4. Capsules: robot-friendly packaging that won

**Locating.** The capsule has one shape and the holder has a matching pocket. A K-Cup is about 46 mm (1.8 in) across the top, 37 mm (1.45 in) at the base and 44 mm (1.75 in) high ([US9232871B2](https://patents.google.com/patent/US9232871B2/en)). The taper guides it into place.

**Piercing.** One needle enters the top and an off-centre needle enters the base ([same patent](https://patents.google.com/patent/US9232871B2/en)). The machine never opens a lid.

**Identifying.** Three approaches exist:

- A Nestlé patent, which appears to match the Vertuo system, describes a ring of about 160 light and dark marks in total round the rim. The machine spins the capsule and reads them with one fixed light sensor, not a camera. A shorter code is repeated inside that ring, at least twice and preferably three to six times, in case part is unreadable. It can carry brewing settings. These figures are the patent's preferred design, not its legal claims ([US9868588B2](https://patents.google.com/patent/US9868588B2/en)).
- Tassimo's barcode tells the machine the water volume, temperature and time ([Make](https://makezine.com/article/maker-news/hacking-the-tassimo-singl)).
- Bartesian's barcode says which spirit to draw and how much alcohol and water to add ([Chowhound](https://www.chowhound.com/1645215/bartesian-cocktail-maker-review/)).

**Dosing.** The factory measures the difficult ingredient and the machine measures only water. That is the most useful answer to "how do you control the measurements?"

**Size.** Keurig reached about 38 million US households in 2022, up from 28 million in 2018 ([annual report](https://www.sec.gov/Archives/edgar/data/1418135/000119312523127140/d456604dars.pdf)). Its US coffee business sold $3.99 billion in 2025, although US pod volume fell 4.8% that year ([2025 10-K](https://filecache.investorroom.com/mr5ir_keurig_drpepper/486/download/KDP%20(Keurig%20Dr%20Pepper%20Inc.)%20Annual%20report%20pursuant%20to%20Section%2013%20or%2015(d)%20(10-K)%202026-02-24.pdf_.pdf)). Nespresso sold about CHF 6.5 billion in 2025 (Nestlé documents, snippet only). PepsiCo bought SodaStream in 2018 for $3.2 billion ([Globes](https://en.globes.co.il/en/article-pepsico-completes-acquisition-of-sodastream-1001263480)). SodaStream's newer gas cylinder clicks in instead of screwing in (snippet only), which is a robot-friendly change made for people.

### 5. Warehouses

Amazon's 2021 certification rules for packages that ship without an extra box ask for a rigid, rectangular, six-sided pack with flat panels and nothing sticking out. The minimum is 152 x 102 x 9.5 mm (6 x 4 x 0.375 in), and the standard class is under 23 kg (50 lb). Plastic bags are never allowed because conveyors can tear them ([Amazon guidelines v10.3](https://assets.aboutamazon.com/e9/12/3e8a35b04ed0bf3f0880b1a40742/amazon-frustration-free-packaging-program-certification-guidelines-v10.3__2021%20(1).pdf)). These rules may have changed since. They are mostly about conveyors and damage, not robot hands.

Amazon's newer robots go the other way and adapt to the products. Sparrow used cameras and AI to identify about 65% of the inventory in 2022 ([TechCrunch](https://techcrunch.com/2022/11/10/amazon-debuts-sparrow-a-new-bin-picking-robot-arm/)). I did not find public pack specifications from grocery automation firms.

### 6. The Opentrons container file

This is the best model to copy. Each container is a small text file that says exactly what the robot needs. I read version 2 of the format in the [Opentrons repository](https://github.com/Opentrons/opentrons/tree/edge/shared-data/labware/schemas).

- **Required:** schema version, file version, namespace, metadata (name and category), brand, parameters (including a unique load name), corner offset from the slot, ordering, outer dimensions, wells and groups.
- **Each well (opening):** shape, x, y and z position, depth, volume, and diameter or side lengths.
- **Optional handling fields:** grip force in newtons, grip height, stacking offsets, pick-up and drop offsets, stack limit and compatible parent.

A real example, a 195 ml reservoir, lists an outer size of 127.76 x 85.48 x 31.4 mm, a 15 N grip force and a 16.8 mm grip height ([definition](https://github.com/Opentrons/opentrons/blob/edge/shared-data/labware/definitions/2/nest_1_reservoir_195ml/2.json)). Version 3 adds explicit "locating features". The repository and its shared-data folder use the Apache 2.0 licence, which allows commercial reuse with notices kept.

It works because the physical shape is standardised. That was a repair, not a starting point: the standard's own foreword says plates from different makers varied and often caused trouble in automated equipment, so an industry group began agreeing dimensions in 1995. Lab plates now share one footprint, 127.76 x 85.48 mm, within ±0.25 mm in the 12.7 mm nearest each corner and ±0.5 mm along the sides ([ANSI/SLAS 1-2004](https://slas.org/SLAS/assets/File/public/standards/ANSI_SLAS_1-2004_FootprintDimensions.pdf)).

**Missing for coffee (my view):** press point, press direction, press depth, press force, dose per press, number of doses, expiry date and cleaning interval.

### 7. Closest patents

These are the nearest I found, not a complete legal search. I mostly read descriptions, because claims were often cut off. The first pass could read claims only in summary, for US10793412B2, US12167817B2 and US7577498B2. The second reader then read all the claims of US10793412B2 and the main claims of the Entegris, Nestlé and 6D Bytes patents.

| Patent | Owner and date | Listed status | What it covers |
|---|---|---|---|
| [US10793412B2](https://patents.google.com/patent/US10793412B2/en) | Carlo Ratti; granted Oct 2020 | Active, to April 2036 | **Closest match.** Robot-arm drink station. Dependent claims add dispensers opened by arm contact, a stored position for each, and a fixed dose per press. The main claim also needs shaking plus muddling, blending or straining, a powered waterproof cap, pouring into the drinking container, an ordering screen or similar input, and a pick-up zone. US fee paid in 2024 |
| [US10815044B2](https://patents.google.com/patent/US10815044B2/en) | 6D Bytes; Oct 2020 | Active, to Jan 2039 | Food kiosk with the robot and all dispensers in predefined positions |
| [US9815191B2](https://patents.google.com/patent/US9815191B2/en) | MBL (Moley); Nov 2017 | Active, to Feb 2035 | Describes a standardised robot kitchen, with fixed positions and a handle that can be gripped only one way |
| [EP3107429B1](https://patents.google.com/patent/EP3107429B1/en) | MBL; Nov 2023 | Active, to Feb 2035 | European member of the same family |
| [US20170348854A1](https://patents.google.com/patent/US20170348854A1/en) and [AU2016370628A1](https://patents.google.com/patent/AU2016370628A1/en) | MBL; filed Dec 2016 | Both abandoned | Kitchen storage with containers that have a long robot handle, codes and locks. The closest on containers |
| [US12167817B2](https://patents.google.com/patent/US12167817B2/en) | Nala Robotics; Dec 2024 | Active, to 2042 | Robot kitchen that tracks a container to a compartment, dispenses, then checks with sensors |
| [US11345519B2](https://patents.google.com/patent/US11345519B2/en) and [US11866229B2](https://patents.google.com/patent/US11866229B2/en) | Entegris; 2022 and 2024 | Active, to 2039 and 2038 | Cap for industrial fluid containers with a groove all the way round, so a robot can grip and release it at any rotation. The claims combine the groove with a sliding ring and latches, not a groove alone |
| [US9868588B2](https://patents.google.com/patent/US9868588B2/en) | Nestlé; Jan 2018 | Active, to 2032 | Code on a capsule rim |
| [US7577498B2](https://patents.google.com/patent/US7577498B2/en) | Motoman, now Yaskawa; Aug 2009 | Expired | Robot arm that takes a cup to an automatic drink dispenser and then to the customer |
| [US5341854A](https://patents.google.com/patent/US5341854A/en) | Alberta hospital group; Aug 1994 | Expired | Drug-mixing robot whose containers have shaped parts for its gripper and sit in known places |

**Printed mats.** I found no patent on a placemat that tells people where to put containers for a kitchen robot. That is a gap in my search, not proof that none exists. The nearest product is Sony's toio toy, whose [printed mats](https://toio.github.io/toio-spec/en/docs/hardware_position_id) carry a pattern that small robots read to find their coordinates. A mat can therefore be a position sensor and not only a picture.

## Numbers to design with

| What | Value | Range or note | Source |
|---|---|---|---|
| Footprint tolerance that works for lab robots | ±0.25 mm near corners | ±0.5 mm elsewhere | [ANSI/SLAS 1](https://slas.org/SLAS/assets/File/public/standards/ANSI_SLAS_1-2004_FootprintDimensions.pdf) |
| Leftover position error Opentrons expects | Millimetre-scale | OT-2: check before every run. Flex: one saved check reused | [Opentrons](https://docs.opentrons.com/ot-2/calibration/labware-offsets/) |
| Grip force on a 195 ml container | 15 N | At 16.8 mm height | [Opentrons file](https://github.com/Opentrons/opentrons/blob/edge/shared-data/labware/definitions/2/nest_1_reservoir_195ml/2.json) |
| K-Cup size | 46 mm top, 37 mm base, 44 mm high | Converted from inches | [US9232871B2](https://patents.google.com/patent/US9232871B2/en) |
| Marks in a capsule rim code | 160 in total | 140 to 180 preferred; the 160 includes 2 to 6 repeats of a shorter code | [US9868588B2](https://patents.google.com/patent/US9868588B2/en) |
| Portion error, early camera-free food robot | about 10% on 130 g | Later version 0 to +6% | [Impress Watch](https://www.watch.impress.co.jp/docs/news/1399031.html); [2023 report](https://www.jara.jp/publications/search_report/2024/rpt-2024003/r5_report_rf_b101.pdf) |
| Fixed-dispenser line speed | about 500 bowls an hour | Company claim | [Fortune](https://fortune.com/2026/06/09/marc-lore-robots-make-500-burrito-bowls-an-hour-a-human-can-make-45/) |
| Amazon minimum pack | 152 x 102 x 9.5 mm | 2021 rules | [Amazon](https://assets.aboutamazon.com/e9/12/3e8a35b04ed0bf3f0880b1a40742/amazon-frustration-free-packaging-program-certification-guidelines-v10.3__2021%20(1).pdf) |
| Possible error of a low-cost arm | more than 5 mm | Authors' remark, not a test | [Roman](https://arxiv.org/pdf/2205.07437) |
| Capture range of a magnetic gripper | about 1 cm | Four neodymium magnets | [Roman](https://arxiv.org/pdf/2205.07437) |
| Starting locator tolerance for a printed mat plate | ±0.5 mm | My estimate: copy the looser lab-plate figure, then test | none |

## Evidence against

1. **Fixed places still need a check.** The OT-2 has a rigid deck, standard containers and exact files, yet Opentrons recommends a position check before every run ([docs](https://docs.opentrons.com/ot-2/calibration/labware-offsets/)). A paper mat and a cheap arm will be worse (my judgement). Two things soften this. The check needs a person's eye, not a camera or AI, and on the newer Flex robot it is saved and reused ([docs](https://docs.opentrons.com/flex/touchscreen/protocol-setup/)). Also, lab robots aim a thin tip into a small well, while pressing a wide pad forgives much more error (my inference).
2. **Even the flagship programme used sensing.** Japan's later bento robots added touch-sensing hands and 3D vision for soft food and food piled loose in a bin ([2023 report](https://www.jara.jp/publications/search_report/2024/rpt-2024003/r5_report_rf_b101.pdf)). Its lines also kept weight checks and AI inspection. The project did not rely on position alone to confirm the result. This counts against the thesis less than it first appears: loose, mixed food is exactly the disorder that pre-filled containers in fixed spots are meant to remove.
3. **Redesigning products is a coordination problem.** Crate standards already existed in Japan, and the project still had to study why firms did not adopt them. Mass-market packaging will not change for one coffee robot. Refillable containers avoid this.
4. **Lock-in can backfire.** Keurig's 2014 brewers rejected unlicensed pods. In early 2015 its sales of brewers and accessories fell 23%, but total sales rose 2% because pods grew. The company's results blamed mainly high shop stocks of brewers ([Vending Market Watch](https://www.vendingmarketwatch.com/coffee-service/news/12071912/keurig-green-mountain-reports-fiscal-second-quarter-2015-results-net-sales-up-2)). TechCrunch blamed the lock. The chief executive said "we were wrong" while discussing the refillable My K-Cup, which the company brought back ([TechCrunch, 2015](https://techcrunch.com/2015/05/08/keurig-ceo-blames-coffee-pod-drm-for-falling-sales/amp/)).
5. **The money is moving towards adaptable robots.** Amazon's Vulcan has done over 500,000 stows of varied items, although skilled people are still much faster ([IEEE Spectrum](https://spectrum.ieee.org/amazon-stowing-robots)).
6. **If everything is fixed, why have an arm?** Capsule machines and Infinite Kitchen reached scale without one. An arm makes sense if it does several jobs, or if learning is the point.
7. **People still do the work.** Posha's owner chops and loads, and Moley's demo was set up in advance. Filling, washing and restocking do not disappear.

## What this means for a coffee robot

These are my inferences from the evidence above.

- **Pre-measure, don't measure.** Let the container set the dose: a fixed-stroke pump, a one-dose chamber or a pre-filled pod. The robot counts presses and never judges amounts.
- **Print sockets, not only pictures.** Use the mat as the map for people, with raised or recessed locators that force each container into place. Copy the capsule's taper so it self-centres.
- **Make each base a different shape,** so milk cannot go in the coffee spot. That gives identification with no camera.
- **Make parts round where the robot touches them.** The Entegris groove works at any rotation. A wide, flat press pad does the same job for a pump.
- **Use one motion.** One straight downward press, at one height, with one tool.
- **Hold containers down as well as in place.** A press pushes down but also tips a tall bottle.
- **Keep three cheap checks:** a switch or scale to show the mug is there, a weight change after each press, and a touch-off point to re-zero the arm. None needs a camera or AI.
- **Publish a container file** modelled on Opentrons, adding press point, stroke, force and dose. I found no kitchen equivalent of the file. The wider idea of a robot-friendly kitchen is not new (see the Malta study in section 2), so the original part would be the open container file plus a robot that runs alone from it.
- **Let the tool forgive error.** Use magnets, funnels or tapers that pull the arm into place from several millimetres away, as Roman does.
- **Hold the bottle in the mat, not in the gripper.** Pressing a pump needs one part to hold and another to push.
- **Iced coffee first is consistent with the evidence.** Cold liquids suit fixed-dose dispensing and avoid near-boiling water.
- **Before selling anything,** have a patent professional read US10793412B2 and US10815044B2.

## Gaps

- METI's own pages returned "access denied". Programme facts come from the food association, the robot industry association, the RFA and press. Fiscal 2026 METI funding is unconfirmed.
- I found no published dimensions for a robot-friendly meal container. The tray features rest on one search snippet.
- I found no current company filing for Moley, and no 2026 update for Else Labs or Samsung Bot Chef.
- Container details for TechMagic were not found. Hyphen, Oliver and Chef Robotics container details are snippet only.
- Nespresso's 2025 sales are snippet only. One search summary mixed up CHF 6.5 and 6.6 billion; the second figure belongs to a different Nestlé division.
- Only US10793412B2 has had every claim read. The others were read from descriptions, summaries or main claims. This is not a legal opinion.
- Current Amazon packaging rules and grocery automation pack specifications were not found.
- I found no independent test of how accurately a robot arm places or presses objects using only a printed mat.

## Sources

1. RFA introduction guide, June 2026. https://robot-friendly.org/wp/wp-content/themes/robot-friendly/asset/pdf/guidance.pdf (official, opened)
2. RFA publications list. https://robot-friendly.org/publication/ (official, opened)
3. Japan Ready-made Meal Association release, 18 March 2025. https://www.nsouzai-kyoukai.or.jp/wp-content/uploads/2025/03/0318.pdf (official, opened)
4. Fiscal 2023 food project report. https://www.jara.jp/publications/search_report/2024/rpt-2024003/r5_report_rf_b101.pdf (official, opened)
5. Association slides to the agriculture ministry, November 2023. https://www.maff.go.jp/j/shokusan/kikaku/jizoku/attach/pdf/index-42.pdf (official, opened)
6. Impress Watch, March 2022. https://www.watch.impress.co.jp/docs/news/1399031.html (news, opened)
7. Shokuhin Shimbun, March 2025. https://shokuhin.net/118365/2025/03/31/ryutu/souzai/ (news, opened)
8. Risupack, March 2024. https://www.risupack.co.jp/risupack_contents/article/2752 (company, opened)
9. Nikkan Kogyo on the Risupack container. https://www.nikkan.co.jp/articles/view/00745386 (news, not opened)
10. Octa Robotics and partners, building project report, 2025. https://jara.jp/various/koubo/img/2024/facility_03.pdf (official, opened)
11. Panasonic, retail product database, October 2022. https://news.panasonic.com/jp/press/jn221005-1 (company, opened)
12. Mohan et al., Design principles for robot inclusive spaces, 2013. https://designsociety.org/download-publication/34954/Design+principles+for+robot+inclusive+spaces (paper, opened)
13. SUTD digital twin study, 2024. https://www.eurekalert.org/news-releases/1046689 (news release, opened)
14. IEEE Spectrum on Kachaka. https://spectrum.ieee.org/warehouse-robots-in-living-room (news, opened)
15. Digital Trends on the Moley demo. https://www.digitaltrends.com/home/moley-robotics-robo-chef/ (news, opened)
16. Digital Trends on Moley at CES 2021. https://www.digitaltrends.com/home/moley-robotics-kitchen-future-ces-2021/ (news, opened)
17. TechCrunch on Posha, May 2025. https://techcrunch.com/2025/05/06/meet-posha-a-countertop-robot-that-cooks-your-meals-for-you (news, opened)
18. Posha cost article, 2026. https://www.posha.com/stories/what-a-cooking-robot-costs-in-2026---and-who-it-actually-suits (company, opened)
19. The Spoon on Else Labs. https://thespoon.tech/tag/else-labs (news, opened)
20. TechCrunch on Samsung Bot Chef, January 2020. https://techcrunch.com/2020/01/07/samsungs-knife-wielding-robotic-chef-is-all-flash/amp/ (news, opened)
21. Yahoo Finance on the Spyce sale, November 2025. https://finance.yahoo.com/news/sweetgreen-sells-spyce-wonder-186m-163347918.html (news, opened)
22. Fortune on Wonder, June 2026. https://fortune.com/2026/06/09/marc-lore-robots-make-500-burrito-bowls-an-hour-a-human-can-make-45/ (news, opened)
23. Restaurant Dive on Hyphen, August 2025. https://www.restaurantdive.com/news/cava-chipotle-invest-hyphen-automated-makeline/757450/ (news, opened)
24. TechCrunch on Chef Robotics, April 2026. https://techcrunch.com/2026/04/17/chef-robotics-escaped-the-robot-cooking-graveyard-and-says-its-thriving-heres-why/ (news, opened)
25. Keurig Dr Pepper 2022 annual report. https://www.sec.gov/Archives/edgar/data/1418135/000119312523127140/d456604dars.pdf (filing, opened)
26. Keurig Dr Pepper 2025 Form 10-K, linked in section 4. (filing, opened)
27. TechCrunch on Keurig 2.0, May 2015. https://techcrunch.com/2015/05/08/keurig-ceo-blames-coffee-pod-drm-for-falling-sales/amp/ (news, opened)
28. Make on Tassimo barcodes. https://makezine.com/article/maker-news/hacking-the-tassimo-singl (news, opened)
29. Chowhound on Bartesian. https://www.chowhound.com/1645215/bartesian-cocktail-maker-review/ (review, opened)
30. Globes on SodaStream, December 2018. https://en.globes.co.il/en/article-pepsico-completes-acquisition-of-sodastream-1001263480 (news, opened)
31. Nestlé 2025 results. https://www.nestle.com/media/pressreleases/allpressreleases/full-year-results-2025 (official, not opened; access denied)
32. Amazon packaging certification guidelines v10.3, 2021, linked in section 5. (official, opened)
33. TechCrunch on Amazon Sparrow, November 2022. https://techcrunch.com/2022/11/10/amazon-debuts-sparrow-a-new-bin-picking-robot-arm/ (news, opened)
34. IEEE Spectrum on Amazon Vulcan. https://spectrum.ieee.org/amazon-stowing-robots (news, opened)
35. Opentrons repository, labware schemas and definitions. https://github.com/Opentrons/opentrons (repository, opened)
36. Opentrons labware offsets. https://docs.opentrons.com/ot-2/calibration/labware-offsets/ (official, opened)
37. ANSI/SLAS 1-2004. https://slas.org/SLAS/assets/File/public/standards/ANSI_SLAS_1-2004_FootprintDimensions.pdf (standard, opened)
38. toio mat position specification. https://toio.github.io/toio-spec/en/docs/hardware_position_id (official, opened)
39. Patents linked in sections 3, 4 and 7, all on Google Patents (patents, opened; claims not always visible)
40. Aquilina, Saliba and Fabri, robot-friendly kitchen study, 2026. https://www.um.edu.mt/library/oar/bitstream/123456789/149435/1/Designing_homes_and_robots_for_co_existence_a_universal_approach_to_assisted_living_for_older_adults_2026.pdf (paper, opened by second reader)
41. Li et al., Roman 3D-printable add-ons, 2022. https://arxiv.org/pdf/2205.07437 (paper, opened by second reader)
42. Opentrons Flex protocol setup. https://docs.opentrons.com/flex/touchscreen/protocol-setup/ (official, opened by second reader)
43. Keurig second-quarter 2015 results, Vending Market Watch. https://www.vendingmarketwatch.com/coffee-service/news/12071912/keurig-green-mountain-reports-fiscal-second-quarter-2015-results-net-sales-up-2 (news, opened by second reader)
44. Restaurant Business on the completed Spyce sale, January 2026. https://www.restaurantbusinessonline.com/technology/sweetgreen-completes-sale-spyce-robotics-business-wonder (news, opened by second reader)
45. NBC New York on the first Infinite Kitchen site. https://nbcnewyork.com/news/business/money-report/inside-sweetgreens-first-automated-location-and-the-salad-chains-plans-to-take-the-tech-nationwide/4450109 (news, opened by second reader)

## Second-reader check

Checked 24 December 2026. All ids start with "robot-friendly-products-".

| Id | Verdict | What changed |
|---|---|---|
| 01 | corrected | Patent, date, status and add-on claims are right. Added that the main claim also needs muddling, blending or straining, pouring, an order input and a pick-up zone. Softened "already patented" in the short answer. |
| 02 | confirmed | Wording matches the OT-2 page. Added that the newer Flex saves one check and reuses it. |
| 03 | corrected | Dimensions and tolerances are right. "Standardised first" was wrong: plates varied for years and the standard fixed that. |
| 04 | confirmed | Counted 11 required fields in the live version 2 file. Licence is Apache 2.0. |
| 05 | confirmed | 51 makers, 59 suppliers, 17 systems, four years from fiscal 2021. No change. |
| 06 | confirmed | About 10 workers, 5 fewer, about 20 million yen per line per year at full use. A projection. No change. |
| 07 | corrected | The report starts from the existing crate standard. It does not say a new crate was unnecessary. Still no container dimensions found. |
| 08 | could-not-check | Page returned an error again. A fresh search extract gave the same features, so it stays "snippet only". |
| 09 | confirmed | Touch-sensing hands and 3D vision AI are in the report. Added that the vision was for loose, piled food, which this concept avoids. |
| 10 | confirmed | 250 packs an hour, no image sensor, about 10% error, 130 g demo setting. It did use a weighing sensor. |
| 11 | corrected | October 2026 item is an English version of the June standard. A July guideline was missing. B 0004 covers managing several robots. |
| 12 | confirmed | 38 million in 2022 and 28 million in 2018. Based on survey data and company estimates. |
| 13 | corrected | About 160 marks is the whole ring, including the repeats. It is a preferred design, not a legal claim. |
| 14 | corrected | Announced November 2025, completed late December 2025. $100 million was cash and $86.4 million was Wonder stock. |
| 15 | confirmed | Spoken claims by Wonder's chief executive, not a measured result. No change. |
| 16 | confirmed | Guidelines M.1 to M.3 match. Fixed a line saying the paper prefers pushes over grips. Its robot handled no objects. |
| 17 | confirmed | Groove, any-rotation grip and both dates are right. Added that the claims need a sliding ring and latches too. |
| 18 | corrected | The 23% fall was brewers and accessories only. Total sales rose 2%, and the company mainly blamed shop stock levels. |

**Biggest gap found:** the first draft missed the University of Malta kitchen (2026) and UCLA's Roman add-ons (2022). Both are now in section 2. They make the idea look more credible and less new.
