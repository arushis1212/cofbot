# cofbot

**Can a simple robot do useful things with no camera and no AI, if the things it handles are made robot-friendly?**

This repo holds the research into that question. It started as a coffee robot. Coffee turned out to be a weak way to prove the idea, so the repo also ranks better ones.

![The same blind arm passes the same jar between two spots. On the left the ordinary jar has drifted off centre and been knocked over. On the right the jar has a printed handle and a cone-shaped foot, and the arm is still going.](images/ordinary-vs-robot-friendly.png)

*The idea in one picture. This is an illustration, not a test result.*

## Short answer

**Mostly yes, with one correction.** "No camera and no AI" holds up. "No sensors at all" does not. The version that works is: **fix the place, shape the object, and check the result.**

Evidence for it:

- A robot replaying a recorded path picked up containers in their original places 75 times out of 75 ([note 04](research/04-what-robots-are-good-at.md)).
- A cheap hobby arm made 100 out of 100 scripted pick-ups from one known spot with no learned AI. It needed funnel-shaped guides and feedback from its motors ([note 05](research/05-open-source-arms.md)).
- In 2014, a research robot that could not see the objects picked up cleaning tools lying flat 6 times out of 30. With a $10 printed grip added, it managed 30 out of 30 ([note 24](research/24-how-to-prove-it.md)).
- Drink chains already work this way at scale. Mixue reported automatic dispensers in more than 18,000 stores by June 2026 ([note 22](research/22-drink-chains-that-already-automated.md)).

Where it needs care:

- **Cheap arms are weak.** One can push steadily with about 2.5 to 5 newtons. Ordinary pump bottles need 21 to 55 ([notes 05](research/05-open-source-arms.md) and [07](research/07-liquid-containers-and-pumps.md)).
- **Squeezing gives uneven amounts.** Let the container measure, or weigh the cup ([note 09](research/09-measuring-and-cheap-sensing.md)).
- **A printed mat shows where things go but does not hold them.** Use shaped pockets ([note 10](research/10-placemat-and-positioning.md)).
- **For one fixed job, a vending-style machine is cheaper than a robot.** A robot earns its place by doing several jobs ([note 13](research/13-case-against.md)).

## What to try first

**[The towel test](ideas/towel-test.md)**: one evening, about $60 to $105, no robot to build and no code. Cover a toy claw machine with a towel so nobody can see in. Stick a ping-pong ball on each small object so the claw has something to hold. Then compare it with a person who can see.

It comes first because it answers the biggest open question for the least money: is the gap between ordinary and robot-friendly objects real on a cheap machine?

| Step | Idea | Why it is there |
|---|---|---|
| 1 | [The towel test](ideas/towel-test.md) | Cheap, quick and easy to understand |
| 2 | [One handle, and strangers pick the objects](ideas/one-handle.md) | Much stronger proof, with a cheap robot arm. About $190 to $280 |
| 3 | Coffee | A fun later episode with the same arm |

Other plans: [beat the claw](ideas/beat-the-claw.md) and [the blindfolded robot](ideas/blindfolded-robot.md). See [how all the ideas scored](ideas/ranking.md).

## The coffee robots

![Two coffee robots side by side. On the left a six-motor arm works bottles on a paper mat. On the right a mug rides a sled under hanging jugs and nudges a paddle.](images/coffee-arm-vs-mug-sled.png)

- **At home:** a mug that slides under hanging jugs and nudges a paddle beat the arm in blind scoring ([ranking](ideas/ranking.md)).
- **A $2 drive-up loses money at normal costs.** The estimate is about $3 a cup at 300 drinks a day, so a realistic price is about $3.25 to $3.75. Skipping AI saves 16 cents a cup at most ([note 21](research/21-two-dollar-drive-up.md)).
- **Movement data from a blind robot is worth about nothing.** Buyers pay for variety and video ([note 23](research/23-is-the-data-worth-money.md)).

## What is in here

- [`ideas/`](ideas/) has the ranking and four full plans.
- [`research/`](research/) has 24 fact-checked notes with their sources.
- [`images/`](images/) has the two sketches above.

## How far to trust this

- **Nothing here has been built or tested.** The plans are on paper only.
- AI agents did the research, a second AI reader checked it against the sources, and AI judges did the scoring. Mistakes are still possible.
- Prices and stock are from December 2026. Check them before you buy.
- Nothing here is legal advice, including the notes on patents and food rules.
