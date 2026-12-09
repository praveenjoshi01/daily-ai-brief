# Title options

1. **(Recommended) Copilot Fusion: how GitHub built a model router that prices the switch**
   *Subtitle: First on the Coding Agent Index at $4.13 a task, against $12.61 for Claude Code with Opus 5.5. The design detail that matters most is a prompt cache.*
2. **What the leaderboard doesn't tell you about Copilot Fusion: the router's hardest problem was its own cache**
   *Subtitle: Early on, about 1 in 10 same-model turns started with a full cache hit, against nearly 9 in 10 when the model ran alone.*
3. **You (probably) aren't pricing your model switches**
   *Subtitle: GitHub cut root-model changes from 52% to 37% of turns. Here is why that is a cost feature.*

---

# Copilot Fusion: how GitHub built a model router that prices the switch

If you've built model routing into an agent, the plan probably looked simple. Send easy turns to a cheap model and hard turns to a strong one, and watch the bill fall.

On December 7, GitHub published how its version of that plan works. Copilot Fusion at its Max setting scored 60 on the Artificial Analysis Coding Agent Index, first of 17 agents, at **$4.13 per task**. Claude Code with Opus 5.5 scored 58 at $12.61. Those are GitHub's figures from the index, and I come back to how far to trust them.

> The hard part of routing wasn't choosing the model. It was pricing the switch.

[PRAVEEN: 1–2 sentences, only if true — have you tried routing between models in an agent and seen the cost or quality move the wrong way? What did you find?]

**Where to find it:** "Copilot Fusion: #1 among coding agents, at one-third the cost," GitHub Blog, December 7, 2026. The team listed is Aashna Garg, Shengyu Fu, Carlos Castro, Siddharth Singha Roy and Andy Salerno. Fusion went generally available on October 28. This post is the first detailed account of the mechanism.

## What this post covers

- **The problem:** a router that breaks its own cache
- **How it works:** effort levels, routing, plans, three workflows, health checks and keep-by-default
- **The diagram:** my version, with the switch cost drawn in
- **The bridge:** a query planner with a cost model
- **What the evidence says:** four results, ranked
- **Limitations I'd name:** three of them
- **Closing:** one number to measure this week

## The problem: a router that breaks its own cache

Providers bill cached input at about a tenth of the fresh price, according to GitHub's post. An agent session resends its whole history every turn, so nearly all of its input can be cached, as long as the same model keeps reading the same prefix.

A router breaks that. Send turn 12 to a different model and that model has no cache for turns 1 to 11. The whole history is billed at the fresh price.

GitHub measured this in early telemetry. For one model family, about 1 in 10 same-model turns started with a full cache hit. When that model ran alone, the figure was nearly 9 in 10. The cause was conversation prefixes that changed between roles.

Takeaway: a routing decision changes the price of every token already in the conversation.

## How it works

### 1. The effort level

The user picks Standard, High or Max. Each level is a cost weight plus a set of allowed plans. Standard allows a handful of efficient plans. Max opens more than 150, including the strongest models at their highest reasoning effort.

What's interesting: the user sets the budget and the system decides how to spend it.

### 2. Routing

For each turn, Fusion scores what the task requires. It re-checks against the conversation, including recent user messages, and not only the last one.

### 3. The decision table and the plan

An ordered table for the chosen effort level maps those scores to a plan: a workflow pattern, plus a model and reasoning effort for each role. Each table is a versioned data file, validated at startup, so policy ships and rolls back without a code change. Every decision is labelled with the rule that fired.

What's interesting: the policy is plain data you can diff and audit.

### 4. Three workflows

- **Single.** One model handles the turn. Most turns end here.
- **Cascade.** An efficient model drafts. A read-only judge scores the draft from 1 to 5. A 3 or higher is accepted, and anything lower goes to a stronger model for repair.
- **Critique.** One model drafts, up to three critics from a different model family review it, and the first model revises.

Judges and critics return feedback. They don't take over the main context.

### 5. The health check

Before a plan runs, each model is checked against the user's access, endpoint availability and live signals such as error rate. If a model in a multi-model plan is unhealthy, the request falls back to one healthy model, chosen by a fine-tuned ranker.

### 6. Keep-by-default

This is the cache fix. One root model owns the conversation. On follow-up turns, the planner prefers the closest plan that keeps the current root model and workflow shape. Switch cost grows with history length and with how warm the current cache is, so a switch has to earn its cost. GitHub's example of a switch that does: a quick fix that turns into a cross-cutting refactor.

