# Title options

1. **(Recommended) Superpowers on Codex: the benchmark where a spec-plan-test workflow cost the strongest model 10.7 points**
   *Subtitle: GPT-6.2 Sol solved 65.5% of 42 real issues on its own and 54.8% with the workflow, at nearly three times the cost. The weakest model went up.*
2. **You (probably) haven't re-tested your agent's workflow prompt since the last model upgrade**
   *Subtitle: One benchmark, three models, one workflow: +7.1 points for the weakest and −10.7 for the strongest.*
3. **What the Superpowers benchmark doesn't tell you: which step does the damage**
   *Subtitle: 432 runs, a bundle tested as a bundle, and an interval the post leaves out.*

---

# Superpowers on Codex: the benchmark where a spec-plan-test workflow cost the strongest model 10.7 points

If you've set up a coding agent this year, you've probably given it a process. Write a spec first, then a plan, then tests, then code. It feels like discipline, and you would ask the same of a new hire.

On December 12, Randal Olson published a benchmark of one of the most popular versions of that process, the Superpowers plugin. He ran 42 real issues through Codex with and without it. The strongest model he tested, GPT-6.2 Sol, solved **65.5% of issues on its own and 54.8% with the workflow**, and its median cost per issue went from $0.75 to $2.19.

> The workflow didn't change. The model did.

[PRAVEEN: 1–2 sentences, only if true — have you kept a workflow prompt or AGENTS.md across a model upgrade without re-testing it? What did you find when you did?]

**Where to find it:** "The Superpowers plugin is probably making your AI coding agent worse" by Randal S. Olson, December 12, 2026. Results, methods and prompts are at github.com/rhiever/superpowers-benchmark under MIT. Olson's site lists him as an Applied AI Engineer at OpenAI, and that matters later.

## What this post covers

- **The problem:** process prompts get written once and kept
- **How it works:** the tasks, the two arms and the grader
- **The diagram:** the result redrawn issue by issue
- **The bridge:** a workflow prompt is a prior
- **What the evidence says:** the numbers, with the interval the post leaves out
- **Limitations I'd name:** three, starting with the source
- **Closing:** the one test to run

## The problem: process prompts get written once and kept

Superpowers is a set of skills by Jesse Vincent and the team at Prime Radiant. Its README lists support for 16 coding agents and shows about 338,000 GitHub stars. It makes the agent brainstorm requirements, write a design, break it into a plan, work test-first and request a review before finishing.

Each of those steps was a fix for something agents used to get wrong. The question Olson asks is whether they still pay for themselves on current models. Most teams never check, because the workflow keeps producing tidy plans and tests, and that looks like quality.

*Takeaway: a workflow that produces good-looking artefacts hasn't been shown to produce more solved issues.*

## How it works: the tasks, the two arms and the grader

### 1. The tasks

There are 42 issues. Thirty come from the hard split of Longtail-SWE v1.2, chosen from 74 screened candidates to spread across languages and repositories. Twelve come from SWE-bench-Live, four each in Python, TypeScript and Go. Every task had to fail with an empty patch and pass with the reference patch.

One design choice is worth noting. The Longtail issues were picked because earlier attempts had both passed and failed on them. That selects for issues where the outcome is in doubt, which is where a workflow could plausibly make a difference.

### 2. The two arms

Both arms used Codex CLI 0.174.0 at high reasoning effort, on GPT-6.2 Sol, GPT-6.1 Terra and GPT-6 Luna. Both got the same task statement and the same checkout. The plain arm got a short handoff prompt. The Superpowers arm got the pinned v7.0.2 skills and an explicit instruction to follow them.

The Superpowers arm is not the stock plugin. Olson patched it for what he calls settled requirements: the agent resolves requirements from the task and repository with no interactive approval loop, and it executes the plan inline. The written design, the test-first rule and the final review stay.

### 3. The grader

Each run started in a fresh thread and a clean container with no network, and had 60 minutes. Grading ran on separate infrastructure. The agent's own changes to test files were left out of grading, so a run could not pass by editing tests. Longtail issues got two draws per model and arm, and SWE-bench-Live issues got one, for 432 scored runs.

*Takeaway: the comparison is clean on the inputs. It is a non-interactive version of the workflow, and that limits what it can say.*

## The diagram

![Solve rate with and without Superpowers for three models, and per-issue outcomes](diagram_2026-12-15.png)

