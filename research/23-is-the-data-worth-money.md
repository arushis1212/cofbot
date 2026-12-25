# Is the data worth money, and what is the real asset?

Researched 24 December 2026. "My estimate" marks my own arithmetic. "Snippet only" means I saw a search summary, not the page. Most data prices below are asking prices, not completed sales.

## Short answer

**No. Movement logs from a blind robot repeating a script are worth about zero to robotics companies.** Buyers pay for variety and for pictures matched to actions. This robot has neither, by design. The better the thesis works (nothing changes, nothing is seen), the less anyone can learn from the recordings.

**Adding cameras only for logging helps a little.** I estimate a one-time value of roughly $3,000 to $7,500 for about 50 deliberately varied hours, if a buyer appears. This is a rough guess: one seller asks far more for varied, person-guided data, and a scripted robot in one room may fetch nothing. It is not a steady income.

**Selling customer data is a bad trade.** One location-data firm paid apps $0.03 per US user per month. California reached a $375,000 settlement with DoorDash for trading customer data without telling people or letting them opt out.

**The real asset is proof plus a standard:** containers, docks and mats that work without a camera, and test results showing how often they work and how much misplacement they forgive.

**A better first product:** a "blind robot test kit" for labs, classes and owners of small arms. Comparable physical kits are offered at $900 to $1,400. It would be a small business. The prices are public, but I found no sales figures.

## What the evidence says

### 1. What robotics companies buy, and the price

The market is real and busy.

