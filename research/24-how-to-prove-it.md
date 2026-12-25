# How to prove a thesis about robot-friendly environments with a cheap home build

Research date: 24 December 2026. Bracketed numbers point to the Sources list. "My calculation" means exact arithmetic run for these notes. "My estimate" and "my choice" are judgement, not published facts.

## Short answer

**A coffee robot that works does not prove the thesis.** It proves that one robot can make one drink. The thesis is a comparison: the same simple robot should do much better when the containers and spots are designed for it.

So the core test is a fair race. Run the same blind robot with ordinary containers and with robot-friendly ones, on marked spots and in self-centring pockets. Do 40 rounds of all four combinations in shuffled order.

- **Support:** the full friendly setup finishes at least 38 of 40 drinks untouched, and beats the ordinary setup by at least 25 percentage points.
- **Against:** the friendly setup finishes 32 or fewer, or ordinary containers do nearly as well.

**A better idea than starting with the robot:** run the test by hand first, in a weekend. A blindfolded person or a drill-press stand can play the blind robot. If friendly containers do not win there, a robot will not save them. Then, once the robot works, put the same containers on a second, different machine. If they still work, the cleverness really is in the containers.

**The closest earlier test found supports the idea.** In 2014 a robot with no object vision, using tools set in fixed places, grabbed ordinary cleaning tools lying flat 6 times out of 30. With a $10 printed grip it managed 30 out of 30 [1][2]. One limit matters: the ordinary tools mostly slipped because their weight twisted them out of the grip. The test shows the value of a better shape to hold, not of forgiving a misplaced object.

## What the evidence says

### 1. How robot people measure "it works"

- **Response-robot tests (NIST and ASTM).** These have the most usable rule for a home builder. Do 10 runs. If none fail, stop. If one fails, do 20, with no more than 1 failure allowed. Otherwise do 30, with no more than 3. The short versions only count on the first attempt at a setting. Any repeat attempt needs all 30 [3]. NIST describes this as 80% reliability with 80% confidence [3][4]. Resets are allowed, but every one is logged [3]. This is a floor, not a high bar.
- **Assembly tests (NIST task board 3).** Teams submit 32 trials and report completion, speed and a 95% confidence interval. Reliability is worked out from successes, trials and a chosen confidence level [5].
- **Robot-learning papers are looser.** One 2026 preprint tabulated 13 well-known papers. The most common count was 10 to 20 trials per condition, and none of the 13 gave confidence intervals [6]. A 2026 review of robot-hand research found a median of 15 trials per condition overall, and near 20 in each year since 2024 [7]. It also quotes a Toyota research team warning that many papers may be measuring noise [7].
- **Good practice** is to write down what success means beforehand, have a different person judge, mix the order of the runs, match starting conditions, and describe the failures [8].
- **Time between rescues.** One 2026 paper ran robots for an hour and counted tasks per hour and mean time between interventions. The best system finished 124 tasks per hour at 82.7% success, and needed help about every 137 seconds [9]. Video clips hide this number.

### 2. The statistics in plain words

**The rule of three.** If you see zero failures in N tries, the true failure rate could still be as high as about 3 divided by N, with 95% confidence. It works well above about 30 tries [10]. Zero failures in 60 cups means "at most about 5% fail", not "it never fails".

**How many perfect cups in a row?** The question is how long a streak a machine that is not good enough could fluke. For 95% reliability at 95% confidence, 0.95 multiplied by itself 59 times is 0.0485. That is under 5%, so 59 cups are enough.

| Claim | 80% confidence | 90% confidence | 95% confidence | Rule of three (95%) | 95% confidence, one failure allowed |
|---|---|---|---|---|---|
| 80% reliable | 8 | 11 | 14 | 15 | 22 |
| 90% reliable | 16 | 22 | **29** | 30 | 46 |
| 95% reliable | 32 | 45 | **59** | 60 | 93 |
| 99% reliable | 161 | 230 | **299** | 300 | 473 |

*My calculation, exact binomial. Zero failures except in the last column.*

