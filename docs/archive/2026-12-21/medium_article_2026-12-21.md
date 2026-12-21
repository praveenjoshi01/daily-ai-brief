# Title options

1. **OpenAI's Etched kernels: what the 97% actually measures** *(recommended)*
2. What OpenAI's kernel post doesn't tell you about agents on new hardware
3. The model didn't learn the chip. The measurement loop did.

**Subtitle:** OpenAI says its models wrote a kernel for a chip they'd never seen and reached 97% of an estimated roofline in 28 hours. The number is real. The interesting part is the two gates around it.

---

If you've ever tuned a kernel, you know the slow part isn't typing the code. It's the loop: change one thing, check the output still matches, measure, read the profile, guess again. On new hardware with thin docs, that loop is where weeks go.

On December 18, OpenAI said its models ran that loop on Etched's hardware, whose architecture and programming environment weren't in their training data. Working from documentation and measured feedback, they wrote a Kimi-K3 Gated MLA kernel from scratch that reached **97% of its estimated roofline in 28 hours**, with outputs matching the reference at a cosine similarity above 0.999.

The headline reads as "AI writes kernels now." The post supports a narrower and more useful claim.

**The model didn't learn the chip. The measurement loop taught it.**

[PRAVEEN: 1-2 sentences, optional. Have you run an agent against a performance target, not just a pass/fail test? What did it need to stop guessing?]

## Where to find it

