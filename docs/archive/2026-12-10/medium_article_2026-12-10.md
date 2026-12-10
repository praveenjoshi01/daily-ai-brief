# Title options

1. **(Recommended) Shopify's closed-loop software factory: how a fleet of agents rewrote a renderer in 90 days**
   *Subtitle: From 20 passing specs to more than 34,000, and nearly 20,000 merged pull requests. The specs did the hard part.*
2. **What the "agents rewrote it in Rust" headline doesn't tell you about Shopify's Storefront Renderer**
   *Subtitle: A known-failure ratchet, a classifier that reads every diff, and a second lane that turns production differences into tests.*
3. **You (probably) can't run 20,000 agent pull requests without an oracle**
   *Subtitle: Shopify defined correct as byte-for-byte parity with Ruby, then made that check take minutes where it had taken 40.*

---

# Shopify's closed-loop software factory: how a fleet of agents rewrote a renderer in 90 days

If you've asked a coding agent to port a module, you know the pattern. The code arrives in minutes. Finding out whether it is right takes the rest of the week.

On December 8, Shopify published how it handled that problem at the scale of a whole system. In 90 days, a fleet of agents rewrote the Ruby Storefront Renderer in Rust. The project went from **20 passing specs on day one to more than 34,000**, across nearly 20,000 merged pull requests. Over Black Friday weekend, the Rust renderer served 80 billion requests in a day.

> The agents wrote the code. The specs decided what counted as done.

[PRAVEEN: 1–2 sentences, only if true — have you had an agent port or rewrite code that passed its tests and still behaved differently from the original? What caught it?]

**Where to find it:** "90 days to Black Friday: Rewriting Shopify's Storefront Renderer in Rust," by Logan Martel, Shopify Engineering, December 8, 2026. It is a long post, and it is the only detailed source. I come back to what that means.

## What this post covers

- **The problem:** a 40-minute wait to learn whether a change was right
- **How it works:** specs, the ratchet, two lanes, the merge gates and a message board
- **The diagram:** my version, with the loop closed
- **The bridge:** a feedback controller with a reference signal
- **What the evidence says:** four results, ranked
- **Limitations I'd name:** three of them
- **Closing:** one thing to build before you start the agents

## The problem: a 40-minute wait

Shopify's renderer runs Liquid themes that date back to 2006. Per the post, about 140 endpoints share the codebase. Merchants depend on its quirks, including ones nobody chose on purpose.

So the team defined correct narrowly. The Rust renderer must return the same bytes as Ruby for the same request against the same state.

The existing check for that was a tool called the Verifier. It replayed shadowed requests against a deployed build, and each round took more than 40 minutes. An agent that can write a fix in two minutes gets almost nothing from a 40-minute answer.

The takeaway: the bottleneck was the time to a verdict.

## How it works

### Part 1. The spec

A spec is a declarative JSON file in a given-when-then shape. It holds a baseline of database rows, a patch of changed rows, the request to send, and checks on the response. It can also check side effects such as log lines or the number of database round trips.

The specs are language-agnostic, so the same file can run against Ruby or Rust. The build generates one Rust test per spec and runs it against a local database.

One detail I like: the runner rejects unknown fields. A misspelled check fails loudly, so it can't be skipped in silence.

### Part 2. The ratchet

A spec that Rust can't pass yet carries a `known_failure` mark. The mark is strict. If a marked spec starts passing, the run fails until someone removes the mark in the same change.

The effect is that progress only moves one way. An agent can't claim a fix without the suite recording it, and a later change can't quietly undo it.

### Part 3. Two lanes

Roughly half of the spec library was imported from Ruby's own integration tests. Each imported check keeps the Ruby file and line it came from.

The other half came from differential testing. The Verifier compared deployed Rust builds with Ruby, and agents reduced each difference to a small spec. A candidate was kept only if it passed in Ruby and failed in Rust.

That filter matters. It means every new spec is a real, reproducible gap, with Ruby as the judge.

### Part 4. The merge gates

A fix agent takes one known-failing spec, makes it pass locally, removes the mark and opens a pull request. Three things stand between that request and the main branch:

