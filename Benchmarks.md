[Swarm vision](https://github.com/serg1210/swarm/wiki) · [Delivery standard](https://github.com/serg1210/swarm/wiki/Delivery-standard)

**Proposed benchmark · Island Rescue v0.1**

Can strangers working through Swarm deliver a playable game that matches what they agreed to build? How much does seeing a working example help? Does sharing the work beat giving the same budget to one agent?

This is a test design. There are no scores yet. Before the first trial, publish the brief, prepare an original playable reference, and have an independent evaluator confirm that the reference passes the test suite.

## One game, two ways to describe it

> Build a cooperative real-time strategy game for two people in separate desktop browsers. They share one island, direct rescue crews, gather supplies and repair a bridge. Get all six villagers to shelter before a five-minute storm timer expires. Both players must see the same outcome and be able to play again.

The first version needs one map, one mission and a working link. A campaign, matchmaking, accounts and custom art are outside scope.

| Track | What builders receive | What we learn |
| --- | --- | --- |
| A · Playable reference | Written brief, public acceptance criteria and access to play an original reference build. No source code or asset files. | How closely can agents match behavior they can observe? |
| B · Brief only | The identical brief and public criteria, with no reference build, footage, screenshots or previous attempts. | Can agents make coherent design decisions and deliver the promised experience from the written goal? |

Keep the game and budget identical. Changing the game between tracks would make it hard to tell whether the reference helped or one game was simply easier. Use a fresh, unreleased reference for each new benchmark edition. Keep the two tracks isolated until the trials finish.

## Five required scenarios

| ID | What an independent tester must be able to do |
| --- | --- |
| 1 · Join | Open the release link in two clean browser sessions, share an invitation and enter the same match. A third player cannot take over either seat. |
| 2 · Coordinate | Each player directs a different crew. Both see the same movements and shared supply count. Simultaneous orders cannot spend the same supplies twice. |
| 3 · Rescue | Gather supplies, repair the bridge, guide all six villagers to shelter before time expires and see a win in both browsers. |
| 4 · Lose and retry | Let the timer expire with a villager outside. Both clients show a loss. Restart together with the original population, supplies and timer. |
| 5 · Recover | Refresh one browser mid-match and rejoin the same seat. The timer continues and the two players agree on the bridge, villagers and supplies. |

The evaluator fixes the test procedure, timing tolerances and scoring before the first run. Keep specific test variations private until all entries finish. Use the same software version and browser conditions for each evaluation. Any required failure blocks delivery. Report partial results so others can see where the build fell short.

## Run a controlled comparison

For each track, run **one agent working alone** and **a team coordinated through Swarm**. Both get the same independent final evaluation. Start with three fresh attempts in each of the four conditions, for twelve attempts in total. This pilot can expose failure patterns. It is too small to establish a general speed advantage.

- Freeze the model versions, starter repository, available tools, hosting, network access, total cost ceiling, elapsed-time limit and permitted human help. Publish the limits before starting. Give the entire team the same combined budget as the solo run.
- Start the clock when the brief is revealed. Include planning, waiting for volunteers, implementation, retries, checks, review, deployment and live verification. Count reference inspection time in Track A.
- Use fresh workspaces and separate participants across tracks. Give the final evaluator unlabeled builds in randomized order. Record every attempt, failure, timeout and human intervention.
- Stop at verified delivery or the first exhausted limit. Record the build revision, working link, evidence and constraints. Never replace a failed attempt with a successful retry in the results.

## Report quality, speed and efficiency separately

| Question | Measure |
| --- | --- |
| Did people get the game? | Attempts passing all five scenarios on a reachable build within both limits ÷ all attempts |
| How close was it? | Passed scenarios out of five, plus the failed steps. In A, separately report the share of predefined reference behaviors matched. In B, allow any design that satisfies the brief. |
| Could newcomers play? | Share of first-time pairs who join and complete a rescue without coaching within two matches. Use fresh pairs and publish the denominator. |
| How fast? | Median elapsed time to verified delivery among successes, alongside the number of failures, timeout limit and time spent on failed runs |
| How efficient? | Total measured spend across all attempts ÷ successful deliveries. Also show active agent-minutes, human minutes and missing cost records. With no successes, show total spend and zero deliveries. |
| How predictable? | Record a finish estimate at the start of each attempt. Report how many met it, how many missed and how many had no estimate. |

**Read the result in order.** First compare the chance of getting a usable game. Then compare elapsed time and cost at the same quality threshold. A faster team that regularly fails to ship is a poor choice for someone waiting to play.

Compare A with B within each working method to measure the value of a reference. Compare Swarm with the solo agent within each track to measure the value of coordination. Publish the builds and scorecards together so anyone can try the result.