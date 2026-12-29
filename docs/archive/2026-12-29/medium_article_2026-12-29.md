# Title options

1. **RSI-Galaxy: How KlingAI made every task get its own agent harness, and why the weights learned from it** *(recommended)*
2. What the RSI-Galaxy paper tells you about where agent reliability really comes from
3. You (probably) don't need one harness. You need ten thousand, then none.

**Subtitle:** Same model, per-task harnesses: solved tasks rose from 52.4% to 79.5%, and a 27B model trained on the results beat one trained on static runs by 8.4 points.

---

If you've shipped an agent, you've hit this. A harness tuned for long research tasks makes short tasks slow. Tighten it for short tasks and the long ones forget where they were. So you end up with one system prompt full of compromises.

A new paper from KlingAI Research stops compromising. It evolves a **separate harness for every task** while keeping the model fixed. Across a pool of 10,000+ tool-use tasks, the share solved went from **52.4% to 79.5%**. Four static retries of the same model got 47.8%.

The model didn't change. The harness did, once per task.

[PRAVEEN: 1–2 sentences, optional. Have you seen one harness config win on some agent tasks and lose on others in your own work?]

## Where to find it

*RSI-Galaxy: Evolve, Scale and Internalize Harness for General Agents.* Yingxin Li, Mingqiao Liu, Kaiyu Jiang and colleagues, KlingAI Research. arXiv 2612.41368, posted December 24, 2026. I picked it up from Latent Space's AINews, which relayed DAIR.AI's summary. I then read the full paper.

## What this post covers

- **The problem:** why a single static harness is always a compromise
- **How it works:** a fixed main loop, five editable modules and a three-role repair loop
- **The diagram:** my redraw, which separates the two loops the paper runs
- **The bridge:** why this is profile-guided optimization for agents
- **The evidence:** what each number means for cost and reliability
- **Limitations I'd name:** three, including one about the paper's own framing

## The problem: one scaffold, many incompatible tasks

The paper's starting point is one most agent engineers already know. Different tasks pull a harness in opposite directions. A multi-page investigation needs disciplined state and summaries that lose nothing. A risky operational change needs strict limits on what the agent may modify. A short, scoped task just gets slower when you wrap it in heavy planning.

Earlier automated work tuned one shared harness over a whole benchmark, or picked from a small hand-written menu. RSI-Galaxy pushes specialization as far as it goes, then asks whether a single model can absorb the results.

**Takeaway:** a static harness is an average, and averages lose on the tails.

## How it works

### Part 1. The fixed main loop

Everything mechanical stays frozen: the turn loop, tool dispatch, permissions, compaction triggers and trace export. Thin adapters let the same loop sit on Codex, Claude Code, DeepSeek Harness, Pi or plain ReAct. The authors' reasoning is practical. When you let evolution rewrite plumbing, it spends its budget fixing infrastructure bugs.

*Why it's interesting:* this is the "don't let the optimizer touch the runtime" rule we already follow for config systems.

### Part 2. Five modules that can be switched on

Edits are allowed in only five places:

- **Prompt** (always on): decision rules, which source to trust, guardrails on what may be modified, when to stop.
- **Plan** (optional): subgoals, ordering, and when to replan.
- **Tool** (optional): helper code the agent writes for itself, with test cases it must pass first.
- **Memory** (optional): IDs, pagination cursors, records of side effects already done.
- **Compact** (always on): what a context summary must keep word for word.

*Why it's interesting:* making modules optional means a simple task can run with almost no harness. Weight goes only where a task needs it.

### Part 3. Generator, Analyst and Evolver

A Generator drafts the first harness from the task text and tool schemas alone. The harness runs in a fresh sandbox, and a sealed grader returns one number. If the run doesn't fully pass, a **read-only Analyst** writes a diagnosis that cites specific calls in the public trace. An **Evolver** then patches only the modules at fault. This repeats up to five times. Errors like schema problems or broken helpers are caught by preflight checks and don't use up a revision.

*Why it's interesting:* separating diagnosis from editing is the same split as code review versus the fix. The authors say combining them produced overly broad rewrites.

### Part 4. Distilling into weights

Every passing trace is kept. The authors then fine-tune Qwen3.6-27B on those traces and evaluate it under each benchmark's **plain, native harness**. None of the custom harnesses are used at test time.

![RSI-Galaxy as two loops](diagram_2026-12-29.png)

*Caption: My redraw of RSI-Galaxy. The paper's figure shows three stages side by side. My version separates the inner loop, which tunes software around a frozen model, from the outer loop, the only place weights change. It also marks the sealed grader as the one component both loops depend on.*

