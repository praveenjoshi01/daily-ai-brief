Up to 7.5x faster decoding, with the model's weights frozen.

That is the headline from an EPFL, Maryland and KAIST paper posted on November 25. The method is called Floodgates, and it works on looped language models, which run the same block of layers several times per token.

Why it matters if you serve models: speculative decoding usually disappoints because the draft model is small, so the big model rejects much of what it proposes. Here the drafter is the model itself, run for one loop.

How it works:
- One loop drafts a block of 8 to 13 tokens in parallel, taught by small LoRA adapters that switch on only while drafting.
- The draft reads the deep cache the model already built during the last verification. That alone was worth 10% to 32%.
- The full model checks the block in one step and keeps tokens up to the first mismatch.

Three caveats. The models are small research ones, about 1.1B to 3.5B. At a full batch the gain drops to 2.1x to 2.7x. And at batch size one, outputs differed on up to seven test problems per task because of floating-point rounding. All numbers are the authors' own.

Question for you: if you run speculative decoding, how many tokens does your verifier accept per step?

Full breakdown: [link to Medium article]

#AIEngineering #LLMInference #SpeculativeDecoding #MLOps
