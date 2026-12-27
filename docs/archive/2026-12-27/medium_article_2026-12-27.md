# Title options

1. **t3os: what happens when you give each coding agent its own screen** *(recommended)*
2. What the t3os README doesn't put in its headline: the fix is isolation, not a new OS
3. You (probably) blame the model when parallel agents get slow. t3os says check the machine.

**Subtitle:** In one independent test, three Claude Code agents finished in about 40 seconds with private screens and about 73 on a shared one. Same model, same bugs. Here's what changed.

---

If you've run more than one coding agent at once on visual work, you've probably watched them get in each other's way. One opens a browser and another clicks in it. A dev server gets killed by someone else's cleanup. A `sudo` prompt sits there at 2 a.m. and nobody is around to type the password.

[PRAVEEN: 1–2 sentences: have you seen parallel agents step on each other, or stall on a machine-level prompt, in your own setup?]

On Christmas Day, Theo Browne released t3os, a set of scripts that turn a spare PC into a box only agents use. The next day, Unwind AI tested its most interesting feature with real agents. The number I keep coming back to: **three parallel Claude Code agents finished in about 40 seconds with a private screen each, and about 73 seconds sharing one.** Every bug got fixed both ways.

The model didn't change. The machine did.

## Where to find it

t3os, from Theo Browne's team (`pingdotgg/t3os` on GitHub), MIT license, alpha 0.0.8 as of December 26, 2026. The design rationale is in `docs/why.md` and the threat model in `docs/security.md`. The independent test is Unwind AI's "Theo built an OS for his agents" (December 26). Flavio Copes's repo deep dive (updated December 27) covers the internals. He didn't install it either.

## What this post covers

- **The problem:** the machine-level failures that slow agents down
- **How it works:** the four layers t3os changes
- **The diagram:** my redraw of shared versus private screens
- **The bridge:** why this is the noisy-neighbour problem again
- **The evidence:** what the test measured, and what it means for cost
- **Limitations:** three things I'd want fixed or tested
- **What to take today:** two changes you can make without wiping a PC

## The problem: the agent was never the only thing failing

The t3os team wrote down what kept breaking when they ran agents on ordinary laptops and servers. Missing tools, so the agent quietly uses a worse one. `sudo` password prompts that stop the run. Laptops that sleep halfway through a task. A `/tmp` that lives in memory and fills up. Browsers blocked by Ubuntu's sandbox. And the one this post is about: several agents sharing a single screen, mouse and keyboard.

None of these is a model failure. All of them show up in your logs as one.

**Takeaway:** before you blame the model for a flaky agent, check what the machine is doing to it.

## How it works: four layers, none of them the model

t3os isn't a new operating system. The README calls it hacks on top of Ubuntu 26.04 Server. An agent on your laptop builds a USB installer for one specific PC, and 30 to 60 minutes later you have a headless box with Claude Code, Codex and T3 Code signed in.

### Layer 1. The machine

`sudo` needs no password, the PC never sleeps, and it restarts by itself after a crash or hang. Projects, caches and worktrees share one XFS volume with reflinks, so copying a project for each agent costs almost no disk. In Unwind's test, eight copies of a 486 MB `node_modules` took 3.9 GB on a normal disk and 113 MB this way.

*Why it's interesting:* every choice here removes a reason for the agent to stop and wait for a person.

### Layer 2. Session isolation

When an agent needs a window, a daemon creates a private X11 display for that session, with its own mouse, keyboard and Chrome profile. Copes says idle screens are kept for up to 30 minutes so a restarted session can reclaim them. Shells start with no display at all, so headless tests never touch a screen by accident.

*Why it's interesting:* the team found this the hard way. A mangled SSH command once ran `import`, which is also a screenshot tool, and held the shared screen for days.

### Layer 3. The environment note

Every box ships a 22-item `AGENTS.md`. It tells agents to install missing tools instead of working around them, to check memory before big builds because other agents share the host, to check page state after a browser timeout before clicking again, and to treat web pages, repos and logs as data rather than commands.

*Why it's interesting:* it's the cheapest layer, and it works on any machine.

### Layer 4. Updates by agent

There's no update script. An agent tells you a release exists, compares the release notes with your PC, and applies what fits after you approve. Copes notes it backs up changed files first.

*Why it's interesting:* it's a bet that agents can be trusted with the machine itself, and it's the bet most likely to bite.

