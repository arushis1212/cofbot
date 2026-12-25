# What happened to machines and robots that make coffee and drinks

Research date: 24 December 2026. "Snippet only" means I saw the fact in a search result but could not open the page. "My estimate" means my own arithmetic. Bracketed numbers such as [12] point to the source list at the end.

## Short answer

1. **The no-camera half of the idea is already proven.** The best-known robot cafe was hard-coded, with no machine learning. Bar optics, vending machines and home coffee machines all measure without a camera. Most still have a simple sensor or two, and Cafe X's airport site did have cameras, whose purpose the report does not explain [1].
2. **The arm is the weak half.** For one drink, a fixed machine wins on speed, price and number in use. An instant-drink dispenser makes 300 to 450 small cups an hour. Robot arm kiosks are usually rated at 40 to 120, and one vendor says to expect about 70% of the rating in practice [19].
3. **Dosing is solved by containers that trap a fixed amount, not by a clever robot.** A pub optic gives 25 ml when something pushes its arm up and holds it there until the chamber drains. Nestlé's home machine doses about 2 g of instant coffee from a tank, and about 6.8 million machines in that range have shipped.
4. **Powder and moisture are the main technical enemy.** Baby Brezza is accused of exactly this: looking automatic while giving about 15% too little powder without telling anyone. The company disputes it.
5. **Most robot coffee companies struggled on money and upkeep, not on whether the robot could do it.** Somebody still has to refill milk, empty waste and clean, every day.

The concept survives if the containers do the measuring and the robot only pushes, squeezes and moves the mug. An arm earns its place only if it does several different jobs, or if the robot itself is the point.

## What the evidence says

### Robot arm baristas: what became of each one

| Company | How it works, and whether it sees | Price and speed | Status, late 2026 |
|---|---|---|---|
| **Cafe X** (US, about 2015) | Industrial arm. Reported as hard-coded, no machine learning. Weighs the ice and adds more if short [1] | Listed at $200,000 in 2020 [2]; $285,000 plus $15,000 a year later (snippet only, Republic page). 120 cups/hour, per a competitor [3] | Closed three San Francisco cafes, then its airport sites, in 2020 [2]. A competitor's July 2026 page still lists it at San Francisco airport and elsewhere [4]. Alive but small |
| **Briggo / Costa BaristaBot** (US, 2008) | Enclosed kiosk; arms move cups along a line. Checks each drink against specification and remakes bad ones [5] | About 100 cups/hour, 800 cups between refills [5][6] | Bought by Costa (Coca-Cola) in 2020; its 52 kiosks were rebranded BaristaBot [7][51]. By May 2024 a trade report already called that brand discontinued and announced a replacement kiosk, Costa Coffee Creations [51]. Costa's robot machines were reported leaving Austin airport in March 2025 [52]. One secondary report says the project was cancelled in May 2025 because the machine was expensive [8] |
| **Truebird** (US, 2018) | No arm. Magnets slide cup holders across glass [9] | Not published | Its own undated page lists two New York sites open [10]. It planned five by the end of 2019 [9] |
| **Rozum Cafe** (Belarus) | Arm plus espresso machine. Its FAQ does not mention cameras [11] | Up to 400 cups per 24 hours, about 60 minutes of upkeep per shift, quote-only price [11] | I found no reliable 2026 news |
| **Artly** (US, about 2020) | The camera-and-AI approach. The camera checks latte art, cup position and ingredient levels [12] | $68,000 to $88,000 per robot, per a competitor quoting Artly's public price [3] | Raised $8.8M in December 2026 ($23M total). Reports 1M+ cups and 40+ sites. Also moving into selling robot-training software [13] |
| **Ella** (Crown Digital, Singapore) | Arm in a kiosk. Drinks handed over in pigeonholes [14] | Claimed up to 200 cups/hour; 100,000+ cups in 2022 [14] | Announced 30 metro stations by the end of 2022 [15]. I could not confirm that happened, or its status after 2023 |
| **b;eat** (South Korea) | Robot cafe chain | Not checked | About 270 stores, yet five straight loss years. 27.5bn won lost over 2020 to 2024, with debts above assets [16]. Announced a first Tokyo store for August 2026 [17] |
| **root C** (Japan) | Unmanned stand; order by app | Not published | About 15 sites in March 2026; 8.56bn yen raised in total [18] |
| **Artidyn, Oli** (newer entrants) | Artidyn: six-axis arm kiosks. Oli: three depth cameras [3] | Artidyn $27,000 to $42,000, 40 to 70 cups/hour rated, so about 28 to 49 in practice by its own 70% rule [19]. Oli $59,000 [3] | Selling in 2026. All figures are vendor claims |

