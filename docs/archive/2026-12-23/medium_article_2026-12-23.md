# Title options

1. **Claude Opus 5.6: the upgrade isn't the model, it's the effort dial** *(recommended)*
2. What the Opus 5.6 launch post doesn't put in the headline
3. You (probably) don't need Opus 5.6 at max effort

**Subtitle:** On Artificial Analysis's index, Opus 5.6 at low effort beats Opus 5.5 at max effort, for about one-ninth the cost per task. Here's what that means for how you route traffic.

---

If you run Claude in production, you've probably set the effort level once, to the highest value you could afford, and never touched it again. That was a sensible default when the gap between effort levels was large and the model only got better at the top end.

[PRAVEEN: 1–2 sentences — what effort/thinking setting do you run today, and have you ever measured whether a lower one would do?]

On December 21 Anthropic released Claude Opus 5.6 and Sonnet 5.6. The leaderboard headline is that Opus 5.6 took first place on Artificial Analysis's Intelligence Index at **65**. The more useful number is lower down the same page: Opus 5.6 at **low** effort scores **59** for **$1.42** a task. Opus 5.5 at **max** effort scored **55** for **$12.22**.

That's four points better for about 8.6x less money.

**The model got better. The bigger change is where you set the dial.**

## Where to find it

"Introducing Claude Opus 5.6 and Claude Sonnet 5.6", Anthropic, December 21, 2026 (model IDs `claude-opus-5-6` and `claude-sonnet-5-6`). Independent numbers: Artificial Analysis's launch write-up for both models, the same day. List prices are unchanged from 5.5: $4/$20 per million input/output tokens for Opus, $2/$10 for Sonnet.

## What this post covers

- **The problem:** why "always max effort" was a reasonable default, and why it isn't now
- **How the release works:** the four pieces that sit between your request and the answer
- **The diagram:** my redraw, with the two layers you own
- **The bridge:** a mental model from compilers
- **What the evidence says:** effort curves, cost per task and what they mean in dollars
- **Limitations I'd name:** three reasons to test before you switch
- **Closing:** the one action to take this week

## The problem: max effort was the safe default

Effort levels trade tokens for quality. For most of the last year, the honest advice was to run the best model at the highest effort you could afford, because the drop-off at lower settings was steep.

Anthropic's own charts show how steep it was for 5.5. On FrontierCode, at **medium** effort, Opus 5.5 scored **31%**. Sonnet 5.5 at medium scored **15%**. If you cared about hard coding tasks, medium was not a real option.

The 5.6 numbers on the same chart: Opus 5.6 at medium scores **56%**, at a lower cost per rollout than Opus 5.5 at medium. Sonnet 5.6 at medium scores **47%** for $0.59, against Sonnet 5.5's 15% for $0.37.

*Takeaway: the bottom of the effort curve moved up much more than the top.*

## How it works: four pieces between your request and the answer

The launch post describes the model, but read closely it also describes a pipeline. Here it is in order.

### Piece 1. The effort setting (yours)

You pick Low, Medium, High or Max (Artificial Analysis also tests an xhigh setting). Thinking is now **always on** for both models: a request that turns it off returns an error. Anthropic's migration advice for teams who ran Sonnet 5.5 without thinking is to set effort to Low and raise `max_tokens`.

*Why it's interesting:* "no thinking" used to be your cheapest mode. That mode is gone, so Low effort is now the floor, and it's a much better floor than it used to be.

### Piece 2. The safeguard classifier (Anthropic's)

Before your request reaches 5.6, a classifier screens for restricted categories: some biology, cryptography and advanced maths, LLM pretraining research (Opus only) and offensive cyber work. Flagged requests are usually redirected to an earlier model, such as Opus 5 or Opus 5.5, and the user is notified. Anthropic puts each category at under 0.5% of sessions. In the API you enable this through fallback models.

*Why it's interesting:* the model you asked for isn't always the model that answers.

### Piece 3. The model itself

Anthropic says Opus 5.6 checks its own work more than 5.5 did. One example: Sonnet 5.6 found 94% of planted errors in a 540-page audit, against 65% for Sonnet 5.5.

*Why it's interesting:* more self-checking per token is exactly what makes lower effort viable. The model spends its budget better, so it needs less of it.

### Piece 4. Your check (yours)

Nothing in the release replaces your tests, your judge or your schema validation. But with a cheaper floor, you can design a loop: run at Low, check, and only escalate the failures.

*Takeaway: two of the four pieces are yours, and they're the ones that decide the bill.*

## The diagram

![Pipeline diagram: Task → Effort router (yours) → Safeguard classifier → Opus/Sonnet 5.6 → Check (yours), with a dashed escalation loop from Check back to the router and a branch from the classifier to an earlier model.](diagram_2026-12-23.png)

