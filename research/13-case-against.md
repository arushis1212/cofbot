# The strongest honest case against the idea

Research date: 24 December 2026. This file argues the other side on purpose. "Snippet only" means I saw the fact in a search result but did not open the page. "My estimate" means my own arithmetic. Numbers in square brackets point to the source list. Most pages were read through a tool that extracts answers, so check exact wording before quoting.

## Short answer

The robotics in the idea is sound. The weak part is the reason to build it.

1. **The most damaging argument: once everything is fixed, you no longer need a robot arm.** A fixed mug, a fixed container and a fixed push describe a vending machine. That machine already exists for homes. Nestlé Japan says it shipped about 6.8 million one-button instant coffee machines from 2009 to the end of 2025 [1]. That machine makes hot black coffee by itself. Its latte and iced drinks still need a person to add creaming powder or ice [1].
2. **The job is too small.** Instant coffee takes about a minute. Refilling, washing and realigning can easily take longer than the time saved.
3. **The packaging has to come from someone.** Machines that needed their own special packs have failed even with very large companies behind them.
4. **A mat marks a spot but does not hold it.** People, pets and children move things, and a blind machine will not know.
5. **Cameras and AI are now cheap and improving fast.** They are not good enough for unsupervised homes yet, but "robots can't do this" is a weaker argument every year.

What survives is narrow: the containers and the holder are the invention, the robot is a cheap test tool, and small sensors confirm each step.

## What the evidence says

### 1. If nothing moves, why use an arm?

