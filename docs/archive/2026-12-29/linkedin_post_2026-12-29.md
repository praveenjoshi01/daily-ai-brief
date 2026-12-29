52.4% → 79.5%. Same model. Different harness for every task.

That's the headline from RSI-Galaxy, a new KlingAI Research paper (arXiv 2612.41368). Across 10,000+ tool-use tasks, giving each task its own evolved harness solved far more than retrying a static one, which reached 47.8% with four tries.

Every agent team I know runs one harness for everything. This paper puts a number on what that compromise costs.

How it works:
• A fixed main loop, plus five modules that can be edited: Prompt, Plan, Tool, Memory, Compact. Simple tasks switch most of them off.
• A read-only Analyst diagnoses the failed trace and an Evolver patches only the faulty module. A sealed grader returns just one number.
• The passing runs are distilled into Qwen3.6-27B, which then runs on a plain harness. It averaged 64.93, against 56.55 when trained on static runs.

The best detail: on an 8-stage robot-controller task, two rounds of prompt fixes didn't stop the agent halting midway. Turning the workflow into one tested helper function did.

The catch: test-time gains rely on a per-task grader you rarely have in production. The distilled model is the part you can actually ship.

If you could change only one module per failed task, which one would fix most of your agent failures?

Full breakdown with my redrawn diagram and three limitations: [link to Medium article]

#AIEngineering #Agents #LLM #MachineLearning #DeveloperExperience
