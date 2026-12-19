13.7% of merged agent PRs needed a fix or revert within 28 days. For humans: 7.0%.

Compare PRs of the same size in the same repo, and the gap drops to 1.1 points. The study can't tell that apart from zero.

Siddhant Khare traced 84,589 merged PRs across 200 public repos and published the protocol and scripts. The headline says agents break things twice as often. The size-matched table says something more useful: agents ship bigger diffs, and big diffs break.

What the data shows:

• 29% of agent PRs changed 500+ lines, vs 15% of human PRs. 58% of agent bad merges were large.
• Passing CI was linked to 2.3 fewer points of bad merges. Human review on agent PRs showed no measurable effect.
• 79% of fixes to agent bad merges were themselves agent PRs. Agents mostly clean up after themselves.

Caveats: the defect audit used two AI raters with no human check, and about 87% of the agent PRs came from Claude Code.

The defect rate follows the diff size, not the author. That's a harness decision, not a model one.

Question for builders: have you set a size budget for agent PRs? What number, and did it change your fix rate?

Full breakdown, with a redrawn chart and three limitations I'd name: [link to Medium article]

#AIEngineering #CodingAgents #DeveloperExperience #SoftwareEngineering