**When there are some failures, give a range.** Two standard methods are Wilson and Clopper-Pearson. Wilson is a good everyday choice. Clopper-Pearson is slightly wider and more cautious.

| Result | Headline | Wilson 95% range | Clopper-Pearson 95% range |
|---|---|---|---|
| 10 of 10 | 100% | 72% to 100% | 69% to 100% |
| 19 of 20 | 95% | 76% to 99% | 75% to 99.9% |
| 27 of 30 | 90% | 74% to 97% | 73% to 98% |
| 39 of 40 | 97.5% | 87% to 99.6% | 87% to 99.9% |
| 99 of 100 | 99% | 95% to 99.8% | 95% to 99.97% |

*My calculation.*

Two warnings:

- **A short streak is weak evidence.** A machine that fails one cup in ten still gets 10 in a row 35% of the time (0.9^10 = 0.349, my calculation).
- **Steps multiply.** If a drink has 10 steps and each works 99% of the time, only 90% of drinks finish (0.99^10 = 0.904). For 95% of drinks, each step must work about 99.5% of the time. This assumes the steps fail independently.

### 3. The experiment that isolates the claim

**Why two changes need four setups.** "Robot-friendly" mixes two ideas: a better container and a better spot. If both change at once, nobody can say which helped.

| | Printed outline only | Self-centring pocket |
|---|---|---|
| **Ordinary container** | A: today's kitchen | B: only the spot is friendly |
| **Robot-friendly container** | C: only the container is friendly | D: the full idea |

**Keep the same:** robot, motor strength, speed, recipe, liquid, scale, and set-up time. Give each setup the same number of tuning hours and log them. The 2014 study did something similar by searching for the best grasp in both conditions [2]. Without this, critics will say the ordinary side was set up to lose.

**Choose fair ordinary containers.** Include a shop-bought pump bottle, not just screw-top jars a blind robot cannot open. If the shop bottle works as well as the custom one, that is worth knowing: the friendly product already exists.

**Copy real human error.** First have three people put containers on the outlines 20 times each, at normal speed, and measure the misses. Use that list of misses in all four setups. In a pocket setup, release the container at the missed position and let the pocket correct it.

**Order.** Do 40 rounds. Each round has one drink from A, B, C and D in random order, so 160 runs. Spread them over at least four days. Coloured water is fine for most, with real coffee and milk for a smaller set. At about 4 minutes each this is roughly 11 hours of running (my estimate).

**Measure:**

1. Drink finished with no unplanned touch (the main result, yes or no).
2. Weight of every dose, compared with the target.
3. Grams spilled, found by weighing a tray.
4. Unplanned human rescues. Count planned steps, such as adding ice, separately.
5. Silent failures: the robot says "done" but the drink is wrong.
6. Human minutes per drink, including refilling, washing and resetting.

**Why 40 rounds?** It can detect a big difference but not a small one.

| True success rates, D against A | Chance that 40 rounds detect it |
|---|---|
| 95% against 60% | 97% |
| 95% against 70% | 80% |
| 95% against 80% | 39% |

*My calculation: exact paired (McNemar) test at the usual 5% level, treating the setups as independent within a round.*

