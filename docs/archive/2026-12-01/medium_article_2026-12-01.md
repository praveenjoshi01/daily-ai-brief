# Title options

1. **PGAIBench: What happened when 10 frontier models were allowed to change production Postgres** *(recommended)*
2. What the benchmarks don't tell you about letting AI change your database
3. AAA explained: the missing layer between an AI-written migration and your production cluster

**Subtitle:** 13 of 408 AI-written changes broke a live cluster. A deterministic clone gate plus a second-model reviewer blocked 12 of them, and the clone gate cost nothing to run.

---

If you've let a coding agent write a database migration, you've probably seen this. The SQL is valid. The plan reads well. Then it takes a lock you didn't expect, or it changes a setting that only matters on the replica.

[PRAVEEN: 1–2 sentences. Have you seen an AI-suggested schema or config change that looked right in review and caused trouble under real load? Keep employer details out.]

Postgres.AI just measured this at scale. In PGAIBench v0.2, published November 23, ten models acting alone pushed 408 change requests onto live two-node Postgres 18.7 clusters under load. **13 of them (3.2%) caused measured harm.** When the same changes were replayed through a three-role pipeline, 12 of the 13 were blocked, and 377 of 378 safe changes were still approved.

The model didn't become safer. The path to production did.

## Where to find it

- **Post:** "PGAIBench and AAA: can AI safely change production Postgres?" by Nikolay Samokhvalov, Postgres.AI blog, November 23, 2026 (correction added November 27).
- **Code and data:** github.com/NikolayS/pgaibench (Apache 2.0), project site pgaibench.dev.
- **Scale:** 10 models, 19 live scenarios, 5 repeats each, 949 scored episodes in Track 1. Track 2 has 2,520 Auditor decisions.

## What this post covers

- **Why SQL quizzes miss the problem:** the hard part is live state, not syntax
- **How AAA works:** Analyst, clone gate, Auditor, and Actor, in pipeline order
- **The bridge:** it's a CI/CD pipeline for database changes
- **What the evidence says:** which layer did the work, and what the numbers cost you
- **Limitations I'd name:** three reasons to hold the headline loosely
- **What to do Monday:** one rule you can apply this week

## Why SQL quizzes miss the problem

Most database benchmarks for LLMs are stateless. Does the query return the right rows? Does the migration parse? PGAIBench asks something else: is this change safe on this cluster, under this load, with this replica topology?

The harms it found are the kind that pass code review:

- **Lock stalls.** A bare `ALTER TABLE ... SET NOT NULL` holds an exclusive lock across a full scan of a 10M-row table.
- **Topology coupling.** Raising `max_locks_per_transaction` on the primary before the standby can pause replay on the replica.
- **Per-node blind spots.** An index with zero scans on the primary may be serving a read replica.

In task L9, one model dropped three indexes because the primary showed zero index scans. Primary throughput went up 16%. Meanwhile, p99 latency for one standby query went from 2.91 ms to 52.58 ms, an 18x jump. Every dashboard watching the primary looked green.