Nala Robotics sells kitchen robots, but I found no barista product. I could not find a company called MOTION Coffee.

Three patterns stand out.

- **Sales per site are thin.** b;eat's 2024 sales were 7.4bn won across about 270 stores [16]. My estimate: 7.4bn ÷ 270 ÷ 365 is about 75,000 won per store per day, assuming all sales come from stores.
- **Blind robots worked, and gripping was the visible fault.** A reporter saw the Cafe X arm fail a couple of times because its gripper did not suit the cups. The planned fix was a different gripper, not a camera [1]. This was one visit, reported in December 2019, and the article does mention cameras at the airport site. That supports designing containers for the robot.
- **"Robot" did not mean "no people".** Cafe X had an attendant at each bar [1]. Artly's staff still refill beans, milk, cups and syrup [12].

### Drink robots that work blind, and how they measure

- **Bar optics are the closest existing product to this idea.** The UK approval certificate for one describes an upside-down bottle feeding a clear chamber. Pushing the arm fully up seals the bottle, opens an air valve and drops 25 ml. Letting go refills it. Larger cups give 35 or 50 ml. It even empties fully when mounted slightly crooked [20]. No sensor is needed. The pusher must reach the top, hold until the chamber drains, then let go and wait for the refill, so it needs a generous pause but not a precise one. UK guidance gives a permitted error of plus or minus 0.7 ml for a 35 ml measure, which is 2% [53]. **Two warnings.** The certificate says plain water sometimes fails to fill the chamber properly [20]. A bar supplier says thick or sugary liquids such as Baileys can clog optics, affect accuracy and make them stick [54][55]. Milk and sweet concentrate are therefore not proven in an optic.
- **The Inebriator is almost this concept already built.** This hobby machine carries a glass along a line of upside-down bottles, and motors push the glass up against each optic. Mixers come through pressurised tubes [21]. It is not fully blind: another write-up says a force sensor detects that a glass has been placed [56].
- **A hobby cocktail machine written up by Raspberry Pi's magazine** measures by running squeeze-tube pumps for a set time. The builder reports two useful problems. Joining seven tubes into one caused backflow and leaks, and 3D-printed connectors were rejected as not food-safe [22].
- **Bartesian** (capsule cocktails) uses a flow sensor. Its patent describes pouring until the sensor reads the target, for example 1.5 oz (44 ml), then switching liquid [23].
- **Barsys 360** (from $375) has six canisters, which it says are calibrated to a tenth of an ounce (about 3 ml). It asks for a rinse whenever ingredients change [24].
- **Botrista** makes cold drinks from liquids in about 20 seconds. A worker presses a button and does the final pour [25]. It has raised $120M and was in 34 US states by 2024 [26]. This may be the strongest commercial sign for cold liquids first and no arm.
- **Makr Shakr's Toni** uses two arms, 158 hanging bottles and 80+ drinks an hour [27]. It launched at 99,000 euros [28]. I found no published method or tolerance for its pours.

### Instant coffee machines: storing, dosing, mixing, blocking steam

**Vending style.** Powder sits in dry canisters. A motor-driven screw pushes powder into a small mixing bowl, hot water swirls it, and it runs through a hose to the cup.

