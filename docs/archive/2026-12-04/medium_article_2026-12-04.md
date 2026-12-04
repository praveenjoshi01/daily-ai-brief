# Title options

1. **(Recommended) The bitter lesson for agent memory: how a raw event log and three tools beat the memory stores**
   *Subtitle: 85.7% of DolphinBench for $4.73, against 70.7% for $96.21. The wiki only helped the smaller models.*
2. **What the memory-store pitch doesn't tell you about a plain event log**
   *Subtitle: One vendor test, five benchmarks, and a 20x cost gap.*
3. **You (probably) compress your agent's memory too early**
   *Subtitle: Write-time extraction against query-time search, with the numbers for each.*

---

# The bitter lesson for agent memory: how a raw event log and three tools beat the memory stores

If you've added memory to an agent, you've probably built a pipeline for it. An extraction model turns each turn into facts. The facts go into a vector store or a graph. A top-k lookup pushes some of them back into the prompt. Then a user asks about something the extractor didn't think was worth keeping.

A Hatchery engineering post published on December 2 tested what happens without the pipeline. The agent kept its raw event log and searched it. On DolphinBench it **passed 85.7% of 600 tasks for $4.73 in total. The Mem0 entry on the same leaderboard passed 70.7% for $96.21.**

> The question isn't what to remember. It's when to compress.

[PRAVEEN: 1–2 sentences — has an agent of yours failed because the memory layer dropped or summarized away the detail it needed?]

**Where to find it:** "The bitter lesson for agent memory" by Arjun Kumar, Hatchery blog, December 2, 2026. The benchmark code is at github.com/clavia-labs/agent-memory-benchmarks, and its README says full trajectories and cost logs are on Hugging Face. This is a vendor engineering post, not a peer-reviewed paper.

## What this post covers

- **The problem:** memory systems decide what matters before anyone asks
- **How it works:** the log, the three tools and the wiki arm
- **The diagram:** my version, marking where compression happens
- **The bridge:** ETL against ELT
- **What the evidence says:** four results, ranked
- **Limitations I'd name:** three caveats, one about the source

## The problem: deciding what matters before anyone asks

The post sorts memory systems by three jobs: encoding experience, consolidating it and retrieving it. Most products do the first two ahead of time. Mem0, as the post describes it, sends each new turn to an extraction model and embeds the resulting facts. Compaction summarizes old turns when the context window fills.

The author's argument is that all of these compress the past while guessing at future questions, and the guess loses information. The alternative is to keep everything and compress when the question arrives.

**Takeaway: write-time extraction is a prediction about future queries, and it can be wrong.**

## How it works

### Component 1. The event log

Every event is appended to a SQLite log with a full-text index (FTS5). There is no extraction model and no background job. The design choice that interests me is the absence: the write path does nothing and costs nothing, which the leaderboard records as $0 ingest.

### Component 2. Three tools

For single-session benchmarks the agent gets `describe` (event types, schemas and samples), `search` (full-text search returning ranked snippets) and `query` (read-only SQL). For multi-session benchmarks a four-tool variant lists, searches, reads and queries past sessions. Retrieval is a loop. The model searches, reads the snippets, and searches again until it has enough.

The post gives one trace. Asked about electronics prices after a schema migration left three price columns, Opus 5.5 searched the log, found the new table and column, read the events after the migration and answered with a single database query. Sonnet 5.5, working from wiki notes that hadn't recorded the right column, took four queries and got it wrong.

### Component 3. The wiki arm

To test consolidation, the author added a "dreaming" pass modeled on Anthropic's description: after each task a second agent reads the log and the task feedback and writes linked wiki pages for the next task. This is the comparison that tells you whether a store adds anything on top of the log.

The post also proposes a three-tier design: a hot cache in context, an index of summaries, and the log underneath. It says plainly that it hasn't built or measured this yet.

## The diagram

![Two memory designs compared: a store that extracts at write time, and a raw event log the model searches at query time, with the untested cache and index tiers shown dashed](diagram_2026-12-04.png)

*My version puts the two designs on one page and marks in orange where information is discarded. The original shows each system separately. Row A is the simplest store design; some systems, such as Codex, also keep transcripts. The dashed boxes are the post's proposed tiers, which it did not test.*

## The bridge

This is ETL against ELT.

A memory store is ETL. You transform events into facts before loading them, so the schema is fixed before you know the queries. The raw log is ELT. You load everything as it happened and transform at query time, when you know what's being asked.

Data teams moved toward ELT when storage got cheap and query engines got good. Here the query engine is the model.