*My redraw of the request path described in Anthropic's launch post. Anthropic's material shows the classifier and the model; my version adds the two layers you own, the effort router and the check, and the escalation loop between them. That loop is where the cost savings come from.*

## The bridge: effort is an optimisation flag

Think of effort levels like compiler optimisation flags.

You don't compile everything at `-O3`. You profile, find the hot paths and spend the build time where it pays off. When the compiler gets better, `-O1` output often beats the old `-O3` output, and the right move is to re-profile, not to keep the old flags.

Opus 5.6 is that compiler upgrade. Your effort settings are the flags. Re-profile.

## What the evidence says

Ranked by how much each number should change what you do:

**1. Low effort beats the old max.** Artificial Analysis: Opus 5.6 low = 59 at $1.42 per task; Opus 5.5 max = 55 at $12.22. If your workload looks like their index, moving from Opus 5.5 at max to Opus 5.6 at low cuts cost per task by about 88% while scoring higher. Per Artificial Analysis, Opus 5.6 scores 65 at max, 62 at xhigh, 61 at high, and 59 at both medium and low. So on that index, the three steps from low to xhigh buy three points, and the last step to max buys three more.

**2. The top of the curve is cheap relative to rivals.** Opus 5.6 at xhigh ties Fable 5.2 at max (62) for $3.35 a task against $32.63. Anthropic separately reports that at High effort Opus 5.6 matches GPT-6.3 Astra's best index score (61) at about a third of the cost. If you need frontier quality, the price of it fell by roughly an order of magnitude on this index.

**3. Customers report the same shape.** Factory told Anthropic that Sonnet 5.6 at Medium used about 45% fewer output tokens per run than at High, with similar results. Vendor-quoted, but consistent with the independent index.

**4. One cost goes up.** In Claude Code, Sonnet 5.6 pulls more tools into context and costs about 10% more at default effort. Budget for that if Claude Code is a big line item.

*Takeaway: for most workloads, the cheapest upgrade this month is to lower the dial, not raise it.*

## Limitations I'd name

**1. The two sources disagree about the old model, so be careful with deltas.** Anthropic reports Opus 5.5 at 69.2% on Terminal-Bench 4.1; Artificial Analysis reports 59% for it. Both put Opus 5.6 at 73%. Harness differences can move a score by ten points, and Anthropic's cost-per-rollout charts are its own estimates built from Artificial Analysis token counts. Treat "how much better than 5.5" as harness-dependent until you measure it on yours.

**2. It isn't better everywhere.** Artificial Analysis found Opus 5.6 slightly behind Opus 5.5 on AA-Briefcase, and Sonnet 5.6 further behind Sonnet 5.5 there and on GDP.pdf all-pass. Opus 5.6 still hallucinates at 31% on AA-Omniscience (down from 50%). GPT-6.3 Astra leads on Terminal-Bench-Science and FrontierPhysics. An index average can hide your workload's regression.

**3. The fallback blurs what you're measuring.** Artificial Analysis ran its index with Anthropic's default fallback enabled, so a small share of answers may have come from earlier models. Your evals have the same issue: if a task touches a screened category, a Low-effort Opus 5.6 run might actually be an Opus 5.5 answer. Log which model actually responded before you trust a per-effort comparison.

## Closing

The leaderboard story is "new #1 at 65." The engineering story is that the floor rose: Low effort on the new model clears the old model's ceiling on the index that tracks it.

That turns effort from a set-once config value into a routing decision: start low, check, escalate only what fails. Better models keep shipping; the savings only reach your bill if your harness is built to take them.

**This week, re-run your eval suite at Low and Medium on Opus 5.6 and Sonnet 5.6 before you change anything else.**

## Now I want to hear from you

1. Have you measured your own effort curve? On your workload, is the jump from Low to Max closer to Artificial Analysis's six points, or much larger?
2. If you run a Low-first escalation loop, what's your escalation trigger: a test failure, a judge score, or the model's own uncertainty?
3. How are you handling safeguard redirects in your eval logs: tagging the answering model, excluding those runs, or not tracking them yet?

## References

1. Anthropic. "Introducing Claude Opus 5.6 and Claude Sonnet 5.6." December 21, 2026. https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6
2. Artificial Analysis. "Claude Opus 5.6 and Sonnet 5.6" (launch analysis). December 21, 2026. https://artificialanalysis.ai/articles/claude-opus-5-6-and-sonnet-5-6
3. Anthropic. "Updating Claude's constitution." December 21, 2026. https://www.anthropic.com/news/updating-claudes-constitution
4. Nayak, B. "Benchmarks are a good filter and a bad decision." Efficient Agent (Substack), December 21, 2026. https://efficientagent.substack.com/p/benchmarks-are-a-good-filter-and

---

*Further reading: all my articles on AI engineering in one place → [link to hub article]*

*If this was useful, follow me here on Medium for a practitioner's breakdown of the AI engineering news that actually changes how you build.*
