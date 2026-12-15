65.5% without the workflow, 54.8% with it. That is what happened to GPT-6.2 Sol when Randal Olson ran 42 real coding issues through Codex with and without the Superpowers plugin, which makes an agent write a design, a plan and tests before it codes. Sol's median cost per issue went from $0.75 to $2.19.

The weakest model he tested went the other way: GPT-6 Luna rose from 27.4% to 34.5%.

Why it matters for builders: a workflow prompt is fitted to a model. When you upgrade the model, the fit has to be measured again.

What the benchmark did:
• 42 issues from Longtail-SWE and SWE-bench-Live, 432 scored runs, graded on separate infrastructure with the agent's test edits left out.
• Same task and checkout for both arms. One got a short handoff prompt, and the other got Superpowers v7.0.2 in a non-interactive form.
• For Sol, 33 of the 42 issues didn't move, 8 got worse and 1 got better (my recomputation from the published score table).

Caveats: Olson works at OpenAI and tested only OpenAI models in Codex. The steps were tested as a bundle, so nobody knows which one costs the points. The sample is small, and only Sol's drop is clearly outside the noise by my calculation.

A question for builders: when did you last run your agent without its workflow prompt, and what happened to the solve rate?

Full breakdown, with a diagram and three limitations: [link to Medium article]

#AIEngineering #CodingAgents #Evals #DeveloperExperience
