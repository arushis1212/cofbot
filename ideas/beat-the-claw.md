# Beat the claw

A toy claw machine (about $60 on sale) runs a fixed programme with nobody steering. It goes to the same corner, drops, grabs, carries and puts back. Strangers lend small objects that fit a 45 mm box. The blind claw tries each one as it is, and again wearing a printed knob on top and a cone-shaped foot below. A practised "perfect aim" player, with eyes, a brain and plenty of time, tries the ordinary objects on the same claw. Ordinary visitors try too. If the blind claw with friendlier objects beats careful aiming, the sentence is: "We didn't make the robot smarter. We changed what it picks up." Nothing has been built yet. The first test costs about $65 if you already have filament, and it decides whether to continue.

> Written by an AI designer and corrected by an AI engineering check. Nothing here has been built. Prices are estimates or listings from December 2026, so check them before you buy.

## What happens

**THE MACHINE**

- Use a home claw machine about 10 x 7.5 x 13.5 inches with separate controls for travel, lift and claw. Avoid "self-adjusting grip" and "win modes".
- An Arduino (a small hobby controller) works relays, which are electric switches wired across the joystick contacts. Allow at least nine: eight movements plus the token switch, because many of these toys need a token to start. The programme must never close two opposite directions at once.
- Replace the batteries with a mains supply at the same voltage, so the grip does not fade.
- Sideways moves always run to the end stops, because timed moves drift. The object sits where the claw lands in one corner. Scoring is at the opposite corner. Cover the prize chute with a flat floor.

**THE FRIENDLY PARTS**

- Knob: a 25 mm ball on a 10 mm square neck, about 30 mm tall. The claw tips close under the ball, so the object hangs instead of being squeezed. The open claw must span more than 45 mm to allow a 10 mm miss. If it does not, use a smaller ball.
- Foot: 30 mm wide at the bottom, widening upward at 45 degrees.
- Cup: 32 mm floor, 72 mm rim, 20 mm deep, so the slope is 45 degrees. Trim any side that meets a wall.
- Spacers bring every knob to the same height, about 100 mm, so one drop distance suits all.
- A strap joins the parts. Printed hollow, they should weigh about 15 g and use under $0.50 of plastic (estimate). Five sets can be reused.

**THE OBJECTS**

Twenty strangers each lend one thing for a month. It must fit a 45 mm box and weigh under 30 g: an eraser, large die, bottle cap, short key fob, toy figure, small plush. Lip balms, toy cars and most matchboxes are too long. An object counts only if the perfect-aim player lifts it at least once in ten practice drops.

ONE CYCLE, ABOUT 45 SECONDS (estimate)
Press token, run to the corner, drop, close, lift, carry to the far corner, return, wait for the swing to stop, lower into the cup, open, rise.

**WHAT A STRANGER SEES**

Two clips side by side: a person steering at an ordinary eraser, and the unattended controls lifting the same eraser with a knob on, again and again.

**THE JOBS ROUND**

One second programme for three jobs: pick up, carry, lower, let go. It moves a small jingle bell so it rings, puts a tea bag into cool water, and moves a loose lid to another pot. Only the objects and board change. Keep water shallow and away from the wiring. Try the ordinary versions too.

## The comparison

**THREE PLAYERS, ONE CLAW**

1. Blind claw: the fixed programme, nobody steering.
2. People: 20 visitors with the normal joystick and 60 seconds.
3. Perfect aim: one practised person who wants the claw to lose, not the builder. They may look from every side and use extra tokens if the timer runs out. They get ten practice drops per object, then the counted tries, with one grab per try.

Player 3 is a stand-in for a camera or AI added to this claw. Either could only choose where, when and how deep to grab. It is a stand-in, not a test of AI.

**THE FOUR-WAY TEST, BLIND CLAW ONLY**

- A: ordinary object, flat floor
- B: ordinary object, sloped cup
- C: friendly object, flat floor
- D: friendly object, sloped cup
Each has 20 objects x 4 tries = 80 tries, so 320 in all.

**FAIRNESS RULES**

- Ordinary objects stand on a raised floor, so the same drop brings the claw tips just above it. All players use that floor.
- In the blind tests every object is put down slightly wrong, from one list of misses used for all set-ups. The list comes from ten friends placing an object on a mark five times each. Lower the object until it rests, then let go.
- Each ordinary object lies whichever way worked best in practice, and gets the better of two cup sizes (32 or 50 mm floor).
- A try succeeds if the object is still held at the far corner after two seconds. Someone else checks a sample from uncut video.
- The order is shuffled. The plan and pass marks are posted first, and the design is frozen after a pilot.

**THE OTHER PLAYERS**

Perfect aim, ordinary objects: 80 tries. People, ordinary: 80. People, friendly in the cup: 80. Total counted tries: 560.

**PASS MARKS, SET IN ADVANCE**