- Generalist AI said in November 2025 that it had trained on over 270,000 hours of real handling data and was adding more than 10,000 hours a week. It also said quality and diversity matter more than volume. [Generalist](https://generalistai.com/blog/nov-04-2025-GEN-0)
- One seller announced contracts worth up to $8.0 million, of which $2.5 million is firm. The data covers battery-swap and construction robots. Hours and hourly price were not disclosed. [FOFO release, December 2026](https://www.prnewswire.com/news-releases/fofo-gains-traction-in-physical-ai-first-robot-training-data-delivery-accepted-as-nasdaq-listed-u-power-leads-customer-base-302967899.html)
- Scale AI says it supplies Physical Intelligence, Generalist AI and Cobot, according to a trade tracker. [RobotTraining.jobs](https://robottraining.jobs/research/robot-training-data-vendors/2026-11)

Prices depend on what is recorded:

| Type of data | Asking price per hour | Source |
|---|---|---|
| Head-camera video of people, 1 million hours | $2.50 (one camera), $4 (two) | [Build AI](https://shop.build.ai/) |
| Same, 100,000 hours | $4 and $8 | [Build AI](https://shop.build.ai/) |
| First-person video, off the shelf | $2.40 | [Human Motion Data](https://humanmotiondata.com/) |
| First-person video, small orders | $90 to $270 | [Robotics Center](https://www.roboticscenter.ai/marketplace) |
| Handheld gripper recordings | About $60 existing, up to $150 custom | [Price tracker, October 2026](https://robottraining.jobs/research/robot-training-data-prices/2026-10) |
| Handheld gripper recordings, small orders | $375 to $600 | [Robotics Center](https://www.roboticscenter.ai/marketplace) |
| Person steering a real robot, China | 500 to 1,000 yuan (about $75 to $150) | [Robot-wiki](https://robot-wiki.com/data-hardware/data-market/) |
| Person steering a robot, with cameras, joints and labels | $450 to $1,200 | [Robotics Center](https://www.roboticscenter.ai/marketplace) |
| Hands with dense touch sensing and 14 cameras | $1,800 | [Robotics Center](https://www.roboticscenter.ai/marketplace) |

One collection firm also sells by the demonstration, at $25 to $80 each. [Buyer's guide](https://roboticscenter.ai/guides/robot-data-collection-service-buyers-guide)

Two points stand out. Plain video is now a cheap bulk good: a market guide reports the lowest Chinese first-person video price fell from 300 to 500 yuan an hour to 15 to 20. [Robot-wiki](https://robot-wiki.com/data-hardware/data-market/) And every robot dataset on the Robotics Center list includes camera images. The items with no video listed are recordings of human bodies or hands, at $225 to $525 an hour. [Robotics Center](https://www.roboticscenter.ai/marketplace)

### 2. Free data sets the floor

- **DROID:** 76,000 demonstrations, about 350 hours, 564 scenes, three stereo cameras, free to reuse with credit. [Paper](https://arxiv.org/html/2403.12945v2)
- **Open X-Embodiment:** more than 1 million robot recordings from 22 robot types. [Project](https://robotics-transformer-x.github.io/)
- **Egocentric-100K:** 100,405 hours of video under a permissive licence, after sharing contact details. [Hugging Face](https://huggingface.co/datasets/builddotai/Egocentric-100K)
- **Hobby arms:** one cleaned collection holds 791 datasets, 50,622 episodes and 251.5 hours, mostly with 2 to 3 camera views, free. [LeRobot](https://huggingface.co/datasets/lerobot/community_dataset_v3) The site showed 90,858 datasets under the LeRobot filter on 24 December 2026. [Hugging Face](https://huggingface.co/datasets?other=LeRobot)

So owners of the same class of arm already give away better data, with pictures.

**Camera-free robot logs are also available without a price tag.** One research set holds joint force, speed and current readings from 1,325 Universal Robots arms, licensed for non-commercial use. [Mendeley Data](https://data.mendeley.com/datasets/35wb9ycrtz/1) Another holds 2,221 simulated peg insertions with force readings and no camera fields, also non-commercial. [EXOKERN](https://huggingface.co/datasets/EXOKERN/contactbench-forge-peginsert-v0) They show that such logs have research uses, such as studying wear and gentle contact. They do not show a paying market.

### 3. What research says makes data useful

**Variety beats repeats.** One study collected over 40,000 demonstrations. Performance rose with the number of different places and objects. For a set number of place-and-object pairs, extra repeats soon stopped helping. The authors suggest about 50 demonstrations per pair for tasks of similar difficulty, spread over about 32 pairs, each in a different place. [Data scaling laws](https://arxiv.org/html/2410.18647v3)

**The same amount of data is better when scenes differ.** DROID's authors compared two sets of 7,362 demonstrations. The set from many scenes beat the set from only 20 scenes when tested in unfamiliar conditions. [DROID](https://arxiv.org/html/2403.12945v2)

**Task variety matters more than repeats per task.** The same paper adds a caution: more variety is not always better, since differences between human operators can hurt. [Diversity study](https://arxiv.org/abs/2507.06219)

**Joint positions can mislead a learning robot.** When researchers removed joint readings and left only cameras, success at new table heights rose from 0% to 85%, and at new sideways positions from 6% to 64%. The authors' explanation is that, with joint readings, the robot had memorised paths. The gain also needed wide-angle wrist cameras and commands given relative to the hand's current position. Other command styles scored zero. [State-free policy](https://arxiv.org/html/2509.18644v2) A blind robot's log is made almost entirely of the part they removed.

**Force readings help, but alongside pictures.** Adding force to camera images raised average success from about 22% to 83% over six contact-heavy tasks. No version without images was reported. [ManipForce](https://arxiv.org/html/2509.19047v1)

### 4. So what is this robot's movement data worth?

Think of selling a recording of a metronome. The first minute tells you everything, and you could have built one from the instructions. The robot's path came from a script, so the script already contains nearly all the information.

**How fast does it run out?** If a drink takes 2 minutes and uses each motion once, 50 repeats take 50 x 2 = 100 minutes. After that, more drinks add almost nothing (my estimate, borrowing the 50-demonstration guide from camera-based learning).

| Version | Estimated value | Arithmetic (my estimates) |
|---|---|---|
| Blind, scripted, fixed space | About $0 | No priced product found, and similar camera-free logs are shared without charge for research |
| Logging cameras, nothing varied | Close to $0 after the first hours | One scene, one set of objects |
| Logging cameras plus planned variety and labels | $3,000 to $7,500, once | 50 repeats x 30 variations x 2 min = 50 hours, at $60 to $150 |
| Naive hope: every hour sells as bulk video | $14,400 to $28,800 a year | 3 robots x 8 h x 300 days = 7,200 h, at $2 to $4. Unrealistic: those are bulk prices for varied video |

Even the third row equals only 1,500 to 3,750 drinks at $2 each. That compares sales with sales, before the cost of collecting, labelling or making drinks.

**How firm is the third row?** Not very. At Robotics Center's asking price of $375 to $600 an hour for handheld-gripper data, the same 50 hours would be $18,750 to $30,000. Those listings are recordings guided by people. This robot would be replaying a script. Also, the study behind the 50-repeat guide used about 32 different places, while 30 variations on one mat are still one place. Treat $3,000 to $7,500 as a hopeful guess, not a forecast.

**What would raise the value?**

1. Two or three cameras matched in time with the joint readings. One seller lists a suitable USB camera at $30. [Seeed](https://www.seeedstudio.com/SO-ARM101-Bimanual-Robot-Arm-Kit.html) They can record without steering the robot, so the thesis survives.
2. Force readings at the tool.
3. Deliberate variety: different containers, offsets, fill levels and lighting.
4. Failures, labelled with the cause. Several recent datasets exist only to supply failures. [HumanSignal](https://humansignal.com/learning-center/what-separates-a-manipulation-dataset-that-works/)
5. Many sites and many tasks. This is the big one, and the drive-up plan does not have it.

**The closest real company points the same way.** Artly's coffee robots, which use cameras to check cups and latte art ([Digital Trends](https://www.digitaltrends.com/cool-tech/this-robot-barista-is-trying-to-turn-championship-coffee-into-a-scalable-business/)), have served over a million cups at more than 40 locations and produced 1.2 million "data points". [Bots n' Beans](https://botsnbeans.com/news/artly-8-8-million-round-barista-bots-physical-ai-hand/) It reports over $7 million in total revenue since 2021. That comes from robots, leasing, software, services and supplies. Raw data is not listed as a product. [Unite.AI, December 2026](https://www.unite.ai/artly-raises-8-8m-in-new-round-to-scale-robot-training-platform/) Its data makes its own product better.

### 5. Other data from the robot

| Data | Who might care | What the evidence shows |
|---|---|---|
| Pump force and wear | You, first. Then pump makers | Testing pumps over their life is a paid service at labs such as Smithers (snippet only, no public price). I found nobody selling such logs |
| Failure rates | Customers and partners | Backblaze gives its hard-drive failure data away, citing openness and trust. [Backblaze](https://www.backblaze.com/cloud-storage/resources/hard-drive-test-data) Best seen as marketing |
| Machine health | Whoever runs the machines | La Marzocco charges cafes €20.95 to €22.95 (about $24 to $26) per machine per month to see their own data. [Daily Coffee News, August 2026](https://dailycoffeenews.com/2026/08/10/la-marzocco-launches-sistema-for-monitoring-fleets-of-espresso-machines/) A service to operators, not a data sale |
| Movement data | The robot's owner | About 10 minutes of free motion can teach software to estimate force on an arm with no force sensor. [NEXT](https://arxiv.org/abs/2606.12406) Useful, but each owner can record it in 10 minutes |
| Drink demand | You | Coca-Cola used Freestyle data to launch drinks such as Sprite Cherry. It had over 50,000 machines and 11 million drinks a day in 2022. [Food Dive](https://www.fooddive.com/news/how-coca-cola-turns-to-its-freestyle-machine-to-create-shelf-ready-flavors/636660/) |
| Container and dock tests | Builders, labs, container makers | The most original data here. Use it to sell the kit |

On demand data, scale is the problem. A stand selling 300 drinks a day would see about 0.003% of Freestyle's volume (300 / 11,000,000, my estimate).

### 6. Customer app data

**What it earns.** X-Mode paid app makers $0.03 per US user per month for location tracking. [Wikipedia](https://en.wikipedia.org/wiki/X-Mode_social) The Electronic Frontier Foundation reported the same rate in June 2022. It also quoted another broker, SafeGraph, claiming it could earn $1 to $4 per user per year. That is the broker's own income claim, not a payment to the app. [EFF](https://www.eff.org/deeplinks/2022/06/how-federal-government-buys-our-cell-phone-location-data) These are old rates, and US regulators acted against X-Mode in 2024. I found no reliable 2026 price. At that rate, 10,000 users would bring $300 a month (my estimate). One $2 drink equals about 67 user-months.

**What the law requires in late 2026.** This is general information, not legal advice.

- **California** covers a business if any one test is met: revenue above $26.625 million, handling data of 100,000 or more people or households by buying, selling or sharing, or earning at least half its revenue from selling or sharing personal data. [Jackson Lewis](https://www.jacksonlewis.com/insights/navigating-california-consumer-privacy-act-30-essential-faqs-covered-businesses-including-clarifying-regulations-effective-1126) The revenue line rises to $28,488,750 on 1 January 2027, and fines to $2,849 per violation, or $8,547 if intentional. [California regulator](https://www.cppa.ca.gov/regulations/cpi_adjustment.html) A tiny firm living on data sales would be covered.
- **Connecticut**, since 1 July 2026, covers organisations that do business there or target its residents and offer their personal data for sale, with no minimum number of people. Some exemptions apply. [Wiley](https://www.wiley.law/alert-Major-Changes-to-Connecticut-Consumer-Privacy-Law-Will-Take-Effect-July-1-2026) Since 1 October 2026 it also bans selling anyone's precise location. [WilmerHale](https://www.wilmerhale.com/en/insights/blogs/wilmerhale-privacy-and-cybersecurity-law/20260731-connecticut-amends-its-data-privacy-act-to-increase-data-protections)
- **Texas** mostly exempts small businesses, but they still need consent to sell sensitive data. [BakerHostetler](https://bakerlaw.com/insights/texas-data-privacy-and-security-act-decoding-the-small-business-exception)
- About 20 states had broad privacy laws by March 2026 (snippet only, American Bar Association).
- **Federal:** in October 2026 the FTC ordered nine companies, including DoorDash and Instacart, to explain whether they use personal data to set prices or pay. [FTC](https://ftc.gov/news-events/news/press-releases/2026/10/ftc-launches-personalized-pricing-compensation-inquiry) That is an inquiry, not a finding of wrongdoing.

**Who has been in trouble.**

- **DoorDash:** $375,000 in 2024. It gave names, addresses and order histories to a marketing group in exchange for advertising access. California called that a sale. The alleged offence was not telling customers or offering an opt-out, not the sale alone. The settlement was announced on 21 February 2024, subject to court approval. [California Attorney General](https://www.oag.ca.gov/news/press-releases/attorney-general-bonta-announces-settlement-doordash-investigation-finds-company)
- **Drizly** (alcohol delivery): a leak hit about 2.5 million people. The FTC order requires it to destroy data it does not need, and follows its chief executive to future companies. [FTC](https://ftc.gov/news-events/news/press-releases/2022/10/ftc-takes-action-against-drizly-its-ceo-james-cory-rellas-security-failures-exposed-data-25-million)
- **Tim Hortons:** Canadian regulators found its app tracked people every few minutes, even when closed. [Privacy Commissioner](https://priv.gc.ca/en/opc-news/news-and-announcements/2022/nr-c_220601/)
- **Lyft** (not food, but recent): $1.8 million in October 2026, for having no opt-out inside the app. [California Attorney General](https://oag.ca.gov/news/press-releases/privacy-rights-can%E2%80%99t-be-left-rearview-attorney-general-bonta-secures-18-million)

**Best policy:** collect the order, a pickup code and a payment handled by someone else. Use totals to plan stock. Sell nothing personal.

### 7. What could be defended

| Example | What it owned | Lesson |
|---|---|---|
| Shipping containers | The inventor of the corner lock released his patent royalty-free, and it became an international standard. [Twistlock](https://en.wikipedia.org/wiki/Twistlock) | Giving away the shape helps it spread. The money is made around it |
| Keurig | Pod patents expired in September 2012. Unlicensed pods had 14% of the US market by early 2014. [Time](https://time.com/2913062/k-cups-war) | Patents buy time. Brands and partners last longer |
| Opentrons | Software and container files are open. [Repository](https://github.com/Opentrons/opentrons) It charges $14,950 to develop one lab routine and $5,975 for an installation day. [June 2026 price list](https://insights.opentrons.com/hubfs/Products/Support%20and%20Services/Opentrons%20Services%20Brochure.pdf) | Open files, paid robots and know-how |
| Universal Robots | Over 500 add-on products from hundreds of partners by July 2024. [UR](https://www.universal-robots.com/news-and-media/news-center/universal-robots-celebrates-milestone-with-over-500-innovative-products-in-its-ever-expanding-ecosystem/) | An add-on market follows a large base of robots |
| Bambu Lab | Its MakerWorld site lets designers charge $3 to $300 a month for commercial licences and keeps 10%. [Bambu Lab](https://blog.bambulab.com/empowering-our-creators-with-new-commercial-license-membership) | The platform earns, and each file is easy to copy |
| Coca-Cola Freestyle | Drinks brands, machines and 50,000 sites | Data pays when you own the product it improves |

My ranking for this project, strongest first: (1) test evidence and know-how, (2) a container standard others adopt, (3) a trusted name for parts that fit, (4) good locations, if the stand ever exists, (5) a narrow patent on an unusual dock, (6) recipes, (7) movement data. The first two start at zero and grow only with use.

### 8. Earning money without a drive-up

People do buy small physical aids for robot arms:

- Seeed sells a **positioning mat** for two small arms at **$6.80**. Its purpose is to keep arm spacing the same so recordings can be reused. [Seeed](https://www.seeedstudio.com/Bimanual-Robot-Positioning-Mat-800-140mm-p-7022.html) That partly supports the placemat idea: the page describes placing the arms, not the containers. It also shows how low the price of a plain mat is.
- Seeed sells a kit with an arm, camera, test-tube props and a controlled box for **$406**. Its marked zones and fixed lighting match a ready-made 100-episode dataset. [Seeed](https://www.seeedstudio.com/SO-101-Sim-to-Real-Learning-Kit.html)
- A small shop sells printed camera mounts for **$45 to $69**, without cameras or screws. [DC Additive Pros](https://dcadditivepros.com/pages/so-101-vision-kit-builder)
- UMass Lowell offers labs a standard set of everyday objects for **$1,400** and one assembly test board for **$900**, plus shipping. [YCB set](https://uml.edu/research/nerve/ycb-form.aspx), [NIST board](https://www.uml.edu/Research/NERVE/NIST-Assembly-Task-Board-Form.aspx) Both prices cover the objects, sourcing and labour, so they are not proof of a healthy profit.

**How big is the crowd?** The open SO-100/101 arm project had 8,661 GitHub stars on 24 December 2026. [GitHub](https://github.com/TheRobotStudio/SO-ARM100) One seller claims more than 10,000 units shipped (snippet only, unverified).

**A sober sum (my estimate):** if 1% of 10,000 owners bought a $60 kit, that is 100 x $60 = $6,000 in sales before costs. Ten labs at $500 adds $5,000. That can pay for a prototype. It does not replace a job.

## Numbers to design with

| What | Value | Range or note | Source |
|---|---|---|---|
| Value of blind scripted logs | About $0 | My estimate | Section 4 |
| Repeats before learning flattens | About 50 per place-and-object pair | Camera-based study | [Paper](https://arxiv.org/html/2410.18647v3) |
| Handheld-gripper data | $60 to $600 per hour | Asking prices vary tenfold by seller | [Tracker](https://robottraining.jobs/research/robot-training-data-prices/2026-10), [Robotics Center](https://www.roboticscenter.ai/marketplace) |
| Bulk first-person video | $2.40 to $4 per hour | $2 at 5 million hours | [Build AI](https://shop.build.ai/), [HMD](https://humanmotiondata.com/) |
| Robot data with cameras and joints | $450 to $1,200 per hour | Asking price, 10-hour minimum | [Robotics Center](https://www.roboticscenter.ai/marketplace) |
| Logging camera | $30 each | Use 2 or 3 | [Seeed](https://www.seeedstudio.com/SO-ARM101-Bimanual-Robot-Arm-Kit.html) |
| App location data | $0.03 per US user per month | Old rate | [Wikipedia](https://en.wikipedia.org/wiki/X-Mode_social) |
| California fine | $2,663 per violation in 2026 | $2,849 from 2027 | [Regulator](https://www.cppa.ca.gov/regulations/cpi_adjustment.html) |
| Plain mat | $6.80 | 800 x 140 mm (31.5 x 5.5 in) | [Seeed](https://www.seeedstudio.com/Bimanual-Robot-Positioning-Mat-800-140mm-p-7022.html) |
| Lab benchmark kit | $900 to $1,400 | Plus shipping | [UMass Lowell](https://uml.edu/research/nerve/ycb-form.aspx) |

## Evidence against

**Against the data plan**

- The thesis and the data business pull in opposite directions. A space that never changes makes easy robots and dull data.
- Hobbyists give away the same kind of recording, with cameras.
- A coffee-robot firm with cameras and a million cups does not list raw data as a product.

**Against my own conclusion**

- Some camera-free recordings do have list prices, from $225 an hour for hand motion. They capture varied human movement, not a script.
- A market guide says GenRobot claims 740,000 hours from finger sensors. [Robot-wiki](https://robot-wiki.com/data-hardware/data-market/) This is weaker evidence than it looks: the company's published gripper recordings include a camera on each gripper. [GenRobot dataset](https://huggingface.co/datasets/genrobot2025/10Kh-RealOmin-OpenData) The same guide passes on one estimate that labs pay up to $120 an hour for touch data.
- Demand is growing fast, and a specialist buyer might pay for a specific pumping or docking dataset. I found no example.

**Against the kit plan**

- Most designs for these arms are free, so files alone will sell poorly.
- Many owners want to teach robots with cameras. A no-camera kit may seem to miss the point, so sell it as a control test: how far can you get without AI?
- I found sellers and prices, but no sales figures for mats, docks or mounts.

## What this means for the project

1. **Drop "sell movement data" from the plan.** Saying so openly will make the rest more believable.
2. **Keep a different logbook.** For each cycle record container, offset, push force, dose weight, success or failure, and cause. The headline result should be a chart of success against misplacement, for example at 0, 2, 5 and 10 mm (0 to 0.4 in).
3. **Add one or two cameras for proof, not control.** They show failures to people, support the claim, and keep a small dataset possible later. Record only the work area.
4. **Publish the standard free:** mat layout, dock shape and a simple file for each container. Sell the accurate, tested parts.
5. **Better first product: the blind robot challenge kit.** One rigid mat, three docks, three containers, a dose test and a public scoreboard. Suggested price $60 to $100 for hobbyists and $300 to $500 for labs (my estimate). Test demand with 10 pre-orders before making stock.
6. **Collect almost no customer data.** It earns pennies and brings legal duties.
7. **Treat coffee as the demonstration.** The thing to own is the evidence that a prepared space can replace sight for a useful set of jobs.

## Gaps

- Very few completed sale prices are public. Marketplace figures are what sellers ask.
- The price tracker and market guide are small trade sites. I checked Build AI, Human Motion Data and Robotics Center directly, but not every price they repeat.
- I found no buyer statement that directly prices joint-only logs. "About $0" is inferred from what is sold and from the research.
- No reliable 2026 price per user for food-app data.
- No public prices for pump or container testing, and no sales volumes for robot mats and docks.
- I did not check patents on docks or mats.
- Artly's figures are company claims. GeekWire's report blocked access, so I used two smaller outlets.

## Sources

| # | Title | URL | Type | Opened |
|---|---|---|---|---|
| 1 | GEN-0, Generalist AI | https://generalistai.com/blog/nov-04-2025-GEN-0 | Official | Yes |
| 2 | FOFO data contracts | https://www.prnewswire.com/news-releases/fofo-gains-traction-in-physical-ai-first-robot-training-data-delivery-accepted-as-nasdaq-listed-u-power-leads-customer-base-302967899.html | Press release | Yes |
| 3 | Data vendors, November 2026 | https://robottraining.jobs/research/robot-training-data-vendors/2026-11 | Trade site | Yes |
| 4 | Data prices, October 2026 | https://robottraining.jobs/research/robot-training-data-prices/2026-10 | Trade site | Yes |
| 5 | Build AI shop | https://shop.build.ai/ | Price list | Yes |
| 6 | Human Motion Data | https://humanmotiondata.com/ | Price list | Yes |
| 7 | Robotics Center marketplace | https://www.roboticscenter.ai/marketplace | Price list | Yes |
| 8 | Robot data buyer's guide | https://roboticscenter.ai/guides/robot-data-collection-service-buyers-guide | Vendor guide | Yes |
| 9 | Robot training data market | https://robot-wiki.com/data-hardware/data-market/ | Trade site | Yes |
| 10 | DROID | https://arxiv.org/html/2403.12945v2 | Paper | Yes |
| 11 | Open X-Embodiment | https://robotics-transformer-x.github.io/ | Official | Yes |
| 12 | Egocentric-100K | https://huggingface.co/datasets/builddotai/Egocentric-100K | Repository | Yes |
| 13 | LeRobot community dataset v3 | https://huggingface.co/datasets/lerobot/community_dataset_v3 | Repository | Yes |
| 14 | LeRobot dataset listing | https://huggingface.co/datasets?other=LeRobot | Repository | Yes |
| 15 | Data Scaling Laws in Imitation Learning | https://arxiv.org/html/2410.18647v3 | Paper | Yes |
| 16 | Is Diversity All You Need | https://arxiv.org/abs/2507.06219 | Paper | Abstract only |
| 17 | Do You Need Proprioceptive States | https://arxiv.org/html/2509.18644v2 | Paper | Yes |
| 18 | ManipForce | https://arxiv.org/html/2509.19047v1 | Paper | Yes |
| 19 | NEXT | https://arxiv.org/abs/2606.12406 | Paper | Abstract only |
| 20 | What separates a manipulation dataset | https://humansignal.com/learning-center/what-separates-a-manipulation-dataset-that-works/ | Vendor article | Yes |
| 21 | Artly, Bots n' Beans | https://botsnbeans.com/news/artly-8-8-million-round-barista-bots-physical-ai-hand/ | News | Yes |
| 22 | Artly, Unite.AI | https://www.unite.ai/artly-raises-8-8m-in-new-round-to-scale-robot-training-platform/ | News | Yes |
| 23 | Backblaze drive data | https://www.backblaze.com/cloud-storage/resources/hard-drive-test-data | Official | Yes |
| 24 | La Marzocco Sistema | https://dailycoffeenews.com/2026/08/10/la-marzocco-launches-sistema-for-monitoring-fleets-of-espresso-machines/ | News | Yes |
| 25 | Smithers pump testing | https://www.smithers.com/industries/packaging/manufacturers-and-users/primary-pack-testing/consumer-product-packaging-performance-testing/pump-dispenser-and-spray-packaging-testing | Official | Snippet only |
| 26 | Freestyle flavours, Food Dive | https://www.fooddive.com/news/how-coca-cola-turns-to-its-freestyle-machine-to-create-shelf-ready-flavors/636660/ | News | Yes |
| 27 | X-Mode | https://en.wikipedia.org/wiki/X-Mode_social | Encyclopedia | Yes |
| 28 | California privacy law questions | https://www.jacksonlewis.com/insights/navigating-california-consumer-privacy-act-30-essential-faqs-covered-businesses-including-clarifying-regulations-effective-1126 | Law firm | Yes |
| 29 | California thresholds and fines | https://www.cppa.ca.gov/regulations/cpi_adjustment.html | Official | Yes |
| 30 | Connecticut changes | https://www.wiley.law/alert-Major-Changes-to-Connecticut-Consumer-Privacy-Law-Will-Take-Effect-July-1-2026 | Law firm | Yes |
| 31 | Texas small-business rule | https://bakerlaw.com/insights/texas-data-privacy-and-security-act-decoding-the-small-business-exception | Law firm | Yes |
| 32 | 2026 privacy checklist, American Bar Association | https://www.americanbar.org/groups/litigation/resources/newsletters/corporate-counsel/2026-data-security-privacy-compliance-checklist-us-state-law-updates-ai-rules-coppa/ | Legal | Snippet only |
| 33 | FTC pricing inquiry | https://ftc.gov/news-events/news/press-releases/2026/10/ftc-launches-personalized-pricing-compensation-inquiry | Official | Yes |
| 34 | DoorDash settlement | https://www.oag.ca.gov/news/press-releases/attorney-general-bonta-announces-settlement-doordash-investigation-finds-company | Official | Yes |
| 35 | Drizly order | https://ftc.gov/news-events/news/press-releases/2022/10/ftc-takes-action-against-drizly-its-ceo-james-cory-rellas-security-failures-exposed-data-25-million | Official | Yes |
| 36 | Tim Hortons finding | https://priv.gc.ca/en/opc-news/news-and-announcements/2022/nr-c_220601/ | Official | Yes |
| 37 | Lyft settlement | https://oag.ca.gov/news/press-releases/privacy-rights-can%E2%80%99t-be-left-rearview-attorney-general-bonta-secures-18-million | Official | Yes |
| 38 | Twistlock | https://en.wikipedia.org/wiki/Twistlock | Encyclopedia | Yes |
| 39 | K-Cup wars, Time | https://time.com/2913062/k-cups-war | News | Yes |
| 40 | Opentrons repository | https://github.com/Opentrons/opentrons | Repository | Yes, through GitHub's data service |
| 41 | Opentrons service prices, June 2026 | https://insights.opentrons.com/hubfs/Products/Support%20and%20Services/Opentrons%20Services%20Brochure.pdf | Price list | Yes |
| 42 | Universal Robots add-ons | https://www.universal-robots.com/news-and-media/news-center/universal-robots-celebrates-milestone-with-over-500-innovative-products-in-its-ever-expanding-ecosystem/ | Official | Yes |
| 43 | MakerWorld licences | https://blog.bambulab.com/empowering-our-creators-with-new-commercial-license-membership | Official | Yes |
| 44 | Seeed positioning mat | https://www.seeedstudio.com/Bimanual-Robot-Positioning-Mat-800-140mm-p-7022.html | Retailer | Yes |
| 45 | Seeed two-arm kit | https://www.seeedstudio.com/SO-ARM101-Bimanual-Robot-Arm-Kit.html | Retailer | Yes |
| 46 | Seeed learning kit | https://www.seeedstudio.com/SO-101-Sim-to-Real-Learning-Kit.html | Retailer | Yes |
| 47 | SO-101 camera mounts | https://dcadditivepros.com/pages/so-101-vision-kit-builder | Retailer | Yes |
| 48 | YCB object set | https://uml.edu/research/nerve/ycb-form.aspx | Official | Yes |
| 49 | NIST task board | https://www.uml.edu/Research/NERVE/NIST-Assembly-Task-Board-Form.aspx | Official | Yes |
| 50 | SO-ARM100 project | https://github.com/TheRobotStudio/SO-ARM100 | Repository | Yes |
| 51 | WowRobo shop claim | https://shop.wowrobo.com/products/so-arm101-diy-kit-assembled-version-1 | Retailer | Snippet only |
| 52 | Artly, GeekWire | https://www.geekwire.com/2026/robotic-barista-maker-artly-raises-8-8m-to-sell-the-ai-that-trains-its-coffee-robots/ | News | No, blocked |
| 53 | X-Mode and SafeGraph rates, EFF, June 2022 | https://www.eff.org/deeplinks/2022/06/how-federal-government-buys-our-cell-phone-location-data | Advocacy group | Yes |
| 54 | Connecticut's 2026 changes, WilmerHale | https://www.wilmerhale.com/en/insights/blogs/wilmerhale-privacy-and-cybersecurity-law/20260731-connecticut-amends-its-data-privacy-act-to-increase-data-protections | Law firm | Yes |
| 55 | Universal Robots joint stress data | https://data.mendeley.com/datasets/35wb9ycrtz/1 | Dataset | Yes |
| 56 | EXOKERN simulated insertions | https://huggingface.co/datasets/EXOKERN/contactbench-forge-peginsert-v0 | Repository | Yes |
| 57 | GenRobot open gripper data | https://huggingface.co/datasets/genrobot2025/10Kh-RealOmin-OpenData | Repository | Yes |
| 58 | Artly's cameras, Digital Trends | https://www.digitaltrends.com/cool-tech/this-robot-barista-is-trying-to-turn-championship-coffee-into-a-scalable-business/ | News | Yes |

## Second-reader check

Checked 24 December 2026. All 18 cited sources were reopened. "Confirmed" means the source supports the claim. "Corrected" means the main point holds but the wording or context changed.

| ID | Verdict | What changed |
|---|---|---|
| data-value-01 | Corrected | The list does hold 26 datasets, and all its robot recordings include cameras. The three without video are body or hand recordings. Added that camera-free robot logs are shared for non-commercial research. "About $0" is still an estimate |
| data-value-02 | Confirmed | Arithmetic holds. Added that the study advises about 32 different places, which one stand cannot supply |
| data-value-03 | Corrected | Numbers hold as averages. Added that the gain needed wide-angle wrist cameras and one style of movement command |
| data-value-04 | Confirmed | No change. The page shows no date, so this is the price when opened |
| data-value-05 | Confirmed | No change. These are bulk prices, so the smallest listed order is 100,000 hours |
| data-value-06 | Confirmed | No change. The paper states the licence for the dataset itself. "Price floor" is a judgement |
| data-value-07 | Confirmed | No change. The collection covers 46 robot types, not only small hobby arms |
| data-value-08 | Corrected | Arithmetic holds, but the price basis is shaky. Another seller asks $375 to $600 an hour for similar data. Added that range and the reasons a scripted robot may earn less |
| data-value-09 | Confirmed | No change. Averages recomputed as 21.7% and 82.5% |
| data-value-10 | Confirmed | Added a source for the cameras, because the cited article does not cover them. GeekWire was still blocked |
| data-value-11 | Confirmed | Added a second source, a rival broker's figure, and Connecticut's October 2026 ban on selling precise location |
| data-value-12 | Corrected | The case was about selling without notice or an opt-out, not selling alone. Added date and court approval |
| data-value-13 | Corrected | "Anyone" was too broad. The law covers organisations doing business in Connecticut or targeting its residents, with exemptions |
| data-value-14 | Corrected | Prices hold, but the $900 board is on a separate page. These are offered prices, not proof of sales or profit |
| data-value-15 | Corrected | Price and size hold. The page does not say the mat is printed, and it describes placing arms, not containers |
| data-value-16 | Confirmed | No change. The page text mentions two cameras, but the $406 selection lists one |
| data-value-17 | Confirmed | No change. Both prices read directly from the June 2026 price list |
| data-value-18 | Confirmed | No change. 300 / 11,000,000 = 0.0027% |

Also fixed outside the list: the GenRobot point under "Evidence against" implied its data had no cameras. Its published gripper data does include them.