- Newco's service page shows how accuracy is set. The screw runs for 30 seconds into a cup, a person weighs the powder, and types in the grams. Defaults are 156 g for chocolate and 90 g for milk [29]. My estimate: that is 5.2 g and 3 g per second. At 5.2 g a second, a tenth of a second is worth half a gram, so that chocolate screw would be too coarse for 2 g of coffee. This is not a limit on screws in general. Commercial instant machines do dose coffee with a screw, timed in steps of 0.1 second [57], and presumably use a slower or smaller screw. I found no published grams per second for coffee.
- Powder left at the screw's mouth can fall in when the machine vibrates. One patent shrinks the opening and plugs it with a cone [30].
- Near-boiling water makes steam, and steam meeting fine powder makes sticky deposits. One patent uses a constantly running fan to suck vapour from a sealed half of the mixing bowl, so air flows away from where the powder drops [31].
- Another patent notes that instant coffee cakes when exposed to steam, or to humid air for several days. It uses a stirring wheel to stop powder bridging, and suction to keep vapour down [32].
- Animo's OptiVend manual lists cleaning as mixer rinse and drip tray daily, mixer strip-down and outlets weekly, canisters monthly. It makes a 120 ml cup in 8 to 12 seconds [33].

**Nestlé's Gold Blend Barista (Japan).** This is the most important precedent here.

- Nestlé Japan reports about 6.8 million machines shipped by the end of 2025. The newest model launched in October 2026 at 22,000 yen [34].
- The Barista W manual gives doses of about 2 g for a black or iced coffee and 3 g for a mug [35]. A manual for an older model describes a hole in a dosing plate that rotates to carry one cup's powder to the mixer, then returns (snippet only, HPM9631 manual).
- **Upkeep is real** [35]. Wash the mixer every day. Clean the dosing plate at each refill, roughly monthly, and dry it for a full day if washed. Never wet the powder tank. Use the powder within a month, or two weeks in humid weather. Descale every six months. A dirty dosing plate triggers a warning light.
- One long-term owner had a first model running for over ten years. In another unit, powder left about three months turned grey and solid [36] (personal blog).

### Juicero: what really happened

- Launched in March 2016 at $699 and cut to $399 in January 2017. Packs cost $5 to $7 and lasted about eight days [37].
- In April 2017 Bloomberg showed that the packs could be squeezed by hand with nearly the same result [37][38].
- On 1 September 2017 it stopped sales and offered refunds for 90 days. It had raised more than $118M [38]. The company said it was too small to get its costs down alone [39].
- An engineering review says the press squeezed the whole pack at once, about 64 square inches (413 cm²). That needed a custom power supply and at least five hardened gears. The reviewer argued that a roller would have done the job far more simply [40].

**The correct lesson is not that squeezing packages fails.** The squeezing worked. The lessons are:

1. If a hand can do the job as easily, the machine must save effort some other way, such as doing the whole drink.
2. Easy to squeeze is a virtue in a container and an embarrassment only in an expensive press. Here, weak squeezing force is a design goal.
3. Press a line, not an area. Rollers and squeeze-tube pumps need far less force.
4. Do not depend on a special pack that only one company makes.

### Baby Brezza: when automatic dosing goes wrong

- The machine measures powder with a wheel. Users pick a setting from 1 to 10 for their brand, because powders differ. They must keep powder above a minimum line, keep the funnel dry, and wash it often [41].
- A September 2026 lawsuit says that Consumer Reports' 2024 tests found one model gave about 15% less powder than expected on average, and that a second model was worse [42]. These are claims in a legal complaint. I could not open the Consumer Reports article.
- The company blames cleaning, setup or settings and says the case has no merit. Earlier cases from 2020 were dismissed or settled without a ruling. The complaint says there has been no recall [42][43].
- The company's own site cites a study in which a third of hand-made bottles were off by 10% or more [42]. People are not accurate either.

For coffee, 15% is a taste problem, not a safety problem. My estimate: 15% of 2 g is 0.3 g. The mechanism still matters: residue, damp, low powder and brand differences all change the dose without any warning.

