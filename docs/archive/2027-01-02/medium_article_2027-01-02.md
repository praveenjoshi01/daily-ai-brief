# Title options

1. **Chorus: Why blind AI reviewers catch more errors than a group chat** *(recommended)*
   *Subtitle: 240 sessions and 38 planted flaws. Making agents read alone before they talk lifted recall from 91.1% to 96.6%. Then the same builder deleted their coding swarm.*
2. **What the multi-agent hype doesn't tell you: let agents read together, not write together**
   *Subtitle: One experiment, two verdicts. A blind council won on document audits, and a 2,379-call coding session produced zero commits.*
3. **Chorus explained: the missing layer between one reviewer and a swarm**
   *Subtitle: Isolate, cite, then argue. A three-rule protocol for multi-agent review.*

---

# Chorus: Why blind AI reviewers catch more errors than a group chat

*240 sessions and 38 planted flaws. Making agents read alone before they talk lifted recall from 91.1% to 96.6%. Then the same builder deleted their coding swarm.*

If you've put two or three LLM reviewers on the same document, you've probably seen this. The first agent to speak sounds confident. The others agree with it. The final report reads well and still misses the error that mattered.

[PRAVEEN: 1–2 sentences on whether you've seen multi-agent reviewers converge on the first confident answer in your own work.]

A new write-up measures that failure directly. Over 240 sessions, reviewers who worked **alone first** and compared notes only afterwards caught **96.6%** of planted flaws. An open group chat caught 94.9%, and a single agent caught 91.1%. On one trap, a spot-overage charge annualized from a single quarter, the blind council caught it **19 times out of 20**. A solo model caught it 9 times.

The models didn't change. The rule about when they can see each other did.

---

**Where to find it:** "I built and shut down an agent swarm harness (and then pivoted)" by jyo (Jyotiska), published 31 Dec 2026 on the author's blog. It was built during the Lossfunk Residency. I found it through TLDR AI on 1 Jan 2027. All numbers are the author's own, and nobody has reproduced them independently yet.

## What this post covers

- **Why the coding swarm died**: three failure modes, in call counts
- **How the blind-first council works**: isolation, a citation gate and a dissent map
- **The bridge**: why this is just independent sampling
- **What the evidence says**: recall, speed and a cheap model beating a flagship one
- **Limitations I'd name**: three problems with the evidence
- **The takeaway**: where multi-agent review actually belongs

## Why the coding swarm died

The author first built a multi-agent coding runtime. On 10 December the author archived it and deleted almost 10,000 lines of orchestration and container code. The post gives three reasons, each backed by a number from the logs:

- **Drift.** One session made 2,379 model calls and got zero commits merged to `main`.
- **Premature agreement.** The collaboration judge scored some sessions 20/20 while a deterministic verifier marked the answer wrong.
- **Loops.** One run made 3,723 calls and never left its planning and reconciliation loop.

The diagnosis is a distributed-systems argument. A codebase is tightly coupled mutable state, so every extra writer adds coordination overhead. The author cites Kim et al.'s *Towards a Science of Scaling Agent Systems* (arXiv:2512.08296). That paper tested 260 configurations across six agentic benchmarks and found multi-agent results ranging from **+80.8%** on decomposable financial reasoning to **−70.0%** on sequential planning. Its authors conclude that architecture-task alignment determines the outcome.

Premature agreement has support too. Panickssery, Bowman and Feng (arXiv:2404.13076) showed that LLM evaluators can recognize their own outputs and tend to favor them. A judge that rewards fluent agreement is measuring the wrong thing.

**Takeaway:** Multi-agent *writing* to shared state is the setup the research says tends to lose.

## How the blind-first council works

So the author kept the agents and changed the task. They no longer write code together. They audit documents. Chorus v3 is a filesystem store, a CLI, a Next.js studio and an MCP server. Its Blind Audit mode has four parts.

![Blind-first audit flow](diagram_2027-01-02.png)
*My redraw of the Chorus Blind Audit flow, based on the author's text. The original post describes the stages in prose. I've drawn the citation check as its own rejection loop and the dissent map as a separate output, because I think those two rules do as much work as the isolation.*

### Part 1. The Vault and scoped sources

Documents (PDF, DOCX, Markdown, text, CSV) go into a Vault. Each agent is given a set of assigned sources, and in air-gapped mode search and URL tools are blocked. *Why it's interesting:* scoping gives each specialist a different slice of the evidence, so their errors are less likely to overlap.

### Part 2. Stage 1: isolated reading

Each specialist reads its sources with no view of what the others have found. *Why it's interesting:* this is the whole intervention. It removes the moment where a confident early finding shapes everyone else's reading.

### Part 3. The citation gate

Every finding has to include a verbatim quote. Plain Python checks that the quoted text actually exists in the Vault, and rejects the finding with `CITATION_QUOTE_NOT_FOUND` if it doesn't. No LLM judge is involved. *Why it's interesting:* it turns "sounds right" into a string match, so a fluent finding with an invented quote is rejected.

### Part 4. Stage 2: cross-examination and the dissent map

Only then can the agents see each other's findings and challenge them. Disagreements that don't resolve are recorded in a Dissent Map instead of being forced into a consensus. *Why it's interesting:* the system treats disagreement as a useful result, where most agent frameworks treat it as a bug.

**Takeaway:** Isolation, a deterministic evidence check, and a place to keep disagreement. None of the three needs a better model.

## The bridge: this is independent sampling

An ensemble helps only when its members make *different* errors. Bagging works because each tree sees a different bootstrap sample. Train every tree on the same data and the ensemble becomes one expensive tree.

An open-chat council is the second case. After the first message, every agent is conditioned on the same context. Stage 1 isolation is the bootstrap: it keeps the reviewers' errors independent until the point where combining them pays off.

## What the evidence says

Ranked by how much each result would change what I'd build:

**1. A cheap model in the right harness matched a flagship model working solo.** A Flash-class model in the blind council reached **97.3% recall at $0.072 a run**, with 89.9% precision. A flagship reasoning model working solo reached **96.7% at $0.078**, with 85.6% precision. In practice that means similar recall, better precision and a lower bill, without the expensive model. DeepSeek 4.1 Flash in structured mode caught every flaw in 20 of 20 runs at $0.124 a run.

**2. The gain grows with complexity.** On the multi-table audits (an investor deal room and a Phase III clinical trial packet), blind-first scored **94.6% against 84.7%** solo, a 9.9-point gap. Misses drop to about a third of the solo rate, on exactly the documents where a miss costs the most.

**3. Blind-first was also faster.** It averaged **261 seconds** per session against **341** for open chat, about 24% faster. Independent readers work in parallel. Debaters wait on each other.

**4. The aggregate gain is modest.** Across all 240 sessions (30,293 calls), blind-first beat open chat by **1.7 points** and solo by **5.6**. On clean tasks, mid-tier models were already near the ceiling.

**Takeaway:** The structure pays off most on hard, multi-document audits, where it also cuts cost and time.

## Limitations I'd name

**1. One author, one benchmark, and no error bars.** The flaws were planted by the person who built the harness, in four document sets. The post says the council is statistically better but names no test and reports no confidence intervals. With 20 runs per condition on the overage trap, 19/20 against 9/20 is a large gap. The 1.7-point aggregate gap between blind-first and open chat is much less certain.

**2. Several parts change at once.** Blind-first adds isolation, the citation gate and per-agent source scoping together. The post doesn't separate them, so we can't tell how much of the lift comes from isolation alone and how much from the quote check. Not all four models are named.

**3. Planted flaws aren't real errors.** Seeded errors tend to be findable by design. Real audit failures are often omissions: the clause that isn't there, or the table that was never reconciled. A verbatim-quote rule can't cite something that is missing.

[PRAVEEN: optional — one sentence on whether planted-flaw evals have matched real review quality in your experience.]

## The takeaway

The most useful thing in this post isn't the 96.6%. It's the author's own split verdict.

Agents writing to shared state produced drift, loops and false consensus. Agents reading independently, with a deterministic check on their evidence, beat both a single reviewer and an open discussion, often with a cheaper model.

Multi-agent review worked because of rules in the harness, not because of a stronger model.

**If you run LLM review today, try this first:** have each reviewer write its findings before it sees anyone else's, and reject any finding whose quote doesn't string-match the source.

## Now I want to hear from you

1. If you run multi-agent review, do your agents see each other's output before they commit to findings? Have you measured recall both ways?
2. Would a deterministic citation check survive your real documents, with scanned PDFs, tables and paraphrased clauses? What would it reject by mistake?
3. Where have you seen multi-agent *writing* work on shared state, against Kim et al.'s −70% on sequential planning?

## References

1. jyo (Jyotiska). "I built and shut down an agent swarm harness (and then pivoted)." Blog post, 31 Dec 2026. https://blog.jyotiska.in/i-shut-down-my-agent-swarm-harness
2. Kim, Y. et al. "Towards a Science of Scaling Agent Systems." arXiv:2512.08296, v3 April 2026. https://arxiv.org/abs/2512.08296
3. Panickssery, A., Bowman, S. R., Feng, S. "LLM Evaluators Recognize and Favor Their Own Generations." arXiv:2404.13076, 2024. https://arxiv.org/abs/2404.13076
4. TLDR AI, 1 Jan 2027 edition ("AI auditors catch more errors working alone first").

---

*Further reading: all my articles on AI engineering and agent harnesses are collected here: [link to hub article].*

*If this was useful, follow me for one practitioner deep-dive on AI engineering every day.*
