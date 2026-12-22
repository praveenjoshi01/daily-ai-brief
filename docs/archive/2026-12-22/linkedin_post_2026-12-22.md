The best agent on TinkerBench made a fine-tuned model 29x cheaper to run, on $250 of training credits and no internet.

The model wasn't the bottleneck. The eval was.

Thinking Machines' new benchmark hands an agent raw data and a budget. The agent has to pick a base model, build its own training set and its own eval, train, and ship one checkpoint. That checkpoint is then graded on a hidden test set for quality and cost.

What separated winners from losers, per the lab:

→ High scorers spent their time evaluating and building data
→ Low scorers spent it idle, stalled or exploring
→ GPT-6.3 Astra led (31.4) in 6.5 hours; Fable 5.2 came close (28.7) but took 14.9

Two caveats: the lab's headline "1% of frontier cost" doesn't match its own table (29x ≈ 3.4%), and agents ran in different harnesses, so you can't separate model from harness.

The lesson is the same one every ML team learns. If you hand fine-tuning to an agent, read its eval before you read its checkpoint.

Question for you: if an agent handed you a model with a 29x cost cut, what would you need to see in its eval before you routed traffic to it?

Full breakdown with a redrawn diagram: [link to Medium article]

#AIEngineering #MachineLearning #LLMOps #FineTuning #AIAgents