- Automation engineers have a settled rule. One product or high volume points to a dedicated machine. Many products, frequent changes or odd shapes point to a robot. [Assembly Magazine, rigid vs flexible](https://www.assemblymag.com/articles/91333-motion-control-rigid-vs-flexible) [2], [Assembly Magazine, fixed or flexible](https://www.assemblymag.com/articles/92729-automated-assembly-systems-fixed-or-flexible) [3]
- The first of those articles, from July 2013, prices one powered axis at about $5,000, three axes at $15,000 and a small factory (SCARA) robot at $20,000 to $25,000. Those prices are out of date: a 2024 seller guide puts entry-level Epson SCARA arms at about $8,100 to $15,000 ([Standard Bots](https://standardbots.com/blog/epson-scara-robot-price) [33]). Do not quote the 2013 gap as today's gap. The same article also says that when a job needs many axes, a ready-made robot arm is often cheaper than building a complex machine. [Same source](https://www.assemblymag.com/articles/91333-motion-control-rigid-vs-flexible) [2]
- At hobby scale the gap is also clear. One small hobby pump is $24.95 and moves up to 100 mL a minute, so 150 mL of milk takes at least 90 seconds. The seller warns that the supplied tubing is not rated for food and says to buy food-grade tubing. The price also leaves out the 12 V supply, the electronics to switch it, and a container. It moves liquid only, not coffee powder. [Adafruit](https://www.adafruit.com/products/1150) [4] Parts for one open-source SO-101 arm are about $122 in the US, before the printed parts, containers or holders. [Project README](https://github.com/TheRobotStudio/SO-ARM100) [5]
- A fixed pump also handles the measuring problem well. A bench test of a similar $24.90 pump delivered 9% to 11% less than asked at 20 to 100 mL, but repeated itself to within about 0.5% to 0.7%. A steady error like that can be calibrated out. The test was run by the pump's seller. [DFRobot, December 2026](https://www.dfrobot.com/blog-23157.html) [34]
- In coffee, dedicated machines won on numbers. Costa's self-serve machines, which have no arm, number 15,800 in the UK alone. [World Coffee Portal, October 2026](https://www.worldcoffeeportal.com/news/costa-upgrades-more-than-13-000-express-machines-as-uk-self-serve-market-heats-up/) [6] Briggo, a robot coffee kiosk, had five units active when Costa's owner bought it in 2020, after raising $19 million. [Robot Barista Reckoning, a blog](https://warrantbuffet.substack.com/p/the-robot-barista-reckoning) [7]
- Cafe X, the best-known robot arm cafe, closed its three downtown San Francisco shops in January 2020. The founder said the company had learned what it could there and was moving to airports. [The Spoon](https://thespoon.tech/cafe-x-shuts-down-its-three-downtown-san-francisco-locations/) [8] Its trouble was the business and not a robot that could not make coffee. [Blog analysis](https://warrantbuffet.substack.com/p/the-robot-barista-reckoning) [7]

**When an arm does win:** when the same arm does several different jobs, when recipes change often, or when parts arrive in different shapes and heights [2][3]. A placemat with one coffee recipe has none of these. A set of swappable mats, one per task, would have the first two.

### 2. Who fills it, washes it and fixes it?

**Home robots move work around more than they remove it.**

- In an Oxford study, ten UK homes were given a robot vacuum. Over four weeks, human floor-cleaning time fell from about 3 h 43 min to 1 h 50 min. People then spent some new time in the app, though this shrank as they learned it. Total time the floor was being cleaned rose by about seven hours. [Vrain and Wilson poster, 2025](https://ora.ox.ac.uk/objects/uuid:607b7859-b18d-4351-bd18-cb6a6fdcc04c) [9]
- In a six-month US study of 30 homes with Roombas, one person stopped after a few tries because he had to tidy before every run. Another home gave up after five months of breakdowns, even though it liked the cleaning. [Sung, Grinter and Christensen](https://faculty.cc.gatech.edu/~beki/j16.pdf) [10]
- By month six, folding rugs and clearing wires for the robot had become a habit, and upkeep was a new chore. If the robot was stored out of sight, people forgot it. [Same study](https://faculty.cc.gatech.edu/~beki/j16.pdf) [10]
- A 2004 study of Australian time diaries found that appliances rarely cut women's unpaid housework, and sometimes went with more of it. [Bittman, Rice and Wajcman](https://openresearch-repository.anu.edu.au/items/69e28c23-1065-4788-a26f-39fc09408f25/full) [11] Another researcher disputed the method in the same journal issue, so this is contested (snippet only).

**Kitchen gadgets are often abandoned.**

- A 2023 survey of 2,000 UK adults led to an estimate of 18.2 million rarely or never used kitchen gadgets. Asked why, 28% said they were too much effort. [Material Focus](https://materialfocus.org.uk/?p=22341) [12]
- The closest gadget to this idea did worst. Teasmades, bedside machines that make tea by themselves, had the highest never-used figure of the five gadgets named: 14%. [Same survey](https://materialfocus.org.uk/?p=22341) [12] Treat that number with care. The page words it as 14% of all UK adults, which would be millions of people, yet it also estimates only 185,115 unused teasmades. It may mean 14% of owners, but the page does not say so. The survey was run for a campaign that wants people to recycle gadgets.
- Which? found that 20% of its members with a coffee machine had never cleaned or descaled it. About the same share did so less than once a year. It says to clean a steam pipe after using it for milk, and that separate milk frothers and milk cartridges need extra cleaning because milk hardens inside. It does not give a time or a rule for every milk part. [Which?](https://www.which.co.uk/reviews/coffee-machines/article/how-to-clean-your-coffee-machine) [13]

**The milk problem.** Perishable food should not sit out of the fridge for more than two hours, and should be stored at 4 °C (40 °F) or below. [University of Illinois Extension](https://extension.illinois.edu/food/keeping-food-cold) [14] A mat on a counter breaks that rule by mid-morning unless milk is chilled, shelf-stable and single-serve, or carried out each time by a person. If a person carries the milk to the mat, most of the job is done.

**The time sum (my estimate).**

| Step | Assumption | Per week |
|---|---|---|
| Time saved | 2 cups a day, 60 s by hand, 15 s still needed to place and collect the mug, so 45 s saved | 10.5 min |
| Moving milk | 30 s a day | 3.5 min |
| Washing milk parts | 90 s a day | 10.5 min |
| Refill, wipe, realign | one session | 5 min |
| **Result** | 10.5 minus 19 | **about 8.5 min lost** |

With shelf-stable liquid and no milk line, the daily jobs vanish and the result is about 5.5 minutes saved a week, or a little under 5 hours a year. That is a reason to enjoy building it. It is not a strong reason to buy it.

The loss depends almost entirely on one guess: 90 seconds of milk washing every day. If milk stays in its own pump bottle in the fridge and the parts are washed once a week, the same sum comes out at about 0.5 minutes gained, which is break-even. So the fair statement is "little or no time saved with fresh milk", not a firm loss of 8.5 minutes.

### 3. What goes wrong when people, pets and children move things

- **A robot arm at a table broke a child's finger.** At a Moscow chess event in July 2022, a chess robot gripped a seven-year-old's finger after he moved sooner than officials said he should have. Chess officials said it had played in public for many years (over a decade in one report, 15 years in another) without such an accident. [Moscow Times](https://www.themoscowtimes.com/2022/07/25/russian-chess-playing-robot-breaks-child-prodigys-finger-a78394) [35] [Chess.com](https://www.chess.com/news/view/7-year-olds-finger-broken-by-chess-playing-robot) [15] Neither report says what sensors it had, so it does not prove that a missing camera was the cause. It is the closest match I found to this idea: an arm, a marked board, known squares and a person reaching in.
- **Robot vacuums and pet mess.** Earlier Roombas were known for spreading dog mess across floors. iRobot treated it as a serious engineering problem and trained its next model on tens of thousands of images. [TechCrunch, 2021](https://techcrunch.com/2021/09/09/actuator-4/) [16] The maker's fix for a changing home was to add sight.
- **Early Roombas broke things.** In the 30-home study they broke a full-length mirror, swallowed toys and damaged furniture before people rearranged their homes. [Sung et al.](https://faculty.cc.gatech.edu/~beki/j16.pdf) [10]
- **Cheap sensors are not a cure by themselves.** A cat reportedly died in a generic self-cleaning litter box when its door closed. A reviewer blamed a design that turns dangerous if a sensor misses the cat. This is one owner's account, not an official finding. [Cats.com](https://cats.com/news/self-cleaning-litter-box-allegedly-killed-cat) [17] The lesson is to keep force low enough that a missed detection cannot hurt anyone.

### 4. Will AI robots make robot-friendly packs unnecessary?

**Evidence that they will**

- An AI-controlled pair of arms made espresso on a commercial machine with success in the 90%-plus range, using three cameras. The paper also says it ran for 13 hours in a row. The 90%-plus figure is a range covering several tasks, not an exact espresso score. It was measured on one task, a double espresso, after the robot had been trained and corrected on that same job. [Physical Intelligence paper, November 2025](https://arxiv.org/html/2511.14759v2) [18] It used an ordinary commercial espresso machine, grinder and cup, and the paper mentions no robot-friendly packs.
- Figure tested its humanoid in 30 homes it had never seen, in September 2026. It finished 237 of 420 full chores, or 56%. The same setup without the new pretraining managed about 8%. Company-run test. [Humanoids Daily](https://www.humanoidsdaily.com/news/figure-helix-2-5-30-unseen-homes) [19]
- Sunday Robotics reported 99.8% success folding 1,860 garments in 20 homes in December 2026. This is the developer's own number, relayed by a news site, and people sometimes helped remotely. The robot is not on sale. [World Today News](https://www.world-today-news.com/sunday-robotics-memo-robot-folds-laundry-autonomously-in-20-house-beta-test/) [20]

**Evidence that they will not, or not soon**

- 56% means failing almost half the time. Tidying toys, the messiest of the three chores, worked 40% of the time [19]. The test had no liquids or food (snippet only).
- The 1X NEO home humanoid lists at $20,000 or $499 a month. [Delivery tracker, October 2026](https://robotsforthat.com/guides/1x-neo-delivery-date/) [21] Whether anyone has one yet is disputed. One trade site reported first deliveries to developers and some consumers on 3 December 2026, with staff able to guide it remotely through tasks it has not learned. [RobotToday](https://robottoday.com/industry-briefing/1x-technologies-begins-first-neo-home-humanoid-robot-deliveries-with-remote-expert-support/19616) [22] Another tracker, dated 5 December 2026, found no 1X announcement of a customer delivery and still listed it as pre-order. [Human Robots](https://www.humanrobots.si/neo-robot-price-1x-neo-delivery/) [36] I found no owner's account, so treat deliveries as unconfirmed.
- Rodney Brooks, co-founder of iRobot, predicts robot hands will stay far behind human hands past 2036. He puts an affordable robot that can get around a typical US home no earlier than 2035. [Predictions scorecard, January 2026](https://rodneybrooks.com/predictions-scorecard-2026-january-01/) [23] He sells warehouse robots, so he is not neutral.
- The same essay reports that Agility, a humanoid maker, sees homes as a decade or more away [23].

**The argument for changing the world instead**

- IEEE Spectrum has argued that small changes to household objects could bring capable robots home much sooner than waiting for them to handle mess. It shows cups with a second handle for the robot, notched plates and tagged bed sheets. [IEEE Spectrum](https://spectrum.ieee.org/will-we-redesign-our-homes-for-robots) [24]
- Brooks describes this already happening in shipping. Companies choose bag plastics that will not tear under a robot's suction cup, and once the pick is chosen the grab needs almost no feedback [23]. This is the best single fact in favour of the thesis.

**My reading:** AI robots will probably be able to work a normal milk carton before any packaging company makes a robot-friendly one for homes. But a pack that is easy to grip and gives a fixed dose helps an AI robot too. The safe bet is a pack that helps every robot, and people with weak hands, rather than one that only a blind robot needs.

### 5. Why packaging companies will not move first

- **Barcodes had the same standoff.** Food makers did not want to redesign labels while few stores had scanners, and stores did not want scanners while few packs had codes. Consultants estimated that three-quarters of goods and about 8,000 supermarkets were needed before it paid. For groceries, the standoff eased through years of lobbying by the industry committee, new government label rules in 1973 that forced redesigns anyway, cheaper computers and scanners, and the end of price-sticker laws. Kmart and Walmart came later: in the 1980s they required clothing makers to add codes, which spread barcodes beyond groceries. [Richmond Fed](https://www.richmondfed.org/publications/research/econ_focus/2014/q2/economic_history) [25] Five years or so after the first scan in 1974, only about 1% of US grocery stores had scanners. [Slate](https://slate.com/technology/2024/05/barcode-history-technology-controversy.html) [26]
- **Tooling needs volume.** One US bottle maker says a custom mould costs $16,000 to $220,000 and typically suits products selling at least 500,000 to 1 million units a year. [Pretium](https://www.pretiumpkg.com/?p=377) [27] Another supplier sets the bar lower, at about 100,000 a year with runs of 25,000. [SKS Bottle](https://www.sks-bottle.com/info/CustomMolds.html) [37] Both are far beyond a first test, but the lower figure is reachable for a small brand.

| Format that failed | Price | What happened |
|---|---|---|
| Keurig Kold (cold drink pods) | About $365 to $370 machine, $0.99 to $1.29 a drink | Launched October 2015, ended June 2016. Too dear, too big, too slow. [FoodNavigator](https://www.foodnavigator.com/Article/2016/06/10/Price-size-and-consumer-audience-led-to-failure-of-Keurig-Kold/) [28] |
| Juicero (juice packs squeezed by a machine) | $699, later $399; packs $5 to $7 | Shut September 2017, about 16 months after launch. Too small to bring costs down. [Fortune](https://fortune.com/2017/09/01/juicero-is-shutting-down/) [29] Reporters found the packs could be squeezed by hand (snippet only). |
| Drinkworks (cocktail pods, backed by AB InBev and Keurig) | $300; pods $4 to $5 | Trial launch 2018, national June 2020, closed December 2021. That is about three years in all, and 18 months after going national. No official reason. [Whiskey Wash](https://thewhiskeywash.com/lifestyle/drinkworks-maker-of-pod-based-home-cocktail-machines-has-its-last-call/) [38] [Food Dive](https://www.fooddive.com/news/keurig-for-cocktails-abruptly-decides-to-shutter-operations/611684/) [30] |

Juicero is the warning closest to home. It was a robot that squeezed a special pack, and people noticed that hands could do it.

### 6. Where the premise needs correcting

1. **"Robots are bad at picking things up" is wrong when the object is always in the same place.** In one 2026 study, a robot replaying recorded moves on containers in their original spots gripped and finished 75 of 75 times. The same robot using cameras and AI, with containers moved around, gripped 64% to 73% of the time. [Study](https://arxiv.org/html/2610.29692) [31] Two limits: this was an expensive lab robot with a human-like hand, and each run copied a human-guided move for that exact layout. A cheap printed arm still has to prove it can do the same.
2. **The hard part of pouring is the amount.** In that same study the robot judged the pour from a force sensor in its wrist, with no scale to check against. In 37 of those runs the reading was used uncorrected, and the pour missed targets of 100, 200 and 300 g by an average of 67, 95 and 124 g. In the other 38 runs the reading was corrected, and the average miss was 13, 21 and 25 g [31]. The grip was perfect and the drink was still wrong. This is about free pouring. It does not show that a pump or fixed-dose container has the same problem, and the pump test above suggests it does not [34].
3. **"Robots are good at squeezing" is only half true.** Squeezing is easy. Squeezing out the same amount each time is not. The container must do the measuring.
4. **"No AI and no camera" does not have to mean "no sensors".** A switch under the mug, a scale and a limit on pushing force are cheap and need no AI.
5. **"No camera" saves less than it seems.** A hobbyist's SO-101 arm with two small USB cameras and AI trained on 30 examples worked 5 out of 5 times from one fixed start, but 3 out of 7 when the start was moved. [OpenELAB](https://openelab.io/blogs/learn/so-arm101-pick-and-place-lerobot-act-case-study) [32] That fits the idea that a fixed position helps an AI robot too. It is a hint and not proof: the two tests used different training sets, each moved start was tried once, and the write-up itself warns against comparing them directly. Nobody tested the arm without cameras, so it says nothing about whether removing them costs anything.
6. **"The environment never changes" is not a fact about homes.** It has to be built and enforced, with posts, sockets, magnets or a tray.

## Numbers to design with

| What | Value | Range | Source |
|---|---|---|---|
| Time saved per cup | 45 s | 30 to 50 s | My estimate |
| Weekly upkeep the design can afford at 2 cups a day | under 10 min | 7 to 12 min | My estimate |
| Milk out of the fridge | 2 h at most | none | [14] |
| Fridge temperature | 4 °C (40 °F) or below | none | [14] |
| Pump alternative (pump only) | $24.95, up to 100 mL/min | $19.96 to $24.95 by quantity; add power, switch electronics and food-grade tubing | [4] |
| Cheap pump repeatability, 20 to 100 mL | about 0.5% to 0.7% scatter | 9% to 11% under target until calibrated | [34] |
| One open-source arm, parts | about $122 | $122 to $125 (US, EU €124) | [5] |
| Six steps, each 99% reliable | 94% of cups right | 90% at 98.3% each | My estimate: 0.99^6 = 0.94 |
| Step reliability for one bad cup in 100 | 99.83% | none | My estimate: 0.99^(1/6) |
| Custom bottle mould | $16,000 to $220,000 | 100,000 to 1 million a year, by supplier | [27][37] |

At 2 cups a day, 94% means a failed cup about every eight days (1 / (2 x 0.06)).

## Evidence against

These points cut against the case made above, so they favour the original idea.

- Nestlé's 6.8 million machines [1] prove people want one-button instant coffee. They also suggest that a fixed machine with a refillable tank and no AI works at home. The count is shipments since 2009, not machines still in use. It also leaves a gap: the machine does not add milk or ice, which is exactly the iced milk coffee this idea starts with.
- Keurig Kold, Juicero and Drinkworks failed mostly on price, not because fixed-position dispensing failed.
- Barcodes did win. By 1989 more than half of US grocery sales used them [26]. Slow is not the same as never.
- For someone who cannot lift a kettle, or who has a tremor, a minute saved is the wrong measure. I did not find a study of this for coffee.
- The strongest AI robot numbers come from the companies selling them.
- Thirty Roomba homes and ten UK homes are small samples. Neither tells us how many homes give up on robots in general.

## What this means for a coffee robot

**The narrowest version that survives:**

> For one repeated task, on a tray that physically holds each item in place, a cheap robot with no camera and no AI can work well, provided the containers set the dose, small sensors confirm each step, and the same robot can be moved to other tasks by swapping the tray and containers.

What to change because of this:

1. **Make the holder and containers the project.** Print sockets, not just a map.
2. **Test the containers by hand first, then with a simple push mechanism, then with an arm.** If the simple mechanism does it all, the arm has lost.
3. **Compare against a fixed rival:** two pumps and a mug switch. The arm must do something that rival cannot.
4. **Prove a second task.** Swapping mats is the only good answer to "why not a vending machine?"
5. **Start with a shelf-stable or single-serve liquid.** Fresh milk brings the cleaning and the two-hour limit.
6. **Fit existing packs.** A printed adapter around a pump bottle needs no packaging company.
7. **Keep force low and stop when something is touched.** Assume a child will reach in.

**When I would tell them to stop:**

| Stop if | Why |
|---|---|
| The goal is only to get coffee | Buy a machine. It already exists |
| After 30 days, weekly upkeep is longer than the time saved | The robot is a chore |
| Two pumps and a switch match it on every drink, and no second task is planned | The arm adds nothing |
| Fewer than 95 of 100 cups are right with the containers seated | The containers are not doing the measuring |
| It fails without noticing even once in 100 tries with the mug missing | Not safe to leave running |
| It needs a new pack that a food company must make before anyone can use it | The barcode standoff, without a Walmart |
| It can push hard enough to hurt a finger and cannot sense contact | Redesign before anyone else uses it |

If the goal is to learn, or to show that packaging can be designed for robots, most of these are lessons and not reasons to quit. The thresholds are my judgement, not a standard.

## Gaps

- I found no study measuring human time saved by automating instant coffee. The sum above uses my own assumptions.
- I could not open the well-known nine-home Roomba study (Fink and others, 2013), so I do not report how many homes gave up.
- The full 2025 Oxford and IIASA vacuum paper was blocked. I used the authors' poster. Its app-time chart (24 and 15 minutes) was not clearly labelled in the text I could read.
- I found no survey asking owners whether cleaning was why they gave up a coffee machine.
- Costa's count excludes an official split between arm and non-arm machines. "No arm" is my description of the Express design. The figure of five Briggo units comes from a blog, although a 2020 local news result agrees (snippet only).
- I found no report on the chess robot's sensors, and no official finding on the litter box case.
- 1X deliveries rest on one trade site, not a named customer, and another tracker contradicts it.
- I did not check a current price for a small USB camera.

## Sources

| No. | Title and link | Type | Opened? |
|---|---|---|---|
| 1 | [Nestlé Japan, Barista kotone release, August 2026](https://digitalpr.jp/r/140867) | Official, press release | Yes |
| 2 | [Assembly Magazine, Motion control: rigid vs flexible](https://www.assemblymag.com/articles/91333-motion-control-rigid-vs-flexible) | News, trade | Yes |
| 3 | [Assembly Magazine, Fixed or flexible?](https://www.assemblymag.com/articles/92729-automated-assembly-systems-fixed-or-flexible) | News, trade | Yes |
| 4 | [Adafruit peristaltic pump 1150](https://www.adafruit.com/products/1150) | Retailer | Yes |
| 5 | [SO-ARM100 / SO-101 README](https://github.com/TheRobotStudio/SO-ARM100) | Repo | Yes (raw README file) |
| 6 | [World Coffee Portal, Costa Express upgrade, 21 October 2026](https://www.worldcoffeeportal.com/news/costa-upgrades-more-than-13-000-express-machines-as-uk-self-serve-market-heats-up/) | News | Yes |
| 7 | [The Robot Barista Reckoning](https://warrantbuffet.substack.com/p/the-robot-barista-reckoning) | Blog | Yes |
| 8 | [The Spoon, Cafe X closures](https://thespoon.tech/cafe-x-shuts-down-its-three-downtown-san-francisco-locations/) | News | Yes |
| 9 | [Vrain and Wilson, Energy Demand Detectives poster](https://ora.ox.ac.uk/objects/uuid:607b7859-b18d-4351-bd18-cb6a6fdcc04c) | Paper, poster | Yes (PDF text) |
| 10 | [Sung, Grinter and Christensen, Domestic Robot Ecology, 2010](https://faculty.cc.gatech.edu/~beki/j16.pdf) | Paper | Yes (PDF text) |
| 11 | [Bittman, Rice and Wajcman, Appliances and their impact, 2004](https://openresearch-repository.anu.edu.au/items/69e28c23-1065-4788-a26f-39fc09408f25/full) | Paper | Abstract only |
| 12 | [Material Focus, unused kitchen gadgets, June 2023](https://materialfocus.org.uk/?p=22341) | Other, campaign survey | Yes |
| 13 | [Which?, How to clean your coffee machine](https://www.which.co.uk/reviews/coffee-machines/article/how-to-clean-your-coffee-machine) | Other, consumer group | Yes |
| 14 | [University of Illinois Extension, Keeping food cold](https://extension.illinois.edu/food/keeping-food-cold) | Official | Yes |
| 15 | [Chess.com, finger broken by chess robot, 2022](https://www.chess.com/news/view/7-year-olds-finger-broken-by-chess-playing-robot) | News | Yes |
| 16 | [TechCrunch, iRobot's poop problem, 2021](https://techcrunch.com/2021/09/09/actuator-4/) | News | Yes |
| 17 | [Cats.com, self-cleaning litter box](https://cats.com/news/self-cleaning-litter-box-allegedly-killed-cat) | News | Yes |
| 18 | [Physical Intelligence, pi*0.6 paper, November 2025](https://arxiv.org/html/2511.14759v2) | Paper, company | Yes (13-hour figure snippet only) |
| 19 | [Humanoids Daily, Helix 2.5 in 30 homes, September 2026](https://www.humanoidsdaily.com/news/figure-helix-2-5-30-unseen-homes) | News | Yes |
| 20 | [World Today News, Memo beta, December 2026](https://www.world-today-news.com/sunday-robotics-memo-robot-folds-laundry-autonomously-in-20-house-beta-test/) | News | Yes |
| 21 | [There's A Robot For That, NEO delivery date](https://robotsforthat.com/guides/1x-neo-delivery-date/) | Other, tracker | Yes |
| 22 | [RobotToday, first NEO deliveries, 3 December 2026](https://robottoday.com/industry-briefing/1x-technologies-begins-first-neo-home-humanoid-robot-deliveries-with-remote-expert-support/19616) | News | Yes |
| 23 | [Rodney Brooks, Predictions Scorecard, 1 January 2026](https://rodneybrooks.com/predictions-scorecard-2026-january-01/) | Other, expert essay | Yes |
| 24 | [IEEE Spectrum, Will we redesign our homes for robots?](https://spectrum.ieee.org/will-we-redesign-our-homes-for-robots) | News | Yes |
| 25 | [Richmond Fed, Economic History, 2014](https://www.richmondfed.org/publications/research/econ_focus/2014/q2/economic_history) | Official | Yes |
| 26 | [Slate, barcode history, 2024](https://slate.com/technology/2024/05/barcode-history-technology-controversy.html) | News | Yes |
| 27 | [Pretium Packaging, custom moulds](https://www.pretiumpkg.com/?p=377) | Official, supplier | Yes |
| 28 | [FoodNavigator, Keurig Kold, June 2016](https://www.foodnavigator.com/Article/2016/06/10/Price-size-and-consumer-audience-led-to-failure-of-Keurig-Kold/) | News | Yes |
| 29 | [Fortune, Juicero shutting down, 2017](https://fortune.com/2017/09/01/juicero-is-shutting-down/) | News | Yes |
| 30 | [Food Dive, Drinkworks closing, 2021](https://www.fooddive.com/news/keurig-for-cocktails-abruptly-decides-to-shutter-operations/611684/) | News | Yes |
| 31 | [Pouring study with replay controls, 2026](https://arxiv.org/html/2610.29692) | Paper | Yes |
| 32 | [OpenELAB, SO-ARM101 case study](https://openelab.io/blogs/learn/so-arm101-pick-and-place-lerobot-act-case-study) | Retailer blog on a hobby project | Yes |
| 33 | [Standard Bots, Epson SCARA prices, August 2024](https://standardbots.com/blog/epson-scara-robot-price) | Robot seller's guide | Yes |
| 34 | [DFRobot, peristaltic pump bench test, December 2026](https://www.dfrobot.com/blog-23157.html) | Seller's own test | Yes |
| 35 | [Moscow Times, chess robot, July 2022](https://www.themoscowtimes.com/2022/07/25/russian-chess-playing-robot-breaks-child-prodigys-finger-a78394) | News | Yes |
| 36 | [Human Robots, NEO price and delivery, 5 December 2026](https://www.humanrobots.si/neo-robot-price-1x-neo-delivery/) | Other, tracker | Yes |
| 37 | [SKS Bottle, custom moulds](https://www.sks-bottle.com/info/CustomMolds.html) | Official, supplier | Yes |
| 38 | [The Whiskey Wash, Drinkworks closing](https://thewhiskeywash.com/lifestyle/drinkworks-maker-of-pod-based-home-cocktail-machines-has-its-last-call/) | News | Yes |

## Second-reader check

Checked 24 December 2026. I opened every cited page for these 18 claims, plus second sources where a number mattered.

| ID | Verdict | What changed |
|---|---|---|
| counter-case-01 | Corrected | Numbers and price are right. Added that the machine makes hot black coffee and that creaming powder and ice are added separately, so it does not cover iced milk coffee |
| counter-case-02 | Corrected | Quotes are right, but the article is from July 2013. Entry SCARA arms are now nearer $8,100 to $15,000. The article also says an arm can be cheaper than a complex multi-axis machine |
| counter-case-03 | Corrected | Sums are right. The result rests on the guess of 90 s of milk washing a day; weekly washing makes it break-even. The Which? page is narrower than stated |
| counter-case-04 | Corrected | Numbers are right. Now says it was a wrist force sensor on an expensive robot, free pouring only, and that the corrected figures come from 38 other runs |
| counter-case-05 | Corrected | Kold and Juicero hold. Drinkworks lasted about three years from its 2018 trial, so "quickly" does not fit it |
| counter-case-06 | Corrected | The thresholds hold. Kmart and Walmart orders were to clothing makers in the 1980s and did not break the grocery standoff |
| counter-case-07 | Corrected | Pretium's numbers hold. A second supplier quotes about 100,000 a year |
| counter-case-08 | Confirmed | None |
| counter-case-09 | Confirmed | None. The rise in total time includes the robot's own running time |
| counter-case-10 | Corrected | The 14% teasmade figure clashes with the same page's count of 185,115 unused teasmades. Caution added |
| counter-case-11 | Confirmed | Added a second source. Neither gives the sensors, so it is not evidence about cameras |
| counter-case-12 | Corrected | 90%-plus is a range across tasks, for one drink the robot had been trained on. The 13-hour run is in the paper itself |
| counter-case-13 | Confirmed | None |
| counter-case-14 | Corrected | Price holds. Deliveries are disputed: another tracker found none announced as of 5 December 2026 |
| counter-case-15 | Confirmed | None |
| counter-case-16 | Corrected | Scores hold. The source warns the two tests are not a fair comparison, and no camera-free test was run |
| counter-case-17 | Confirmed | None |
| counter-case-18 | Corrected | Prices hold, but it compared a bare pump with a nearly complete arm kit. Supplied tubing is not food rated, and the pump does not handle powder |

**The most useful addition:** a seller's bench test of a $24.90 pump found it repeats to within about 0.5% to 0.7% at 20 to 100 mL once its steady 9% to 11% shortfall is calibrated out [34]. That answers much of the "how do you control the measurements" question, and it strengthens the case for a fixed pump over an arm.
