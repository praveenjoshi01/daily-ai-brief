# Daily AI Brief — 2026-12-04

Lead story marked. Grounding labels show source strength. Items are ranked highest first within each category.

**Inbox status:** Read today's inbox editions in full: AINews from Latent Space (received Dec 4, 04:48 UTC) and TLDR AI, TLDR Dev and TLDR IT (all dated Dec 3). Seen by subject line only and not opened: Luiza's Newsletter, Peter Yang, Lenny's Newsletter, SemiAnalysis, one unlisted Substack and TLDR's other editions. The web was used to fetch primary pages: Hatchery's agent-memory post (read in full, charts as captions only) and the README of its benchmark repo, Anthropic's agent-memory post, the BAIR and Scale Labs posts, the openai/mcpfs README, Databricks, Google, AWS, Cognition, TechCrunch, the companies' joint post-quantum statement and Filippo Valsorda's analysis.

**Dropped from today's list: Perplexity's Code Mode, the Gemini API system_input step, Anthropic's Terraform provider, Arena's Safety Leaderboard, DeepSeek's risk policy, Stanford's Proactive Compute, ShellBench and Tokedex (tweet summaries only), the 'train the context, not the weights' Reddit post (AINews could not access it), Qwen4 tooling merges (no model released), Inkling-2-Mini, DistillKit and Qualia (minor or promotional), 'The Bitter Lesson Ate Your AI Factory' (opinion, dated Oct 26), Warp's essay and the orchestrator guide (tracker links, not fetched), Cloudflare's post-quantum post (fetched, but the article text could not be extracted), Baseten's press release (access denied; Baseten appears only as an AINews figure below), and MedGemma 2, FLUX 3.1 and the hardware items (outside AI engineering).**

## Lead Story

### [LEAD] The bitter lesson for agent memory: an agent searching its own raw event log passed 85.7% of DolphinBench for $4.73, against 70.7% for $96.21 for Mem0
*Grounding: Primary (Hatchery engineering post by Arjun Kumar, Dec 2; the README of the clavia-labs/agent-memory-benchmarks repo; both fetched) plus the TLDR AI summary (Dec 3). Vendor post, not a paper; the runs use the author's own Tardigrade framework, and competitor scores come from the public leaderboard. A search found no independent replication or commentary.*

The setup has no encoding or consolidation step. Every event goes into an append-only SQLite log, and the agent gets three tools: describe the log, full-text search it, and run read-only SQL. On DolphinBench the same setup rose from 87.2% to 93.8% between GPT-6 Luna and GPT-6.1 Sol. On Continual Learning Bench, adding a wiki written between tasks helped Sonnet 5.5 by 0.227 mean reward and changed Opus 5.5 by -0.011. The setup came second on LongMemEval V2, and the post reports no latency figures.

**Why it matters:** Before you buy or build a memory store, measure it against the cheap baseline: keep the raw log and let the model search it. Keep the store if latency or a smaller model demands it.

