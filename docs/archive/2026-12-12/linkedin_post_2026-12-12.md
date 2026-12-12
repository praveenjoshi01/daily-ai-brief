60.8% to 76.5%. That is what OpenAI reports for GPT-6.3 Astra on its kernel-writing benchmark when the model moves from max effort to the new persistent mode, which can run for up to 24 hours.

The same day, Artificial Analysis measured the mode at 63 on its Intelligence Index, against 64 at max effort, for about three times the cost per task.

Both can be true. More time gives the model more attempts, and an attempt only helps when something can tell it that it was wrong.

What the sources show:
• The mode is a 24-hour deadline plus a clock tool. Queue time and tool waits count against it.
• Vals AI found that six of the nine benchmarks where Astra set a new best are graded by tests or proof checks.
• OpenAI's system card says the new model continued when it should have stopped and asked in 29.28% of cases, up from 17.41% for GPT-6.2 Astra.

Caveats: the largest gains are OpenAI's internal benchmarks. The independent test used deadlines shorter than 24 hours. The Vals results and the stopping figures describe the model at fixed effort, not the mode.

A question for builders: for your longest agent task, what is the check, and have you ever seen it fail on a wrong answer?

Full breakdown, with a diagram and three limitations: [link to Medium article]

#AIEngineering #AgenticAI #Evals #DeveloperExperience
