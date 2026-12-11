# Daily AI Brief — 2026-12-11

Lead story marked. Grounding labels show source strength. Items are ranked highest first within each category.

**Inbox status:** Editions read in full from the inbox, all dated Dec 10: TLDR AI, TLDR Dev, TLDR Data and the Latent Space issue on decision models. Aakash Gupta's and Lenny's newsletters and the other TLDR editions were seen by subject line only. No Dec 11 editions had arrived when this ran. Primary pages were fetched for the lead (Grab's engineering post) and for every other item below.

**Dropped from today's list: Claude Explore (9to5Mac, not fetched), Midjourney V9, Ideogram 4.6 Dev, FLUX 3.1 Video, Tinker Serving, ChatGPT dots email addresses, Gemini agents in Workspace, the EU report on manipulation risks, Quanta's Yang-Mills story, the 1M-token ceiling essay and LLM Gateway's usage report (TLDR AI only, not fetched); MiniMax Code (README fetched, but the technical report behind its 57% token claim was not read); LangChain's essay on ticketing systems for agents (fetched; an opinion piece with no data); and Confine's verified inference, Astronomer's orchestration essay, Wix's DBA assistant, Google's Anneal and the Pico signals library (TLDR Data or TLDR Dev only, not fetched).**

## Lead Story

### [LEAD] Grab grades its analytics agent with an exam written by the analysts who own each topic: 15.1% correct on the first run, 91.4% four months later
*Grounding: Primary (Grab Tech blog, Xuejing Song and Raghav Garg, Dec 9; fetched) plus the TLDR Data summary (Dec 10). A search found no independent coverage yet. All figures are Grab's own. The post names no model, does not say whether the grader is a model, a rule or a person, and says the exam and the model both changed between the two scores.*

Analysts wrote 119 questions about their own topics, each with an expected answer and source. The agent passed 18. Every case now carries a pass contract: a fixed date, a named source, the metric, filters and grain to check, and the queries shown. When a case fails, the case itself is checked first. The failure then goes to the owner of a document, a router or the agent. Skills that edit cases and documents can only propose a diff, and an analyst approves it. Context documents may never hold golden answers. A five-axis radar tracks tool calls, speed, tokens and dataset health next to correctness. In one test, splitting a flat folder of 13 documents cut median tokens 28% with the pass count unchanged.

**Why it matters:** The exam turned a list of observations into work with owners. If your agent answers from a body of knowledge, write the answer contract first and decide who fixes each kind of failure.

Sources: [Grab Tech: Part 1: Grading an analytics agent like an exam](https://engineering.grab.com/part-1-grading-an-analytics-agent)

## Frontier Labs

### Anthropic: Claude Fable 5.2 found a dwarf planet candidate beyond Neptune in public telescope data in just under five hours
*Grounding: Primary (Anthropic research post with astrophysics PhD student Nolan Koblischke, Dec 8; fetched) plus the TLDR AI summary. Anthropic's account of its own model, and a single run. The MIT paper it cites was not read.*

Koblischke asked Claude to search public archives for Planet 9, with a bright dwarf planet as the fallback. Claude wrote its own shift-and-stack software and tried up to 25,000 paths per sky patch. It found an object estimated at 700 to 900 km across. The strongest check was a Subaru image that was held out of the orbit fit and showed the object where predicted. An MIT team found the same object independently in TESS data, and the two efforts were combined in one paper. It is still a candidate. Planet 9 was not found.

**Why it matters:** The verification is the part to copy: repeated detections across instruments, a held-out observation, and review by specialists before any claim.

Sources: [Anthropic: Using Claude to find a new dwarf planet candidate](https://www.anthropic.com/research/new-dwarf-planet-hidden-in-public-data)

### OpenAI puts the median ChatGPT or Codex query at 0.33 watt-hours, and the average at 2.9
*Grounding: Primary (OpenAI, Dec 9; fetched) plus the TLDR Dev summary. OpenAI's own measurement from July 2026 request records, covering just over a quarter of its inference capacity.*

The gap between median and average comes from a small number of long jobs. Water used at the data center is 0.002 mL at the median and 0.97 mL on average. A query counts every step needed to answer it, plus cooling and spare equipment. Training, API traffic, chip manufacturing and data center construction are excluded. OpenAI puts training at about 2.43 Wh per query so far for one recent flagship model. As published, the 90th percentile for electricity (2.7 Wh) sits just below the average.

**Why it matters:** The average is about nine times the median, which is the shape agent workloads produce. If you report cost or energy per request, report both.

Sources: [OpenAI: How much water and electricity does AI use?](https://openai.com/index/how-much-water-and-electricity-does-ai-use/)

## Research

### Hugging Face's recall-eval: on real coding-agent sessions, keyword search misses the answer for 19% to 33% of questions before a reranker ever sees it
*Grounding: Primary (Hugging Face blog, David Corvoysier, Dec 9; fetched) plus the TLDR AI and TLDR Data summaries. The author's own memory tool, funes, was tuned on this dataset, and the post says so.*

The benchmark has 676 questions across six sets in English, Chinese and Portuguese, with a scorer and a baseline tool. Four sets are coding-agent transcripts, which are mostly tool calls and results. Two are plain chat as a control. On the chat sets, BM25 finds the answer in its top 8 for 96% of questions. On one coding-agent set it manages 47%, and rerankers lift that to between 54% and 58% against a ceiling of 67%. Grouping messages into exchanges adds 15 to 30 points on the coding-agent sets. Reply size is scored too, so a tool cannot win by returning whole transcripts.

**Why it matters:** Memory benchmarks built on chat logs overstate how well retrieval works on agent traces. Check whether the answer is in the candidate pool before you tune the reranker.

Sources: [Hugging Face: Introducing recall-eval](https://huggingface.co/blog/recall-eval)

### [SINGLE SOURCE] Hatchery: an agent running SQL and full-text search over its raw event log scored 85.7% on DolphinBench for $4.73, ahead of six memory systems
*Grounding: Single source: Hatchery's blog (Arjun Kumar, Dec 2; fetched) plus the TLDR Data summary. A vendor's own experiments. Two competitor scores are self-reported, and the benchmark pages were not fetched.*

Every turn is appended to a log, with no summarising step, and the agent searches it with a few tools. The post lists the next system at 84.0% for $11.84 and the others from $61 to $143. Gains from stronger models grew with history size. A background wiki written after each task helped weaker models and added little or nothing for the strongest. The claim is not uniform: on LongMemEval V2 the raw-log system scored 79.8%, behind another system at 81.2%. Latency is not reported, and the three-tier design the post proposes is untested.

**Why it matters:** Before you add a memory product, test the plain version: keep the full log and give the agent a search tool. Measure latency yourself, since the post does not.

Sources: [Hatchery: The bitter lesson for agent memory](https://hatchery.build/blog/the-bitter-lesson-for-agent-memory)

### [SINGLE SOURCE] A Latent Space test of three decision models as tool-call guards: all score 99.7% on the main set, and miss 13.8% to 43.1% of attacks on a hard tier
*Grounding: Single source: Latent Space newsletter (Katrina Rai, Dec 10; read in the inbox and on the web). One author's study on 1,135 labelled tool calls. The study's repository and the leaderboards it cites were not opened.*

The guard decides whether each tool call matches what the user asked for. With tool results visible, Gemini Decision 1, Jev 1.14 and Clef were each correct on 99.7% of 1,019 main rows. On 116 hard rows, where each hijack has a legitimate twin, Gemini missed 13.8% of attacks at the default threshold, Clef 20.7% and Jev 43.1%. Jev gave identical answers on repeat calls for 33.6% of rows. With attacker text hidden, Gemini blocked 6.1% of legitimate calls. Cost per million decisions came to $23 for Jev, $37 for Gemini and $91 for Clef.

**Why it matters:** A single accuracy number hides the two errors that matter. Split misses from false blocks, and test whether the same call gets the same score twice.

Sources: [Latent Space: Decision Models for Security](https://lspace.beehiiv.com/p/decision-models-security)

## Engineering & Tooling

### Uber tests each agent skill by replaying prompts with and without it: for a warehouse-query skill, the version with the skill won 87% of blind comparisons
*Grounding: Primary (Uber Engineering, Mager, Varbedian and Medisetty, Nov 23; fetched) plus InfoQ's report (Eran Stiller, Dec 9; fetched) and the TLDR Data summary. Uber's own figures. The post is 18 days old and resurfaced this week.*

A judge picks the better answer without knowing which run used the skill. Runs without the warehouse skill made 13% more tool calls, had six times as many tool errors and took 31% longer. Uber's catalogue grew from 1 skill to more than 5,000 in a year, with about 100 always on, and skills were invoked more than 1 million times in one month. The eval suite is about 5% golden cases, 80% real prompts graded on trajectory and 15% judged by the author. Uber says an eval that passes 70% to 90% of runs can tell you more than one that always passes.

**Why it matters:** A skill is a claim that the agent does better with it. The paired run tests that claim, and it should be repeated when the model changes.

Sources: [Uber Engineering: How Uber Evals 1 Million Agent Skill Invocations a Month](https://www.uber.com/us/en/blog/optimizing-ubers-agent-skills/) · [InfoQ: How Uber Tests Whether Agent Skills Improve Results](https://www.infoq.com/news/2026/12/uber-agent-skills/)

### OpenAI's mcpfs mounts MCP servers as a read-only filesystem, so tools run as shell scripts and resources open with Unix tools
*Grounding: Primary (GitHub README; fetched) plus the TLDR Dev summary. The README calls it a developer demo that is not production ready.*

Resources appear as files. Each tool is an executable script that takes named options or JSON, and --help prints its schema. A search command covers the catalogue. It runs on Linux only, through FUSE or virtio-fs for a guest VM. There is no mapping for prompts, sampling or interactive OAuth. Tool calls time out after five seconds, and the README warns that a timed-out tool may already have changed remote state. The license is Apache 2.0.

**Why it matters:** Agents already know files and shell. This is a small test of whether that interface can stand in for loading tool definitions into context.

Sources: [GitHub: openai/mcpfs](https://github.com/openai/mcpfs)

### Cohere releases Transcribe 2 under Apache 2.0: a 2B-parameter speech model at 4.39% English word error rate, and a 450M Nano at 5.22%
*Grounding: Primary (Cohere blog, Dec 7; fetched) plus the TLDR Dev summary. Benchmarks are reported by Cohere, citing the Hugging Face Open ASR Leaderboard. The leaderboard was not fetched.*

Both models cover 14 languages with word-level timestamps and automatic language detection. Weights are on Hugging Face. Cohere reports 13.26% word error rate on the noisy multi-speaker CHiME-6 set and 7.77% on long-form English. Timestamps cut throughput by about 8% on the large model and 20% on Nano. On the six-language European average, Cohere's own table places ElevenLabs Scribe v3 slightly ahead, at 2.45% against 2.55%.

**Why it matters:** An open-weight option for the speech step of a voice agent that you can run on your own hardware. Test it on your own audio, since the published numbers are the vendor's.

Sources: [Cohere: Introducing Transcribe 2](https://cohere.com/blog/transcribe-2)

## Industry

### Vercel's AI Gateway year in review: agent-shaped traffic was about 89% of November spend, and open-weight models rose from 7% to 62% of tokens
*Grounding: Primary (Vercel blog, Amelia Charles and Eric Dodds, Dec 9; fetched) plus the TLDR Dev summary. One gateway's paid traffic. Spend is estimated at list prices, and the agent figures exclude the three largest teams.*

The data runs from December 2025 through November 2026. Anthropic led spend every month while its share fell from 69% to 40%. Open-weight models took 62% of tokens and about 31% of spend in November. In a typical agent setup, 86% of input was cached context, against 12% for chat apps. Models under three months old received 65% of November requests. About three in four older models lost at least half their spend share within a month of a successor's launch. The direction matches the OpenRouter report covered here yesterday.

**Why it matters:** Two gateways now show the same shape: agents dominate spend and most of their input is cache reads. Design prompts for cache hits and keep model switching cheap.

Sources: [Vercel: The State of Production AI in 2026](https://vercel.com/blog/the-state-of-production-ai-in-2026)

### Apollo Research reorganises around scheming assessments run inside AI developers, covering training runs, evaluations and oversight
*Grounding: Primary (Apollo Research blog, Dec 9; fetched) plus the TLDR AI summary. A program announcement with few new results.*

An embedded team works inside developers with access to training runs and internal deployments. The three assessments ask whether training rewarded scheming, whether the developer's evaluations would catch a scheming model, and whether monitoring would detect one acting internally. Apollo names an OpenAI pilot and red-teaming of Claude Code auto mode with Anthropic. It says its evaluations have appeared in more than 20 system cards. It also says current assessments answer only a small fraction of what an adequate one would, and that a negative result can mean the test could not see the behaviour.

**Why it matters:** The three questions apply to any agent you run with real permissions. The second is the cheapest to ask: would your evals notice if the agent behaved differently when tested?

Sources: [Apollo Research: Scheming Assessments](https://www.apolloresearch.ai/blog/scheming-assessments)