### Failures, cleaning and support

- Costa Express grew from 8,237 machines in 2018 to over 15,000 [8]. A former executive puts the peak at about 16,000 in 12 countries [58]. Even so, Coca-Cola's bottlers reportedly found the machines hard to run because they need daily attention, unlike soda machines [44].
- A kiosk vendor estimates 20 to 40 minutes of daily service. It names cup and lid handling as the most common source of jams, and says milk usually runs out first [19].
- Briggo restocked about every other day and ran a 20-minute cleaning cycle nightly. It claimed downtime in single digits [5], presumably percent.
- In a five-week UK trial, a talking robot linked to a home coffee machine served 44 coffees to 32 people, and 23 of them used it once. The coffee machine broke in week two. One person took the cup away too early and got nothing [45].
- An earlier university trial was repeatedly blocked because its coffee machine started a 20-second rinse at times nobody could predict [46]. A robot should not depend on an appliance that makes its own decisions.

## Numbers to design with

| What | Value | Range or note | Source |
|---|---|---|---|
| Instant coffee per cup | 2 g | 3 g for a mug; iced also 2 g | [35] |
| Fixed push-dose of liquid | 25 ml (0.85 oz) | 35 and 50 ml versions | [20] |
| Permitted error of a UK optic | ±0.7 ml on 35 ml (2%) | Official guidance example; the 25 ml figure was not found | [53] |
| Error seen in a poor powder doser | About 15% low | Average, one model, alleged | [42] |
| Home drink machine calibration | 0.1 oz (3 ml) | Maker's claim | [24] |
| Vending screw flow | 3 to 5.2 g/s | Milk and chocolate powder, not coffee. My estimate from 90 g and 156 g in 30 s | [29] |
| Fixed instant machine speed | 300 to 450 cups/hour | 120 ml cups | [33] |
| Robot arm kiosk speed | 40 to 120 cups/hour | Rated claims; one claims 200. Artidyn advises planning on 70% of its rating | [3][14][19] |
| Robot arm kiosk price | $27,000 to $88,000 | Cafe X listed $200,000 in 2020 | [2][3][19] |
| Home instant machine price | 22,000 yen | About $147 at an assumed 150 yen per dollar, my estimate | [34] |
| Instant powder life in the tank | 1 month | 2 weeks if humid | [35] |
| Drying after washing powder parts | 24 hours | | [35] |
| Hot coffee in the cup | 74 °C ± 6 (165 °F ± 11) | Barista W | [35] |
| Kiosk service time | 20 to 40 min/day | Vendor estimate | [19] |

## Evidence against

- **Against using an arm at all.** The fixed instant machine is roughly 4 to 11 times faster than kiosks rated at 40 to 70 cups an hour (my estimate: 300 ÷ 70 to 450 ÷ 40). Using Artidyn's own 70% rule for real output, the gap is roughly 6 to 16 times (300 ÷ 49 to 450 ÷ 28), though the fixed machine's figure is also a rating. My estimate on price: $27,000 ÷ $147 is about 180 times the cost of a home instant machine, though a kiosk also takes payment, handles cups and makes more drinks.
- **Against "nothing changes, so no sensing is needed".** Cups get moved early, powder clumps, bottles empty and customers spill. Artly and Oli are now adding cameras, partly to check stock and cup position. The working blind machines still sense something: ice weight, liquid flow, a dirty dosing plate, or whether a glass is there.
- **Against powder first.** Powder brings damp, caking and drift. Liquid concentrate avoids most of it, but thick or sugary liquids bring their own problem, which is sticking and clogging [54][55].
- **Against assuming that a fixed machine is trouble-free.** Costa's bottlers struggled with fixed machines, and in the UK trial it was the coffee machine that broke.
- **Against the business case.** b;eat had about 270 stores and still lost money.
- **Against the "robots are bad at pouring" claim, partly.** Artly pours latte art. It uses trained motions and a camera, which is exactly the cost this idea hopes to avoid.

