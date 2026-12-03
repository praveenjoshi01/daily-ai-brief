# Title options

1. **(Recommended) Freehand: how Microsoft Research built an agent harness that decides almost nothing**
   *Subtitle: A 200-word prompt and one bash tool beat Codex, Claude Code and Gemini CLI on their own models by 5.1 points, at 49% lower cost. With smaller models, it lost.*
2. **What the Freehand paper tells you about your agent's system prompt**
   *Subtitle: Putting Codex's prompt and tools back cost 3.8 points and 68% more per task.*
3. **You (probably) have too much harness for a frontier model**
   *Subtitle: The three decisions Freehand hands back to the model, and the evidence for each.*

---

# Freehand: how Microsoft Research built an agent harness that decides almost nothing

If you've built an agent, you've probably grown its system prompt one incident at a time. The agent hung on a prompt, so you added a timeout. It edited a file it hadn't read, so you added a rule. It ran out of context, so you added auto-compaction.

A Microsoft Research preprint published on December 1 tested what happens when you take all of that away. The authors' harness, Freehand, **outscored Codex, Claude Code and Gemini CLI on their own frontier models in all 11 settings tested, by 5.1 points on average, at 49% lower cost per task.**

> The models didn't change. What the harness decided for them did.

[PRAVEEN: 1–2 sentences — have you removed a rule or tool from an agent prompt and seen results improve, or get worse?]

**Where to find it:** "Freehand: The Bitter Lesson Comes to Agent Harnesses," arXiv 2612.02442v1, December 1, 2026, by Zezi Zeng, Yuke Zhao and colleagues at Microsoft Research, Xi'an Jiaotong, Zhejiang and Fudan universities. The code is MIT-licensed at github.com/microsoft/FreeHand.

## What this post covers

- **The problem:** what today's harnesses decide before the model sees the task
- **How Freehand works:** the prompt, the shell, the editable history and the meter
- **The diagram:** my redrawn version, with the host boundary added
- **The bridge:** why a harness is a runbook
- **What the evidence says:** the ablations, ranked by how much each part matters
- **Limitations I'd name:** three caveats, one about the paper's own comparison

## The problem: decisions made before the task

The authors audited eight harnesses by reading their source and capturing their API requests. Before any task starts, Codex sends about 15,100 tokens of instructions and tool definitions with 23 callable tools. Claude Code sends about 8,500 tokens with 22 tools, and Gemini CLI about 9,500 with 16. Freehand sends about 350 tokens and one tool.

The paper's argument is that each of those components is a decision fixed in advance. It groups them into three: how to approach the task (strategy), how to act and how long to wait (execution), and what to keep in context (memory).

A fixed command timeout is the clearest example. On one Terminal-Bench 4 task, a 30-second cutoff turned a single long wait into 334 polling calls and a $70.77 run. Freehand's model set its own timeout, waited 24 minutes in one call, and finished for $2.28.

**Takeaway: a preset helps while it prevents more mistakes than it blocks good decisions. The paper claims that balance has flipped for frontier models.**

## How Freehand works

Freehand keeps the standard agent loop and changes who makes the three decisions.

### Part 1. The prompt

The prompt is about 200 words. It describes how the loop runs, names the one tool, explains where the history lives, and says what the status line reports. It gives no workflow, no coding conventions and no tool preferences, and the harness injects no reminders mid-run. The same prompt is used for every model and benchmark.

### Part 2. The shell

There is one tool, bash, with a command and an optional timeout in seconds. The default is 120 seconds, and the model can set anything from 1 second to 24 hours. There are no file, search, patch or GUI tools. The interesting choice is the timeout: the model, which knows what it just launched, decides how long to wait.

### Part 3. Memory as a file

The conversation history is written to a JSON file in the provider's native message format after every turn. If the model edits that file, the edited version is what gets sent next. Pruning a stale log or condensing a finished subtask is therefore just another shell command. Because the format is native, the model can also insert a screenshot into its own history to look at it, so there is no separate image tool.

### Part 4. The meter

After each turn the harness appends one line: turn number, current context size, tokens and cost so far, and elapsed time. It reports where the model stands and doesn't tell it what to do.

**Takeaway: Freehand doesn't just delete presets. For each decision it hands back, it gives the model the means to make it.**

## The diagram

