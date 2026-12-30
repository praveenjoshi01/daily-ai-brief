94.3% at $0.028 a question, against 96.6% at $0.065.

That's Supermemory's Learner-1 against Claude Opus 5.6 on the same job: writing an agent's long-term memory. It gives up 2.3 points of accuracy and costs 43% as much.

Most agents write their own notes, append-only, and the store rots: stale facts, duplicates, preferences nobody holds anymore. Learner-1 is a separate model that only edits memory, and never talks to the user.

How it works:
• It emits typed operations, not prose: new, update (keeps the old version), extend, derive (merge into an inferred memory), forget (an end date, with an audit trail).
• Its reasoning scales with the edits it makes, not with input length (rank correlation 0.91 against 0.59).
• Training is SFT on frontier-model writes, then GRPO against a verifier that penalizes invented memories.

The production shift: updates rose from 6% to 24% of writes, and expiries from 0.3% to 18%.

The caveats: every number is vendor-reported, the base model is undisclosed, it's cloud-only, and accuracy falls to 88.5% with 10 retrieved results instead of 50.

What share of your agent's memory writes are updates or expiries, not appends?

Full breakdown with my redrawn diagram and three limitations: [link to Medium article]

#AIEngineering #Agents #LLM #MachineLearning #DeveloperExperience