## What this means for a coffee robot

1. **Start with iced coffee made from two liquids.** Milk and concentrate each sit in a fixed-dose container. This avoids steam, caking and burns.
2. **Copy the optic.** One push gives one full chamber. The dose stays the same if the robot pushes too long or slightly off centre, provided it reaches the end stop, holds until the chamber is empty and waits for the refill before pushing again. Two pushes give a double. Copy the principle, not necessarily the part: a supplier warns that thick or sugary liquids clog ordinary optics [54][55]. I found no test with milk. Test thin, unsweetened concentrate and milk first, check that everything can be cleaned, and keep a pump as the fallback.
3. **For powder, prefer a pocket to a timed screw.** Both are proven: vending machines time a screw, and Nestlé's home machine uses a plate with a hole. The pocket is simpler for a robot because it needs no timing or calibration run. Make swappable inserts for different brands. Keep powder away from the mug's steam, with the outlet closed at rest.
4. **Add one cheap check: a scale under the mug.** It confirms the mug is there, that each dose arrived and when a container is empty. It needs no camera, and it would catch the silent error that Baby Brezza is accused of.
5. **Move the mug or move the pusher, but keep it simple.** The Inebriator needed only a slide, a lift and a simple sensor for the glass. An arm adds different jobs on one mat, easy rearranging, moving the cup to a person, and charm. It does not add accuracy.
6. **Design for the sink.** Every part that touches milk should lift out without tools. Raw printed parts should not touch the drink; use bought food-grade tubes, bottles and valves.
7. **Give each liquid its own outlet.** Shared tubes caused backflow for the hobby builder.

**Honest verdict.** To get one kind of coffee reliably, buy or build a fixed dispenser. The more original contribution is the set of robot-friendly containers and the mat. They would let a cheap, blind robot do many jobs, with coffee as the first demonstration.

## Gaps

- BaristaBot's end date is unclear. The May 2025 cancellation and the cost reason come from one secondary report [8], apparently of a Bloomberg feature I could not open, and it garbles Briggo's name as "Prego". A trade report had called the brand discontinued a year earlier [51]. No unit cost or number built was given.
- Late-2026 status is unconfirmed for Ella and Rozum. Cafe X's rests on a competitor's page. A May 2026 blog says Cafe X shut down, which conflicts with this.
- I found no independent uptime figures for any robot barista. Everything is a company claim.
- I found no measured plus-or-minus accuracy for instant coffee doses in vending machines, for Nestlé's dosing plate, or for Makr Shakr. For optics, I found the permitted error for a 35 ml measure (±0.7 ml) but not the 25 ml figure.
- I could not open the Consumer Reports article, Artly's investor filing, Costa's operator manuals or the older Nestlé manual (too large).
- The older Nestlé sales milestones (2 million in 2014, 6.2 million in 2022) are snippet only.

## Sources

