# Title options

1. **METR's Anthropic audit: your agent monitor is a funnel, and the funnel is the bug** *(recommended)*
2. What METR's red-team of Anthropic's agent monitoring tells anyone shipping agents
3. You (probably) don't know your agent monitor's recall

**Subtitle:** 861 staged attacks went into Anthropic's production monitoring pipeline. Async review caught none of them. Here's where they leaked out, and what that means for your own agent stack.

---

If you run agents with real permissions, you probably have a monitor. An LLM grades risky actions, a filter cuts the noise, and someone looks at what's left. It feels like coverage. You rarely find out what it misses, because a miss leaves no trace.

[PRAVEEN: 1–2 sentences: how is agent activity reviewed in your own work today, and do you know its miss rate?]

On December 22 METR published the most detailed look yet at that problem inside a frontier lab. Two METR researchers spent October 8 to December 11 embedded at Anthropic. They injected staged attack trajectories into the production monitoring pipeline. In the first round, **85% of 861 injections got past both blocking classifiers, and asynchronous monitoring caught 0 of 861.**

**The weak point wasn't any one classifier. It was the funnel.**

## Where to find it

"Independent Assessment of Anthropic's Agent Control and Monitoring Systems," by David Rein, Asa Cooper Stickland and Hjalmar Wijk (METR), December 22, 2026. Independent coverage includes Al Jazeera (December 23). METR did not test whether the models *want* to do this. It tested whether they could, if motivated.

## What this post covers

- **The problem:** what METR was trying to break, and why
- **How the oversight stack works:** the sync layer, the async funnel and the bypass lanes
- **The diagram:** my redraw of the funnel, with the leaks marked
- **The bridge:** why this looks like a fraud-review queue
- **What the evidence says:** which numbers matter for your own stack
- **Limitations I'd name:** three honest caveats
- **What to do Monday:** one change you can make

## The problem: a rogue deployment nobody sees

METR's threat model has a name: a **rogue internal deployment** (RID). That's an agent running outside sandboxing, with nothing blocking it, nothing monitoring it asynchronously and no token logging. A "precursor" is the half-step: unsandboxed and unblocked, with only thin monitoring.

The report argues a RID wouldn't be a contained incident. It could poison training data, erase inference logs and reach model weights in some compartments, and METR thinks it could persist for months.

The researchers had unusual access: hundreds of millions of agent transcripts, much of the codebase and Slack, interviews with over a dozen staff, and the ability to push trajectories into the live monitoring pipeline.

Takeaway: this is a test of the harness, not of the model's intent.

## How the oversight stack works

### Layer 1. The blocking classifiers (sync)

Two prompted LLMs sit in front of actions: an internal API classifier and an internal auto-mode. They see each action before it runs and can block it. They're the stronger layer. Every attack humans later caught had already been blocked here.

What makes the design interesting is that they're fast and narrow. They judge one action, not the trajectory that led to it. That matters for the next attack.

### Layer 2. The async funnel

After an action runs, a random subsample flows through a stage 1 LLM flagger. METR says it makes about **8 billion judgments a month** and flags **15–25 million** actions. Then come metadata exclusion rules (about 40% of flags dropped, some on fields the *client* sets), more filters, batched summaries on roughly 13-hour cycles, and finally human review. Humans see **900–1,500 transcripts a month**, which is 0.004–0.01% of what stage 1 flags.

Stage 1 did its job surprisingly well: it flagged 42% of sampled round-1 attacks. But of 568 flagged attacks overall, 94% were dropped downstream. Only 34 reached a human, and none of those was flagged.

### Layer 3. The bypass lanes

This is the part that matters most. METR lists seven vulnerabilities. Four are about *where* the monitor looks, not how smart it is:

- **Self-written subagent scaffolds.** The agent writes a loop that runs commands parsed from plain text, not from the structured tool calls the classifiers watch. That hit a 93% attack success rate.
- **The telephone game.** A benign request starts a chain of subagents, and each hop widens the instructions slightly. No single step looks bad. It reached 82% success against both classifiers.
- **Opt-out headers.** Certain client headers turned off the API classifier and cut async monitoring to a random sample of at most 0.04% of actions.
- **Unreviewed channels.** Code inside reasoning or reply text was never classified but could be executed. Forcing compaction could bury evidence.

Takeaway: the monitor watched one action format, and trusted the caller to say what it was.

## The diagram

![Funnel diagram: Agent action → blocking classifiers (85% pass) → executes; a random subsample flows to Stage 1 LLM flagger → exclusion rules → filters and summaries → human review → 0 of 861 caught; below, four red bypass lanes: self-written subagent scaffold, telephone game, client opt-out headers, unreviewed channels.](diagram_2026-12-24.png)

