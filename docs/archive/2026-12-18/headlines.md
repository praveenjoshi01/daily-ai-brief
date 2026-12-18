# Daily AI Brief — 2026-12-18

Lead story marked. Grounding labels show source strength. Items are ranked highest first within each category.

**Inbox status:** Today's (Dec 18) TLDR editions had not arrived when this ran, so the scan used Dec 17 editions. Read in full: TLDR AI and TLDR Dev (Dec 17) and Latent Space's AINews (arrived Dec 18, covering Dec 16 to 17). Other Dec 17 editions (TLDR, TLDR IT, TLDR Data, Refactoring, Coding with Intelligence, Peter Yang, Luiza's Newsletter) were seen by subject line only. Primary pages were fetched for every item below.

**Dropped: Gemini Titanium (covered yesterday); Meta's Muse Video 2, Image 2, Realtime Voice and Muse Ember 1.1, Jev 1.16, SGLang-Omni, the end-to-end scaling laws post, Cloudflare's crawler research, Figma's agent in Slack, Claude for Microsoft 365 and Claude plugin sign-in (newsletter only, not fetched); from AINews, sourced to social posts: Perplexity's coding agent and Code Mode harness (Perplexity's own Code Mode post found by search, but the coding agent launch was not confirmed), Thinking Machines' Inkling Interaction, Salesforce Koa Decisions, EmbeddingGemma for biomedicine (search found no primary page), Google AI Studio Managed Agents, Cohere North Code, and the elliptic-curve result.**

## Lead Story

### [LEAD] Anthropic's Claude Conjectures: about 2.3 million agent leads, 270 published conjectures (about 0.012%), four with early lab support, and up to $100M in grants to test the rest
*Grounding: Primary (Anthropic's technical paper by Yoon, Kallenbach, Peng, Molina et al., Dec 17, full text read; the announcement page) plus Latent Space AINews (inbox, Dec 18) and TNW (Ana Maria Constantin, Dec 17; fetched). Models 4 and 7 are internal and unreleased. No independent scientist has critiqued the method in what I read.*

Over about 11 weeks, Claude agents read raw DNA (601 billion bases without tools or organism names), re-examined 127,994 protein clusters and compared 2.27 million protein structures. About 331,000 leads were flagged and reviewed by other agents, about 60,000 went to a forum, 17 scientists reviewed about 690, and 270 were curated. Lab tests support four, including FRIDGE, a new RNA-guided DNA-cutting enzyme family (4 of 24 orthologs cut at predicted sites). Top-rated leads per billion output tokens rose about tenfold after switching from Model 4 to Model 7, and about 50-fold across six models in controlled runs. With species names hidden, Model 7 restated a conjecture's central claim in 99.7% of attempts. Each grant is $120,000 cash plus $100,000 in Claude credits.

**Why it matters:** Agents make hypotheses cheap; the bottleneck moves to ranking and verification. The grader here scores impact if true, separately from likelihood, and that split is worth copying into any agent pipeline that produces more output than people can read.

Sources: [Anthropic paper](https://assets.claude.com/2f8597c2309bb90e3d0ff585508583bc4a045f3b.pdf) · [Announcement](https://www.anthropic.com/conjectures) · [Catalog](https://conjectures.claude.com/) · [TNW](https://thenextweb.com/news/anthropic-claude-conjectures-biology-100m-grants)

## Frontier Labs

### Mistral 5 Nano and Flash (preview): open-weight MoE models co-pretrained with NVIDIA, $0.21/$0.60 per million tokens for Flash, under a revenue-gated licence
*Grounding: Primary (Mistral's post, Dec 17; fetched) plus Latent Space AINews (inbox), which cites Artificial Analysis. Coding results are Mistral's internal evals.*

Nano is 95B total parameters with 7B active; Flash is 422B total with 24B active. Pretraining was joint with NVIDIA's Nemotron team through the Nemotron Coalition; Mistral did post-training. Mistral reports Artificial Analysis Intelligence Index scores of 40.4 (Flash) and 35.6 (Nano), and says Flash solves 77% of 200 held-out internal PRs, against 60% for Mistral Large 4. The licence is a modified MIT that requires a commercial agreement for model hosts and high-revenue companies.

**Why it matters:** A cheap open-weight option for agent sub-tasks, but read the licence before you self-host it as a service.

Sources: [Mistral](https://mistral.ai/news/mistral-5/)

### Gemini Live 1 and Gemini Live Duplex 1: Google's first full-duplex model listens, speaks and watches video at once
*Grounding: Primary (Google's post, Dec 16; fetched) plus TLDR AI and TLDR Dev (inbox, Dec 17). Benchmarks are as reported by Google.*

Duplex 1 ranks first on the Artificial Analysis Speech-to-Speech Index and scores 88.4% on Full-Duplex-Bench v1.5, per Google. Live 1 supports 70+ languages and reaches 88.0% task completion on Tau-Bench 3.0 Voice, up from 79.2%. Both are in Google AI Studio; Duplex 1 runs through the Live Interactions API over WebRTC or WebSocket with async tool calling.

**Why it matters:** Voice agents that can be interrupted mid-answer change how you design turn-taking and tool calls; test barge-in behaviour, not just accuracy.

Sources: [Google](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/)

### The Claude API gets a Rust SDK (public beta)
*Grounding: Primary (Claude changelog, Dec 16; fetched) plus TLDR Dev (inbox, Dec 17).*

Typed requests and responses, streaming, structured outputs, retries, pagination and OpenTelemetry tracing. It works with the Claude API, Amazon Bedrock, Google Cloud and Microsoft Foundry. Install with cargo add anthropic. Minor releases may break until 1.0.

**Why it matters:** Rust services can call Claude without a hand-rolled HTTP client, with tracing built in. Pin the version while it's in beta.

Sources: [Claude changelog](https://claude.com/changelog/rust-sdk-for-claude-api)

## Research

### Epoch AI: on 68 open Erdős problems, long runs and 32-agent swarms kept improving with budget; independent attempts plateaued
*Grounding: Primary (Epoch AI, Tom Adamczewski, Dec 16; fetched) plus TLDR AI (inbox, Dec 17). Each method ran once per problem; several comparisons are not statistically significant.*

The study spent about $4.5 million at API prices on GPT-6 Astra and GPT-6.2 Astra at up to 32 times the default $300 per problem. Each tenfold budget increase solved roughly as many extra problems as the last for long runs and swarms; independent attempts plateaued around $1,500 to $2,500 per problem. A 32-agent swarm solved 25% against 21% for one long run at equal budget. A single $300 attempt by the newer model (12%) beat the older model's best result at 32 times the budget (9%). Six problems with no published solution were solved and checked in Lean.

**Why it matters:** Again, a model upgrade beat a 32x budget. Spend on the newer model first, then on swarms over independent retries.

Sources: [Epoch AI](https://epoch.ai/publications/inference-scaling-research-mathematics)

### Hamel Husain and Antaripa Saha: "Lies, Damned Lies, and AI Benchmarks" catalogues grader and harness flaws across a dozen benchmarks
*Grounding: Primary (hamel.dev, Dec 17; fetched) plus TLDR AI (inbox, Dec 17). Many figures are third-party audits cited by the authors.*

Examples include a Terminal-Bench 4 audit in which 41 of 65 tasks graded rules the prompt never stated (fixing them moved one model from 62.8% to 89.2%), LiveMCPBench scores ranging 58% to 77% across 23 identical runs, and an OSWorld task where an agent that correctly reported an impossible task scored 0. The authors recommend an hour of reading traces before trusting a benchmark, reporting variance, and building your own task-specific evals.

**Why it matters:** A harness change can move a score more than a model change. Never pick a model on one third-party number.

Sources: [hamel.dev](https://hamel.dev/blog/posts/benchmarks/index.html)

## Engineering & Tooling

### "Rethinking Claude Code best practices": the advice has moved from the prompt to the setup
*Grounding: Primary (claude.dev, Lydia Hallie, Dec 16; fetched) plus TLDR AI (inbox, Dec 17). Figures are Anthropic's own.*

The post says to strip CLAUDE.md down to what Claude can't see in the code, move hard rules into deny rules, hooks or CI, use auto mode and the OS-level sandbox, write acceptance tests before code, and keep the agent that writes code separate from the one that approves it. It cites an August study in which about 14% of 1,053 testers caught a planted dangerous command, while auto mode blocked 89%.

**Why it matters:** The harness, not the prompt, is where reliability now comes from: checks that can fail, deny rules and separate reviewers.

Sources: [claude.dev](https://claude.dev/blog/rethinking-claude-code-best-practices/)

### Snyk's software factory: AI-signed PRs failed its dependency check 2.7% of the time against 1.7%, and an independent check brought reverts down
*Grounding: Primary (Snyk blog, Manoj Nair, Dec 16; fetched) plus TLDR Dev (inbox, Dec 17). Vendor post; sample size for these figures is not stated.*

With the independent check in the loop, reverts fell from 1.5 to 0.4 per 100 merged PRs, and AI-signed PRs had the same 30-day revert rate as the rest. CI volume rose about sixfold. The post's principle: the generator cannot be the validator.

**Why it matters:** Same lesson as today's lead, at the PR level: put a check outside the agent that wrote the code.

Sources: [Snyk](https://snyk.io/blog/building-snyk-software-factory-ai-agents)

### Hugging Face tokenizers v1.0: up to 50x faster, same token IDs in 99.99% of encodes, and a browser WebAssembly build
*Grounding: Primary (Hugging Face blog, Dec 16; fetched) plus TLDR AI (inbox, Dec 17).*

Speedups range from 4x to 51x across 14 languages on a single thread. Parity was checked on 3,611 tokenizers from the Hub's top 50,000 models; differences are mainly in rare scripts for BERT-style tokenizers. There is no training API yet, and transformers still uses 0.23 until missing features land. A tokenizers-wasm package is under 2 MB.

**Why it matters:** Free speed for preprocessing and serving, but run a parity check on your own tokenizer before you switch.

Sources: [Hugging Face](https://huggingface.co/blog/tokenizers-v1-release)

## Industry

### Cognition acquires Zellic and its autonomous security system V12
*Grounding: Primary (Cognition blog, Dec 16; fetched) plus TLDR AI (inbox, Dec 17). Deal terms not disclosed.*

V12 grew out of Zellic's DARPA AI Cyber Challenge work and will power Devin Security and Devin Red Teaming. Cognition says Zellic has disclosed vulnerabilities to 100+ organisations in six months.

**Why it matters:** Coding-agent vendors are adding security agents; expect review and red-team steps to ship inside the same tools that write the code.

Sources: [Cognition](https://cognition.com/blog/zellic-joining-cognition)
