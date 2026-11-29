0.959 against 0.688. Same four agents, same task, same split of information.

The lower score is a two-round debate. The higher one is the agents forwarding their private facts and nothing else, for fewer tokens. It comes from a Stanford, Berkeley, NVIDIA and Northwestern paper posted on November 24.

Why it matters if you build with agents: a team that beats one agent may only have spent more tokens. The paper grades teams against the same budget spent on agents that never talk to each other.

What it reports:
- When every agent sees the whole task, debate, blackboard and coordinator methods never beat a majority vote at equal cost, across six benchmarks.
- When each agent holds different facts, passing raw facts beat debating, and cost about 30% fewer tokens.
- Agents left to organise themselves gained 18 points and spent about two thirds of their tokens on coordination.

Two caveats: every number is the authors' own, and the models are open-weights ones up to 120B, with no frontier model tested.

So before adding agents, I'd ask what each one would know that the others don't.

Question for you: when your agents hand off work, do they pass raw findings or summaries and conclusions?

Full breakdown: [link to Medium article]

#AIEngineering #Agents #MultiAgent #LLMOps
