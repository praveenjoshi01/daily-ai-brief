53.1% at $3.32 a task, against 41.4% at $7.06. Both systems used the same two models.

The first is Perplexity's collaboration harness: Gemini 4 Neon leads, and hands subtasks to DeepSeek-V4.1-Flash. The second is OpenRouter's Auto Router choosing between those two models. Gemini 4 Neon alone scored 53.0% at $6.32. The test covered 158 agent tasks.

Why it matters for builders: a router has to choose before the work starts. A lead model chooses what to hand over once it can see the work.

How the harness works:
• The stronger model leads and owns the output. With the roles reversed, the score fell from 53.1% to 33.5%.
• A hand-off is a written brief. The partner works in the same directory and returns a report, and the lead checks it.
• While the partner works, the harness keeps the lead's prompt cache warm. With Claude Opus 5.5 leading, that cut total task cost by 36%.

Caveats: these are Perplexity's own tests, the harness isn't released, and the pair was run once per task. Telling the lead to delegate most work cut one science benchmark from 63.5% to 38.1%. Most of the saving came from research tasks.

A question for builders: in your pipeline, does the cheap model escalate to the strong one, or does the strong one delegate down? Have you tested the other direction?

Full breakdown, with a diagram and three limitations: [link to Medium article]

#AIEngineering #Agents #LLMOps #DeveloperExperience
