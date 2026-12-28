# Title options

1. **Blood: what a programming language built for coding agents actually changes** *(recommended)*
2. What the Blood hype doesn't tell you: the compiler is the harness
3. Blood explained: the missing layer between your coding agent and "it works"

**Subtitle:** A one-line change checks in about 0.2 seconds across 3.6 million lines. That fast check, not the syntax, is why agents could port whole apps to a language that's six days old.

---

If you've let a coding agent loose on a large codebase, you've probably watched it spend most of its budget waiting. It waits on a full build. It waits on the whole test suite. Then it reads 400 lines of compiler output to find the one error that matters. The model is fast. Everything around it isn't.

Blood, the language the OpenCode team at Anomaly made public on December 22, attacks exactly that. Its README reports that checking a one-line change to a compiler function took **about 0.2 seconds in a 3.6-million-line codebase**. Within five days, builders were posting agent-written ports in it: a headless browser, a design canvas, a film studio, a screen recorder.

The agents didn't get smarter. The thing they write code into did.

`[PRAVEEN: 1–2 sentences — where have you seen agents burn time waiting on builds or misreading compiler output in your own work?]`

---

**Where to find it**
- Repo and README: [anomalyco/blood](https://github.com/anomalyco/blood) (MIT; "early pre-alpha", no backward compatibility before 1.0)
- The agent instructions: [`skills/blood/SKILL.md`](https://github.com/anomalyco/blood/blob/dev/skills/blood/SKILL.md) and `AGENTS.md`
- Independent hands-on test: [Unwind AI, Dec 27](https://www.theunwindai.com/p/everyone-s-rebuilding-apps-in-blood-your-agent-can-too)
- Discussion: [Hacker News, 635 points, 322 comments](https://news.ycombinator.com/item?id=51013015)

**What this post covers**
- **The problem:** why "just let the agent write Rust" stalls on large codebases
- **How it works:** the five pieces of Blood that act like an agent harness
- **The diagram:** my redrawn version of the loop, with the trust boundary added
- **The bridge:** a mental model for what `needs` and `blood test` really are
- **What the evidence says:** which numbers are measured, and which are claims
- **Limitations I'd name:** three honest critiques, including of the sources
- **What to copy on Monday:** even if you never write a line of Blood

---

## The problem: agents are fast, verdicts are slow

A coding agent's loop is: edit, find out if the edit is right, repeat. The model handles the first part. The toolchain handles the second, and most toolchains were designed for a human who compiles a few times an hour.

Hacker News commenter oofbey put a number on that gap. They cited a 1-million-line benchmark where an edit inside one function body took 9.5 seconds to check versus 0.7 seconds for Rust. That's a commenter's figure and it doesn't match the README's 0.2 seconds, so treat both as unreconciled. But it frames the question correctly: **for an agent, time-to-verdict is the speed of thought.**

The second problem is side effects. An agent edits a function, and nothing in the signature tells it, or you, that the function now opens a socket.

*Takeaway: the bottleneck in agentic coding is usually the feedback loop, not the model.*

## How it works: five pieces that act like a harness

### 1. The skill file. Install by prompt.
The README has a line you paste into your agent instead of following install steps: set up Blood from the repo and read its skill. The skill file is a dense table of "write this, not that" pairs, plus the exact standard-library signatures, generated from the compiler so it doesn't drift. `AGENTS.md` requires running a skill-drift test whenever a command, diagnostic or taught form changes.

*Why it's interesting:* the language ships its own system prompt, and CI checks that the prompt is still true.

### 2. Signatures that declare effects
Every function lists the services it touches: `needs { std.sys.Fs }` for files, and so on, plus the errors it can raise with `fails { ... }`. The compiler checks both. Real implementations get wired in at the edge (in `main` or a test) with `provide`. Tests swap in an in-memory file system, a fixed clock or a loopback HTTP client.

*Why it's interesting:* the code review question "does this touch the network?" becomes a type error, not a hunch.

### 3. `blood test` is the inner loop
The skill file tells agents to edit, run `blood test`, and skip `check` and `lint` until the end. The test command runs only the tests the edit can reach, and a store reuses earlier results, so most of the work is already cached.

*Why it's interesting:* the toolchain assumes thousands of small iterations, not a few big ones.

### 4. A finish gate, run once
At the end the agent runs `blood check` and `blood lint` (plus `build` for binaries). That covers code no test reaches.

*Why it's interesting:* it splits "fast and partial" from "slow and complete", the same split good CI makes between pre-commit and merge.

### 5. Outside judges
Here's the part the README doesn't spell out but `AGENTS.md` and the builders do. The repo's own rules require verifying emitter changes with real `clang`/`wasm-ld`, and testing syntax and diagnostic changes on agent evals. Unwind AI's conclusion from testing five projects was the same. The ports that worked had a judge that wasn't the author: Napkin Canvas counts its passes on 18,184 standard browser tests, and Blood Browser has to satisfy Playwright.

*Why it's interesting:* fast verdicts tell the agent the code compiles. Only an outside judge tells it the code is *right*.

![The Blood agent loop](diagram_2026-12-28.png)
*My redrawn version of the Blood agent loop, built from the README, SKILL.md, AGENTS.md and SECURITY.md. The original docs describe steps 1–4 separately. I added the outer loop to an outside judge and the trust boundary underneath, because that's where most of the risk sits.*

## The bridge

If you've built an agent harness, you already know this shape:

- `needs { ... }` is a **permissions manifest**, like an app asking for camera access, except the compiler enforces it.
- `blood test` is the **reward signal**, and the store makes it cheap enough to query on every edit.
- The outside judge is your **eval suite**.

Blood moves two of those three into the language. The third is still on you.

## What the evidence says

Ranked by how much each one matters to a builder, and how much I trust it:

1. **Fast incremental checks (README, self-reported).** About 0.2 s for a one-line change across 3.6M lines. If it holds, that's in principle hundreds of verdicts per agent-minute instead of a handful. That's the mechanism that makes everything else possible. A commenter's conflicting 9.5 s figure means you should measure it on your own code.
2. **Ports that pass outside judges (independent, Unwind AI).** In Unwind AI's test, Blood Browser and real Chromium gave the same answers on a Playwright script, at about 375 ms versus 410 ms, from one 26 MB file. Napkin Canvas exported a 20-slide PDF in 40.7 ms. Practical consequence: narrow tools can be rebuilt small, if a judge exists.
3. **Effect declarations (README, SECURITY.md).** Downloaded packages that need host services or native code you didn't grant are refused. That's a real supply-chain control for agent-added dependencies.
4. **Build cost (builders' claims, relayed by Unwind AI).** Blood Browser's author reports more than 6,000 commits and over $15,000 in tokens. Napkin Canvas's author says agents rewrote 164,000 lines from Rust in 36 hours 42 minutes. Treat these as builders' own numbers. The consequence is clear anyway: "a weekend" can still mean a five-figure token bill.

*Takeaway: the measured wins are about feedback speed and judges. The headline speed claims are the least verified part.*

## Limitations I'd name

**1. The benchmarks are mostly the authors'.** On Hacker News, burntsushi noted the timings are very short and that pinning ripgrep to one thread makes a "faster" rewrite look good. Another commenter suspects some speedups come from agent-written SIMD code, not the language. Even Vessel's own benchmark page says it can't isolate Blood's effect.

**2. The safety story has real holes, and the project says so.** SECURITY.md says the ownership checker still accepts some unsafe programs. Crypto and TLS are unaudited. `allow_ffi: true` runs native code with full privileges and "is not a sandbox". In your own workspace, `caps` only limits a package if that package sets it. "Built in Blood" can also be thin: Unwind AI found only about 500 lines of the clot screen recorder are Blood, with Objective-C doing the recording.

**3. The sources: claims I couldn't verify.** "Written mostly by agents in about two months" is Unwind AI's description, not something the README states. The repo takes no outside pull requests, and a commenter opened an issue because bootstrapping starts from a 49 MB binary you have to trust. The launch date and story mostly come from secondary write-ups, and they disagree with each other.

## Closing

Blood is a language bet, and most language bets lose. But its design makes a point that holds whether Blood survives or not. The system around the model decides how fast an agent learns it's wrong.

The insight that sticks for me: **a fast, partial verdict on every edit, plus a slow, complete gate once, plus a judge the agent can't argue with.**

You can build that loop in any stack this week. Scope your test runner to what changed, make the full check a single finish gate, and give your agent an outside judge before you give it a big task.

## Now I want to hear from you

1. What's your agent's real time-to-verdict on a one-line change in your main repo, and have you measured how much of its budget that eats?
2. Would compile-time effect declarations (`needs { Net }`) change how much you trust agent-added dependencies, or is that what your sandbox is for?
3. For the last thing an agent ported or rebuilt for you, what was the outside judge, and did it exist before the agent started?

## References

1. Anomaly. *Blood* (README, `skills/blood/SKILL.md`, `AGENTS.md`, `.github/SECURITY.md`). GitHub, Dec 2026. https://github.com/anomalyco/blood
2. Unwind AI. "Everyone's rebuilding apps in Blood. Your agent can too." Dec 27, 2026. https://www.theunwindai.com/p/everyone-s-rebuilding-apps-in-blood-your-agent-can-too
3. Hacker News. "The Blood programming language" (discussion), Dec 2026. https://news.ycombinator.com/item?id=51013015
4. Flavio Copes. "A deep dive into the Blood programming language." Dec 24, 2026 (updated Dec 27). https://flaviocopes.com/blood/
5. Context.dev. *Blood Browser* README. GitHub, Dec 2026. https://github.com/context-dot-dev/blood-browser

---

*Further reading: all my articles in one place → [link to hub article]*

*If this was useful, follow me here on Medium. Every week I break down one AI-engineering system, focusing on the layer around the model.*
