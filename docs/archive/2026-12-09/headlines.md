# Daily AI Brief — 2026-12-09

Lead story marked. Grounding labels show source strength. Items are ranked highest first within each category.

**Inbox status:** No Dec 9 editions had arrived when this ran, so the scan used the Dec 8 editions. Read in full from the inbox: TLDR AI, TLDR, TLDR IT and the Latent Space feature on web time travel (all Dec 8). Other TLDR editions and Lenny's Newsletter were seen by subject line only. Primary pages were fetched for the lead (GitHub's post, the Terminal-Bench 4.1 leaderboard and Artificial Analysis's October article) and for every other item below.

**Dropped from today's list: Grok 4.8 teaser (rumor), the 'unverifiable tasks' and AI persuasion essays (opinion, not fetched), HappyWan and Live Imitation (outside AI engineering), InfoWorld's supervisor-tree piece (opinion; fetched, worth a read), Airbus's 5x cost stress test, Atlassian and Cursor, Hugging Face Container Repos, Devin Security and the 'state of agentic engineering' post (not fetched), and the Mantic, Exa and Epochal details in the Latent Space feature (not fetched).**

## Lead Story

### [LEAD] Copilot Fusion: GitHub explains the router that ranks first among coding agents at $4.13 a task, and why its prompt cache was the hard part
*Grounding: Primary (GitHub blog, Dec 7; fetched) plus the TLDR AI and TLDR summaries (Dec 8). Independent checks: the Terminal-Bench 4.1 leaderboard (fetched) lists Copilot Fusion (max) first at 71.2% ± 2.9%. Artificial Analysis's own article from Oct 28 (fetched) covers an earlier run on index v2.0. The December index figures come from GitHub's post; the Artificial Analysis chart data did not load. GitHub does not name the models Fusion uses.*

For each turn, Fusion scores what the task needs, looks up an ordered decision table for the chosen effort level (Standard, High or Max) and issues a plan: a workflow plus a model and reasoning effort for each role. The workflows are Single, Cascade (a cheap draft, a read-only judge that scores it 1 to 5, and repair by a stronger model below 3) and Critique (up to three critics from another model family). GitHub reports index 60 for Max at $4.13 per task, against 58 at $12.61 for Claude Code with Opus 5.5. Switching models re-bills the whole history at the fresh price, so the planner prefers plans that keep the current root model. That cut root-model changes from 52% to 37% of turns.

**Why it matters:** If you route between models, price the switch. A cached read costs about a tenth of a fresh one, so a router that ignores cache warmth can spend its own savings.