## What the evidence says

All figures are from the Hatchery post. I'd rank them like this.

**1. The cost gap is larger than the accuracy gap.** With the leaderboard's GPT-5.6 Luna model, the raw log passed 85.7% of DolphinBench for $4.73. Graphon, whose score is self-reported, passed 84.0% for $11.84, and Mem0 70.7% for $96.21. For a builder, that is about a twentieth of Mem0's cost with 15 more points.

**2. Consolidation helps mid-tier models and not the top ones.** On Continual Learning Bench's 40-episode database suite, adding the wiki raised mean reward by 0.227 on Sonnet 5.5, 0.134 on Haiku 5.5 and 0.118 on GPT-6 Luna. It added 0.039 on GPT-6.1 Sol, which the post puts within run-to-run spread, and changed GPT-6.1 Terra by -0.004 and Opus 5.5 by -0.011. The raw log alone took Opus 5.5 from 0.422 to 0.768. So whether a store pays depends on the model you ship.

**3. Stronger models get more from the same log, at a price.** On DolphinBench, accuracy went from 87.2% on GPT-6 Luna to 93.8% on GPT-6.1 Sol, while the run cost went from $2.47 to $36.38. That is 6.6 points for about 15 times the money. The post says the log beat putting all 500K tokens in context at every tier for roughly a tenth of the cost.

**4. Very long histories are still hard.** On BEAM at 10M tokens, the best model reached 67.0%, up from 53.2% on GPT-6 Luna. A third of the questions were still missed.

The setup did not win everything. On LongMemEval V2 it scored 79.8%, behind AgentRunbook-C at 81.2%. The post notes that system also searches raw transcripts, using grep over files.

**Takeaway: the log is a strong, cheap baseline, and what you gain by adding a store shrinks as the model gets stronger.**

## Limitations I'd name

**1. The source is a vendor testing its own stack.** The runs use Tardigrade, a framework published by the same GitHub organization as the benchmark code, and the post ends with a product pitch. Competitor scores are taken from the public leaderboard, not rerun. The BEAM prompts were tuned on 20 questions from BEAM-100K. The subtitle claims state of the art on all major memory benchmarks, while the body shows second place on LongMemEval V2. I searched for independent replication or commentary and found none.

**2. There are no latency numbers.** Agentic search spends inference inside the turn. The post concedes this matters for user-facing products and then reports only accuracy and cost. A setup that costs $4.73 for 600 tasks may still be too slow for a chat reply.

**3. "Dreaming adds nothing" rests on one suite.** It is 40 episodes of one task type, averaged over five runs (three for one arm), using the author's own wiki implementation. Anthropic's post, which the author cites, reports cases where a wiki helped. I'd treat the wiki result as a hypothesis for your own eval.

## Closing

The question isn't what to remember. It's when to compress. In this test, compressing late won on cost and mostly on accuracy, because a strong model with SQL is a better retriever than an extractor that guessed in advance.

I usually argue that the value sits in the system around the model. This post narrows that claim. The system that won was small: an append-only log and three tools. The larger one, the wiki, earned its place only on mid-tier models, the same reversal Microsoft's Freehand paper showed for harness rules earlier this week.

**Before you add a memory store, log every event losslessly, give the agent search and read-only SQL over that log, and make the store beat it on your own eval.**

## Now I want to hear from you

1. What does your memory layer cost per task at write time, and have you measured it against a raw log with search?
2. The wiki helped Sonnet 5.5 by 0.227 and did nothing for Opus 5.5. Which side of that line is the model you ship on?
3. How many seconds of in-turn search would your users accept in exchange for not losing detail?

## References

1. Kumar, A. "The bitter lesson for agent memory." Hatchery blog, December 2, 2026. https://hatchery.build/blog/the-bitter-lesson-for-agent-memory
2. clavia-labs. "Agent Memory Benchmarks" (code and README). GitHub, 2026. https://github.com/clavia-labs/agent-memory-benchmarks
3. Martin, L. "The components of agent memory." Anthropic, November 6, 2026. https://www.anthropic.com/research/components-of-agent-memory
4. Mem0. "DolphinBench" (benchmark and leaderboard results). GitHub, 2026. https://github.com/mem0ai/dolphinbench

PS: I read the post in full and the repo's README. The charts were available to me only as captions, so every number here comes from the post's text. I did not rerun anything or open the leaderboard result files.

---

**Further reading:** [link to hub article] — all my articles on AI engineering in one place.

*If this was useful, follow me here on Medium for a practitioner-level breakdown of one AI engineering story each day.*