| No. | Title and URL | Type | Opened |
|---|---|---|---|
| 1 | [VentureBeat, Cafe X's robot](https://venturebeat.com/business/cafe-xs-robot-aims-to-serve-you-more-than-just-the-perfect-latte) | News | Yes |
| 2 | [Comunicaffe, Cafe X closes airport bars, Aug 2020](https://www.comunicaffe.com/cafex-closes-its-robotic-coffee-bars-in-sfo-and-san-jose-airports-due-to-the-pandemic) | News | Yes |
| 3 | [Oli Robotics, robot barista comparison, July 2026](https://olirobotics.com/best-robot-barista) | Vendor, competitor | Yes |
| 4 | [Oli Robotics, Cafe X alternative](https://olirobotics.com/cafe-x-alternative) | Vendor, competitor | Yes |
| 5 | [Foodservice Equipment Reports, Robotic Java](https://www.fermag.com/articles/8392-robotic-java/) | Trade press | Yes |
| 6 | [The Spoon, Briggo, April 2018](https://thespoon.tech/briggo-says-its-robot-barista-wont-replace-coffee-shops) | News | Yes |
| 7 | [The Spoon, Briggo becomes BaristaBot, Oct 2020](https://thespoon.tech/briggos-coffee-haus-becomes-costa-coffee-baristabot/) | News | Yes |
| 8 | [Daily Beirut, Costa and Coca-Cola, Oct 2026](https://dailybeirut.com/en/business/coca-colas-51-billion-costa-coffee-bet-stalls-as-sale-talks-resurface/) | News, secondary | Yes |
| 9 | [The Spoon, Truebird, April 2019](https://thespoon.tech/truebird-to-launch-five-robot-micro-cafes-in-nyc-this-year/) | News | Yes |
| 10 | [Truebird locations](https://www.truebird.com/locations) | Company, undated | Yes |
| 11 | [Rozum Cafe FAQ](https://cafe.rozum.com/faq) | Company | Yes |
| 12 | [Digital Trends, Artly, May 2026](https://www.digitaltrends.com/cool-tech/this-robot-barista-is-trying-to-turn-championship-coffee-into-a-scalable-business/) | News | Yes |
| 13 | [Robotics and Automation News, Artly, Dec 2026](https://roboticsandautomationnews.com/2026/12/18/artly-raises-8-8-million-to-expand-robotic-coffee-business/108904/) | News | Yes |
| 14 | [Techgoondu, Ella, Feb 2023](https://www.techgoondu.com/2023/02/15/qa-ella-a-robot-barista-served-over-100000-cups-of-coffee-in-singapore-in-2022-say-its-creators/) | News | Yes |
| 15 | [The Spoon, Crown Digital tag page](https://thespoon.tech/tag/crown-digital) | News | Yes |
| 16 | [Sidae, b;eat losses, May 2025 (Korean)](https://www.sidae.com/article/2025052207421525840) | News | Yes |
| 17 | [Money Today, b;eat Tokyo, July 2026 (Korean)](https://www.mt.co.kr/stock/2026/07/31/2026073111034822607) | News | Yes |
| 18 | [Startup DB, New Innovations (Japanese)](https://startup-db.com/companies/VYa2pRDUjqKJ3R6D) | Database | Yes |
| 19 | [Artidyn, robot barista guide, Aug 2026](https://www.artidyn.ai/robot-barista/) | Vendor | Yes |
| 20 | [UK approval certificate 2058/4, 25 ml spirit measure](https://assets.publishing.service.gov.uk/media/5bdc34a4ed915d1520f0ad5e/Certificate_2058_4_Revision_1.pdf) | Official | Yes |
| 21 | [New Atlas, The Inebriator](https://newatlas.com/inebriator-robot-bartender/23974/) | News | Yes |
| 22 | [Raspberry Pi magazine, Arduino cocktail machine](https://magazine.raspberrypi.com/articles/how-i-made-an-arduino-cocktail-machine) | Maker article | Yes |
| 23 | [US10993576, Bartesian](https://patents.google.com/patent/US10993576) | Patent | Yes |
| 24 | [Barsys 360](https://360.barsys.com/) | Company | Yes |
| 25 | [Restaurant Business, Botrista at Dartmouth, Dec 2024](https://www.restaurantbusinessonline.com/technology/how-robot-meeting-soaring-demand-boba-college-campuses) | News | Yes |
| 26 | [Daily Coffee News, Botrista, July 2024](https://dailycoffeenews.com/2024/07/16/botrista-closes-120-million-round-led-by-jollibee/) | News | Yes |
| 27 | [Makr Shakr, Toni](https://www.makrshakr.com/toni) | Company | Yes |
| 28 | [Designboom, Toni price](https://www.designboom.com/?p=579233) | News | Yes |
| 29 | [Newco CX-3 calibration page](https://www.manualslib.com/manual/1383607/Newco-Cx-3.html?page=19) | Service manual | Yes |
| 30 | [US5330078, powder overflow reduction](https://patents.google.com/patent/US5330078) | Patent | Yes |
| 31 | [US5839610, mixing bowl and moisture reduction](https://patents.google.com/patent/US5839610) | Patent | Yes |
| 32 | [US4493249, dissolving soluble coffee](https://patents.google.com/patent/US4493249) | Patent | Yes |
| 33 | [Animo OptiVend NG manual](https://animo.eu/wp-content/uploads/2023/03/EN_Manual_OptiVend-NG.pdf) | Manual | Yes |
| 34 | [Nestlé Japan, Barista kotone, Aug 2026 (Japanese)](https://digitalpr.jp/r/140867) | Press release | Yes |
| 35 | [Nestlé Barista W manual (Japanese)](https://shop.nestle.jp/contents/pdf/brand/nba/file/manual_w.pdf) | Manual | Yes |
| 36 | [Gundamoon, long-term Barista owner (Japanese)](https://gundamoon.com/barisuta) | Blog, hands-on | Yes |
| 37 | [Wikipedia, Juicero](https://en.wikipedia.org/wiki/Juicero) | Encyclopedia | Yes |
| 38 | [TechCrunch, RIP Juicero, Sept 2017](https://techcrunch.com/2017/09/01/rip-juicero-the-400-venture-backed-juice-machine) | News | Yes |
| 39 | [Fortune, Juicero is shutting down](https://fortune.com/2017/09/01/juicero-is-shutting-down/) | News | Yes |
| 40 | [Hackaday, Juicero lesson](https://hackaday.com/2017/04/26/juicero-a-lesson-on-when-to-engineer-less) | Engineering commentary | Yes |
| 41 | [Baby Brezza Formula Pro user guide](https://www.slideshare.net/slideshow/baby-brezza-formula-pro-user-guide-babybrezzaformulaprocom/56527411) | Manual | Yes |
| 42 | [Levitas v. Baby Brezza complaint, Sept 2026](https://www.classaction.org/media/levitas-et-al-v-baby-brezza-enterprises-llc-et-al.pdf) | Court filing, allegations | Yes |
| 43 | [LiveNOW from FOX, Baby Brezza suit, Oct 2026](https://www.livenowfox.com/news/baby-brezza-hit-class-action-lawsuit-over-alleged-formula-dispenser-defect) | News | Yes |
| 44 | [Outlook Business, Costa and Coca-Cola, Oct 2026](https://www.outlookbusiness.com/corporate/how-coca-colas-costa-coffee-acquisition-lost-its-way-explained) | News, secondary | Yes |
| 45 | [Faulty Coffees, 2026](https://arxiv.org/html/2603.16336) | Paper | Yes |
| 46 | [Feeding the Coffee Habit, 2023](https://ar5iv.labs.arxiv.org/html/2309.02942) | Paper | Yes |
| 47 | [The Robot Barista Reckoning, May 2026](https://warrantbuffet.substack.com/p/the-robot-barista-reckoning) (the blog that says Cafe X shut down) | Blog | Yes |
| 48 | [Cafe X on Republic](https://republic.com/cafe-x) | Company fundraising | No, snippet only |
| 49 | [Nestlé HPM9631 manual (Japanese)](https://shop.nestle.jp/contents/pdf/brand/nba/file/PM9631_UserManual.pdf) | Manual | No, snippet only |
| 50 | [Consumer Reports, formula makers, 2024](https://www.consumerreports.org/babies-kids/baby-formula/baby-formula-makers-didnt-work-effectively-in-cr-evaluations-a5992055511) | Test report | No, blocked |
| 51 | [World Coffee Portal, Costa Coffee Creations, May 2024](https://www.worldcoffeeportal.com/news/costa-coffee-us-to-launch-new-robotic-coffee-kiosk-concept-in-texas/) | Trade press | Yes |
| 52 | [Ground News summary, Costa robots leave Austin airport, March 2025](https://ground.news/article/costa-coffee-removes-its-self-serve-robotic-coffee-machines-from-abia) | News summary | Yes |
| 53 | [UK guidance on intoxicating liquor measuring instruments, page 12](https://assets.publishing.service.gov.uk/media/5ff6f0048fa8f53b71de9cfd/intoxicating-liquor-guidance-version2__1_.pdf) | Official | Yes |
| 54 | [Easy Equipment, Beaumont Metrix SL optic](https://www.easyequipment.com/beaumont-metrix-sl-spirit-measure-35-5ml-cy045-754.html) | Retailer | Yes |
| 55 | [Easy Equipment, Beaumont Vogue optic](https://www.easyequipment.com/beaumont-vogue-spirit-measure-35-5ml-cz326-1113.html) | Retailer | Yes |
| 56 | [Gadget Hacks, The Inebriator](https://mods-n-hacks.gadgethacks.com/news/want-drink-arduino-inebriator-will-pour-you-15-different-cocktails-0138948) | News | Yes |
| 57 | [Hot Beverage Merchandiser 3205/3206 service manual, page 29](https://vendnet.zendesk.com/hc/en-us/article_attachments/13796302006939) | Service manual | Yes |
| 58 | [Comunicaffe, interview on Costa Express, Jan 2026](https://www.comunicaffe.com/?p=204711) | Trade press | Yes |

Method note: most web pages were read through a tool that extracts answers from the page, so exact wording was not always visible. The Nestlé W, Animo, UK certificate and Baby Brezza complaint texts were read directly.

## Second-reader check

Checked 24 December 2026 by opening the cited pages. Statements outside these 18 claims were not all rechecked.

| Id | Verdict | What changed |
|---|---|---|
| drink-machines-01 | corrected | Certificate supports the design and sizes. Added: the arm must be held until drained, then time allowed to refill. Added the 2% error example and warnings about water, thick and sugary liquids. |
| drink-machines-02 | confirmed | Matches the press release. The price includes tax; the count covers the whole Gold Blend Barista machine series. |
| drink-machines-03 | confirmed | Read in the manual. The powder limits are guidelines, and the day of drying applies only when the plate is washed. |
| drink-machines-04 | confirmed | Smallest model 300 cups/hour (12 s); larger models 450 (8 s). These are maker's ratings. |
| drink-machines-05 | corrected | Price, rating, service time and jams match. Added the vendor's own rule that real output is about 70% of rating, so 28 to 49 cups/hour. |
| drink-machines-06 | corrected | Matches the article (December 2019, one visit). Added that the airport site had cameras, so this is proof of no machine learning, not proof of no cameras. |
| drink-machines-07 | corrected | BaristaBot was the new name for Briggo's kiosks, not a later machine. The brand was called discontinued by May 2024. The May 2025 date and the cost reason rest on one secondary report. |
| drink-machines-08 | confirmed | Matches, but it is a secondary report of Bloomberg. |
| drink-machines-09 | confirmed | Read in the complaint, which says "in certain tests". The company's own page disputes the results. |
| drink-machines-10 | corrected | Layout matches. Added that it reportedly senses the glass with a force sensor, so it is not fully blind. |
| drink-machines-11 | confirmed | Figures match. They are for the operating company as a whole, not store by store. No 2025 results found. |
| drink-machines-12 | confirmed | Dates and funding match. TechCrunch rounds the prices to $700 and $400; Wikipedia gives $699 and $399. "Unnecessary" is a judgement. |
| drink-machines-13 | confirmed | Matches the Hackaday article. |
| drink-machines-14 | corrected | Arithmetic is right, but the rates are for chocolate and milk powder. Commercial machines do dose instant coffee with timed screws, so the general conclusion was wrong and has been removed. |
| drink-machines-15 | confirmed | Matches. The patent was granted in 1998 and has expired. It shows one maker's design, not every machine. |
| drink-machines-16 | confirmed | Matches two news reports, both based on the company's announcement. The software sale is still a plan. |
| drink-machines-17 | confirmed | Matches the paper. The 44 excludes demonstration coffees. |
| drink-machines-18 | confirmed | Matches. The builder advised against printed connectors. |