- **Primary:** "From better models to faster inference with Etched", OpenAI, December 18, 2026 ([post](https://openai.com/index/faster-inference-with-etched/)). No individual authors or model names are given.
- **Independent coverage:** Unite.AI (Dec 18), AlphaSignal (Dec 18) and RuntimeWire (Ryan Merket, Dec 18). All three are secondary write-ups; none includes outside benchmarks or a statement from Etched.

## What this post covers

- **The problem:** why new silicon is a kernel bottleneck
- **How the loop works:** the four pieces the post describes, and two it doesn't
- **The diagram:** my redrawn loop, with the missing boxes marked
- **The bridge:** why this looks like test-driven development with a speedometer
- **What the evidence says:** four results, ranked by how much they tell you
- **Limitations I'd name:** three, including one about the post itself
- **What to do this week:** one change for anyone running agents on performance work

## The problem: new chips wait on kernels

A new accelerator is only as fast as the kernels that run on it. Someone has to write attention, prefill and decode paths for that specific memory layout and instruction set, then tune them.

OpenAI frames the goal as shrinking that development time for new silicon. Etched is a good stress test. AlphaSignal describes its Sohu chip as a transformer-only ASIC with dedicated attention and feed-forward paths, citing Etched's own site. That's a long way from the GPU code that fills most training data.

So the question isn't "can a model write CUDA?" It's "can a model learn an unfamiliar target from docs plus feedback?"

**Takeaway:** the claim being tested is transfer to new hardware, not code generation.

## How it works

OpenAI doesn't publish its harness. Read carefully, the post still describes four parts.

### 1. The input: documentation, not examples

The models got Etched's programming-model and architecture docs. That's the only prior knowledge the post mentions.

*Why it's interesting:* it's the same position a new hire is in. Docs, a target and a reference.

### 2. The generator: write or edit the kernel

For the MLA kernel, the models started from scratch. For prefill and decode, they started from implementations that expert kernel engineers (and, for Kimi-K3, earlier AI agents) had already optimised.

*Why it's interesting:* those are two different tasks. Building from zero to near the ceiling, and squeezing more out of code an expert already tuned.

### 3. Gate one: correctness against a reference

Every result reports a numeric closeness check: cosine similarity above 0.999 for MLA and prefill, KL divergence of 0.015 or less for DeepSeek decode.

*Why it's interesting:* without this gate, "faster" is meaningless. A kernel that skips work is always fast.

### 4. Gate two: measured performance

The post says the models used measured feedback to find which changes work. The MLA result is measured against an estimated roofline: the ceiling set by the chip's compute and memory bandwidth. The others are measured against engineer baselines.

*Why it's interesting:* a roofline gives the loop a target with a known top. The agent can tell how much headroom is left, not just whether it got faster.

### What's missing

The post doesn't name the models, describe the loop, give the number of runs, state compute cost or say how many human hours went in. Unite.AI and RuntimeWire both flag the same gaps.

**Takeaway:** the system is "generator + two gates + a loop." Only the gates are described in detail, and they are what makes the result checkable.

## The diagram

![The kernel loop: docs feed a model that writes a kernel; a correctness gate and a performance gate send measured feedback back to the model](diagram_2026-12-21.png)

*My redrawn version of the loop the post implies. Solid boxes are stated in OpenAI's post. The dashed boxes are things any such loop needs that the post doesn't describe: how the roofline was estimated, what harness and budget ran it, and whether anyone checked end-to-end output quality rather than numeric closeness.*

## The bridge

This is test-driven development with a speedometer bolted on.

The reference output is the unit test. The roofline is the spec for "done." The agent is the developer who keeps editing until both pass.

Nothing about that structure is specific to kernels. Any task with a trusted checker and a measurable target fits it.

## What the evidence says

Here are the four results, ranked by how much I think they tell you.

**1. Prefill: +14.2% per chip over an expert-optimised Kimi-K3 2.8T baseline, in 30 hours.** This is the strongest one. Beating a tuned baseline is harder than approaching a ceiling, and the comparison is against a real implementation, not an estimate. *Practical consequence:* if it holds, the model's work pays off on code your engineers consider finished.

**2. MLA from scratch: 97% of estimated roofline in 28 hours.** The headline, and the most impressive story. But it depends entirely on how the ceiling was estimated, which the post doesn't say. AlphaSignal notes the headline language drifts from "estimated roofline" to "peak speed." *Practical consequence:* treat it as "close to the ceiling OpenAI computed," not "97% of the chip."

**3. DeepSeek-V3.1 671B decode: +27%, +49% and +116% at concurrency 1, 16 and 256.** The gain grows with load. Unite.AI cautions against reading 116% as a general speedup. *Practical consequence:* gains show up at high concurrency. Check your actual serving profile before quoting the big number.

**4. Kimi KDA decode: +21.25% at concurrency 8 over an engineer baseline.** One data point at one concurrency level, with no accuracy metric reported. *Practical consequence:* encouraging, not yet usable as a planning number.

**Takeaway:** every result reported a numeric check except the last. That gate is what turns an agent's speed claim into something you can trust.

## Limitations I'd name

**1. No absolute numbers, no method for the ceiling.** OpenAI publishes percentages only: no throughput, no latency, no explanation of how the roofline was computed. A 97% figure means nothing until you know what 100% was. This is the post's biggest gap.

**2. Numeric closeness isn't task quality.** Cosine similarity and KL divergence show the kernel computes nearly the same numbers. Unite.AI points out they don't show end-to-end output quality on real tasks, and the post doesn't explain why those thresholds were chosen.

**3. Cost and human effort are missing.** "28 hours" says nothing about how many runs, how much compute, or how much expert steering went in. OpenAI's framing that this once took weeks or months isn't verified anywhere. Until the inputs are published, you can't compare this with hiring a kernel engineer.

## Closing

The headline is a model learning an unfamiliar chip. The mechanism is older and more portable: a generator wrapped in two checks it can't argue with, a reference output and a measured ceiling, running until both are satisfied.

That's the part you can copy. You don't need OpenAI's models to build the gates.

**This week, pick one agent task where you only check pass/fail, and add a measured target with a known ceiling (latency, cost or throughput) that the agent sees on every iteration.**

## Now I want to hear from you

1. Which result do you trust more: 97% of an estimated roofline, or +14.2% over an expert-tuned baseline? Why?
2. What correctness threshold would you require before shipping an agent-written kernel: cosine 0.999, an end-to-end eval, or both?
3. If OpenAI published the compute and human hours behind the 28 hours, what number would make this cheaper than a kernel engineer for you?

## References

1. OpenAI. "From better models to faster inference with Etched." December 18, 2026. https://openai.com/index/faster-inference-with-etched/
2. Nash, T. "OpenAI models optimize inference on unfamiliar Etched hardware." Unite.AI, December 18, 2026. https://www.unite.ai/openai-models-optimize-inference-on-unfamiliar-etched-hardware/
3. AlphaSignal. "OpenAI Agents Write Etched's Sohu Chip to 97% Peak Speed in 28 Hours." December 18, 2026. https://alphasignal.ai/news/openai-agents-write-etched-s-sohu-chip-to-97-peak-speed-in-28-hours
4. Merket, R. "OpenAI says its models built an Etched kernel that hit 97% of its estimated ceiling in 28 hours." RuntimeWire, December 18, 2026. https://runtimewire.com/article/openai-says-its-models-built-an-etched-kernel-that-hit-97-of-its-estimated

---

**Further reading:** all my articles on AI engineering and agent harnesses: [link to hub article]

*If this was useful, follow me here on Medium for a practitioner's read on one AI engineering story a day.*