*My version adds the right-hand panel, which the post doesn't have. I recomputed from the published score table how many of the 42 issues got better, stayed the same or got worse for each model. For Sol, 33 issues didn't move, 8 got worse and 1 got better.*

## The bridge: a workflow prompt is a prior

If you've trained models, you know this trade.

A strong prior helps when the learner is weak. It adds bias and removes variance. The same prior hurts when the learner is strong enough to find a better answer by itself.

A workflow prompt is a prior over how to solve the task. Luna needs it. Sol pays for it.

## What the evidence says

| Model | Plain | With Superpowers | Change |
|---|---|---|---|
| GPT-6.2 Sol | 65.5% | 54.8% | −10.7 |
| GPT-6.1 Terra | 56.0% | 53.6% | −2.4 |
| GPT-6 Luna | 27.4% | 34.5% | +7.1 |

**Sol's drop is the result that holds up.** The post reports no interval, so I computed one from the score table: 10,000 bootstrap resamples, grouping issues by repository as the methods file describes. For Sol the change is −10.7 points, with a 95% interval of about −18 to −3. For Terra and Luna the interval crosses zero. Pooled across the three models the change is −2.0 points, with an interval of about −8 to +4. That calculation is mine, with repositories inferred from the task names.

So the honest summary is narrower than the headline. The workflow clearly hurt the strongest model. It did not clearly help the weakest.

**Cost moves more than accuracy.** Sol's median cost per issue went from $0.75 to $2.19. Dividing each by its solve rate gives roughly $1.15 per solved issue against $4.00, which is a rough ratio of mine. In the score table, Sol's median run went from about 11 minutes to about 17, and Luna's from about 6 to about 22.

**The direction is the same on both benchmarks for Sol.** It fell from 75.0% to 63.3% on Longtail-SWE and from 41.7% to 33.3% on SWE-bench-Live, by my split of the table.

Olson's reading is that the workflow tells strong models how to do something they can already work out, when what they need is the goal. He also cites Anthropic as having cut more than 80% of the Claude Code system prompt for newer models. I haven't read that source.

*Takeaway: on a frontier model, this workflow bought fewer solved issues for about three times the money.*

## Limitations I'd name

**1. The source has a stake, and it tested one vendor.** Olson works at OpenAI and tested only OpenAI models in OpenAI's CLI. Superpowers lists 16 supported agents, Claude Code among them, and there is no Claude Code arm. The title says "your AI coding agent". The data says Codex.

**2. It isn't the plugin as people use it, and the bundle was never split.** The interactive brainstorm, where a person answers questions, was patched out. That may be the step that earns its place. Olson says he didn't test the steps separately, so nobody knows whether the design document, the test-first rule or the review costs the points.

**3. The sample is small.** Sol's gap comes from 9 issues that flipped out of 42, with one or two draws each. Eugene Yan's NeurIPS workshop talk this week cites one agent scoring between 57.9% and 76.8% across 23 identical runs of a benchmark. More draws could move these numbers.

## Closing

I usually argue that the system around the model matters more than the model. This benchmark doesn't contradict that. It adds a condition: a harness is fitted to a model, and when the model changes, the fit has to be measured again.

One thing to do this week: take 20 issues your team has already closed, run your agent with and without your workflow prompt, and count the solved ones.

## Now I want to hear from you

1. When did you last run your agent without its workflow prompt, and what happened to the solve rate?
2. Which step would you bet costs Sol the points: the written design, the test-first rule or the review?
3. Luna with the workflow reached 34.5%, and Terra without it reached 56.0%. When is adding process a better buy than moving up a model tier?

## References

1. Olson, R. S. "The Superpowers plugin is probably making your AI coding agent worse." December 12, 2026. https://www.randalolson.com/2026/12/12/superpowers-plugin-coding-agent
2. Olson, R. S. superpowers-benchmark repository: README, docs/methods.md, workflow templates, rate card and data/scores.csv, 2026. https://github.com/rhiever/superpowers-benchmark
3. Vincent, J. and Prime Radiant. Superpowers repository and README, 2026. https://github.com/obra/superpowers
4. Yan, E. "Evals: The Rest of the Iceberg and Horizons to Explore." Keynote, NeurIPS 2026 workshop on evals, December 12, 2026. https://eugeneyan.com/speaking/neurips-2026

---

**Further reading:** [link to hub article]

If this was useful, follow me for one deep dive like this each day on the systems around the model.
