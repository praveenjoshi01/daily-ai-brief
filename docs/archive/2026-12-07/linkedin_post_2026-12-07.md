33.6% to 53.8%, with the memory harness and the task model unchanged.

That is what a University of Washington and AI2 team got by training one thing: the small model that rewrites an agent's notebook after each task.

Three hand-designed memory harnesses on the same untrained 9B model stayed between 32.1% and 36.5%. Swap only the note-writer for a frontier model and the same agent reached 61.7%. A small model can follow good notes. It can't write them until it is trained to.

How NoteTaker trains the writer:
• Fine-tune on a larger model's notebook rewrites, so RL has a signal to start from.
• Run RL on nine-task segments, 16 rollouts each, with the task model frozen.
• Credit each rewrite only with the tasks that came after it, compared with the other rollouts at the same position.

Caveats: one writer was trained per benchmark, the repository lists code and no checkpoints, and with pass/fail feedback only, the AppWorld result fell from 29.1% to 11.4%. I found no independent replication.

A question for builders: who writes your agent's memory today, the model doing the task or a separate one?

Full breakdown, with a redrawn diagram and three limitations: [link to Medium article]

#AIEngineering #LLM #AgentMemory #AgenticAI
