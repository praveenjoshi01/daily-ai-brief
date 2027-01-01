# Medium article — 2027-01-01

**Title options**
1. **LLaDA3.0 Self-Spec: How Ant built speculative decoding without a draft model** *(recommended)*
2. What the model card doesn't tell you about LLaDA3.0-Air-Preview's 3.27x speedup
3. You (probably) don't need a second model to speculate

**Subtitle:** One set of weights drafts with diffusion and verifies autoregressively. Ant reports 3.27x end to end on general tasks and 2.44x on agentic ones. Here is how it works, and what the speedup doesn't cover.

---

If you've run speculative decoding in production, you know the draft model is where the pain is. It's a second checkpoint to train, version, quantize and keep in sync with the target. Every time the target model changes, the draft's acceptance rate drops and you have to retrain it.

Ant Group's InclusionAI team has shipped an open-weight model that removes the second model entirely. LLaDA3.0-Air-Preview drafts a block of tokens with **block diffusion** and verifies it with **one autoregressive pass** through the same backbone. On general tasks, Ant reports **3.27x end-to-end speedup** over the same model decoding one token at a time.

> The draft model didn't get better. It disappeared into the target.

[PRAVEEN: 1–2 sentences, optional. Have you had a draft model go stale after a target-model update, or decided speculative decoding wasn't worth maintaining?]

**Where to find it:** [LLaDA3.0-Air-Preview model card](https://huggingface.co/inclusionAI/LLaDA3.0-Air-Preview) and [tech blog](https://www.inclusion-ai.org/LLaDA3.0/), Ant Group InclusionAI team, December 2026. The weights are MIT-licensed, and serving requires a forked SGLang branch. It was surfaced by TLDR AI on Dec 31.

## What this post covers
- **The problem:** why the separate draft model is the expensive part of speculative decoding
- **How it works:** the four stages of Self-Spec, from diffusion draft to autoregressive verify
- **The diagram:** my redrawn version of the loop
- **The bridge:** an analogy you already know from code review
- **What the evidence says:** which numbers matter, and what they mean for latency and cost
- **Limitations I'd name:** three reasons not to trust the headline yet
- **What to do with it:** the one insight to keep

## The problem: speculation has a maintenance bill

Standard speculative decoding pairs a small draft model with the big target. The draft proposes k tokens, and the target checks all k in one forward pass. It keeps the longest acceptable prefix. Done right, the output distribution is exactly the target's, just faster.

The catch is the pairing. The draft has to predict the target well, or acceptance collapses and you pay for two models with no speedup. Multi-token prediction (MTP) heads reduce this by attaching the draft to the target. Ant's own baseline shows the ceiling, though: Ling-3.2-Air with MTP gets 2.05x end to end on general tasks and just 1.39x on agentic ones, according to the tech blog.

**Takeaway:** the draft model is a system component with its own lifecycle, and that lifecycle is what Self-Spec tries to remove.

## How it works

LLaDA3.0-Air-Preview is continued training of Ling-3.2-Air, a mixture-of-experts model with 124B total parameters and 5.5B active, per the model card. The training optimizes two objectives together: ordinary next-token prediction and masked block reconstruction. The result is one network that can fill a block in parallel *and* score tokens causally. Both paths share the backbone and output head.

### Stage 1. The diffusion drafter

Given the committed context, the model masks a block of k future positions and fills them in parallel. Three design choices make that draft worth checking:

- **BiKDA** extends the base model's Kimi Delta Attention with a backward pass inside the block, so draft tokens can see each other. The cache across blocks is still updated only causally, so verification stays cheap.
- **SOLDIFF** learns which masked positions to reveal first, rather than revealing left to right or by confidence. Training weights the positions revealed earlier more heavily.
- **Block routing** picks one set of experts for the whole block, which cuts how many expert weights have to be read during drafting.

*Why it's interesting:* the drafter is free to be non-causal, because correctness is enforced later.

### Stage 2. The correction head (optional)

A small GRU reads the chosen draft tokens and their diffusion hidden states, then adjusts the candidate distribution for the next position. It reuses the diffusion computation, so there's still just one draft pass and one verify pass. Ant gives no number for how much this head contributes.

*Why it's interesting:* it gives a parallel draft a little of the sequential dependency that diffusion lacks, without another backbone pass.

### Stage 3. The autoregressive verifier

The same backbone then runs causally over the draft. It uses the textbook speculative-sampling rule, as the tech blog describes it. Accept token i with probability min(1, p/q), where p is the verifier's probability and q the draft's. At the first rejection, resample from the leftover max(p − q, 0) and throw away the rest of the block. If every token passes, sample one bonus token.

*Why it's interesting:* this is the standard rule, which is the point. Because the verifier controls the output, sampled text should follow the AR path's own distribution, though Ant doesn't state this as a guarantee.

### Stage 4. Dynamic draft and verify

Draft length adapts to recent acceptance and prediction confidence. The verification range adapts to confidence at each position and to verification cost.

*Why it's interesting:* k isn't a hyperparameter you tune once. It's a control signal.

## The diagram

![LLaDA3.0 Self-Spec loop](diagram_2027-01-01.png)

*My redrawn version of Self-Spec, based on the model card and tech blog. The original shows the draft and verify passes. My version draws the feedback path as an explicit loop (dashed): acceptance history from the verifier sets the next block's length k.*

## The bridge: a junior who writes, a senior who reviews

Think of it as code review where the author and the reviewer are the same engineer in two modes.

The drafter is the fast first pass: write the whole function at once, in any order. The verifier is the careful review: read line by line, keep the longest correct prefix, and rewrite at the first bug. Dynamic draft length is the trust level. After a run of clean reviews, you let the author submit bigger PRs.

What matters is that the reviewer has the same context as the author, so less gets rejected.

## What the evidence says

All figures below are Ant's, measured at batch size 1 on 4 GPUs in BF16, against each model's own autoregressive baseline:

| Workload | Self-Spec end-to-end | Self-Spec decode only | Ling-3.2-Air MTP end-to-end |
|---|---|---|---|
| General (6 benchmarks) | 3.27x | 3.38x | 2.05x |
| Agentic (6) | 2.44x | 3.35x | 1.39x |
| Vision-language (4) | 2.58x | 2.65x | 1.84x |

Here's what I'd take from the table:

1. **Math and code gain the most.** Per the tech blog, single-request end-to-end speedups reach 4.05x on MATH-500 and 3.95x on AIME25. LiveCodeBench v6 is the low point at 2.29x. Predictable, formulaic output is where a parallel draft gets accepted most often.
2. **Agentic workloads lose most of the gain outside decoding.** Decoding speeds up 3.35x, but end to end only 2.44x. Prefill, long tool outputs and tool latency aren't sped up. If your agent spends most of its wall-clock time waiting on tools, the 3x won't show up for you.
3. **Against MTP, Self-Spec is 1.4x to 1.8x faster** (3.27/2.05, 2.58/1.84, 2.44/1.39), according to Ant's own table. The gap is widest on agentic tasks. Both baselines are "each model's own AR", so this compares speedup ratios, not tokens per second.
4. **Quality costs a little.** The Self-Spec model trails its AR base on LiveCodeBench v6 (79.52 vs 83.92), SWE-bench Pro (51.98 vs 53.63) and HLE (27.34 vs 31.42). It leads on GPQA Diamond (86.11 vs 83.96). Some Ling numbers are marked as internal evaluations.

**Takeaway:** for single-stream latency on predictable output, this is a real 3x. For tool-heavy agents, plan on about 2.4x, and measure it yourself.

## Limitations I'd name

1. **Every number was measured with one active request.** The launch command sets max running requests to 1. Speculative decoding usually gains less as batch size grows, because the verifier's spare compute goes away. Ant has published nothing at production concurrency, and no tokens-per-second figures.
2. **The source is a preview, and key numbers are missing.** There's no paper, no acceptance rates, and no training-compute figures. The correction head has no ablation, and some benchmark cells are empty. The model card's overview and its table even describe the agentic 2.44x differently. The tech blog says comparisons with other speculative-decoding methods, such as EAGLE, are still to come.
3. **"No draft model" isn't "no cost."** You've swapped a second checkpoint for continued training on two objectives, a new attention variant, and a forked serving stack that needs four GPUs with FlashAttention-3. The blog also notes that with Self-Spec, generated code can differ from the AR output. For anyone who needs reproducible outputs, that's a testing burden.

## Closing

The usual story about inference speed is about kernels and hardware. This one is about where the draft lives. Put the drafter and the verifier in the same weights, and the maintenance bill of speculative decoding mostly goes away. You also get a speed control (draft length) that tunes itself from acceptance.

The insight to keep: **speed came from the architecture of the decoding loop, not from a faster model.**

If you serve a single-user coding or math agent, benchmark Self-Spec against your current MTP or draft-model setup at *your* concurrency before you believe anyone's 3x, including Ant's.

## Now I want to hear from you
1. At what batch size does your current speculative-decoding setup stop paying for itself, and would a draft built into the model change that?
2. Agentic decoding speeds up 3.35x, but end to end only 2.44x. In your agents, what share of wall-clock time is generation versus tool latency?
3. Would you accept a small quality drop on SWE-bench Pro and LiveCodeBench for 3x faster single-stream decoding, or is the AR baseline untouchable for coding work?

## References
- Ant Group InclusionAI Team. *LLaDA3.0-Air-Preview* (model card). Hugging Face, December 2026. https://huggingface.co/inclusionAI/LLaDA3.0-Air-Preview
- Ant Group InclusionAI Team. *LLaDA3.0* (technical blog). December 2026. https://www.inclusion-ai.org/LLaDA3.0/
- OrcaRouter. *LLaDA3.0-Air-Preview: Ant's 125B Open Vision-Language Model*. December 2026. https://www.orcarouter.ai/blog/llada-3-0-air-preview-release
- TLDR AI, edition of 2026-12-31 ("Ant's LLaDA drafts tokens in parallel").

---

**Further reading:** all my articles on the systems around the model: [link to hub article]

*If this was useful, follow me here on Medium for a daily deep-dive on the engineering layer around AI models.*