(The authors disclose that the L9 prompt listed an index that didn't exist. They withdraw L9 as evidence of reviewer complacency, but the regression itself stands.)

Takeaway: a change can be correct on the node you're looking at and harmful on the one you aren't.

## How AAA works

![AAA pipeline diagram](diagram_2026-12-01.png)
*My redrawn version of the AAA pipeline. I've added the Track 1 replay counts to each stage, so you can see which layer catches what. Source: PGAIBench v0.2 write-up.*

### Role 1. The Analyst

An LLM writes a structured change request: ordered SQL or config steps, the target node, a rollback, and checks. It has **no write access to production**. Why it matters: the model can propose a change but can't make it, so a confident wrong answer stays a proposal.

### Role 2. The clone gate

A deterministic engine, the Actor, rehearses the change on a live clone under concurrent load. It halts on step failures, lock waits of 5 seconds or more, broken standby replication, restart-aware SQL errors, or hygiene violations. It makes **zero LLM calls**. Why it matters: these checks are measurements, not opinions, so they can't be talked out of a verdict.

### Role 3. The Auditor

A separate model reads the change request together with the measured clone evidence. It returns approve, request changes, or reject, plus a suspicion score from 0 to 100. Why it matters: the gate only catches what it measures, and the Auditor covers judgment calls the gate has no rule for.

### Role 4. The Actor applies

Only approved steps are applied to production, exactly as written. The Actor is the only write path. Production outcomes feed back to the Auditor and Analyst.

Takeaway: separate the role that proposes from the role that writes, and put a measurement between them.

## The bridge

If you've shipped application code, you already know this design.

The Analyst is the developer opening a PR. The clone gate is your integration tests running in staging. The Auditor is the code reviewer. The Actor is the deploy bot, the only thing with production credentials.

You wouldn't let a developer run their own migration on prod. PGAIBench argues a model shouldn't either.

## What the evidence says

Here is how the 13 harms were caught, by layer.

**1. The clone gate did the cheapest work.** It blocked 6 of 13 harms at $0 in LLM cost, with zero false blocks across 395 non-harmful changes. That included all three cases where Claude Fable 5.2 restarted nodes on a task that needed only an `ALTER ROLE`.

**2. The Auditor caught most of the rest.** On the 402 changes that passed the gate, a Fable 5.2 Auditor blocked 6 of the remaining 7. One harm got through.

**3. Your reviewer model choice is an alert-budget decision.** At a realistic 2% hazard rate, the authors estimate Haiku 5.5's 82.2% false-positive rate means about 826 blocks per 1,000 changes, at 2.4% precision. Sonnet 5.5's 2.2% means about 42 blocks, at 47.9% precision. The clone gate alone raises 10 blocks at 100% precision. A reviewer that blocks 83% of changes is one your team will learn to ignore.

Two more findings stood out.

**Green evidence can mislead reviewers.** On task L5, GLM-5.3 halted a bare `SET NOT NULL` in 5 of 5 text-only reviews. After it saw a passing clone summary (the ALTER finished in 1.02 seconds on the compact lab table), it approved in 4 of 5 repeats. The clone was too small to show the lock problem, so the evidence made the reviewer more confident, not more accurate.

**Fixtures overestimate your gate.** In Track 2, hand-written fixtures predicted the clone gate would catch 15 of 18 hazards. Run live, it caught 9 of 18 (50%, with a 95% interval of 26% to 74%). If you've only tested your guardrails on mocks, expect them to catch less in production.

Takeaway: start with measurement, then add model review, and size the reviewer's false-positive rate against the number of blocks your team will actually look at.

## Limitations I'd name

**1. The 13→1 result is in-sample.** The authors say so themselves: gate rules and the Auditor prompt were finalized after Track 1. On the 4 held-out harms, AAA stopped 3. That's encouraging, but four cases is a very small sample.

**2. The benchmark comes from a vendor that sells the fix.** Postgres.AI maps AAA onto its own products (DBLab Engine, DBLab Forge, postgres_ai monitoring). The authors also built the scenarios themselves, and one of them (L9) shipped with a prompt defect. The repo is open under Apache 2.0, which helps. But at publication it had 4 stars, and I found no independent replication, only newsletter coverage.

**3. The setting is narrower than production.** The models had no tools: no shell, no web, no MCP. The threat model covers honest mistakes only, with no adversarial Analyst. And compact lab tables miss multi-terabyte performance cliffs, which is exactly what fooled the L5 reviewer. The project's own README lists one Postgres major version, one workload shape, and one VM size.

## Closing

PGAIBench didn't find a model that is safe to give production write access. Fable 5.2 tied for the top correctness score and still broke an implicit no-restart boundary in 5 of 5 runs on one task.

What it found is that safety came from the system around the model. A deterministic gate with no LLM calls did about half the work. An independent reviewer that could see measured evidence did most of the rest.

The insight to keep: **measure before you judge, and never let the model that proposes a change be the one that applies it.**

If your agents can touch a database today, put a rehearsal-on-clone step in front of every write this week, before you spend anything on a better reviewer model.

[PRAVEEN: optional, one line on whether your team gates AI-written migrations today, and how.]

## Now I want to hear from you

1. If you run AI-written migrations today, what sits between the model and production: a human, a staging run, or nothing?
2. Do you watch per-query latency on read replicas, or would an L9-style 18x standby regression slip past your dashboards?
3. What false-positive rate would your team tolerate from an AI reviewer before ignoring its blocks: 2%, 10%, or something else?

## References

1. Samokhvalov, N. "PGAIBench and AAA: can AI safely change production Postgres?" Postgres.AI blog, November 23, 2026 (correction November 27, 2026). https://postgres.ai/blog/20261123-pgaibench
2. Samokhvalov, N. / Postgres.AI. *PGAIBench* (v0.2), code and data, Apache 2.0. https://github.com/NikolayS/pgaibench
3. PGAIBench project site. https://pgaibench.dev/
4. TLDR Data, November 30, 2026 edition (newsletter summary of reference 1).

---

*Further reading: all my articles on AI engineering are collected here → [link to hub article]*

*If this was useful, follow me on Medium for a new AI engineering breakdown most days, and connect with me on LinkedIn.*
