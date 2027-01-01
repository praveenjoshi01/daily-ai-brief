3.27x faster decoding, with no draft model.

Ant Group's new open-weight LLaDA3.0-Air-Preview uses one set of weights for both halves of speculative decoding. Diffusion writes the draft, and an autoregressive pass checks it.

Why builders should care: the draft model has always been the maintenance tax of speculative decoding. It's a second checkpoint that goes stale every time the target changes. This removes it.

How it works:
• Block diffusion fills k tokens in parallel. Attention is bidirectional inside the block, and the reveal order is learned.
• The same backbone verifies the draft causally, using the standard accept-with-probability-min(1, p/q) rule.
• Draft length adapts to recent acceptance, so speed tunes itself.

The fine print (all numbers are Ant's own, at batch size 1): agentic tasks get 3.35x in decoding but only 2.44x end to end. The model also trails its base on SWE-bench Pro and LiveCodeBench.

My question for you: in your agents, how much of wall-clock time is generation, and how much is waiting on tools?

Full breakdown, with a redrawn diagram and three limitations: [link to Medium article]

#AIEngineering #LLMInference #SpeculativeDecoding #MachineLearning