Count objects that improved, because repeats with one object are not independent.
1. Main claim: D beats perfect aim on at least 12 of 20 objects and is worse on no more than 2. If there were no real difference, luck would do this less than 1 time in 100.
2. Product half: D beats B by the same rule. If not, the knob and foot are not shown to help beyond the cup.
3. Place half: D beats C by the same rule. If friends' misses are only a few millimetres, this may well fail, and I say so.
4. D succeeds in at least 72 of 80 tries.
The visitors' results are reported without a pass mark.

**THE REPEAT RUN**

Announce one run of 59 friendly cycles with one object, about 55 minutes with rests. A light beam below the claw counts the hanging object, and the programme stops at the first miss. All 59 would support 95 percent reliability for that object. A machine that is truly 99 percent reliable would still fail this about 45 times in 100. A run of 299 takes about 4.6 hours and is a later goal.

## Cost and time

STAGE 1: ABOUT $175 WITH ONE CLAW, $235 WITH TWO
- First claw machine: about $60 on sale, $80 regular. Stock is not confirmed.
- Arduino-type board $15, relays $15
- Mains supply and voltage converter $15
- Small switches $8, light-beam sensor $6
- Filament $20, straps and putty $8
- Kitchen or postal scale $12, phone tripod $15
- Second claw machine, bought only after the first test passes: $60
- If you own no soldering iron or wire, add about $25.
The claw price comes from the research notes. The rest are my estimates.

STAGE 2: THE SECOND ROBOT, $0 TO $200
Borrow an SO-101 arm if possible. Otherwise it is about $122 in parts or $200 bought. Everything together is then about $355 to $460, which can pass the $400 limit. Skipping the second claw saves $60. Buy the arm only after stage 1 passes.

EVENINGS OF ABOUT 2.5 HOURS, FOR A FIRST BUILD (estimates)
- 1 to 2: the first test, with no wiring
- 3 to 6: wire the relays and write the fixed sequence
- 7 to 9: print and adjust the knob, foot, spacers and cups
- 10 to 11: pilot, fix, freeze the design, post the plan
- 12: measure people's misses and collect objects
- 13 to 19: perfect-aim practice and tries (about 7 hours), practice for the ordinary objects (about 2 hours), then the 320 blind tries (about 9 hours)
- Two get-togethers of about 2 hours: 20 people, 8 plays each, about 12 minutes per person
- 20 to 22: repeat run, jobs round, video
That is about 22 evenings plus two social sessions. Stage 2 adds about 8 evenings.

Skills needed: 3D printing, roughly 20 to 30 simple solder joints, and a short programme of "press this for long enough to reach the stop". Do not leave the machine running while you sleep or go out. Keep play free of charge. That avoids the most obvious paid-prize-game problem, but local rules vary.

## What it would prove

**IF IT PASSES**

- For this claw and small objects like these 20, changing the object and its resting place helped more than careful, practised aiming did. That supports the thesis at small scale, compared with eyes and a brain.
- The four-way table shows how much came from the product and how much from the place.
- One movement handled 20 objects the builder did not choose, once each wore the same knob and foot.
- If visitors do no better than the blind claw on friendly objects, there is no sign that seeing helped. Eighty tries cannot prove the two are equal.

**WHAT THE SECOND ROBOT ADDS**

The same knobs and cups go on a small arm with a different hand. Its typical sideways error is 3.6 mm when it always arrives from the same side, well inside the 20 mm slope. Keep each load under 110 g. Run 20 objects x 2 tries, ordinary and friendly, both in cups: 80 tries. Then try two jobs the claw cannot do: tipping a small cup of rice and shaking salt. A round ball could turn in a two-finger hand, so the arm grips the square neck. This is untested. If the gain appears again, the result is less likely to be a quirk of one machine.

**WHAT IT WOULD NOT PROVE**

- That cameras and AI are useless. A better hand guided by AI might lift the ordinary objects easily.
- That heavy, wet, soft or large products would work.
- That 95 percent reliability holds for every object. The run of 59 covers only the object tested.
- That any company will change its products.

## What a sceptic would say

"Of course a handle helps."
Agreed, and the video says so first. It credits the 2014 study, where a $10 printed grip took a robot from 6 of 30 to 30 of 30, and the Japanese machines that hook a ring on the prize. This adds the size of the gain against careful aiming, one movement for 20 objects, and the split between product and place. My searches found no earlier test like it, which does not prove there is none.

"You never compared a camera or AI."
Correct. Perfect aim stands in for them on this claw only. If someone lends an AI arm, run the same 20 objects on it.

"Claw machines are built to lose."
Every player uses the same machine and power supply. Measure the pull before and after each session: tie the knob to a 200 g weight on a scale, lift, and note the largest drop in the reading before the claw slips. A weak robot is deliberate, because the thesis is about how little robot is needed.

"You chose hard objects."
Strangers chose them, within a size and weight limit, and any object the claw never lifted in practice was removed.

"The cup did all the work."
Set-up B gives ordinary objects the cup too. The answer is published either way.

"It's a vending machine."
Partly fair, since the main test is one job. The jobs round uses one programme for three jobs, but all are still lift-and-place. Tipping and shaking need the arm.

