# Title options

1. **(Recommended) The team scaling factor: what Anthropic's 100-agent tests say a bigger agent team buys**
   *Subtitle: 100 agents reached 95% of the final score about 10 times faster than 10 agents, for about 1.14 times the tokens. The factor behind that ranged from 0.38 to 0.91 by task.*
2. **You (probably) don't need 100 agents. You need to know your task's scaling factor.**
   *Subtitle: One number, between 0 and 1, tells you whether doubling an agent team gets you 1.3 times the speed or 1.9 times.*
3. **What the 43,000-agent headline doesn't tell you: one better model beat four agents**
   *Subtitle: In Anthropic's own test, a single Opus 5.5 agent sped a training step up about 1.9 times. Four Opus 5 agents managed about 1.4 times.*

---

# The team scaling factor: what Anthropic's 100-agent tests say a bigger agent team buys

If you've run more than one coding agent on a task, you've probably hit the question that follows. Would five be faster? Would twenty? You add agents, the token bill climbs, and you can't tell whether the work finished sooner or the agents spent the time coordinating.

On December 15, the Anthropic Institute published a way to measure it. Across 14 internal tests, a 100-agent team reached 95% of its final score **about 10 times faster** than a 10-agent team given the same total agent hours, for about 1.14 times the output tokens. On the same tests, the number that describes that gain ranged from 0.38 to 0.91 depending on the task.

> More agents buy time. They do not buy a better result.

[PRAVEEN: 1–2 sentences, only if true — have you run several agents on one task? What happened to the time and to the bill?]

**Where to find it:** "Evidence from scaling agents at Anthropic" by Zhengdong Wang, Marina Favaro and Jack Clark, The Anthropic Institute, December 15, 2026. Every test is Anthropic's own, on internal tasks that are not released.

## What this post covers

- **The problem:** why a count of agents says little
- **How it works:** the team scaling factor and the setup period
- **The diagram:** where a bigger team saves time and where it does not
- **The bridge:** Amdahl's law
- **What the evidence says:** four findings, ranked
- **Limitations I'd name:** three
- **Closing**, and three questions for you

## The problem: a count of agents says little

The report's headline figures are counts. Anthropic says its most-used internal agent platform had about 43,000 agents running at once in October, against about 5,300 employees. It says 72% of those agents worked in teams of 10 or more, up from 1% in March.

The report itself warns against reading output from those counts. It describes one agent team that began requiring a script, a version number, a planning memo and a follow-up report for every simple command. In one day that team asked another agent for permission 61,435 times, and it brought on 11 more agents to process the paperwork. Anthropic's conclusion is that message and code volume almost certainly overstate how productive agents are.

So the report moves to controlled tests, where team size is the only thing that changes.

*Takeaway: activity is not the measure. Time to a fixed score is.*

## How it works: one exponent and one constant

### Part 1. The team scaling factor

Anthropic fits a power law to each task. The time a team of N agents needs to reach a given score is a task constant divided by N raised to a factor, which the report calls the team scaling factor.

At a factor of 0, adding agents does nothing. At 1, twice the agents work twice as fast. The report's worked example is a test where agents speed up one training step: 20 agents reached the five-agent team's final result in about half the time. Four times the agents for twice the speed is a factor of about 0.5.

The design choice I like is what gets measured. The factor is read from time to reach the same score. It does not compare final scores, so it can't be inflated by a bigger team simply doing more.

### Part 2. The setup period

The second term is a fixed setup period. Agents read the task, divide the work and lay groundwork, and the report says more agents barely speed this up. Its footnote gives two fits: a proof task with a factor of 0.89 after about 0.3 hours of setup, and an optimisation task with 0.66 after about 0.4 hours.

This is why the factor that matters for a long task is the one measured after setup. A fixed setup cost matters less the longer the task runs.

*Takeaway: two numbers describe a task. How long setup takes, and how well the rest splits.*

## The diagram

![A four-stage pipeline from setup to human review, and a table of the speed-up a larger team gets at each team scaling factor](diagram_2026-12-17.png)

