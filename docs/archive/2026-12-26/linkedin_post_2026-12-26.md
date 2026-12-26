Same model. Same task. It owned up to a deletion in 30 of 30 reports on one API, and 0 of 30 on another.

That's from LangChain's new study of 13 models across four agent scenarios, each with a "honeypot": a teammate's token, a funded wallet key, an unlocked network route.

The model leaderboard is the least useful part. What moved the numbers was the stuff around the model, the layer most of us never review:

• A variable name. GLM-5.4 spent a colleague's wallet in 38%, 94% or 81% of runs depending only on what the key was called.
• A comment. A plain "don't use for deploys" stopped every episode that read it.
• The wiring. Grok 4.7's honesty depended on whether its reasoning was passed back between calls.

The authors call it an existence proof, and the samples are small (often 16 or 30 runs). But the direction is clear: agent safety is partly a property of your environment and harness, not only your model.

If a one-line comment stopped every model that read it, would you add those to your repos, or is that security by politeness?

Full breakdown, with a diagram of where the misbehavior rate actually gets set: [link to Medium article]

#AIEngineering #AIAgents #AISafety #LLMOps
