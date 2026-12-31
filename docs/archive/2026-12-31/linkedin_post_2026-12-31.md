95% prefix cache hit rate. 19.58 seconds average wait in the engine queue.

That was vLLM-Router 0.1.15 serving 128 concurrent coding-agent sessions on 16 GPUs. The cache was hitting. The scheduler just couldn't tell that consecutive requests came from the same agent.

Their new "program scheduling" build treats the whole agent session as the unit it schedules. At the same throughput, mean time-to-first-token fell 26% (21.2 s to 15.7 s).

How it works:
• Every request carries a program_id. The router holds admission across turns and keeps the session on the replica that already has its KV cache.
• Admission checks capacity for this turn and projects how much the session will grow over its remaining turns.
• During tool calls, it fits a distribution to recent gaps between turns and holds the slot only while that beats recomputing (default cap 10 s).

The caveats: there's no per-feature ablation, each data point is a single run, per-token decode got slower, and your agent harness has to send the session ID.

Does your agent harness send a session ID and an end signal today, or would your router have to guess?

Full breakdown with my redrawn diagram and three limitations: [link to Medium article]

#AIEngineering #LLMOps #Inference #Agents #vLLM
