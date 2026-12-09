$4.13 per task against $12.61, for about the same score.

That is GitHub's figure for Copilot Fusion Max against Claude Code with Opus 5.5 on the Artificial Analysis Coding Agent Index. GitHub published how the router works on December 7.

The part I'd study isn't which model it picks. It's what a switch costs. Cached input is billed at about a tenth of the fresh price, and a model switch re-bills the whole conversation history.

How Fusion handles it:
• Each turn gets a plan from a versioned decision table: one model, a cheap draft with a judge and repair, or a draft with critics from another model family.
• Early telemetry showed about 1 in 10 same-model turns starting with a full cache hit, against nearly 9 in 10 when the model ran alone.
• The fix was keep-by-default: prefer the plan that keeps the current model. Root-model changes fell from 52% to 37% of turns.

Caveats: this is a vendor post, it doesn't name the models, and the score lead (60 against 58) is inside the noise. The Terminal-Bench 4.1 leaderboard does list Fusion first at 71.2% ± 2.9%.

A question for builders: if you route between models, do you know your cache hit rate before and after you turned routing on?

Full breakdown, with a redrawn diagram and three limitations: [link to Medium article]

#AIEngineering #LLM #AgenticAI #DeveloperExperience