Takeaway: the router's default answer on a follow-up turn is "same model as last time."

## The diagram

![One turn through Copilot Fusion](diagram_2026-12-09.png)

*Figure 1. My redraw of the per-turn flow GitHub describes. My version adds the orange loop: the last turn's root model and its cache feed back into the plan choice. GitHub describes this in prose, and it is the piece a plain "router picks a model" diagram leaves out.*

## The bridge

A database query planner doesn't pick the fastest join in the abstract. It picks the cheapest plan given what is already in memory.

Fusion works the same way. The decision table is the planner. The effort level is the cost weight. The prompt cache is the buffer pool, and a model switch is a cold read. (The mapping is mine, not GitHub's.)

## What the evidence says

Ranked by how much I'd act on each:

1. **Cost, not score, is the result.** On GitHub's figures, the top five agents on the index sit between 58 and 60. Their cost per task runs from $4.13 to $15.47. Fusion Max used 7.7M tokens and 30 minutes per task, against 15.9M and 66 minutes for Claude Code with Opus 5.5. Consequence: at this tier, you are choosing on cost and time.
2. **Keeping the model pays.** In an online experiment, keep-by-default cut root-model changes from 52% to 37% of turns. GitHub reports a 95% cache hit rate for Fusion Max, tied for best among the top five.
3. **Workflows help only on long, verifiable work.** On long terminal tasks, every cost-quality-optimal configuration GitHub measured was multi-model. On multi-turn conversational tasks, no workflow beat the best single model. Consequence: don't wrap a chat loop in critics.
4. **Offline wins can lose online.** One learned router looked strong offline and lost engagement in production, because its reward ignored quota effects. Re-checking the task mid-session cut user churn 10.5% and cost 7% more.

The Terminal-Bench 4.1 leaderboard, which I checked directly, lists Copilot Fusion (max) first at 71.2% ± 2.9%, ahead of two Claude Code entries at 65.8%.

## Limitations I'd name

**1. The source is the vendor, and it doesn't name the models.** GitHub's post never says which models Fusion routes between. Artificial Analysis's October article listed Claude Opus 5.5, Claude Sonnet 5.5, GPT-6 Astra and GPT-6 Sol at launch. I couldn't load Artificial Analysis's December chart data, so the index figures here are GitHub's account of it. Every benchmark number in the post is for Max.

**2. The score lead is inside the noise.** The index gap is 60 against 59 and 58. On Terminal-Bench, 71.2 ± 2.9 and 65.8 ± 3.1 overlap slightly. In October, on the previous index version, Artificial Analysis had Fusion two points *behind* Claude Code with Opus 5.5. The cost gap is the durable finding.

**3. Costs are at list API prices.** They exclude subscriptions and discounts. If you pay a flat rate for one agent, the comparison changes. And since most everyday turns run as Single, the benchmark gains from workflows won't show up in conversational work.

## Closing

I usually argue that the value sits in the system around the model. This post is a clean example, with a twist: the system's best move was often to leave the model alone.

The idea I'd keep is that a model switch is a purchase. Its price is your history length times the gap between fresh and cached input.

This week, log two numbers for your own agent: the cache hit rate per session, and how often consecutive turns go to different models.

## Now I want to hear from you

1. If you route between models, do you know your cache hit rate before and after you turned routing on?
2. Have you seen a judge-and-repair cascade beat a single strong model on anything other than long, testable tasks?
3. Would you put your routing policy in a versioned data file, or does yours live in code and prompts today?

## References

1. GitHub Staff (Garg, A., Fu, S., Castro, C., Singha Roy, S. and Salerno, A.). "Copilot Fusion: #1 among coding agents, at one-third the cost." GitHub Blog, December 7, 2026. https://blog.github.com/ai-and-ml/copilot-fusion-1-among-coding-agents-at-one-third-the-cost/
2. Terminal-Bench 4.1 leaderboard, accessed December 9, 2026. https://www.tbench.ai/leaderboard/terminal-bench/4.1
3. Artificial Analysis. "GitHub Copilot Fusion orchestrates Anthropic and OpenAI models to balance performance and cost." October 28, 2026. https://artificialanalysis.ai/articles/github-copilot-fusion-orchestrates-anthropic-and-openai-models-to-balance-performance-and-cost
4. Artificial Analysis Coding Agent Index v2.1 (chart data not retrieved). https://artificialanalysis.ai/agents/coding

---

*Further reading: [link to hub article]. Follow me for a daily breakdown of one AI engineering story, with the numbers and the caveats.*
