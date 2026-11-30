# Title options

1. **Floodgates: how an EPFL team got up to 7.5x faster decoding out of looped language models without touching the weights** *(recommended)*
2. You (probably) don't need a second model to draft tokens: what Floodgates shows about looped LLMs
3. Floodgates explained: the missing step between "speculative decoding" and "a drafter that knows what the model knows"

**Subtitle:** One loop of the model drafts a block of tokens, the full model checks them in one step, and decoding runs up to 7.5x faster at batch size one. At full batch the gain is 2.1x to 2.7x.

---

If you've served a small model yourself, you've probably tried speculative decoding and been underwhelmed. The draft model is cheap, so it guesses badly, so most of its guesses get thrown away. [PRAVEEN: 1-2 sentences, optional: have you tried speculative decoding or a draft model on a self-hosted model, and what speedup did you see?]

A paper from EPFL, the University of Maryland and KAIST, posted on November 25, reports **up to 7.5x faster decoding** on looped language models, with the model's weights frozen. The fastest earlier method on that same model reached 6.6x. On the four-loop Ouro 2.6B the gap is wider: 5.1x against 3.1x.

The weights didn't change. The decoding loop did.

## Where to find it

"Looped Models are Fast Multi-Token Predictors," by Ayhan Suleymanzade, Sean McLeish, Sehoon Kim, Jinwoo Kim and Antoine Bosselut, arXiv 2611.33896v1, November 25, 2026. The method is called Floodgates. The code is on GitHub under Apache-2.0, with seven trained drafters. I read the main text and parts of the appendix. A Hacker News thread picked it up on November 30. Every number below is the authors' own.

## What this post covers

- **The problem:** a cheap drafter is a weak drafter
- **How it works:** draft, refine, verify, in that order
- **The diagram:** one decoding step with the cost of each box
- **The bridge:** speculative execution in a CPU
- **What the evidence says:** four findings, ranked
- **Three limitations,** one of them about the word "lossless"
- **What to do with it**

## The problem: a cheap drafter is a weak drafter

Speculative decoding has two parts. A fast drafter proposes several tokens. The full model checks them all in one forward pass and keeps them up to the first one it disagrees with. The output is the same as normal decoding, only faster.

The catch is the drafter. It is usually a small separate network, or the first few layers of the big one. Either way it has a fraction of the parameters, so the full model rejects a lot of what it proposes.

Looped models give you another option. A looped model runs the same block of layers several times per token: 4 times in the Ouro models, 32 in Recurrent Llama 3.2 and Huginn. One pass through that block is cheap, and it uses every weight the model has.

**Takeaway: in a looped model, "shallow" doesn't mean "small".**

## How it works

### Step 1. Draft a block in one loop

After the last accepted token, Floodgates appends a row of mask tokens: 12 for the base models, 8 for the reasoning ones. It runs the shared block once over all of them in parallel and reads a draft token out of each slot.

Two design choices matter here. The slots attend to the *final-loop* cache of the earlier tokens, which the model already computed when it verified them. So the one-loop drafter reads full-depth context at no extra cost. And the drafting is taught by rank-64 LoRA adapters that switch on only at the mask slots. The base weights stay frozen, which is why the verified output doesn't change.

The adapters are trained on the model's own generations, with earlier slots weighted more heavily, because a slot only counts if every slot before it was accepted.

### Step 2. Refine, but only on deep models

On a 32-loop model a drafting pass is a small share of a decoding step (7% of the layer evaluations on Recurrent Llama 3.2), so there is budget for more. Floodgates runs the plain pretrained loop over the draft window again, up to 24 times, and each pass revises all the draft tokens at once. These passes use no adapters and need no training.

On a 4-loop model one loop is already a quarter of a step. There the paper skips this stage.

### Step 3. Verify in one step

The full model runs all its loops over the draft block, accepts tokens up to the first mismatch, and substitutes its own token there. This pass also produces the deep cache the next draft will read.

### Step 4. Under load, verify less

At large batch sizes verification stops being free. Floodgates multiplies the drafter's confidence along each sequence to estimate which slots will survive, and verifies only the most promising ones across the batch.

**Takeaway: the drafter is the model itself, run once, reading a cache that was already paid for.**

## The diagram

