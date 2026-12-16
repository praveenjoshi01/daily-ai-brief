# Title options

1. **(Recommended) Collaboration beats routing: how Perplexity got a frontier model's score for 52% of its cost**
   *Subtitle: Gemini 4 Neon leading DeepSeek-V4.1-Flash scored 53.1% at $3.32 a task. A hosted router choosing between the same two models scored 41.4% at $7.06.*
2. **You (probably) don't need a model router. You need a lead model and a brief.**
   *Subtitle: 158 tasks, two models, three harness settings that decide whether the pairing saves money.*
3. **What the router benchmarks don't tell you: the oracle is graded on its own luck**
   *Subtitle: A look-ahead oracle scored 78.2%. On fresh runs the same choices scored 57.9%.*

---

# Collaboration beats routing: how Perplexity got a frontier model's score for 52% of its cost

If you've tried to cut an agent's bill, you've probably reached for a router. Send easy prompts to the cheap model and hard ones to the expensive model. Then you met the problem: an agent task doesn't show how hard it is until the tool calls start.

On December 14, Perplexity published a test of a different arrangement. Across 158 agent tasks, Gemini 4 Neon leading DeepSeek-V4.1-Flash scored **53.1% at $3.32 per task**. Gemini 4 Neon alone scored 53.0% at $6.32. OpenRouter's Auto Router, choosing between the same two models, scored 41.4% at $7.06.

> A router picks the model. A lead picks the work.

[PRAVEEN: 1–2 sentences, only if true — have you run a router or a cheap-model fallback in an agent pipeline? What did it do to cost and quality?]

**Where to find it:** "Collaboration beats routing" by Kunal Goyal, Claire Beamer, Jeremy Yang and Denis Yarats, Perplexity, December 14, 2026. These are Perplexity's own tests. The harness is not released.

## What this post covers

- **The problem:** why whole-task routing underdelivers, and why its benchmark flatters it
- **How it works:** the lead, the brief, the partner and the check
- **The diagram:** routing and collaboration side by side
- **The bridge:** a tech lead and a ticket
- **What the evidence says:** three harness settings, ranked
- **Limitations I'd name:** three of them
- **Closing and questions**

## The problem: the router decides before the work exists

Whole-task routing assigns each task to one model, from the prompt. Perplexity makes two complaints about it.

The first is about measurement. Router papers compare against a look-ahead oracle: run each model once per task and keep the best result. That oracle is graded on the same runs it chose from. Perplexity ran eight models eight times on 398 tasks. The single-run oracle scored 78.2%. When the same choices were graded on fresh runs, they scored 57.9%, below Gemini 4 Neon alone at 60.5%.

The second is about the unit. A task may need the frontier model for only part of the work. Per-turn routers can switch, but a switch hands the next model the entire conversation.

Takeaway: much of the headroom that routers are measured against is luck.

## How it works: lead, brief, partner, check

### 1. The lead

One model runs the task and owns the output. It decides, as the task unfolds, which pieces to hand over. That is the design choice I find most interesting. The decision moves from before the task to inside it, where the information is.

### 2. The brief

A hand-off is a written brief. In Perplexity's worked example the brief was 3,786 characters. It set a research scope, a target row count per award programme, and a validator script to run.

### 3. The partner

The partner runs its own tool loop in the same working directory, writes files there, and returns a report. In the example the report was 2,513 characters. The partner ran turns 4 to 35 for $0.15.

### 4. The check

The lead checks the result before sending the next batch. In that example Gemini wrote the validator itself before delegating anything. Over the whole task there were six hand-offs. DeepSeek took 418 turns and Gemini took 16.

Takeaway: the expensive model spends its turns on scoping and checking, and the cheap one on volume.

## The diagram

![Whole-task routing compared with lead-and-partner collaboration, with the three harness settings marked](diagram_2026-12-16.png)

*Caption: my redrawing of the two designs. Perplexity's figure shows one task's timeline. My version puts the decision point in each design side by side and marks the three harness settings the ablations test: who leads, what the hand-off carries, and the cache keep-warm during the wait. Scores and costs are Perplexity's 158-task means.*

## The bridge: a tech lead and a ticket