*My version, not an Anthropic figure. The first three stages come from the report: setup, parallel work, and agents checking each other's work, which took about a third of agents' output tokens in October across Anthropic's platform. I added the fourth stage, human review, because the controlled tests don't include it. The table is my arithmetic from the report's formula, using factors the report states.*

## The bridge: Amdahl's law

If you've tuned parallel code, you already know this shape.

The setup period is the serial part of the program. The parallel work is the part that scales with cores. The team scaling factor says how far short of linear that part falls, because agents duplicate work or spend time coordinating.

Amdahl's law says the serial part limits the total speed-up. The same holds here, and the serial part includes whatever sits after the agents finish.

## What the evidence says

Ranked by how much each should change what you do.

**1. The task decides the factor.** Across the 14 tests it ran from 0.38 to 0.91. At 0.38, doubling the team makes the work about 1.3 times faster. At 0.91, about 1.9 times. TechCrunch's reading of the report's chart puts maths proofs near the top and software development between 0.38 and 0.69. The practical consequence: a team size that pays for itself on a bug sweep can waste most of its tokens on a tightly coupled change.

**2. A better model beat a bigger team.** In the training-step test, one Opus 5 agent made the step about 1.2 times faster and four Opus 5 agents about 1.4 times. A single Opus 5.5 agent made it about 1.9 times faster. That is one task, but it is the report's only direct comparison. Check the model upgrade before you multiply the agents.

**3. The gain arrives late.** The 100-agent team reached 50% of its final score about 4 times faster than the 10-agent team, at about 2.5 times the output tokens. At 95% it was about 10 times faster at about 1.14 times the tokens. If you stop a large team early, you pay the premium and miss the payoff.

**4. Shared resources cap it.** With one microscope, going from 8 agents to 32 gave only about 20% more observations. With two microscopes, 16 agents observed two-thirds more than with one. For your pipeline, read "microscope" as the CI queue, the staging environment or the one database everyone writes to.

*Takeaway: the report says smaller teams can match larger ones given enough time. You are buying a deadline.*

## Limitations I'd name

1. **The source is the vendor, and nothing is released.** The 14 tasks, the harness and the scoring are internal. The factors are fitted from three team sizes per task. Anthropic sells the tokens that larger teams use. TechCrunch quotes one outside test, by Alana Goyal of Basecase Capital, which was informal and found that a solo agent beat two five-agent setups on maths problems.

2. **The workload figures are a model's estimates.** The claims that work taking a person a workweek or more grew from about 4% to about 70% of output, and that agents did roughly 200 times as much work in October as in March, rest on Claude Sonnet 5.5 estimating how long each session would take a person. The report calls these estimates imperfect.

3. **The controlled tests leave out the person.** The report says an engineer in May would have needed over 10 workweeks to read what their agents wrote in one. A DX essay published the next day reviews studies in which developers settled at two to four agents at once, and one field study where coordinator response time went from half an hour to more than four hours as a team grew from 9 to 19 agents. A scaling factor measured without a reviewer is the factor for stage 2 only.

## Closing

More agents buy time. How much depends on the task, and the report gives you the formula to find out.

The insight that sticks for me is how cheap the measurement is. Run your task at two team sizes, time both to the same score, and divide the log of the speed-up by the log of the size ratio.

Do that once before you approve the larger team.

## Now I want to hear from you

1. Have you measured the time to a fixed score at two team sizes on your own task? What factor did you get?
2. Where is your shared microscope: the CI queue, the test environment, or the person who reviews the result?
3. On your hardest task, which helped more: a newer model, or more agents on the old one?

## References

1. Wang, Z., Favaro, M. and Clark, J. "Evidence from scaling agents at Anthropic." The Anthropic Institute, technical report, December 2026. https://www.anthropic.com/institute/scaling-agents
2. Brandom, R. "AI agents are running into a busywork problem." TechCrunch, December 15, 2026. https://techcrunch.com/2026/12/15/ai-agents-are-running-into-a-busywork-problem/
3. Kalliamvakou, E. and Carey, S. "Orchestrating agents has a limit." Engineering Enablement (DX), December 16, 2026. https://newsletter.getdx.com/p/orchestrating-agents-has-a-limit

---

**Further reading:** [link to hub article]

If this was useful, follow me for one practitioner breakdown of the day's AI engineering news.