![One Floodgates decoding step, redrawn. The top row is plain decoding: R loops buy one token. The bottom row is the loop the paper describes: a one-loop draft over mask slots, optional refinement passes, then one full verification that accepts tokens up to the first mismatch. My version adds two things the paper's figure leaves out: the cost of each box as a fraction of a decoding step, and the arrow showing that verification writes the deep cache the next draft reads.](diagram_2026-11-30.png)

## The bridge

This is speculative execution, the trick CPUs use.

The one-loop draft is the branch predictor. Verification is the commit stage. A rejected token is a misprediction, and everything after it is flushed.

A predictor is only worth having if it is cheap and usually right. Floodgates gets "usually right" by letting the predictor use the whole model.

## What the evidence says

Ranked by how much each finding should change your expectations.

**1. Using all the weights beats a separate drafter.** On Ouro 1.4B, the one-loop drafter reached about 5.5x on GSM8K and MATH-500. A separate five-layer drafter reached 4.3x and 4.1x with 4.5 times as many trained parameters (278M against 61M). Consequence: less to train, and more tokens accepted per step.

**2. The loop itself matters.** The authors applied the same method to the first layers of ordinary Llama 3.2 1B. It peaked at 3.5x to 4.3x, and needed half or all of the 16 layers to get there. One loop of the looped version reached 4.9x and 5.8x while running 7% of the layers. Consequence: don't expect these numbers on a standard model.

**3. Reading the deep cache is worth 10% to 32%.** Two drafters that differ only in which cache they read: the final-loop one was faster on all ten model and benchmark pairs tested.

**4. The gain shrinks under load.** At the largest batch that fits on one A100, Floodgates produced 2.1x and 2.7x the tokens per second of plain decoding on the two Ouro models. That is about half the batch-size-one speedup. On Recurrent Llama 3.2 at batch size 128, an older method was slightly ahead, 1.75x against 1.65x.

Training a drafter took 3.8 to 14.7 hours on one GPU and 31M to 121M parameters.

**Takeaway: expect about 5x for a single request and about 2x to 3x when the GPU is full.**

## Limitations I'd name

**1. "Lossless" comes with a footnote.** The appendix says that at batch size one, Floodgates and plain decoding gave different answers on up to seven test problems per task, because bfloat16 rounding changes when several tokens are verified together. Outputs were bit-identical only in the serving experiments, which used batch-invariant kernels. The headline 7.5x is also the best model, greedy decoding, batch size one.

**2. These are small research models.** The seven models run from about 1.1B to 3.5B parameters. Recurrent Llama 3.2 scores 47% on GSM8K. Nothing here shows the method on a model you would put in front of users, and the paper's own test on a standard model came in lower. Commenters on Hacker News asked the same question.

**3. Sampling and the baselines.** Under sampling, Floodgates was fastest in 16 of 24 settings, and an earlier method beat it on Recurrent TinyLlama. Two of the baselines have no public code and were reimplemented by the authors. All timings come from one GPU type.

## Closing

The weights didn't change. The decoding loop did.

The insight that sticks: a drafter should be cheap in compute, and it doesn't have to be poor in knowledge. Looped models let you have both, because one pass through the block is the whole model at a fraction of the depth.

One thing to do this week: if you run speculative decoding, log accepted tokens per step. That number, more than drafter speed, tells you whether your drafter is worth its cost.

## Now I want to hear from you

1. If you run speculative decoding in production, how many tokens does the verifier accept per step, and at what batch size?
2. Would a 2x to 3x throughput gain at full batch be enough for you to pick a looped model over a standard one of the same size?
3. Have you seen a "lossless" inference method change outputs through floating-point rounding? How did you catch it?

## References

1. Suleymanzade, A., McLeish, S., Kim, S., Kim, J., Bosselut, A. "Looped Models are Fast Multi-Token Predictors." arXiv:2611.33896v1, 2026. https://arxiv.org/abs/2611.33896
2. Floodgates code and trained drafters (Apache-2.0). https://github.com/MisakiTaro0414/floodgates
3. Hacker News discussion, November 30, 2026. https://news.ycombinator.com/item?id=50694426

---

**Further reading:** [link to hub article]

If this was useful, follow me for one grounded AI engineering deep-dive a day.