"People had a bad joystick and a clock."
True, so the main claim is against perfect aim.

"One builder, one machine."
Repeat 40 tries on the second machine, and ask another person to repeat it from the files.

**NOT YET TESTED**

- How much a toy claw can lift, how wide it opens, and whether its grip stays constant
- Whether the end stops and one fixed drop time give the same landing point
- Whether there is height to lift a 100 mm object clear of a 20 mm deep cup, and floor space for the cups
- Whether the lifting chain tangles if the claw rests on a knob and goes slack
- Whether a tall object slides down the slope or tips over
- Whether the timer cuts a cycle short
- Whether toy motors survive about 1,500 cycles. Rest them 10 seconds between goes.
- Whether the chosen model can be wired this way. The notes describe a different toy.
- Whether careful aiming fails often enough to leave a gap

## Where it leads

**A FOLLOWING**

"Bring something small and beat the claw" could run at a maker fair, school or library, and as a video series. Each episode is one stranger, one object, a guess from the viewer, and a result added to a public list. Failures are listed too. Whether people will watch is unknown.

**A STANDARD**

Publish a free one-page drawing: ball, neck, foot, cup and total height, the weight limit, and the millimetres of error measured in the tests. Version 1 is for objects up to 45 mm and 30 g. It becomes more than one person's idea only when a second builder with a different robot uses the drawing without help, so that is the first milestone.

**A BUSINESS, UNPROVEN**

I found no evidence that brands want this. Strapped-on knobs are also ugly, so the next step is one object with the shape built in, such as a lid whose knob is the ball and whose base is the cone. A patent already covers a similar idea for suction robots, a sticker the robot applies, so check patents before selling anything. Show the lid and the results table to:
- owners of small robot arms and teachers, who might use a printed kit
- people who find gripping hard, who may find a knob easier without any robot
- five packaging or warehouse people, asked one question: what result would make you test this?
Spend nothing on a product until at least one group asks for it.

**THE COFFEE ROBOT**

It can come back later as an episode, with a pod, cup and lid all wearing the same knob. Those are heavier and wetter than anything tested here, so they would need the arm and their own tests.

## The first test

Buy one machine (about $60) and print one knob, foot, cup and a few spacers (about $1 of plastic). Do no wiring. Work the joysticks by hand for one or two evenings. First measure how wide the claw opens, the height under the raised claw, and the clear floor around its landing point. If a 100 mm object cannot clear the cup, use smaller objects.

1. SAME SPOT? Tape paper to the floor. Run the claw into the corner until it stops, lower it and mark where it lands. Repeat 20 times. Pass: every mark within 10 mm of the middle.
2. STRONG ENOUGH? Strap a small bag of coins between the knob and foot. A US nickel weighs 5 g, and the parts weigh about 15 g. Lift, carry to the far corner and return, 10 times each at 20, 30, 45 and 60 g in total. Pass: 10 of 10 at 45 g. If it manages less, set the object limit from what it can lift.
3. DOES THE SLOPE WORK? Lower the friendly object 5, 10 and 15 mm off centre, let go when it rests, 10 times each. Pass: it settles upright in the middle all 20 times at 5 and 10 mm. The 15 mm result only shows the limit. My arithmetic says a tall object simply let go could tip from about 10 mm.
4. IS THERE A GAP? Take six ordinary small objects. After practice, aim as well as you can, 5 tries each. Then do the same six with knob, foot and cup, running blindly into the corner. Go ahead if the friendly side gets at least 27 of 30 and the ordinary side gets 18 or fewer.

**STOP RULES**

- If test 1 fails, add small switches as better end stops (about $8) and retry once.
- If test 2 or 3 fails, change the knob or cup once and retry. For tipping, use a shorter object or a wider foot and matching cup.
- If careful aiming gets 19 or more of 30, the gap is probably too small for this machine to show reliably. Stop there, having spent about $65 plus filament if you had none, and move the same knob, cup and four-way test to the SO-101 arm. It has already made 100 of 100 scripted pick-ups of a tool from one known spot, using funnel-shaped guides and motor position feedback.

## Still untested

- How much a toy claw can lift, how wide it opens, and whether its grip stays constant over many cycles
- Whether running to the end stops and lowering for a fixed time lands within 10 mm every time
- Whether the machine has enough height and floor space for a 100 mm object, the cups and the far corner
- Whether a tall object slides upright into the cup or tips over
- Whether the lifting chain tangles when the claw rests on a knob and goes slack
- Whether the chosen model's token switch, timer and joysticks can be wired to relays. The shop page and two manuals could not be opened, so the timer and power details come from similar toys.
- Whether toy motors survive about 1,500 cycles
- Whether careful aiming fails often enough on ordinary objects to leave a measurable gap
- Whether people's natural placing errors are large enough for the cup to show a benefit
- Live stock and current price of the claw machine, and most part prices, which are estimates
- Whether the SO-101 arm can tip and shake using the square neck
- Whether viewers, builders or companies will care