Sources: [GitHub: Copilot Fusion](https://blog.github.com/ai-and-ml/copilot-fusion-1-among-coding-agents-at-one-third-the-cost/) · [Terminal-Bench 4.1 leaderboard](https://www.tbench.ai/leaderboard/terminal-bench/4.1) · [Artificial Analysis (Oct 28)](https://artificialanalysis.ai/articles/github-copilot-fusion-orchestrates-anthropic-and-openai-models-to-balance-performance-and-cost)

## Frontier Labs

### Google's launch discounts on Gemini 4 Carbon and Argon end, doubling API rates to $4 input and $20 output per million tokens
*Grounding: Primary reporting (The Register, Lindsay Clark, Dec 7; fetched) plus the TLDR IT summary. Google's pricing page was not fetched.*

Standard-tier input went from $2 to $4, output from $10 to $20 and cached input from $0.10 to $0.20 per million tokens. Gemini 3.8 Flash doubles on January 1, to $1.50 and $7.50. From December 15, Argon API requests are redirected to Carbon at Carbon's rates. A Google spokesperson said this is the scheduled end of 50% introductory discounts announced at launch, and that caching discounts stay.

**Why it matters:** Cached input is still a twentieth of the fresh input price. After a doubling, cache hit rate matters twice as much to the bill.

Sources: [The Register](https://www.theregister.com/ai-and-ml/2026/12/07/google-doubles-api-prices-for-gemini-coding-models/5315004)

### Cohere releases Transcribe 2 and Transcribe 2 Nano, open-weight speech recognition models under Apache 2.0
*Grounding: Primary (Cohere blog, Dec 7; fetched) plus the TLDR AI summary. Nearly all benchmark figures are Cohere's own.*

Transcribe 2 has 2B parameters and Nano has 450M. Both cover 14 languages with word timestamps and language detection. Cohere reports an English word error rate of 4.39% for Transcribe 2 and 5.22% for Nano on the seven-dataset Open ASR average, and 19.96% for Transcribe 2 on Arabic. Served with vLLM on one H100, Cohere reports 4,310 times real time for Transcribe 2 and 8,120 times for Nano.

**Why it matters:** If you run transcription in a pipeline, there is now an Apache 2.0 option you can self-host. Test it on your own audio, because the numbers are the vendor's.

Sources: [Cohere: Transcribe 2](https://cohere.com/blog/transcribe-2)

### [UNCONFIRMED] Testers say OpenAI is routing some Codex users from GPT-6.2 Astra to a faster unannounced model
*Grounding: Secondary: TestingCatalog (Dec 7; fetched; an AI-drafted piece with human review) plus the TLDR AI summary. All evidence is from testers' posts on X. OpenAI has confirmed nothing.*

Per TestingCatalog, one tester coined the name 'Astra Next' and reports tasks finishing 30 to 50% faster at Max effort, mostly from using fewer tokens. Another timed one task at 33 minutes against 45. The samples are few and hand-picked, and the GPT-6.3 name is a community guess.

**Why it matters:** Treat it as a rumor. The practical point holds either way: a model name in a picker may not pin the model you get, so log what you can if you benchmark.

Sources: [TestingCatalog](https://www.testingcatalog.com/openai-routes-some-codex-users-to-gpt-6-3-astra/)

## Research

### Daniel Kang's Confine: two designs that formally verify zero-data-retention inference, on small models
*Grounding: Primary (Daniel Kang's Substack, Dec 7; fetched) plus the TLDR AI summary. The author's own work; the incidents it cites were not checked.*

The post argues that hardware attestation shows which software runs in an enclave and not whether that software keeps data. Verity uses Verus to prove that KV-cache entries in a Qwen3-0.6B service come only from the current request. Bastion uses Lean to prove that an unmodified llama2.c executable can read only its model files and write only to a private pipe, using 15 kinds of system call. Limits are stated: one request per enclave, small models and prompts, and timing and hardware side channels are not ruled out.

**Why it matters:** Zero data retention is today a contract term. This is a first sketch of what evidence for it could look like, and it is far from a production serving stack.

Sources: [Daniel Kang: Formally verified ZDR AI inference](https://ddkang.substack.com/p/formally-verified-zdr-ai-inference)

### Meta's Mini-Frontier-Lab: 29 tasks that test whether agents can train language models, from pretraining to serving
*Grounding: Primary (the facebookresearch/Mini-Frontier-Lab README; fetched) plus the TLDR AI summary. The README reports no agent results, and the paper was not read.*

An agent takes one of 29 tasks or carries a model through five stages from random weights to a finished assistant. Tasks span pretraining (6), mid-training and fine-tuning (4), reinforcement learning (8), agents (5) and alignment and serving (6). Each is scored against the reproduced result of a strong reference recipe. Clocks run 3 to 14 hours and most tasks need eight H100 or H200 GPUs. The license is MIT.

**Why it matters:** It joins RSI Bench and FrontierCS 2 from last week as a measure of agents doing ML engineering. It is costly to run, so most teams will read the paper's numbers and not reproduce them.

Sources: [GitHub: facebookresearch/Mini-Frontier-Lab](https://github.com/facebookresearch/Mini-Frontier-Lab)

## Engineering & Tooling

### vLLM's sleep mode now leaves 3 MiB on the GPU, down from 16,730 MiB, so a co-located trainer gets nearly all of it
*Grounding: Primary (vLLM blog, Dec 7, by authors from Alibaba Cloud, Inferact, NVIDIA and SJTU; fetched) plus the TLDR AI summary. Much of the full setup needs open pull requests or the authors' fork.*

In reinforcement learning setups where vLLM and the trainer share GPUs, memory vLLM holds while asleep is lost to training. The team first released what vLLM owned, down to 4,887 MiB, then used the CUDA driver's checkpoint feature to move each worker's GPU memory to host RAM, and then removed a 128 MiB driver residue. After the first cycle, sleep takes 3 to 6 seconds and wake 4 to 7, against minutes for a restart. On a 46B model, the freed memory raised training throughput about 6 to 7%.

**Why it matters:** If you alternate rollouts and training on the same GPUs, this removes the choice between a slow restart and a smaller batch. Check which parts have merged before you plan around it.

Sources: [vLLM blog](https://vllm.ai/blog/2026-12-07-sleep-whole-gpu)

### [SINGLE SOURCE] Same prompt, temperature 0, five different answers: one engineer traces Qwen4's run-to-run drift in vLLM to a top-k kernel
*Grounding: Single source: Siddhant Khare's write-up (Dec 7; fetched) plus the TLDR AI summary. One GPU, one vLLM build and one prompt for the determinism test. Code and data are said to be public; not checked.*

On a 131,072-token prompt, five runs of Qwen4-35B-A3B gave five summaries. Runs first diverged at token 2,052, the first position where the sparse-attention indexer must drop a block from its top 512. The kernel returned the same blocks in a different order each run, floating-point addition is order-sensitive, and expert routing amplified the difference. A stable top-k made two cold runs match bit for bit. Cached and uncached runs still differ, and the author has not found why. The whole investigation cost $22.

**Why it matters:** Temperature 0 does not guarantee the same output twice. If your evals or caches assume it does, test that at your real context lengths.

Sources: [Siddhant Khare: Nine strange things Qwen4 did](https://siddhantkhare.com/writing/nine-strange-things-qwen4-did)

### [SINGLE SOURCE] Gemini in production: a non-streaming call that passes 32,768 output tokens is billed for its input twice
*Grounding: Single source: Grigory Sapunov on Gonzo ML (Dec 6; fetched) plus the TLDR IT summary. One pipeline over research PDFs, October to December. Several figures rest on small samples, and some behavior is not documented by Google.*

The author reports that a non-streaming call on Gemini 4 Carbon or Argon generates at most 32,768 tokens per hop. Past that, the server starts a second hop whose billed input is the full prompt plus the output so far. One request measured at 101,874 input tokens was billed 236,516. Streaming raises the cap to 65,536. On implicit caching, the same PDF with a different final question hit the cache 1 time in 104, and requests that shared their opening turns hit 10 times in 10.

**Why it matters:** Two checks for any Gemini 4 pipeline: stream long calls, and put shared content in early turns with the task-specific text last.

Sources: [Gonzo ML: Gemini in production](https://gonzoml.substack.com/p/gemini-in-production-what-actually)

### Web 'time travel' search for post-training: Parallel, Perplexity, Exa and Epochal all now sell search with a date cutoff
*Grounding: Latent Space feature (Dec 8; read in full) plus the Parallel and Perplexity launch posts (both fetched). Exa, Epochal and Mantic are covered through Latent Space only. All results are the vendors' own.*

The products let an agent search archived pages as of a past date, so a grader can score a forecast against what happened later. Parallel's Lookback costs $1 per 1,000 requests, and Parallel reports no confirmed leaks of later content in 22,455 test searches. Perplexity's Time Machine goes back 365 days at its usual $5 per 1,000 searches. In its forecasting experiment, about 90% of training groups gave no learning signal with live search, because every forecast found the answer, against about 25% with the cutoff. The trained model's held-out score rose from 0.77 to 0.80.

**Why it matters:** If you train or evaluate agents with web search on, the live web leaks answers. A date cutoff is becoming a standard part of the environment. The reported training gain is small so far.

Sources: [Latent Space](https://lspace.beehiiv.com/p/time-travel) · [Parallel for Model Labs](https://parallel.ai/blog/parallel-for-model-labs) · [Perplexity: Time Machine](https://www.perplexity.ai/hub/blog/freeze-the-web-with-perplexity-time-machine)

### Grok Build, the renamed Cursor, makes its cloud agents multiplayer: teammates can steer a running agent from Slack, Teams or a pull request
*Grounding: Primary (the product changelog, Dec 7; fetched; the page carries a banner saying Cursor is now Grok Build) plus the TLDR AI summary.*

Agents started from shared surfaces now run under a team-owned service account, so personal secrets and files are not attached to the agent's VM. The agent acts as whoever is steering it: it uses that person's auth, credits commits to them and bills usage to them. Only team members with repository access can view or steer it. Workflows that relied on personal secrets or skills need team-level configuration.

**Why it matters:** The identity model is the part to study. Shared agents need a service account by default and per-user authority at the moment of action.

Sources: [Changelog: multiplayer cloud agents](https://cursor.com/changelog/multiplayer-slack)

## Industry

### OpenAI, Microsoft, NVIDIA and Notion back 'interoperable context': portable skills, instructions and knowledge across AI tools
*Grounding: Primary (the interoperable-context.org letter, updated Dec 7; fetched) plus the TLDR AI and TLDR IT summaries. A statement of intent, with no specification or timeline.*

The letter says users should be able to carry knowledge bases, skills, instructions and documents between the AI tools they choose, and that conversation history and personalization can reasonably stay inside a platform. It names MCP, AGENTS.md, Agent Skills and Agent Plugins as existing standards. The four companies commit to extending those, writing new ones where none exist, and forming a working group.

**Why it matters:** If you maintain agent instructions and skills, keeping them in the named formats is the low-risk choice. Anthropic and Google are not listed.

Sources: [Interoperable context letter](https://interoperable-context.org/letter)