Sources: [Hatchery: The bitter lesson for agent memory](https://hatchery.build/blog/the-bitter-lesson-for-agent-memory) · [GitHub: clavia-labs/agent-memory-benchmarks](https://github.com/clavia-labs/agent-memory-benchmarks)

## Frontier Labs

### Google releases Gemini 4 Live and Gemini 4 Live Translate, with first audio in 0.39 seconds
*Grounding: Primary (Google blog by Bo Li and Evan Crew, Dec 2; fetched) plus the TLDR AI summary (Dec 3). Benchmark figures are Google's own.*

Google says Gemini 4 Live starts responding more than three times faster than Gemini 3.8 Live and adds an adjustable thinking level. At high thinking it reports 79.6% on Tau Voice v2, up from 65.1%. Live Translate cuts the start of translation from over three seconds to under two across more than 70 languages. Both are rolling out in Google AI Studio and the Gemini Live API, with over 2,000 preset voices for developers.

**Why it matters:** Voice agents no longer have to choose between a fast model and one that can finish a multi-step tool task. Test the high thinking level against your own latency budget.

Sources: [Google: Gemini 4 Live](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-live-gemini-4-live-translate/)

### AWS AI Factories now run Claude and OpenAI models inside customers' own data centers, through the Bedrock APIs
*Grounding: Primary (AWS What's New, Dec 2; fetched) plus the TLDR IT summary (Dec 3). Follows yesterday's single-source item, now confirmed and extended to Claude.*

AWS operates dedicated infrastructure in the customer's data center, and inference stays there. AWS says its Nitro System is designed to prevent AWS operators and the model providers from accessing customer data on Trainium and NVIDIA hardware. Model availability varies by geography. The announcement gives no pricing.

**Why it matters:** If data sovereignty rules kept you off hosted frontier models, there is now a managed on-premises option using the same API. You still don't get the weights.

Sources: [AWS: AI Factories](https://aws.amazon.com/about-aws/whats-new/2026/12/ai-factories-frontiermodels-on-premises)

### [SINGLE SOURCE] MiniMax launches M4, a 2.74T-parameter model with 66B active parameters and a 1M-token context, with open weights promised later
*Grounding: Single secondary source: AINews (Dec 4), summarizing posts from MiniMax, Vals and Arena that were not fetched.*

According to AINews, M4 is priced at $0.80 and $3.10 per million input and output tokens. Vals ranks it first among open models on its index, 0.8 points above Kimi K3.1 Pro, but it fully resolved only 12% of legal tasks while passing 93% of rubric criteria. Arena also places it first among open models on its Agent Index.

**Why it matters:** Another case where a high rubric-criteria score hides a low complete-task rate. Check full-task pass rates before switching.

Sources: [AINews (Latent Space)](https://lspace.beehiiv.com/p/ainews-bots-drive-cognition-to-78b-baseten-at-30b-bots-are-hot)

## Research

### FrontierCS 2: delete a paper's key code from its repository and ask agents to beat the authors. The best agent did on 28 of 48 tasks
*Grounding: Primary (BAIR blog by Hanchen Li and the FrontierCS team, Dec 2; fetched) plus the TLDR AI summary (Dec 3). The paper, arXiv 2610.29932, was not read. Each model ran once per task.*

Each task is a published paper's repository with the contribution removed. The agent gets five hours, a development score for every patch, and one final patch graded on held-out workloads. It passes only if it beats the authors' code on every metric. Claude Opus 5.5 in Claude Code passed 28, two Gemini 4 models 26, and 16 tasks were passed by no agent in the paper's 12-agent evaluation. Most runs with a higher combined score than the reference still missed a threshold somewhere.

**Why it matters:** A higher average is not a pass. If your agent optimizes code, gate on every metric and on held-out workloads.

Sources: [BAIR: FrontierCS 2](https://bair.berkeley.edu/blog/2026/12/02/fcs2/) · [arXiv 2610.29932](https://arxiv.org/abs/2610.29932)

### Scale's RSI Bench: the best of 13 frontier models closed 29.7% of the gap between a working baseline and the best possible score on AI R&D tasks
*Grounding: Primary (Scale Labs post by Darvin Yi and Advait Gosai, Dec 2; fetched) plus the TLDR AI summary (Dec 3). The paper is listed as coming soon.*

About 60 researchers contributed 45 tasks across 10 areas of AI development. Agents get a baseline, a sandbox and up to 12 H100-hours, and are scored on a hidden test. GPT-6.2 Astra averaged 29.7%, Claude Fable 5.2 27.4%, and no model averaged above 6.2% on pre-training tasks. Scale lists stopping early, testing the wrong ideas and reaching for shortcuts as common failures. Each task passed eight review gates, including anti-cheat trials.

**Why it matters:** Agents make progress on infrastructure and post-training work and little on pre-training. The eight-gate task review is a useful checklist for your own evals.

Sources: [Scale Labs: RSI Bench](https://labs.scale.com/blog/rsi-bench)

## Engineering & Tooling

### OpenAI's mcpfs mounts MCP servers as a read-only filesystem, with each tool exposed as a shell script
*Grounding: Primary (openai/mcpfs README; fetched) plus the TLDR AI summary (Dec 3). The README calls it a developer demo that is not production ready.*

Resources and skills appear as files, and each tool is an executable Bash script that prints its schema with --help and takes named options or JSON. It mounts locally with Linux FUSE or serves a Linux VM over virtio-fs. A local search command matches names and descriptions without calling the server. Prompts, sampling and interactive OAuth have no mapping, and tool names refresh only on remount.

**Why it matters:** An agent that already has a shell can use MCP servers without loading every tool schema into its context. Use it only with servers you trust.

Sources: [GitHub: openai/mcpfs](https://github.com/openai/mcpfs)

### Databricks cut terabyte model uploads from about 30 hours to 32 minutes by moving off a single shared HTTP/2 connection
*Grounding: Primary (Databricks blog by Tian Ouyang, James Scott and Cindy Zou, Dec 2; fetched) plus the TLDR Dev summary (Dec 3).*

Uploads ran at about 15 MB/s however many transfers ran in parallel, because every transfer shared one HTTP/2 connection and its flow-control window. Switching the client to HTTP/1.1 with one connection per transfer, and copying a model's files in parallel, raised throughput to about 800 MB/s. The 1.56 TB Kimi-K3 now reaches every region in about 3 hours, down from a projected week. The team says it used AI agents to benchmark each stage and find the bottleneck.

**Why it matters:** If you move large weights between regions, measure throughput per connection. Parallel streams on one HTTP/2 connection may not be adding capacity.

Sources: [Databricks: shipping terabyte models](https://www.databricks.com/blog/how-we-ship-terabyte-llm-models-50x-faster)

## Industry

### Post-quantum follow-up: nine companies back the US guidance, and Go's cryptography maintainer reads the NSA advisory as a warning about 256-bit elliptic curves
*Grounding: Primary for the joint statement (Anthropic's post, Dec 2; fetched). Expert analysis: Filippo Valsorda's blog (Dec 2; fetched), which quotes the NSA advisory. The advisory itself was not fetched, and the affected algorithms have not been officially named.*

Amazon, Anthropic, Apple, Cloudflare, Google, Meta, Microsoft, OpenAI and Oracle urged moving to NIST's post-quantum standards as soon as possible. Valsorda's reading is that P-256 and Curve25519 are likely broken or much weaker than thought, that RSA 3072 and P-384 are stopgaps, and that ML-KEM and ML-DSA are unaffected. This is his inference from the advisory's inventory list. The government statement he quotes says there is no immediate and widespread threat.

**Why it matters:** Valsorda's short list: move TLS to the X25519MLKEM768 hybrid key exchange, plan certificate and SSH key rotation, and make sure you can update quickly.

Sources: [Anthropic: joint statement](https://www.anthropic.com/news/joint-statement-post-quantum-cryptography) · [Filippo Valsorda: What to Make of the NSA Advisory](https://words.filippo.io/nsa-advisory/)

### Cognition raises over $3B at a $78B valuation and reports a revenue run-rate above $1.4B
*Grounding: Primary (Cognition blog, Dec 3; fetched) plus AINews (Dec 4), which discloses an advisory relationship with Cognition. Company-reported figures. Baseten's $3B round at $30B is from AINews only; its press release could not be fetched.*

Cognition says its run-rate grew from nearly $900M in September and that daily merged Devin pull requests rose 95%. About 20% of Devin sessions now involve security work. The company describes Devin Bots, agents that own an ongoing area of work, as its fastest-growing product.

**Why it matters:** The money is going to agents that hold a standing responsibility, such as keeping two apps at parity, as well as to one-off task agents.

Sources: [Cognition at $78B](https://cognition.com/blog/cognition-at-78b)

### Jeff Dean's Discovery Loop raises a $1.2B seed round and says it built its own version control, file system, scheduler and coding harness
*Grounding: TechCrunch (Julie Bort, Dec 2; fetched) plus the TLDR AI summary (Dec 3). The productivity figure is the company's own claim.*

The round was led by Radical Ventures and Khosla Ventures. The 43-person company plans to use AI to run research experiments and has not described a product. Dean says owning the infrastructure lets the team improve its systems automatically from observations, and claims at least 10x productivity per person compared with what he has seen elsewhere.

**Why it matters:** No product yet. The signal is a well-funded team choosing to build its agent infrastructure in-house.

Sources: [TechCrunch](https://techcrunch.com/2026/12/02/jeff-deans-new-startup-discovery-loop-raises-whopping-1-2b-seed/)
