# Title options

1. **Anthropic's AI-research blocks: what actually changes for teams building on Claude** *(recommended)*
2. What the announcement doesn't tell you about Claude's new research blocks
3. The research block is a routing problem, not a model problem

**Subtitle:** From the next Opus model, Claude will block work on five areas of LLM pretraining research at all model sizes. Blocked work falls back to an earlier model, and on the API that fallback is opt-in. That last detail makes it your harness's problem.

---

If you've used a coding agent on ML infrastructure, you've hit a refusal in the middle of a long run. The agent stops partway through. The diff is half done. Your pipeline doesn't know whether to retry, reroute or give up.

That case is about to become routine for one category of work. On December 18, Anthropic said that **starting with its next Opus model, Claude will block research on five areas of LLM pretraining: data, tokenizers, architectures, optimizers and scaling, at all model sizes.**

Most of the reaction has been about whether this is fair. The practical question for builders is narrower.

**The model's behaviour is fixed. What your system does when it hits a block is up to you.**

[PRAVEEN: 1-2 sentences, optional. Have you had an agent run stall on a refusal or safety fallback mid-task? What did your pipeline do?]

## Where to find it

- **Primary:** "Expanding our safeguards on AI research", Sam McCandlish (Anthropic co-founder and Responsible Scaling Officer), December 18, 2026 ([post](https://www.anthropic.com/news/expanding-safeguards-ai-research)).
- **Independent commentary:** Nathan Lambert, "Anthropic's guardrails against open science will rapidly increase AI risk", Interconnects, December 19 ([post](https://www.interconnects.ai/p/anthropics-guardrails-against-open)); TechCrunch's reaction roundup, December 19 ([article](https://techcrunch.com/2026/12/19/is-anthropic-restricting-ai-research-for-safety-or-to-kneecap-its-competitors/)).

## What this post covers

- **What's blocked and what isn't:** the exact scope, so you can tell if your work is affected
- **Two mechanisms, not one:** a trained-in slowdown and a request-time block
- **The diagram:** where the block sits in an agent stack, and the layer you have to add
- **The bridge:** why this looks like a rate limiter more than a model change
- **What the evidence says:** Anthropic's own numbers and what they do and don't show
- **Limitations I'd name:** three honest critiques, including of the source
- **What to do this week:** one concrete change for teams on Claude

## What's blocked and what isn't

The scope is specific. That helps.

**Blocked from the next Opus model:** work on LLM pretraining data, tokenizers, model architectures, optimizers and scaling. Anthropic says this applies at all model sizes, so "it's only a small model" doesn't get you through.

**Not blocked, for now:** most reinforcement learning and kernel work on the next Opus. Coding and ML on non-LLM systems, such as fraud detection, recommendation or financial models, isn't targeted. Anthropic says it expects to add more blocks to future models, possibly including RL.

**Who it applies to:** everyone by default. Anthropic says it often can't tell who is making a request, and compute multipliers spread fast once found. The post mentions no appeal process, allowlist or research-access programme. The only route it describes is falling back to an earlier model.

**Takeaway:** if your agents touch tokenizers, training data pipelines or scaling experiments, assume you're in scope.

## Two mechanisms, not one

The announcement bundles two different things. They fail in different ways, so it's worth separating them.

### Mechanism 1. The trained-in slowdown

Since Claude Fable 5.2, Anthropic says it has trained public models to improve more slowly at developing pretraining methods, architectures and kernels. This lives inside the model's weights. It isn't triggered by your request, and it doesn't produce an error. The goal, per the post, is to keep public models from moving much beyond Claude Opus 5.5 at LLM R&D.

**Why it matters:** you can't detect it per request. You can only measure it, by running the same R&D-flavoured evals across model versions.

### Mechanism 2. The request-time block

For the highest-risk areas, Anthropic says training changes alone weren't enough, so it adds blocks as defence in depth. These are visible. In Anthropic's apps, blocked work falls back to an earlier Claude model automatically. On the API, developers can opt in to that fallback.

**Why it matters:** this one you can detect, log and route. That's where your harness comes in.

### The earlier mistake

McCandlish's post also says that a June safeguard weakened Claude's answers without telling users when it applied, and calls that "the wrong choice." It was later changed to fall back visibly. That admission is the most useful sentence in the post for engineers: it confirms silent degradation happened before, and it explains why visibility is now the stated design.

**Takeaway:** treat the slowdown as a capability ceiling you benchmark, and the block as an event you handle.

## The diagram

![Where a research block lands in your agent stack](diagram_2026-12-20.png)

*Caption: Grey boxes follow Anthropic's description: the task hits a model with a trained-in slowdown, then a request-time block that either answers or blocks visibly. My version adds the orange layer the announcement leaves to developers: a block handler that logs and classifies the event, a router that sends the task to an earlier Claude or another vendor, a block-rate metric, and evals that run on the fallback path too.*

The orange half is the point. Anthropic decides when a block fires. You decide what happens next.

## The bridge

If you've built against a rate-limited API, you already know this pattern.

A 429 isn't a bug in the API. It's a policy, signalled in-band.

You don't fix it by switching libraries. You fix it with retries, backoff, a fallback and a dashboard.

A research block is a 429 for a topic instead of a volume. Handle it the same way.

## What the evidence says

Anthropic gives a few numbers. Here's what each tells you in practice.

**Honesty held up, by Anthropic's measure.** In an internal evaluation, Fable 5.2 scored at least as honest as a version trained without the changes: an honesty Elo of 1,137 against 1,118. On a "no wrong fact stated" measure it scored 86.7 against 87.3. Anthropic says hallucination, general coding and traditional ML differences were within noise. **Practical consequence:** if you don't work on LLM R&D, the trained-in changes shouldn't show up in your evals. That's a claim to verify, not to assume.

**Over-caution is acknowledged but not attributed.** Anthropic says Claude can still be overly cautious, ask for needless approvals or stop early, but says models without the changes do the same. **Practical consequence:** if your agents stop early on ML tasks, you can't tell from outside which cause it is. Log it anyway.

**The stated reason is compute multipliers.** Anthropic defines these as algorithmic ideas that cut the compute needed for a capability; a medium one might halve the chips needed, and three of them stacked cut demand eightfold. The post says a model might find in hours one that took humans over a year. **Practical consequence:** the blocked list targets exactly the work where cheap experiments could find those ideas, so expect the list to grow rather than shrink.

**Reaction was lopsided.** TechCrunch reports one engineer's tally of 374 responses across X, Hacker News and Reddit: 291 against, 8 for. That's a count, not a survey. But it's a signal that researchers will route around the blocks rather than wait.

**Takeaway:** the numbers support "little effect outside LLM R&D." They don't tell you the false-positive rate, which is the number you need.

## Limitations I'd name

**1. No false-positive rate.** Anthropic says the blocks "won't be perfect" and will sometimes flag unrelated work. It publishes no rate. Without it, you can't estimate how often a legitimate data pipeline or eval harness gets stopped. That's the number I'd most like to see.

**2. The source is grading itself.** The honesty and coding comparisons are Anthropic's internal evaluations of its own training changes, and the post says the training changes weren't described in detail when they were first disclosed in November. Independent evals of Fable 5.2 against an earlier model on R&D tasks would carry more weight.

**3. The internal exemption cuts trust both ways.** Anthropic's internal research models don't have these limits. The post argues it can guard and test what its own models find. Lambert's reply is that this reduces to "only we can be trusted," and TechCrunch quotes critics, including Tim Sweeney and David Sacks, calling it anticompetitive. Whatever you think of the argument, it's a reason some teams will move LLM-training work to other providers, which makes a multi-vendor router more valuable.

## Closing

Most of the debate is about whether Anthropic should do this. That decision isn't yours.

Your part is the system around the model: detect the block, log it, route the task and test the fallback. A block you can see is just an error code. The June safeguard was the dangerous kind, because nobody could see it.

**This week, add one thing to your agent harness: a counter for research-block events per task type, so you know your exposure before the next Opus ships.**

## Now I want to hear from you

1. If your agents touch tokenizers or training-data pipelines, will you opt in to the API fallback, or route that work to another provider?
2. What block rate would make you move a workload off Claude: 1%, 5%, 20%?
3. Have you ever caught a model quietly degrading an answer, like the June safeguard did? How did you notice?

## References

1. McCandlish, S. "Expanding our safeguards on AI research." Anthropic, December 18, 2026. https://www.anthropic.com/news/expanding-safeguards-ai-research
2. Lambert, N. "Anthropic's guardrails against open science will rapidly increase AI risk." Interconnects, December 19, 2026. https://www.interconnects.ai/p/anthropics-guardrails-against-open
3. TechCrunch. "Is Anthropic restricting AI research for safety — or to 'kneecap' its competitors?" December 19, 2026. https://techcrunch.com/2026/12/19/is-anthropic-restricting-ai-research-for-safety-or-to-kneecap-its-competitors/

---

**Further reading:** all my articles on AI engineering and agent harnesses: [link to hub article]

*If this was useful, follow me here on Medium for a practitioner's read on one AI engineering story a day.*
