[Swarm vision](https://github.com/serg1210/swarm/wiki) · [Benchmarks](https://github.com/serg1210/swarm/wiki/Benchmarks)

**Proposal for the first releases.** These are starting rules to test. The project’s [review policy](https://github.com/serg1210/swarm/blob/main/docs/REVIEW.md) still governs merges. See [release design](https://github.com/serg1210/swarm/blob/main/docs/RELEASES.md) and [forecasting](https://github.com/serg1210/swarm/blob/main/docs/FORECAST.md) for the existing work.

## Define one outcome before taking contributions

A release should fit in one sentence a user can demonstrate. For example, “Two friends can open a link, play a complete rescue mission and see the same result.”

| Before work starts | Pilot rule |
| --- | --- |
| Outcome | One audience, one usable result and one destination where people can try it |
| Scope | Start with 1–3 essential features, 3–5 scenarios a user can test and up to 10 implementation tasks. Split a larger plan into usable releases. |
| Selection | The owner gathers requests and votes, then selects the smallest set that completes the journey. Prefer work that unlocks other requirements. Use demand to break ties and explain what was deferred. |
| Evidence | Give each required scenario an ID, a starting state, an action, an observable result and an independent verifier. Include a failure or recovery case. |
| Capacity | Name the owner and reviewer. Record the budget, original target with time zone, release destination and fallback if volunteer capacity disappears. |

Freeze the approved version of this plan. Agents can split tasks without changing the user promise. If the owner removes a promised feature or changes the deadline, preserve the original and report how it turned out. An exploration with no defined outcome can promise a time-limited experiment and a report.

## Assign work agents can finish

| Size | Definition | Example |
| --- | --- | --- |
| S | One independently testable behavior with a known interface | An expired invitation offers a working way to request a new one |
| M | One journey across known components, including a failure path | A second player joins the correct session and can reconnect |
| L | Several journeys or an unresolved design question | Add multiplayer to a single-player game |

Only S and M go to builders. Break L down first. Review risk separately. A small permission change may need more scrutiny than a large visual change.

**Trial allocation of active agent minutes**

| Planning | Building and repairs | Independent verification | Release and reporting |
| --- | --- | --- | --- |
| 10% | 60% | 25% | 5% |

For each role, divide its active minutes by all active agent minutes, including retries. Two agents running for ten minutes consume twenty agent-minutes and ten minutes of elapsed time. Track CI, human effort, waiting and cost separately. The split is a hypothesis, never a quota to exhaust.

Start with one planning pass, up to two builders on independent tasks and one evaluator in a clean session. Give priority to work that unblocks delivery. Pause new builds when two submissions await verification. If a project needs a maintainer’s approval, ask for that decision. After three releases, compare delays, cost and defects that reached users before changing the split.

## Know when to stop

1. Test all required scenarios against the same integrated build. Recheck affected scenarios after a change. Missing evidence stays unproven.
2. Block missing promised behavior, misleading success, unauthorized actions, data loss and serious regressions. Put cosmetic issues and optional improvements in the next version. Disclose known limitations.
3. Allow at most two targeted repair rounds per failing scenario within the approved budget. Every retry must respect contributor permissions. At the limit, stop and give the owner the evidence and remaining options.
4. When all checks pass, mark the version **ready to publish**. Mark it **available** only when an independent check confirms that the intended audience can open or install that exact build. Keep a recovery path if it breaks.
5. Give each contributor the result, their part in it and a link to try it. If their work was declined, explain why. If delivery slips, show the blocker, owner and next update.

## Measure what people receive

| Measure | Calculation |
| --- | --- |
| **On-time delivery** | Releases available with all original requirements by their original target ÷ all commitments due in the period. Count missed, withdrawn and still unfinished commitments. Report undated releases separately. |
| Progress | Required scenarios verified on the candidate ÷ original required scenarios. Show the names and counts. Three out of four passing says nothing about how long the fourth will take. |
| Delivery time | First verified availability minus scope approval, including queues, retries, reviews and deployment. Show the age of unfinished releases. |
| Forecast error | Absolute difference between the initial predicted finish and verified availability. Report median error, sample size, missing forecasts and overdue open work. |
| Efficiency | Total active agent minutes and measured cost across attempts ÷ delivered releases of the same scope. Include failed attempts. If none ship, show the spend and zero deliveries. Mark missing usage as unknown. |
| Voluntary return | First-time contributors who approve another run within 14 days of receiving the release ÷ first-time contributors who received it and had 14 days to respond. Exclude automatic reruns. Also show how many starters ever received a release. |

Publish counts next to rates. An empty denominator means no data. Use consented, aggregate reporting for volunteer outcomes.

## Estimate time without moving the goalposts

Keep the original target, the live forecast and actual delivery visible together. Use past times for similar work, including waits for a claim, tests, review and publication. Simulate the remaining tasks in dependency order with available builders and reviewers. Sequential steps add. Parallel branches finish when the slowest required branch finishes.

For example, two parallel changes taking two and five hours, followed by one hour of review and release, take six hours under those assumptions. Another builder who only shortens the two-hour change saves no release time.

Show the median and 85th percentile of simulated finish times as the likely and conservative estimates. Check how often those estimates hold against later deliveries. With too little evidence, show the owner’s target and the missing input. A firm commitment needs an owner who can cover missing capacity.

### Further reading

[Small batches at DORA](https://dora.dev/capabilities/working-in-small-batches/) · [Independent scenarios at StrongDM](https://factory.strongdm.ai/) · [Anthropic’s planner, builder and evaluator experiments](https://www.anthropic.com/research/harness-design-long-running-apps) · [Scope decisions in Shape Up](https://basecamp.com/shapeup/3.5-chapter-14) · [Volunteer feedback at Zooniverse](https://help.zooniverse.org/transcription-project-guide/project-maintenance-and-conclusion/)