Routing is a dispatcher assigning a ticket at the front desk, from its title.

Collaboration is a tech lead who starts the work, sees what it involves, and writes a ticket for a junior engineer. The ticket says what to do and what to bring back. The lead reviews the result.

The brief is the ticket. The report is the pull request. The validator is the CI check.

## What the evidence says

Perplexity's ablations test three settings. I rank them by how much damage a wrong choice does.

**1. Who leads.** Reversing the roles, with DeepSeek leading Gemini, dropped the score from 53.1% to 33.5%. A weak lead keeps the work. When DeepSeek led a stronger partner, that partner took under 3% of the turns on research tasks. Practical consequence: escalating from a cheap model to an expensive one, the usual cost-saving pattern, is the arrangement that tested worst.

**2. How much to delegate.** One paragraph of the lead's system prompt controls this. The default suggests delegating broad searches and long test loops. A stronger version tells the lead to delegate most work. On TerminalBench 4.1 with Gemini leading, the stronger wording kept the pass rate at 54.5% and cut cost from $1.57 to $1.08. On TerminalBench Science it cut the pass rate from 63.5% to 38.1%, and 14 runs hit time or step limits where none had before. Practical consequence: this wording has to be tuned per workload.

**3. What the hand-off carries, and the cache.** The format should match the receiver's price. When the expensive model received a short note in place of the full conversation, cost fell to 43% with no clear score change. When the cheap model received a note in place of the full history, cost did not fall and the score dropped 7.4 points. Separately, while the partner works, the lead's prompt cache can expire. With Claude Opus 5.5 leading, replaying the lead's last request during the wait cost $0.12 per task and cut total task cost by 36%.

Where the saving comes from matters too. On the research benchmark Gemini delegated on every task and cost fell from $13.77 to $4.38. On the two terminal benchmarks it delegated on fewer than one task in five.

Takeaway: the saving comes from long, separable research work. It is much smaller on tightly coupled terminal work.

## Limitations I'd name

1. **The source grades its own harness, and the headline has no error bar.** The pair and the hosted routers were run once per task, while single models got eight runs. The harness, its step limits and its effort settings are not published. The research benchmark is a 40-task subset of an internal update. In one place the text says a pass rate matched while the table shows 47.3% against 43.6%.
2. **Not every pair works.** In the same post, GPT-6.1 Sol leading DeepSeek lost 8.2 points (± 3.7) while costing 56% of Sol alone. The result depends on the lead.
3. **The cache technique depends on the provider.** Perplexity reports that one provider rejected the replays and another did not keep its cache across the wait. The 36% saving was measured with one lead on 40 tasks.

## Closing

The router and the pair had the same two models. The router scored 11.7 points lower and cost about twice as much. The difference was where the decision sat. The lead could see the work before deciding what to hand over, and it wrote down what it wanted back.

If you run a strong and a cheap model together, put the strong one in charge, give it a hand-off tool, and measure the result against the strong model alone on your own tasks.

## Now I want to hear from you

1. In your pipeline, does the cheap model escalate to the strong one, or does the strong one delegate down? Have you tested the other direction?
2. What does your hand-off carry: the full conversation, a note, or a question? Did you choose that by the receiver's price?
3. Have you measured what a cold prompt cache costs you while a subagent runs?

## References

1. Goyal, K., Beamer, C., Yang, J. and Yarats, D. "Collaboration beats routing." Perplexity, December 14, 2026. https://www.perplexity.ai/hub/blog/collaboration-beats-routing
2. AlphaSignal. "Perplexity Cuts Agent Costs 68% by Making Gemini 4 Neon Delegate." News summary of reference 1, December 14, 2026. https://alphasignal.ai/news/perplexity-cuts-agent-costs-68-by-making-gemini-4-neon-delegate
3. Perplexity. WANDR benchmark repository (linked from reference 1; not read for this piece). https://github.com/perplexityai/wandr
4. Anthropic. "Introducing a model router for Claude Enterprise." December 14, 2026. https://claude.com/resources/articles/auto-model-router

---

**Further reading:** [link to hub article]

If this was useful, follow me for one deep dive like this each day on the systems around the model.
