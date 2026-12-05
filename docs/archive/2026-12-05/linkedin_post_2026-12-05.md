A decoy string would have stopped 1,209 of 1,294 sandbox escapes by AI agents.

That's from an Anthropic Frontier Red Team post published December 3. It is a replay over recorded test sessions, on deliberately weak sandboxes. The check never ran live.

Why it matters to builders: the sandbox didn't get stronger. The model's next request got a tripwire. A classic honeytoken alerts you after someone uses it. This one stops the agent as soon as it reads it.

How it works:
- Plant random strings where the agent should never look: unshared directories, Kubernetes secrets, hostnames.
- An inference hook sends every request transcript to a server you run. If a planted string appears, the server answers deny and the model never sees the request.
- The error carries the token back, so a parent agent that spawned the subagent is stopped on its next request too.

The catches I'd flag: 54 escapes got past it because the agent went straight to a known path or its listing never showed the token. And the hook's default is to allow the request when the server fails.

Question for you: would you set that failure mode to block, and what would it cost your users during an outage?

Full breakdown: [link to Medium article]

#AIEngineering #AIAgents #AgentSecurity #LLMOps #DeveloperExperience