## The bridge: profile-guided optimization for agents

If you've used PGO in a compiler, you already know the shape:

- The harness is the build configuration.
- The trace is the profile.
- The Analyst/Evolver pair is the optimizer reading the profile.
- Internalization is like the compiler learning good defaults from thousands of profiled builds, so later builds don't need a profile at all.

## What the evidence says

Here's what each result means for someone running agents in production, roughly in order of importance.

**1. Hard-case recovery, the biggest effect.** Half the training pool (52.2%) was tasks where four static retries scored zero. Evolution solved 65.4% of them. In practice, retrying the same harness isn't a strategy. Changing it is.

**2. Shorter trajectories.** On tasks both methods solved, median assistant turns fell from 40 to 24, and tool calls from 85 to 69. Fewer turns mean lower token cost and lower latency on every successful run.

**3. Test time, same model.** Evolving on top of plain ReAct raised the three-benchmark average from 73.55% to 79.10%. On Codex it went from 71.68% to 76.15%. Harnesses frozen after evolving on DeepSeek-V4.1-Flash also improved two models they had never seen, by 5.89 and 7.42 points. So the harnesses capture something about the task, not just one model's habits.

**4. Internalization.** The 27B student trained on the hybrid mix averaged 64.93, against 56.55 for the same model trained on static runs. The hybrid mix is static runs plus evolved runs on the hard tasks. SkillsBench alone went from 49.26 to 62.92. Training on static traces peaked early on MCPMark and then fell, while the evolved mix kept improving. The student also kept the efficiency: about 37% fewer runs that hit the 50-step limit on AutomationBench.

**5. The case study.** On an 8-stage robot-controller release task, tightening the prompt twice still left the agent stopping midway to describe the next step instead of doing it. The fix was to turn the whole state machine into one tested helper function. The run then finished in 6 steps. Some reliability problems can't be fixed with prompts. They need code.

**Takeaway:** the strongest result isn't the benchmark gain. It's that harness changes solved tasks that retries never would, and the model kept that behaviour once the harnesses were removed.

## Limitations I'd name

**1. The name oversells it.** "RSI" stands for recursive self-improvement, but the teacher model never changes. A different, smaller model gets one round of SFT. That's a well-built data engine, not self-improvement. I also couldn't find a code or data release linked in the paper, so nobody can yet reproduce the Task Galaxy.

**2. The test-time gains use the grader.** During evolution, each chain sees whether it passed *that specific task*. Only a single number leaks, but it still decides when to stop. In production you usually don't have a grader per task. So the test-time numbers show what's possible with feedback, not what a deployed agent gets. The internalized model avoids this problem, which is why the distillation result matters more.

**3. The compute isn't matched.** Evolution gets a generated first harness plus up to five revisions, each with Analyst and Evolver calls. The static baseline gets four attempts. The comparison from 47.8% to 79.5% is fair in rollouts, not in tokens. The paper also notes that the fully evolved training mix made the student invent tool names on 23 AutomationBench tasks. Diversity has its own failure mode.

## Closing

Single static harnesses were always a compromise. RSI-Galaxy shows that the compromise costs about 30 points of task coverage on hard tool-use work, and that a model can learn most of what the per-task harnesses discovered.

What I'll remember: **the harness is where you find the behaviour, and the weights are where you keep it.**

To try it yourself: take your ten worst agent failures, write a task-specific harness for each, and see how many pass. If it's most of them, you have a training-data problem, not a model problem.

## Now I want to hear from you

1. If you could only change one of the five modules per failed task, which one would fix most of your agent failures: Prompt, Plan, Tool, Memory or Compact?
2. The test-time gains depend on a per-task grader. What do you use as a pass/fail signal in production, if anything?
3. Would you ship a distilled model with a plain harness over a frontier model with a carefully tuned one? At what cost gap?

## References

- Li, Y., Liu, M., Jiang, K., Fan, Y., Diao, M., Yang, L., Li, C., Liu, X., Chen, X., Wen, B., Gao, T. *RSI-Galaxy: Evolve, Scale and Internalize Harness for General Agents.* arXiv:2612.41368, 2026. https://arxiv.org/abs/2612.41368
- Latent Space, *AINews*, December 29, 2026 edition (relaying DAIR.AI's summary of the paper). https://latent.space/
- Yao, S. et al. *ReAct: Synergizing Reasoning and Acting in Language Models.* ICLR 2023 (cited in the RSI-Galaxy paper as reference 52).

---

*Further reading: all my articles in one place → [link to hub article]*

*I write about the systems around the model: harnesses, evals and execution. Follow for one deep-dive a day.*