The 25-point rule only holds when the friendly setup is close to 95%. If the truth were 80% against 55%, also 25 points, 40 rounds would detect it only 58% of the time. For 95% against 80%, about 85 rounds are needed for an 80% chance (second reader's calculation).

A published example shows the same pattern. A gap of 36 points was settled in 17 to 23 trials, while gaps of about 9 points were still unsettled after 100 [11].

**Write the pass lines down first.** A preregistration is a time-stamped, read-only plan posted before data collection [12]. It stops anyone moving the goalposts, including you.

### 4. Robustness tests

Researchers usually disturb one thing at a time, then combine them. One benchmark uses 14 kinds of disturbance. Single changes cut the success of five learned robot models by roughly 30% to 50%, and combined changes by at least 75% [13]. Those figures come from simulation. Real robots were used only to check that the pattern was similar.

For offsets, two studies are good models for *how to test*. Neither is evidence for a blind robot that simply drops things into a pocket, because both robots searched or sensed:

- **A gripper with built-in give** was tested at ±4 mm sideways plus 8° of twist, in 8 direction combinations with 5 tries each. It used a spiral searching motion, and a force sensor on an expensive research arm kept the push constant. It scored 40 of 40 on a square peg with a 2 mm sloped edge. With its flexible joints all locked it scored 0%. Lids with a wider 7 mm slope tolerated ±6 mm, also with the spiral search. A triangular peg managed 35 of 40. The paper did not test sideways offsets without the search [14].
- **A soft-wristed arm** was tested at 0, 10, 15 and 20 mm. It succeeded every time up to 15 mm, but with only 5 tries per setting [15]. It used a camera and an AI vision model, so it is not a blind example. Five out of five only shows better than about 55% (my calculation).

**Suggested plan** (my design, borrowing the 8 directions by 5 tries):

| Disturbance | How | Amount | Expected good result |
|---|---|---|---|
| Container shifted | 8 compass directions, marked with a printed gauge | 2, 5, 10 and 15 mm, 40 tries each | Works at 2 and 5. Mostly works at 10. **Stops safely** at 15 |
| Bottles swapped | Put syrup in the coffee spot | 20 tries | It does not fit, or the robot refuses |
| Fill level | Full, half, nearly empty, empty | 10 each | Same dose until nearly empty, then a warning |
| Temperature | Fridge-cold, room, warm | 10 each | Dose within limits, or a known correction |
| Idle time | First press after 5 minutes, 8 hours and 3 days | 10, 10 and 5 | First dose is right, or is thrown away |
| Robot moved | Unplug, move to another table, set up again | 5 moves, 4 drinks each | No re-tuning needed |

The last row matters. In one published test, a learned robot went from 13 of 20 successes to 0 of 8 after the lab was reorganised [8]. The drop is too big to be luck, but the authors only *suspect* the changed surroundings and do not say what moved. It fits the claim that change breaks robots without proving it. A blind robot must show that its own fixed base protects it.

### 5. A fair comparison with an AI robot

| System | Task | Result | What it took |
|---|---|---|---|
| ACT on an SO-101 hobby arm, 2026 [16] | Pick up a ball, put it in a basket | 1 of 40 with 12 demonstrations, **37 of 40 with 100** | Arm costs a few hundred dollars, two USB cameras, a rented graphics processor for training and a gaming-class one (RTX 5070 Ti) to run it. Tested on ten fixed ball positions. This was the best of the methods tried. At 100 demonstrations the next best managed 30 of 40, and one managed 0 of 30 |
| Four models on an SO-101, 2026 [17] | Four tabletop tasks | Averages of 32.5% to 56% | 100 demonstrations per task, 20 tests per cell |
| π*0.6, 2025 [18] | Espresso, with real machines | Above 90%, and a 13-hour run | Two arms, three cameras. Espresso data amount not stated |
| Live Imitation, December 2026 [19] | Pouring water over coffee, and three others | 88% to 100% over 16 tests each. Across all nine tasks in the paper, seven reached 88% to 100% and the two hardest only 63% to 69% | 40 minutes of live teaching for these four (17 minutes to an hour across all nine), three cameras, two data-centre graphics cards, a two-armed robot |
| Blind robot, friendly containers | This project | Not yet known | No demonstrations. Design and printing time instead |

**The uncomfortable part.** The 100 demonstrations averaged 17 seconds each [16]. That is about 28 minutes of recorded motion (my arithmetic, without resets or mistakes). "AI needs huge amounts of data" is no longer safe to say about one simple task. Safer claims to test are that the blind system is steadier over hundreds of cups, easier to understand when it fails, and needs no teaching for each new site.

Do not compare your 40 cups with someone else's percentage as if it were one contest. The tasks differ. For a real contest, give an SO-101 the same containers and the same 40 rounds.

### 6. Earlier cases where changing the place beat adding brains

- **Printed grips on tools (2014).** The best match. Cleaning coverage averaged 86.5% with ordinary tools and 98.8% with modified ones. One grasp-and-place program worked for all 10 modified tools, while each ordinary tool needed its own [2]. Putting tools back flat also improved, from 18 of 30 to 29 of 30. Limits: 3 tries per tool, an expensive research robot, and a person handed over the tools for the cleaning test. Results were all-or-nothing by tool (two light tools always worked lying flat, eight never did), so this is closer to 10 tools than 30 separate tries. Each tool still needed its own cleaning motion.
- **Amazon warehouses.** More than 1 million robots deployed. The Hercules and Titan models read codes on the floor and work in areas closed to ordinary staff [20]. These robots **do** use a camera to read the floor, and Hercules also has a forward-facing 3D camera to recognise people, pods and other robots. The newer Proteus uses sensors to move around obstacles and is not confined to those zones [20].
- **AutoStore storage grids.** In May 2025 the maker's Europe, Middle East and Africa region alone had 931 live systems and 34,301 robots [21].
- **Container ports: a warning.** All 10 of the largest US container ports use some automation, and 4 use automated cargo-moving equipment. A few operators told US government auditors that it stacks more densely, while others said it moves boxes more slowly [22]. Two operators said it was still slower after several years, and some said it cannot handle unexpected events without a person [22]. A controlled place does not guarantee speed.
- **Elevators, dishwashers, robot vacuums, lab robots.** These are sound examples of the principle, but I found no clean before-and-after figure I could open. Delivery-robot makers claim success above 99% with linked elevators (snippet only, seller's own number). Roomba owners have been reported rearranging homes and buying different rugs (snippet only).

An industry review in February 2026 makes the same general point: the most dependable robots work where the site is built around them, while homes keep changing [23].

### 7. What would make other people believe it

**Uncut video plus data.** ManipulationNet, a 2026 system designed to run robot tests across many labs (early stage, with no count of labs given), shows a one-time code in the video, films from a separate camera, checks logs against the footage, and registers each trial at launch so failures cannot be hidden [24]. A home version is easy: show a clock and that day's random word on screen, film continuously, and number every run.

**Files others can use.** Open hardware certification requires original design files, a parts list and a licence that allows changes. Photos and instructions are recommended [25]. The HardwareX journal template also asks for a cost breakdown and editable files in a public archive [26].

**Someone else repeating it.** In Google's ROBEL project, two labs built the robots from the shared software and documents alone, with no visits. The published comparison, one turning task on a robot hand, reached the same final performance at both [27]. The home equivalent is one friend, the files, and no phone calls.

**The weekend version with no robot** (my design, about $30 to $60 if you own a printer):

1. **Settle test.** Drop a mug into a pocket from 2, 5, 10 and 15 mm off centre. Measure where it ends up. This tests the pocket alone.
2. **Blind press test.** Use a drill-press stand or a lever with a fixed stop as the robot. It goes down and up, nothing else. Compare an ordinary bottle, a shop pump bottle and your container at each offset. Weigh every dose.
3. **Blindfold test.** A person wears a blindfold and may only slide a block along a rail to fixed stops, then press. They follow a card exactly and may not feel around.
4. **One motor.** Automate only the press and let it run 300 times over a bucket on a scale.

If the friendly container does not clearly win tests 1 and 2, redesign it before building an arm.

### 8. The scorecard

| # | Test | Pass | Fail | Why this line |
|---|---|---|---|---|
| 1 | First gate, full friendly setup | 10 of 10, or 19 of 20, or 27 of 30 | 4 or more failures in 30 | NIST rule [3]. A cheap early check |
| 2 | Main result, setup D | 38 of 40 or better | 32 of 40 or worse | 38 shows better than 85%. At 32, even the hopeful end of the range is under 90% |
| 3 | Gap between D and A | 25 points or more, paired test below 5% | Under 10 points | The smallest gap 40 rounds usually catch |
| 4 | Dose | 95% of doses within ±10% | Under 85% | My choice. Check it with a taste test |
| 5 | Spills | 2 g or less in 95% of cups | More than 10 g in any cup | My choice. 2 g is about 1% of a 250 mL drink |
| 6 | Unplanned rescues | 1 or fewer per 20 drinks | More than 1 per 10 | Matches line 2 |
| 7 | Shifted by 5 mm | 40 of 40 | Under 36 of 40 | 40 of 40 shows better than 92%. 5 mm is my choice. The 4 to 6 mm in [14] needed a searching motion |
| 8 | Shifted by 15 mm, empty, or swapped | Stops and asks for help, 20 of 20 each | Any "done" light on a bad drink | 20 of 20 shows better than 86%. Silent failure is the worst kind |
| 9 | Second machine, same containers | 10 of 10, or 19 of 20 | 4 or more failures in 30 | Shows the value is in the containers |
| 10 | Rebuilt by someone else | Passes line 1 | Needs undocumented help | Copies the ROBEL idea [27] |
| 11 | Human time per drink | Less than making it by hand | More than by hand | Without this it is a demo, not a helper |
| 12 | Before any public claim of "95% reliable" | 59 of 59, or 92 of 93 | Anything less: quote the range | Table in section 2 |
| 13 | Before any commercial claim of "99%" | 299 of 299, or 472 of 473 | Anything less | Table in section 2 |

*Bounds are 95% one-sided, my calculation. Results between pass and fail mean "not proven yet", not "nearly passed".*

**Aim higher than the line.** A machine that truly works 95% of the time reaches 38 of 40 only 68% of the time. One that works 99% of the time does so 99% of the time (my calculation).

**Passing line 2 and line 3 together is harder still.** Line 3 asks for a *measured* gap of 25 points, and a true gap of exactly 25 will measure below that nearly half the time. Second reader's calculation:

| True success, D against A | Chance of passing lines 2 and 3 together |
|---|---|
| 95% against 70% | 45% |
| 95% against 60% | 65% |
| 99% against 70% | 76% |
| 99% against 60% | 97% |

A fairer line 3 is "the paired test is below 5%", with the measured gap and its range reported beside it. Decide this before the test, not after.

## Numbers to design with

| What | Value | Range or note | Source |
|---|---|---|---|
| Trials per condition in 13 robot papers | 10 to 20 typical | None gave confidence intervals | [6] |
| NIST quick gate | 10 of 10, 19 of 20, 27 of 30 | 80% reliability, 80% confidence | [3][4] |
| NIST assembly benchmark | 32 trials | Report a 95% interval | [5] |
| Perfect cups for 90%, 95% and 99% | 29, 59, 299 | At 95% confidence | My calculation |
| Step success needed for 95% of 10-step drinks | 99.5% | Assumes independent steps | My calculation |
| Main test size | 40 rounds, 160 runs | Detects gaps of about 25 points if the friendly setup is near 95% | My calculation |
| Offset pattern | 8 directions by 5 tries | 40 per distance | [14] |
| Offset handled by a gripper with give | ±4 mm on a 2 mm slope, ±6 mm on a 7 mm slope | Plus 6° to 8° of twist. Needed a spiral search and a force sensor. Do not use as a pocket size | [14] |
| Gain from printed grips, flat grasps | 6 of 30 to 30 of 30 | Upright grasps: 27 of 30 to 30 of 30 | [2] |
| Hobby-arm AI on one simple task | 37 of 40 | Range 80% to 98% | [16], my calculation |

## Evidence against

- **Winning the comparison may look obvious.** "A machine works better with parts made for it" is what every factory knows. The interesting result is *how much* better, at what cost, and which change did the work.
- **The pocket may do everything.** If B does as well as D, the lesson is "hold things in place", not "redesign products".
- **Blind may be the wrong word.** Amazon's floor robots read codes with a camera [20]. The 2014 tool robot had no object vision, but people placed the tools accurately [2]. The person is part of the system and must be counted.
- **The AI gap is shrinking.** A hobby arm reached 37 of 40 on one simple task [16], and another lab taught four tasks in 40 minutes each [19]. Both are the authors' own tests.
- **Zero compute is a small saving.** The bigger costs are likely to be containers, cleaning and human time. I did not find a study that separates them.
- **Forty home trials are not independent evidence.** One robot, one kitchen and one builder can share a hidden problem. The second machine and the second builder matter more than another 100 cups.
- **None of this tests the business.** It says nothing about a $2 price, three robots working together, food rules, or selling data.

## What this means for the project

1. **Change the headline.** From "a robot that makes coffee without AI" to "how much easier does a robot's job get if we redesign the containers?" That is a question people can check.
2. **Order of work:** weekend hand test, then one motor, then line 1 of the scorecard, then the 160-run comparison, then a second machine and a second builder.
3. **Post the plan and pass lines before the main test.** Publish every run, including failures.
4. **Add cheap checks.** Lines 6 and 8 are very hard to pass with no sensing at all. A scale and a "container present" switch still fit "no cameras, no AI".
5. **Say it honestly.** "38 of 40 drinks, so probably between 83% and 99%" is more convincing than "95% success".

## Gaps

- I found no published test that compares ordinary and robot-friendly drink containers on the same blind robot. This project could be the first, though absence from my search is not proof.
- I found no measurement of how accurately people place a mug on a printed outline. The project should measure it.
- The full ASTM standards are paid documents. I relied on NIST's own descriptions, one of which is an older report.
- The exact amount of espresso training data, and the number of espresso tests, were not stated in the text I could read [18]. The last part of that page was not read.
- One source reports coffee pouring at 100% for Live Imitation (snippet only). I confirmed the 88% to 100% range in the paper, but not which bar was coffee.
- The often-quoted figure that automated ports are 7% to 15% less productive comes from a consultancy page I could not open (snippet only).
- I could not open the hospital study of a lab-automation robot, or the elevator-robot articles.
- The dose and spill lines are my choices. A small taste test should set them.

## Sources

| # | Title | URL | Type | Opened |
|---|---|---|---|---|
| 1 | Simple 3D-printed grip for household robots, IEEE Spectrum, 2014 | https://spectrum.ieee.org/simple-3d-printed-grip-household-robots | News | Yes |
| 2 | Enhanced Robotic Cleaning with a Low-cost Tool Attachment, IROS 2014 | https://hcrlab.cs.washington.edu/assets/pdfs/2014/xu2014iros.pdf | Paper | Yes |
| 3 | DHS, NIST and ASTM robot test methods overview | https://www.nist.gov/document/dhsnistastmrobottestmethods-2pdf | Official | Yes |
| 4 | NIST ground robot tests | https://nist.gov/el/intelligent-systems-division-73500/standard-test-methods-response-robots/ground-robot-tests | Official | Yes |
| 5 | NIST assembly task board 3 benchmark | https://www.nist.gov/document/benchmark-nist-assembly-task-board | Official | Yes |
| 6 | PhAIL: a real-robot benchmark, 2026 | https://arxiv.org/html/2605.29710 | Preprint | Yes |
| 7 | Learning Dexterous Manipulation, review, 2026 | https://arxiv.org/pdf/2610.33486 | Preprint | Yes, in part |
| 8 | Robot Learning as an Empirical Science, 2024 | https://arxiv.org/html/2409.09491v1 | Preprint | Yes |
| 9 | Habilis-β, 2026 | https://arxiv.org/html/2602.18813 | Preprint | Yes |
| 10 | Rule of three (statistics) | https://en.wikipedia.org/wiki/Rule_of_three_(statistics) | Encyclopedia | Yes |
| 11 | Is Your Imitation Learning Policy Better than Mine?, 2025 | https://arxiv.org/html/2503.10966 | Paper | Yes |
| 12 | OSF preregistration help | https://help.osf.io/article/145-preregistration | Official | Yes |
| 13 | The Colosseum, 2024 | https://arxiv.org/abs/2402.08191 | Paper | Abstract only |
| 14 | FAAF Hand for object insertion, 2024 | https://arxiv.org/html/2407.21245 | Paper | Yes |
| 15 | Robust and Resilient Soft Robotic Object Insertion, 2025 | https://arxiv.org/html/2509.17666 | Preprint | Yes |
| 16 | From 12 to 200 Demonstrations, 2026 | https://arxiv.org/html/2610.37170 | Preprint | Yes |
| 17 | Benchmarking models on SO-101, 2026 | https://arxiv.org/html/2606.08881 | Preprint | Yes |
| 18 | π*0.6: a VLA That Learns From Experience | https://arxiv.org/html/2511.14759v2 | Paper | Yes, in part |
| 19 | Live Imitation: Robot Learning in Minutes, 2026 | https://arxiv.org/pdf/2612.16126 | Preprint | Yes, in part |
| 20 | Amazon robotics overview | https://aboutamazon.com/news/operations/amazon-robotics-robots-fulfillment-center | Company | Yes |
| 21 | AutoStore installations in EMEA, 2025 | https://logistik-heute.de/en/news/warehouse-robots-autostore-reaches-more-1-100-installations-emea-214021.html | News | Yes |
| 22 | GAO-24-106498, port automation, 2024 | https://www.gao.gov/products/gao-24-106498 (full report: https://www.gao.gov/assets/d24106498.pdf) | Official | Yes, summary and the performance section of the full report |
| 23 | Where autonomy works, Epoch AI, February 2026 | https://epoch.ai/publications/where-autonomy-works-evaluating-robot-capabilities-in-2026 | Report | Yes |
| 24 | ManipulationNet, 2026 | https://arxiv.org/html/2603.04363 | Preprint | Yes |
| 25 | Open hardware certification: documentation | https://certification.oshwa.org/process/documentation.html | Standard | Yes |
| 26 | HardwareX article template, 2021 | https://zenodo.org/records/5078227/files/HardwareXTemplate_20210707.pdf | Official | Yes |
| 27 | ROBEL, Google Research | https://research.google/blog/robel-robotics-benchmarks-for-learning-with-low-cost-robots/ | Company | Yes |

Snippet-only claims came from search results for a Georgia Tech Roomba study (NBC News, https://www.nbcnews.com/id/wbna21102202), Relay Robotics (roboticstomorrow.com) and McKinsey on ports (https://www.mckinsey.com/industries/logistics/our-insights/the-future-of-automated-ports).

## Second-reader check

Checked 24 December 2026. All sums were redone from scratch. Notes outside these 17 claims were only checked where the same source was open, so [18], [21], [23], [25] and [26] were not re-read.

| id | Verdict | What changed |
|---|---|---|
| proof-01 | Confirmed | Table III gives 6, 30, 27 and 30 of 30. Added that ordinary tools failed by slipping under their own weight, and that results were all-or-nothing by tool |
| proof-02 | Confirmed | Averages recomputed from Table V: 86.5% and 98.8%. Added that each tool still needed its own cleaning motion |
| proof-03 | Confirmed | Added the rule that repeat attempts need all 30 runs |
| proof-04 | Confirmed | 29, 59 and 299 are right. The source supports only the rule of three. The rest is arithmetic |
| proof-05 | Corrected | 97%, 80% and 39% are right. The 25-point rule only holds near 95% success. The cited review supports paired tests but does not contain these figures |
| proof-06 | Confirmed | No change. Several of the 13 papers gave only vague counts, such as "tens" |
| proof-07 | Confirmed | Added that this was the best method of those tried, on ten fixed positions, with a gaming-class graphics card to run it |
| proof-08 | Corrected | The paper has nine tasks, not four. Two reached only 63% to 69% |
| proof-09 | Confirmed | No change |
| proof-10 | Corrected | Numbers are right, but the robot used a spiral search and a force sensor. It is not evidence for a passive pocket |
| proof-11 | Corrected | Numbers are right. The authors only suspect the cause |
| proof-12 | Corrected | Figures come from simulation. Abstract only |
| proof-13 | Corrected | Hercules also has a forward-facing 3D camera. The page does not directly say Proteus works without floor markers |
| proof-14 | Confirmed | Checked in the full report. Added two operators' experience and the point about unexpected events |
| proof-15 | Confirmed | 68% and 99% are right. The cited NIST page does not contain them. Added the odds of passing lines 2 and 3 together |
| proof-16 | Confirmed | Added that it is early stage |
| proof-17 | Corrected | The published match is for one task on one of the two robot types |

Also fixed: the review's median trial count is 15 overall, not 20 [7], and the soft-wrist study used a camera and an AI vision model [15].
