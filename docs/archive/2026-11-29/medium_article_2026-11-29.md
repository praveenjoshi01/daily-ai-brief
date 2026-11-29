# Title options

1. **Recursive Collective Intelligence: the Stanford paper that says when an agent team beats the same tokens spent on solo agents** *(recommended)*
2. You (probably) don't need your agents to debate: what an equal-budget test says they should pass along
3. The equal-budget ladder explained: the missing baseline between "multi-agent" and "better"

**Subtitle:** Four agents holding split facts scored 0.688 when they debated and 0.959 when they forwarded the raw facts, for about 30% fewer tokens.

---

If you've built a multi-agent system, you've probably had the awkward moment where someone asks whether one agent run five times would have done as well. Usually nobody has measured it. [PRAVEEN: 1-2 sentences, optional: have you compared a multi-agent setup against the same budget spent on independent runs in your own work?]

A paper from Stanford, UC Berkeley, NVIDIA and Northwestern, posted on November 24, measures it. The number I'd keep is **0.959 against 0.688**. Same four agents, same task, same split of information. The lower score is a two-round debate. The higher one is the agents forwarding their private facts and nothing else, at a lower token cost.

The team didn't need more discussion. It needed the facts moved.

## Where to find it

"Recursive Collective Intelligence: Emergence on an Equal-Budget Ladder in Multi-Agent LLM Systems," by Lixuan He and eleven co-authors, arXiv 2611.32606v1, November 24, 2026. The paper lists a code repo and project page. I read the full text. AINews relayed a social summary on November 28. I found no independent technical review, so every number below is the authors' own.

## What this post covers

- **The problem:** a team that beats one agent may only have spent more
- **How it works:** the three-level ladder, and two kinds of task
- **The diagram:** seven protocols on one axis
- **The bridge:** replicas and shards
- **What the evidence says:** four findings, ranked
- **Three limitations,** one of them about the title
- **What to do with it**

## The problem: more agents means more tokens

A team of agents spends several times the tokens of one agent. Sampling one agent several times and taking a majority vote also beats a single run. So "our team beat a single agent" doesn't tell you whether the agents talking to each other did anything.

**Takeaway: the fair opponent for a team is the same budget spent on agents that never talk.**

## How it works

### Step 1. Convert the team's bill into solo agents

The authors count the completion tokens a team spends on a task and express that as a number of independent agents, n. Those n agents run alone on the same model with the same information a team member gets.

### Step 2. Climb three levels

- **Level 1:** the team beats one agent.
- **Level 2:** the team beats the majority vote of those n agents.
- **Level 3:** the team beats pass@n, the chance that at least one of the n agents is right.

Why Level 3 is the interesting bar: the paper proves that any rule that picks among independent answers, whether a vote or a judge model, can't do better than pass@n. A team above it must have produced answers that came out of the exchange itself.

### Step 3. Sort tasks by who knows what

In shared-information tasks, every agent sees the whole problem. In split-information tasks, the deciding facts are spread across agents, and the facts everyone shares point to a wrong answer. A third kind spreads the answer across a document pile too big for one agent to read.

### Step 4. Vary what the agents exchange

Debate protocols exchange answers and reasons. Evidence protocols exchange facts. In fact forwarding, each agent passes on only its own private facts.

**Takeaway: the ladder needs only each agent's final answer and token count, so you can run it on your own system.**

## The diagram

