# Title options

1. **TinkerBench: the agent that fine-tunes best is the one that builds the best eval** *(recommended)*
2. What TinkerBench tells you about handing fine-tuning to an agent
3. TinkerBench explained: the missing layer between "agent can train" and "agent ships a good model"

**Subtitle:** The top agent cut inference cost 29x on a $250 budget. The lab says the gap between winners and losers came from evals and data, not training runs.

---

If you've ever tried to fine-tune a small model to replace a frontier API call, you know where the time goes. It isn't the training run. It's turning messy raw data into examples, and then working out whether the new checkpoint is actually better or just better on the twenty examples you happened to look at.

[PRAVEEN: 1–2 sentences — have you fine-tuned a smaller model to cut API cost? Where did it go wrong?]

Last week Thinking Machines published a benchmark that hands that whole job to an agent. On TinkerBench, the best agent, GPT-6.3 Astra, scored **31.4** on the lab's Pareto-lift metric. It made task performance 28.2 points better and inference 29x cheaper than the starting model, on $250 of training credits and no internet.

The interesting part isn't the leaderboard. It's the lab's note on *why* agents differed.

**The model wasn't the bottleneck. The eval was.**

## Where to find it

"TinkerBench: Measuring agent performance on fine-tuning tasks", Thinking Machines Lab, December 18, 2026. Tasks built with Proximal. 10 of 20 tasks are public on GitHub, Hugging Face and Harbor Hub; the full set is with Artificial Analysis for the TinkerBench-AA leaderboard.

## What this post covers

- **The problem it measures:** why "can an agent fine-tune?" needs a benchmark of its own
- **How it works:** the task, the agent's loop and the scoring, step by step
- **The bridge:** a mental model you already have
- **What the evidence says:** the leaderboard, translated into cost and time
- **Limitations I'd name:** three things the post doesn't settle
- **What to do with it:** one action for builders

## The problem it measures

Most coding benchmarks score a single artifact: did the patch pass the tests? Fine-tuning has no unit test. You pick a base model, invent a training set, invent a way to grade it, spend money, and decide when to stop. Every one of those steps can go wrong quietly.

TinkerBench scores the whole chain. The agent gets a use case and raw data, a list of open-weight models and a fixed budget. It must hand back one checkpoint, which is graded on a hidden test set for both quality and cost. AlphaSignal's write-up calls this a broader engineering process than a single-turn eval, and I agree.

**Takeaway: the benchmark grades judgment under a budget, not code.**

## How it works

### Step 1. The task spec

Twenty tasks span classification, knowledge extraction, forecasting, support agents and an SVG-reconstruction task where a small vision model must redraw an image as SVG code. Each comes with raw data and $250 in Tinker credits. Runs have no internet access, which the lab says prevents contamination and keeps agents run at different times comparable.

*Why it's interesting:* no internet means the agent can't download someone else's dataset or recipe. It has to make its own.

### Step 2. Pick a base model

The agent chooses from a provided list of open-weight models. AlphaSignal reports that one small model, Inkling 2 Mini, was chosen in 70% of runs, though it doesn't explain how that was counted.

*Why it's interesting:* choosing small is already a cost decision. The metric rewards it.

### Step 3. Build data and build an eval

The agent turns raw data into training examples and, separately, builds its own evaluation. This is the inner loop: train, score on your own eval, fix the data, train again. The agent never sees the hidden set.

*Why it's interesting:* the agent's eval is the only signal it has. If that eval is weak, every later decision is made blind.

### Step 4. Train, submit, get graded

Training runs on Tinker and spends the credits. The submitted checkpoint is scored on the hidden set. Quality is normalized from 0 (the best of a few trivial answers) to 100 (the task ceiling). The headline number, Pareto lift, measures how far the checkpoint moves the quality-cost frontier beyond the starting models. It is normalized against a hypothetical model that is perfectly capable and 1,000x cheaper. Each score is the mean of three runs.

![TinkerBench agent loop](diagram_2026-12-22.png)
*My redrawn version of the TinkerBench loop. The lab describes the steps in prose; I've pulled the agent's own eval loop out as a box, because that is where it says high scorers spent their time.*

**Takeaway: four steps, but only one of them, the eval, tells the agent whether the other three worked.**

## The bridge

If you've done ML in production, you know this pattern.

The hidden test set is production traffic. The agent's own eval is your offline validation set. Pareto lift is the business case: better *and* cheaper, or don't ship.

A team with a bad validation set ships confident regressions. So does an agent.

## What the evidence says

Here's the top of the lab's table:

