0.2 seconds to check a one-line change across 3.6 million lines. That's the number in the README of Blood, the language the OpenCode team made public on December 22.

Five days later, builders are posting apps their agents ported into it: a 26 MB headless browser that matched Chromium on a Playwright test in Unwind AI's hands-on review, a design canvas, a film studio.

The agents didn't get smarter. The thing they write code into did.

What Blood actually changes for an agent:
• Every function declares what it touches (needs { Fs }), and the compiler checks it. "Does this hit the network?" becomes a type error.
• The inner loop is just blood test: only the tests your edit can reach, with earlier results cached. The full check and lint run once at the end.
• The ports that worked had an outside judge: 18,184 browser tests, or Playwright. Fast verdicts say it compiles. A judge says it's right.

The catch, in the project's own words: pre-alpha, the ownership checker still accepts some unsafe programs, crypto and TLS are unaudited, and most speed claims are the authors' own.

You don't need Blood to copy the loop. You need a fast partial check, a single finish gate and a judge.

What's your agent's real time-to-verdict on a one-line change in your main repo?

Full breakdown with my redrawn diagram and three limitations: [link to Medium article]

#AIEngineering #CodingAgents #DeveloperExperience #ProgrammingLanguages
