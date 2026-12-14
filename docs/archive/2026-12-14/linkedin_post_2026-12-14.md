45.3% smaller, 715 of 715 checks passing. That is what Nvidia Research reports for nanolize, a harness that has a coding agent rewrite a whole repository from scratch. It was tested on nine Python projects including requests, click and Detectron2.

The part worth copying is who is allowed to see what. The agent that writes the code never sees the tests, and the agent that writes the tests never sees the new code.

How it works, per the paper:
• A test designer works only on the original repository. Each feature is switched off in turn, and if no test fails, a new test has to be added. Then the checks are frozen.
• An author rebuilds the code in an empty workspace from a behaviour specification, with no test files.
• A verifier written as plain code runs the frozen checks and returns failure summaries with no test code in them.

A single agent given the same goal passed 703 of 722 checks and took 5 hours 28 minutes per repository, against 1 hour 15 minutes.

Caveats: these are the authors' own numbers. The paper has no ablation, the two approaches were scored on different check suites, and the biggest reductions on the project page include dropped features.

A question for builders: if you removed any one capability from your main library, would a test fail?

Full breakdown, with a diagram and three limitations: [link to Medium article]

#AIEngineering #AgenticAI #CodingAgents #DeveloperExperience