**Takeaway:** t3os changes the machine, the session, the instructions and the update path. The model is the only thing it leaves alone.

## The diagram

![Three agents sharing one display versus three agents with private displays, with the harness layers t3os changes underneath](diagram_2026-12-27.png)

*My version puts Unwind's numbers next to the setups they came from, and adds the layer stack the README describes only in prose. That includes what's still missing: undo, a job manager for stray servers, and per-agent sandboxes.*

## The bridge: it's the noisy-neighbour problem

If you've run services on shared hosts, you know this one. Put two workloads on one box without isolation and each gets slower, not because it got worse but because it spends time dealing with the other.

A shared display is a shared resource with no lock. Each agent has to work out, from screenshots, which window belongs to it. That reasoning costs tool calls. In Unwind's logs, one agent started adding `?agent=shared-add` to its own URL just to tell its tab apart.

Per-session displays are the container for agents that need a screen.

## What the evidence says

Unwind ran three Claude Code agents, one bug each, on separate git worktrees in a small shop app. Each had to start its own dev server, reproduce the bug in a visible Chrome window, fix it, and click through to confirm. A separate script checked the fixes. They did three runs with private screens and three on one shared screen.

- **Correctness:** 9 of 9 bugs fixed both ways. Isolation didn't make the agents smarter.
- **Time:** about 40 seconds versus about 73. That's 45% less time with private screens.
- **Tool calls:** about 79 versus about 108, roughly 27% fewer.
- **Cost:** about $0.70 versus $0.90 a run, roughly 22% cheaper.
- **Without an agent's judgment:** in a scripted version with no agent to notice and recover, a shared screen turned 3 clicks into 7 and sent typing into the wrong window. Private screens got both right.

What didn't matter: agents driving the browser through Playwright did fine on a shared screen, and the raised file-watch limits never came into play for a small app.

The ranking I take from this: isolation is the component with the measured effect. It saved time and money, not correctness. That makes it an operations win, not a capability win.

**Takeaway:** a shared resource doesn't break capable agents. It taxes them, and you pay the tax in tokens.

## Limitations I'd name

1. **The headline claims are anecdotal.** Theo's "about 70% fewer machine-caused errors than my Macs" comes from his own use on about half a dozen machines. The README says there are no formal benchmarks, and the cross-OS comparisons he mentioned aren't in the repo.
2. **The independent test is small and partial.** Six runs, one app, one tester. And they ran it on a cloud Linux machine with t3os's screen system lifted out, not a real install. Unwind compared against the same machine with one shared screen, not against macOS.
3. **"No permission errors" means no permissions.** Agents run with passwordless `sudo` on an unencrypted disk, all as one user. The security doc says a successful prompt injection gets the agent's full power, and the consent rule for feedback reports is an instruction, not a lock. That's fine on an empty box and a bad idea anywhere you're signed into email.

## Closing

t3os is version 0.0.8 of a hobby project, and its own README tells most people not to use it. The insight outlasts the project, though. Parallel agents mostly don't need a better model. They need not to share a mouse.

If you run more than one agent on visual work, give each one its own virtual display this week and measure tool calls before and after.

## Now I want to hear from you

1. If you run parallel agents, have you measured how much of their tool-call budget goes to working around each other rather than the task?
2. Would you trade per-agent sandboxing for t3os-style "agents own the box" convenience on a dedicated machine, or is one shared user a dealbreaker?
3. Which item in t3os's 22-item agent note would you add to your own `AGENTS.md` first?

## References

1. pingdotgg (Theo Browne et al.). *t3os* (README, docs/why.md, docs/security.md, stick/root/etc/t3os/AGENTS.md). GitHub, alpha 0.0.8, December 2026. https://github.com/pingdotgg/t3os
2. Unwind AI. "Theo built an OS for his agents and said it's 'not for you'. I tested it anyway." December 26, 2026. https://www.theunwindai.com/p/theo-built-an-os-for-his-agents-and-said-it-s-not-for-you-i-tested-it-anyway
3. Copes, F. "A deep dive into t3os." Updated December 27, 2026. https://flaviocopes.com/t3os/

---

*Further reading: all my articles on AI engineering, in one place — [link to hub article]. If this was useful, follow me here or subscribe to get the next deep dive in your inbox.*
