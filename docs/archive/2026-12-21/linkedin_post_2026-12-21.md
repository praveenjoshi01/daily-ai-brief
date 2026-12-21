97% of roofline in 28 hours, on a chip the model had never seen.

That's OpenAI's Dec 18 claim: its models wrote a Kimi-K3 attention kernel for Etched's hardware from documentation alone.

The headline says "AI writes kernels now." The post shows something more useful to builders: the model didn't learn the chip. The measurement loop taught it.

• Gate 1, correctness: every kernel checked against a reference output (cosine similarity > 0.999 or KL ≤ 0.015). A kernel that skips work is always fast, so this comes first.
• Gate 2, performance: measured against an estimated roofline or an expert baseline, then fed back into the next edit.
• The strongest result isn't the 97%. It's +14.2% prefill throughput over code expert engineers had already tuned.

What's missing: which models, how the ceiling was estimated, compute cost and human hours. All four results are OpenAI's own numbers.

My take: you can copy the pattern without OpenAI's models. A generator inside two checks it can't argue with.

Question for builders: which do you trust more, 97% of an estimated ceiling, or +14% over a tuned baseline?

Full breakdown, with a redrawn diagram of the loop: [link to Medium article]

#AIEngineering #AIAgents #MLOps #DeveloperExperience
