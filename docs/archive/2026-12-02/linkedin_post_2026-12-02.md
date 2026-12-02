With $3 to spend per pull request, a panel of AI reviewers from different model families caught 66.2% of critical bugs. The same budget spent within one model family caught 61.3%.

That's from GitHub's write-up of how Copilot code review works now (November 30).

The point for builders: GitHub had the strongest models available, and still got its best result per dollar by orchestrating cheaper ones. The reviewer didn't get smarter. The panel did.

How it works:
- Every tier uses the same prompt and tools. Only the number of reviewers, the models and the merge step change.
- Lite merges 4 cheap reviewers by vote. Max runs 8 reviewers from 3 model lines and uses an aggregator agent that re-checks findings against files outside the diff.
- Median results per review: Lite finds 57% of bugs (recall) at $0.19, Balanced 61% at $1.18, and Max 67% at $7.90 with a 12-minute review.

The catch I'd flag: GitHub measures recall against what other agents and humans found, which tends to favor bigger panels.

Question for you: if you run an AI reviewer, have you measured how often two runs miss the same bug, or do you assume they're independent?

Full breakdown: [link to Medium article]

#AIEngineering #CodeReview #AIAgents #LLMOps #DeveloperExperience
