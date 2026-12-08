About 30% of valid solutions rejected. About 20% of passes broken.

That is what Fidian reports after regrading 30,247 agent runs on 20 benchmarks against its own ground truth. On one legal benchmark, the model that ranked first by that ground truth placed 10th officially.

If you pick models from leaderboards, or use a benchmark's tests as a reward or a filter, the grader's error is in your decision.

How the audit reads a grader:
• Treat it as a classifier, with precision (are its passes valid?) and recall (does valid work pass?).
• Official score = true pass rate × recall / precision, per model. When that ratio differs by model, the ranking changes.
• Picking the best of five attempts with the official grader raised official scores 13 to 15 points and true scores 4 to 9.

Caveats: Fidian sells a verifier, built the ground truth itself and has released no data or code. I found no independent replication. Earlier independent audits, one by Wang, Zou and co-authors and one from Berkeley RDI, found task and grader defects in agent benchmarks.

A question for builders: do you know the false-pass rate of your own eval suite, or only its pass rate?

Full breakdown, with a redrawn diagram and three limitations: [link to Medium article]

#AIEngineering #LLM #Evals #AgenticAI