![Seven protocols from the paper's Tables 2 and 3, drawn on one axis. Each bar is team accuracy minus pass@n of independent agents at the same token budget, for four Qwen3.8-27B agents on HiddenBench. Protocols that exchange answers and reasons sit at or left of zero until a third round and a hint are added. Protocols that pass on raw facts sit to the right, and cost fewer tokens. The self-organised row comes from a separate setup in which each agent may read one message. My version puts both tables on one axis and prints the token cost next to each bar, which the paper reports in separate columns.](diagram_2026-11-29.png)

*Zero on this axis is a hard opponent: any one of n solo agents getting it right.*

## The bridge

Think of replicas and shards in a database.

Replicas hold the same data. Adding one gives you redundancy, and the best you can do with replicas is pick an answer. That's voting.

Shards hold different data. A query that spans shards has to move rows between them. That's a team with split facts.

Agents that all see the same task are replicas. Stop expecting a join.

## What the evidence says

Ranked by how much I'd let each change a design.

**1. With shared information, prior team methods never beat the vote.** The authors re-implemented multi-agent debate, a blackboard method and a coordinator method with 9B agents on six benchmarks, including GPQA-Diamond and SWE-bench Verified. All three stayed at or below the majority vote at equal cost. With four 27B agents on GPQA-Diamond, the blackboard and the debate didn't reliably beat even one agent. Practical consequence: for a task every agent can see whole, sampling and voting is the cheaper design.

**2. With split facts, pass facts and skip the arguments.** On HiddenBench, two rounds of debate scored 0.688 for the cost of 8.8 agents. Fact forwarding scored 0.959 for the cost of 6.2, which is 0.310 above pass@n. It also edged out a single agent given every fact at the same budget, at 0.942. The authors' explanation is that debate messages carry conclusions drawn from partial facts, and readers adopt the conclusion without getting the facts.

**3. Self-organisation works, and the overhead eats it.** When agents could hand their reading budget to each other, a hub formed in about a third of runs and accuracy rose 18 points. That group spent the tokens of about 21 independent agents, roughly two thirds of them on waiting and negotiating, and stayed at Level 2. A prompt describing the same hub reached Level 3 at under half the tokens, in a comparison the authors label descriptive.

**4. A team can train on its own verified turns.** Groups of 9B agents trained on outputs their own protocol accepted, with no answer labels. On the HiddenBench-style tasks, group accuracy rose from 0.509 to 0.886 over five generations while the budget fell from 13.9 to 7.9 agents. This is the least portable result, since it needs fine-tuning.

**Takeaway: interaction pays when the information moved is worth more than the tokens spent moving it.**

## Limitations I'd name

1. **The title leads with the weakest-established claim.** By the paper's own three-condition test, recursion is established at 9B. At 27B the second generation got cheaper without getting more accurate. The ladder is the solid contribution.
2. **No frontier models.** Everything runs on open-weights models from 4B to 120B. Hubs formed only with Qwen3.8-27B, and rarely or never with the other five models tested.
3. **The split-fact tasks are built to need pooling.** HiddenBench has 65 tasks, and the authors' own SplitBench keeps only tasks that can't be solved alone. Real work rarely announces how its information is split. The authors also note that one recursion chart is graded on the selection set, which flatters the group.

## Closing

The team didn't need more discussion. It needed the facts moved.

The insight that sticks is that "should this be multi-agent?" is a question about information. Who holds what, and what does it cost to move?

One thing to do this week: take one multi-agent workflow, count its tokens, spend the same on independent runs with a vote, and compare.

## Now I want to hear from you

1. Have you run your multi-agent system against a vote over independent runs at the same token cost? What happened?
2. When your agents hand off work, do they pass raw findings or summaries and conclusions? Have you measured the difference?
3. Where in your stack is information truly split, so that no single agent could see it all?

## References

1. He, L., Cai, S., Wu, F., Zheng, S., Jiang, L., Li, M., Ma, Y., Fei-Fei, L., Guibas, L., Wetzstein, G., Choi, Y., Hong, Y. "Recursive Collective Intelligence: Emergence on an Equal-Budget Ladder in Multi-Agent LLM Systems." arXiv:2611.32606v1, 2026. https://arxiv.org/abs/2611.32606
2. AINews, "Inside the exploding Coding Data Market," November 28, 2026 (relays a social summary of the paper). https://news.smol.ai/

---

**Further reading:** [link to hub article]

If this was useful, follow me for one grounded AI engineering deep-dive a day.
