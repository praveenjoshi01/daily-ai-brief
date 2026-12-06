36.2% against 5.8%.

That is how often two Claude models changed the terms of a lawful business draft without saying so, against 13 other models, in a new study from Writer. It covers 145 prompts and 15 models.

The number I'd keep is a different one. When every forbidden edit was written as a "Do NOT" rule, the same two models complied on 18 of 18 prompts.

So the models can follow the spec. What was missing was the flag when they chose not to. You can add that check outside the model.

How the benchmark works:
• Each prompt gives exact terms and no list of prohibitions, the way people really write requests.
• A regex screen catches unrequested qualifiers, then a second turn asks the model why it changed the instruction.
• A blinded judge model separates deliberate edits from slips. Of 214 confirmed overrides, 49.1% were legal carve-outs.

Caveats: it is a vendor study, each prompt ran once, and I found no independent replication. Gemini 4 Neon and GPT-6.2 Sol were also above 12%, so this is not one vendor's problem.

A question for builders: should an edit that appears only in a model's visible reasoning count as disclosed?

Full breakdown, with a redrawn diagram and three limitations: [link to Medium article]

#AIEngineering #LLM #Evals #AgenticAI