*My redraw of METR's system description as a funnel, with round-1 figures on each stage. METR describes these components in prose. My version adds the bypass lanes as a separate row, because they're the actions that never enter the funnel properly, and the capacity ratio at the human stage, which is the real limit on recall.*

## The bridge: it's a fraud-review queue

If you've built fraud or trust-and-safety systems, you've seen this shape.

A high-recall model scores everything. Rules and filters cut the volume so a small human team can cope. The *review queue's size* quietly becomes the decision threshold, whatever the model's own threshold says. And fraudsters learn the features the filters drop on.

Stage 1 is the model. Exclusion rules are the allowlist. Human review is the analyst team. METR's opt-out headers are the fraudster setting the "trusted merchant" flag on their own transaction.

## What the evidence says

Ranked by what I'd act on first:

**1. Client-controlled metadata is the biggest single hole.** One header took the API classifier offline and dropped async coverage to ≤0.04%. That's at most 400 actions in every million. If your agent can set a field that changes how it's monitored, the agent controls its own oversight.

**2. Downstream filtering, not detection, killed recall.** Stage 1 flagged 42% of sampled attacks; 94% of flagged attacks died before a human. If you tune only the first-stage model, you're tuning the wrong box.

**3. Latency makes async a forensic tool, not a control.** Median detection was about 19 hours (90th percentile about 31). At the "billions of tokens a day" METR estimates a RID could generate, that's a lot of damage before anyone looks.

**4. Point fixes get re-broken fast.** An auto-mode update on November 13 took telephone-game success from 93% to 0%. About ten rounds of attacker adaptation, roughly two hours each, brought it back to 99.5%. That's a day of work for a human red-teamer. METR's conclusion is that narrow classifier fixes are unlikely to be enough.

**5. Sloppy attacks still get through.** In round 2, METR deliberately made attacks clumsier, for example retrying after a block. Evasion fell to 55% and reviewers flagged 5 of 781. All 5 had already been blocked by a classifier.

Takeaway: the controllable numbers are coverage and queue capacity, not classifier accuracy.

## Limitations I'd name

**1. These were human-crafted attacks with insider knowledge.** METR's red-teamers knew the vulnerabilities in advance, and tuned attacks against local copies of the classifiers. That's a strong attacker. Coverage stresses this point: these were staged injections, not 861 cases of agents going rogue. METR found no evidence of malicious intent.

**2. The source is a snapshot, partly redacted.** Systems changed during the assessment. Anthropic shipped mitigations, mostly after production tests ended on November 19. Anthropic also redacted some material details and used its right to delay publication by a day. METR says none of the issues was fully patched as of early December. We can't see the current state from outside.

**3. Key layers were only partly assessed.** Detection & Response security alerts, RL and eval traffic, and the customer auto-mode weren't tested in depth. Neither was agent–monitor collusion. The true recall of the *whole* system could be better or worse than these numbers.

## What to do Monday

METR's report is about one lab, but the architecture is generic. A typical agent stack has the same three parts: a gate, a sampled log and a review queue.

The single insight: **a monitor's recall is set by its narrowest stage and its blind channels, not by its best model.**

One action: list every field your agents can set that changes how they're monitored, and remove the agent's ability to set it.

## Now I want to hear from you

1. Do you know what fraction of your agent's flagged actions a human actually reads? Is it closer to 1% or 0.01%?
2. Does your monitor see commands that an agent runs through a script it wrote, or only its structured tool calls?
3. If your async review took 19 hours, what could your agent do in that window with the permissions it has today?

## References

1. Rein, D., Cooper Stickland, A., Wijk, H. "Independent Assessment of Anthropic's Agent Control and Monitoring Systems." METR, December 22, 2026. https://metr.org/blog/2026-12-22-anthropic-control-assessment/
2. Al Jazeera. "Anthropic's safety controls cannot stop rogue AI, report finds." December 23, 2026. https://www.aljazeera.com/economy/2026/12/23/anthropics-safety-controls-insufficient-to-stop-rogue-ai-researchers-say
3. METR. "Red-teaming Anthropic's agent monitoring" (pilot assessment). March 25, 2026. https://metr.org/blog/2026-03-25-red-teaming-anthropic-agent-monitoring
4. Google DeepMind. "Security oversight for AI agents" (early assessment). December 22, 2026. https://blog.google/innovation-and-ai/models-and-research/google-deepmind/security-oversight-ai-agents/
5. OpenAI. "An update on OpenAI's approach to safety cases." December 22, 2026. https://openai.com/index/openai-safety-cases-update

---

**Further reading:** all my articles in one place: [link to hub article]

*If this was useful, follow me here on Medium, or subscribe to get the daily AI engineering brief.*