![Freehand's loop: the model receives a status line each turn and controls strategy, command timeouts and its own history, inside a boundary the host still owns](diagram_2026-12-03.png)

*My version of the paper's architecture figure. I've added the outer box the paper describes in its text but doesn't draw: permissions, sandboxing and total budgets stay with the host. Everything inside that box is the model's call.*

## The bridge

A harness is a runbook.

A runbook makes a new on-call engineer safe. Hand the same step-by-step runbook to your most senior engineer and require them to follow it, and they'll be slower and sometimes wrong, because the runbook was written before this incident and they're looking at it now.

The prompt rules are the runbook, the meter is the dashboard, and the sandbox is the access policy, which applies to whoever is on call.

## What the evidence says

Averaged over the 11 settings, Freehand cost $3.73 per task against $7.34 for the first-party harnesses. The ablations, all run with GPT-6-astra inside Freehand's own loop, show where that comes from. I'd rank them like this.

**1. The prompt and tools matter most.** Putting Codex's system prompt and tool set back into Freehand cut the Agents' Last Exam score from 67.5% to 63.7% and raised cost by 68%. On Terminal-Bench 4 it cost 2.5 points and 53%. For a builder, that's the part to test first: your rules and wrappers may be costing accuracy as well as tokens.

**2. Control over time comes second.** mini-swe-agent also offers only bash, but it fixes a 30-second timeout and a six-step checklist. It scored 53.7% against Freehand's 57.1% on Terminal-Bench 4 at 35% higher cost. The timeout interrupted 38 of 63 tasks. So fewer tools alone doesn't explain the result.

**3. Self-managed memory saves money, not points.** Replacing the editable history with auto-compaction at 90% of the window left accuracy unchanged and raised cost by 19% on Agents' Last Exam and 7% on Terminal-Bench 4. On short tasks the models left their history alone on 99.8% of runs.

**4. The result reverses for smaller models.** On Terminal-Bench 4, Claude Code beat Freehand 41.6% to 34.9% with Claude Sonnet 5.5, and Codex beat it 34.9% to 29.2% with GPT-6 Sol. With Opus 5.5 and GPT-6-astra, Freehand led by 7.0 and 2.5 points.

**Takeaway: the harness still moved the score by about 5 points and halved the cost on the same model. Which direction it moved depended on the model tier.**

## Limitations I'd name

**1. The authors graded their own harness, and some of the 11 wins are thin.** The smallest margin is 0.9 points (55.2% against 54.3% on Terminal-Bench Science with Opus 5.5), while Freehand's own round-to-round standard deviation is reported as 0.2 to 4.0 points. The aggregate result is tested and significant. "Wins all 11 settings" is weaker than it sounds, and MLQ.ai's coverage notes there is no independent replication yet.

**2. The crossover is measured on one benchmark.** The lower-tier reversal comes from Terminal-Bench 4 only, with three models. The authors list finding where the crossover sits as future work. Until then, "frontier" means the three models they tested.

**3. It's compared against products with the product parts removed.** The README says Freehand has no sandbox and no approval prompts. The baselines carry prompts written for interactive users, which is part of why they cost more. The paper says safety boundaries belong to the environment, and it ran everything in containers or VMs. That is a fair design position, but your team would have to build that environment before using this.

## Closing

The models didn't change. What the harness decided for them did. I usually argue that the value is in the system around the model, and this paper doesn't contradict that: the same model scored about 5 points higher or lower depending on its harness. What it changes is the direction of the work. For the strongest models, the useful harness work was removing instructions and exposing levers such as time, memory and cost.

**Run your agent's eval suite once with the rules stripped out of the system prompt, on the model tier you actually ship, before you add the next rule.**

## Now I want to hear from you

1. How many tokens does your agent send before the task starts, and when did you last test whether each rule still earns its place?
2. Would you let a model edit its own conversation history in production, given that it saved 7% to 19% in cost and no accuracy here?
3. The reversal showed up between Sonnet 5.5 and Opus 5.5. Where do you think the models you ship sit relative to that crossover, and how would you find out?

## References

1. Zeng, Z., Zhao, Y., Tian, M., Yang, Y., Dai, Q., Liu, B., Qiu, K., Zhuang, B., Zhu, J. & Luo, C. "Freehand: The Bitter Lesson Comes to Agent Harnesses." arXiv:2612.02442v1, December 1, 2026. https://arxiv.org/abs/2612.02442
2. Microsoft. "FreeHand" (code and README). GitHub, 2026. https://github.com/microsoft/FreeHand
3. MLQ.ai Newsroom. "Microsoft's minimalist Freehand harness beats Claude Code and Codex at 49% lower cost." December 2, 2026. https://mlq.ai/news/microsofts-minimalist-freehand-harness-beats-claude-code-and-codex-at-49-lower-cost/

PS: I read the paper's main text and parts of Appendices B, C and G for this piece, not every appendix table.

---

**Further reading:** [link to hub article] — all my articles on AI engineering in one place.

*If this was useful, follow me here on Medium for a practitioner-level breakdown of one AI engineering story each day.*