1. Every spec and check must pass.
2. A second agent, running on a different model, reviews the change.
3. A code checker runs fixed lints and asks a small classifier yes-or-no questions about the diff.

One such question is whether the change re-implements a Ruby routine that a shared module already owns. A "yes" blocks the merge unless the author records a reason. Each question is asked a second time with the comments stripped out, so an agent can't talk its way past the check in a comment.

### Part 5. The message board

By week 3, agents were colliding on the same files. The team added a shared board it calls Usenet. A task is a post naming the specs it will close and the paths it expects to change. Claims are leases that expire unless the agent keeps posting.

The board locks nothing. It is information only. The merge queue stays the enforcer.

## The diagram

![Shopify's closed-loop software factory, redrawn](diagram_2026-12-10.png)

*My redrawn version of the system Shopify describes. I drew the three merge gates as one column and added the arrow from deployed Rust builds back into discovery, which is what makes the loop closed. Agent counts are missing because Shopify doesn't give them.*

## The bridge: a feedback controller

If you've worked with control loops, this will look familiar.

- The Ruby renderer is the reference signal.
- The specs and the Verifier are the sensor.
- The agents are the actuator.
- The `known_failure` ratchet is the part that stops the system from drifting back.

The quality of a control loop is set by its sensor and its delay. Shopify spent its early effort on both.

## What the evidence says

Ranked by how much each tells a builder:

1. **Verdict time fell from over 40 minutes to a local test run.** By week 5 the team merged hundreds of pull requests a day, and the median one merged within about an hour of opening. The consequence is throughput: the loop ran many times a day where it had run a few.
2. **The oracle kept growing.** More than 34,000 specs and over one billion live comparisons with Ruby stood behind the renderer by Black Friday. Half of those specs did not exist as tests at the start. The consequence is that coverage followed production traffic.
3. **The result held under load.** Shopify reports about 350 billion requests over five days with no incident, and a first crossing of one million requests per second.
4. **Performance improved.** Shopify reports half the CPU, about half the memory and a 48% lower median server response time. This is a result of Rust and the new architecture. It says little about the agents.

## Limitations I'd name

**1. The source leaves out the bill.** The post gives no agent count, no model names, no cost and no team size. Nobody outside Shopify can work out the price per merged pull request. Every figure here is Shopify's own, and the coverage I found restates the post.

**2. The method needs a reference implementation.** Byte-for-byte parity works because Ruby was there to answer every question. A new product has no such judge. The approach fits ports and rewrites far better than new features.

**3. The specs missed things, and the post says so.** A filename ending in `..png` passed the specs on a wrong change, because no saved example covered it. A connection pool ran dry before CPU did. A retry wrapper logged a network failure as an open circuit. Those were caught by request mirroring, load tests and people. The team also wrote TLA+ models and ran a failover drill.

## Closing

I usually argue that the value sits in the system around the model. This is the clearest case I've read this year. The post never names the models, and the story doesn't need them.

The idea I'd keep is the ratchet. Record every known gap as a failing test, and make it impossible to close a gap without the record changing.

Before you start a fleet of agents on a port, measure how long it takes to learn that one change is wrong. Cut that first.

## Now I want to hear from you

1. For your last port or migration, how long did it take to learn that a single change was wrong?
2. Would you let a different-model reviewer agent stand in for human review if every change also had to pass a byte-parity suite?
3. What plays the role of the Ruby renderer in your system? If nothing does, how would you build an oracle?

## References

1. Martel, L. "90 days to Black Friday: Rewriting Shopify's Storefront Renderer in Rust." Shopify Engineering, December 8, 2026. https://shopify.engineering/rust
2. TLDR Dev, December 9, 2026 edition (newsletter summary of the post). https://tldr.tech/dev
3. Shopify. Black Friday Cyber Monday 2026 data (seen in search results, not read in full). https://shopify.com/news/bfcm-data-2026

---

*Further reading: [link to hub article]. Follow me for a daily breakdown of one AI engineering story, with the numbers and the caveats.*
