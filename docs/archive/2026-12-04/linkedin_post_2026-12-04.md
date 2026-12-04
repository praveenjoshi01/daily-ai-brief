An agent searching its own raw event log passed 85.7% of DolphinBench for $4.73. The Mem0 entry on the same leaderboard passed 70.7% for $96.21.

That's from a Hatchery engineering post published December 2. It's a vendor test on the author's own framework, and I found no independent replication yet.

The point for builders: the question isn't what to remember. It's when to compress. Memory stores extract facts before anyone has asked a question, and that guess loses detail.

How the setup works:
- Every event goes into an append-only SQLite log. There is no extraction step and no ingest cost.
- The agent gets three tools: describe the log, full-text search it, and run read-only SQL. It searches until it has enough.
- A wiki written between tasks raised mean reward by 0.227 on Sonnet 5.5 and did nothing for Opus 5.5.

The catch I'd flag: the post reports no latency, and search happens inside the turn. It also came second on one of the five benchmarks.

Question for you: what does your memory layer cost per task at write time, and have you measured it against a raw log with search?

Full breakdown: [link to Medium article]

#AIEngineering #AIAgents #AgentMemory #LLMOps #DeveloperExperience
