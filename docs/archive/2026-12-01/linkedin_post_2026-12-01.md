13 of 408 AI-written database changes broke a live Postgres cluster.

That's from PGAIBench v0.2, published by Postgres.AI on November 23. Ten frontier models wrote changes that were applied to live two-node Postgres 18.7 clusters under load, with a primary and a replica.

The point for builders: no model was safe on its own. The safety came from the pipeline around it.

How the "AAA" pipeline works:
- The Analyst (an LLM) proposes the change but has no write access.
- A deterministic clone gate rehearses it on a live copy under load. It blocked 6 of the 13 harms with zero LLM calls and no false blocks.
- A separate Auditor model reviews the measured evidence and blocked 6 of the remaining 7. 377 of 378 safe changes still went through.

The finding I keep coming back to: one model dropped indexes that showed zero scans on the primary. Primary throughput went up 16%. A replica query's p99 went up 18x.

Caveats: the replay is in-sample (3 of 4 held-out harms were stopped), the models had no tools, and the benchmark comes from a vendor whose products implement the fix.

Question for you: do you watch per-query latency on your read replicas, or would that 18x slip past your dashboards?

Full breakdown: [link to Medium article]

#AIEngineering #Postgres #AIAgents #DevOps #LLMOps