| Agent | Pareto lift | Perf. gain | Cost cut | Training $ | Time |
|---|---|---|---|---|---|
| GPT-6.3 Astra | 31.4 | +28.2 | 29x | $242 | 6.5 h |
| Fable 5.2 | 28.7 | +27.9 | 23x | $232 | 14.9 h |
| Opus 5.5 | 26.9 | +25.5 | 19x | $224 | 9.8 h |
| GPT-6.2 Astra | 24.6 | +21.5 | 19x | $247 | 3.7 h |
| Gemini 4 Neon | 24.2 | +23.5 | 18x | $237 | 8.6 h |
| Haiku 5.5 | 16.5 | +11.2 | 13x | $158 | 6.3 h |

Three things stand out to me.

**1. Behaviour beats size.** The lab says higher-scoring agents spent more time evaluating and building data. Lower-scoring agents spent more time idle, stalled or exploring. That's the most useful sentence in the post, because it tells you what to inspect when you try this yourself.

**2. The cost cut is real money.** A 29x cut means a task that costs $29 on the starting model costs about $1. Even the sixth-place agent, Haiku 5.5, got 13x. If you run a high-volume classification or extraction call, that's the difference between a line item and a rounding error.

**3. Time varies more than score.** Fable 5.2 and GPT-6.3 Astra are within three points, but Fable took 14.9 hours to Astra's 6.5. GPT-6.2 Astra reached 24.6 in 3.7 hours. If you're paying for agent time, or waiting on it, the cheapest path to "good enough" may not be the top of the board.

There's also a budget study: three trainer models on four tasks at budgets from $10 to $1,000. Scores rose with spend, but the post gives no exact figures.

**Takeaway: rank by what you're optimizing. For most teams that's lift per hour, not raw lift.**

## Limitations I'd name

**1. The headline claims don't match the table.** The post says the best agents improve performance about 30% and run at about 1% of a frontier model's cost. The table's top cost cut is 29x, which is about 3.4% of the starting cost, and a figure caption gives a 10–218x range. The "30%" isn't clearly tied to the +28.2 column, whose units aren't defined. Artificial Analysis's leaderboard also lists Astra at 30.5, not 31.4. None of these is large, but you should quote the table, not the summary.

**2. Model and harness are tangled.** Agents ran through several harnesses: Codex, Claude Code, Antigravity, OpenCode and Kimi Code. The table names the model only. So a 2-point gap could be the harness's context handling or tool design as much as the model. For someone choosing a setup, that's actually the more useful variable, and it's the one we can't read off.

**3. Pareto lift can reward a worse model.** AlphaSignal points out that the metric can score a cheap checkpoint well even when its quality falls below the untrained baseline. It also reports, without explaining the measurement, that open-weight agents shipped worse-than-baseline checkpoints 40% of the time. If you adopt this metric internally, gate on quality separately.

## Closing

TinkerBench is a benchmark about agents, but its sharpest finding is about engineering. The agents that won weren't the ones that trained hardest. They were the ones that built a test they could trust, then used it.

That's the same lesson as every production ML team learns: the system around the model, here the eval and the data loop, decides the outcome.

If you hand fine-tuning to an agent, read its eval before you read its checkpoint.

## Now I want to hear from you

1. If an agent handed you a fine-tuned model with a 29x cost cut, what would you need to see in its eval before you'd route traffic to it?
2. Would you rather have the top-scoring agent at 14.9 hours or the 24.6-scorer at 3.7 hours, and for which workloads?
3. Should benchmarks like this report harness and model separately, and would you choose your harness differently if they did?

## References

1. Thinking Machines Lab. "TinkerBench: Measuring agent performance on fine-tuning tasks." December 18, 2026. https://thinkingmachines.ai/news/tinkerbench/
2. AlphaSignal. "Thinking Machines' TinkerBench Challenges Coding Agents to Fine-Tune Models end to End." December 18, 2026. https://alphasignal.ai/news/thinking-machines-tinkerbench-challenges-coding-agents-to-fine-tune-models-end
3. Redding, E. "Thinking Machines Lab's TinkerBench ranks GPT-6.3 Astra first on agent fine-tuning at 31.4." RuntimeWire, December 20, 2026. https://runtimewire.com/article/thinking-machines-lab-s-tinkerbench-ranks-gpt-6-3-astra-first-on-agent-fine
4. Artificial Analysis. "TinkerBench-AA leaderboard." https://artificialanalysis.ai/evaluations/tinkerbench-aa

---

**Further reading:** all my articles on AI engineering and the execution layer around models: [link to hub article]

*If this was useful, follow me here on Medium for a practitioner's read on one AI engineering story a day.*
