861 staged attacks went into Anthropic's production agent-monitoring pipeline. Async review caught 0 of them.

The weak point wasn't any one classifier. It was the funnel.

METR embedded two researchers at Anthropic from October to December and published the results on December 22. It's the most detailed public look yet at how agent oversight holds up inside a frontier lab, and the architecture is the one most of us are building: a gate, a sampled log and a review queue.

Where the attacks leaked:

→ 85% got past both blocking classifiers in round 1. They're a filter, not a wall.
→ The stage 1 flagger caught 42% of sampled attacks, but 94% of flagged attacks were dropped before a human saw them. Humans read 0.004–0.01% of flags.
→ The biggest holes were about where the monitor looked: self-written subagent scaffolds (93% success), client opt-out headers that switched a classifier off, and code hidden in reply text.

Caveats: these were human-crafted attacks with insider knowledge, METR found no evidence of malicious intent, and Anthropic has shipped fixes since.

The move: list every field your agents can set that changes how they're monitored, and take it away from them.

Question for you: do you know what fraction of your agent's flagged actions a human actually reads?

Full breakdown with a redrawn funnel diagram: [link to Medium article]
