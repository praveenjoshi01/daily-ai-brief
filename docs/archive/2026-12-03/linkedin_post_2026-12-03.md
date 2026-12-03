A 200-word prompt and one bash tool beat Codex, Claude Code and Gemini CLI on their own frontier models: 5.1 points higher on average, at 49% lower cost per task.

That's from Freehand, a Microsoft Research preprint published December 1. The results are the authors' own runs and haven't been replicated yet.

The point for builders: the models didn't change. What the harness decided for them did. And with smaller models the result reversed, so this isn't "delete your scaffolding."

How it works:
- The prompt only describes the runtime. It has no workflow rules, and there is one tool, bash, where the model sets each command's timeout.
- The conversation history is a file the model can edit, and a one-line meter after each turn shows context size, cost and time.
- Putting Codex's prompt and tools back into the same loop cost 3.8 points and 68% more per task on one benchmark.

The catch I'd flag: with Claude Sonnet 5.5, Claude Code beat Freehand 41.6% to 34.9% on Terminal-Bench 4. The right amount of harness depends on the model tier you ship.

Question for you: how many tokens does your agent send before the task starts, and when did you last test whether each rule still earns its place?

Full breakdown: [link to Medium article]

#AIEngineering #AIAgents #LLMOps #DeveloperExperience #AgentHarness
