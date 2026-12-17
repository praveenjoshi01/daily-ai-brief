100 agents reached 95% of the final score about 10 times faster than 10 agents, for about 1.14 times the tokens.

That is from the Anthropic Institute's December 15 report on agent teams, across 14 internal tests with total agent hours held equal. The same report says smaller teams can match larger ones given enough time.

Why it matters for builders: more agents buy time, and how much depends on the task. They do not buy a better result.

How the measurement works:
• The team scaling factor is one exponent per task. At 0, more agents do nothing. At 1, twice the agents work twice as fast.
• Across the 14 tests it ranged from 0.38 to 0.91. Doubling a team gives about 1.3 times the speed at the low end and about 1.9 times at the high end.
• Each task has a setup period that more agents barely speed up, so the gain arrives late: about 4 times faster to 50% of the score, about 10 times faster to 95%.

Caveats: every test is Anthropic's own and none is released. On one task, a single Opus 5.5 agent beat four Opus 5 agents. The controlled tests don't include a person reviewing the output.

A question for builders: on your hardest task, which helped more, a newer model or more agents on the old one?

Full breakdown, with a diagram and three limitations: [link to Medium article]

#AIEngineering #Agents #LLMOps #DeveloperExperience
