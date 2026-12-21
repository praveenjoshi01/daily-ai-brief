# Daily AI Brief — 2026-12-21

Lead story marked. Grounding labels show source strength. Items are ranked highest first within each category.

**Inbox status:** It's Monday morning (UTC); no TLDR, Latent Space or Import AI edition had arrived for Dec 20–21 at run time. Read in full: AI by Aakash (Dec 20), AlphaSignal's Sunday deep dive on looped transformers (Dec 20) and Anthropic's Claude Code product email (Dec 20). SemiAnalysis (datacenters), Peter Yang's Claude Duet podcast and the Ollama Glimmer 1.5 notice were seen by subject line only. Primary pages were fetched for every item unless the grounding label says otherwise.

**Dropped: Skydive, quick write, Claude widgets, Gemini Titanium, Muse Video 2, Gemini Live Duplex, Claude Code voice mode and the Anthropic research blocks (covered in the last week); Lydia Hallie's Claude Code best-practices post (covered Dec 18); the "Don't pay Claude API rates" post (Dec 15, similar item covered Dec 9); OpenAI IPO and valuation reports, Perplexity and Irregular funding, DeepSeek Flash on OpenRouter (AI by Aakash only, not fetched); FermiSense's looped Gemma 4 retrofit (AlphaSignal only; a search found no primary source); LocalAI 5.3, llama.cpp MoE cache flag and trending voice-agent repos (aggregator only, off-niche).**

## Lead Story

### [LEAD] OpenAI's models wrote a kernel for Etched hardware they had never seen and reached 97% of an estimated roofline in 28 hours
*Grounding: Primary (OpenAI post, Dec 18; fetched) plus independent write-ups from Unite.AI, AlphaSignal and RuntimeWire (Dec 18; fetched). All numbers are OpenAI's; no outside benchmarks and no statement from Etched.*

Working from Etched's docs and measured feedback, the models wrote a Kimi-K3 Gated MLA kernel from scratch (cosine similarity above 0.999 vs reference). Starting from expert-tuned code they also raised Kimi-K3 2.8T prefill throughput 14.2% per chip in 30 hours, DeepSeek-V3.1 671B decode 27%, 49% and 116% at concurrency 1, 16 and 256, and Kimi KDA decode 21.25% at concurrency 8. The post doesn't name the models, say how the roofline was estimated, or give absolute throughput, compute cost or human hours.

**Why it matters:** The method is portable: a generator wrapped in a correctness gate and a measured target. Any agent task with a trusted reference and a known ceiling fits it. Read the 97% as relative to OpenAI's own estimate.

Sources: [OpenAI](https://openai.com/index/faster-inference-with-etched/) · [Unite.AI](https://www.unite.ai/openai-models-optimize-inference-on-unfamiliar-etched-hardware/) · [AlphaSignal](https://alphasignal.ai/news/openai-agents-write-etched-s-sohu-chip-to-97-peak-speed-in-28-hours) · [RuntimeWire](https://runtimewire.com/article/openai-says-its-models-built-an-etched-kernel-that-hit-97-of-its-estimated)

## Frontier Labs

### OpenAI posts a model-generated proof of the Birch–Swinnerton-Dyer rank conjecture, with a Lean formalization; no mathematician has verified it yet
*Grounding: Secondary: Unite.AI (fetched), describing OpenAI's GitHub release; also in AI by Aakash (inbox, Dec 20). OpenAI's repo was not fetched directly. Unverified claim.*

The release (committed Dec 20 UTC) is four manuscripts claiming the rank case of BSD for every elliptic curve over the rationals. Lean covers the rank identity and some companion results but not the higher symmetric-power extension. Per Unite.AI, the README says most results used ChatGPT Pro thinking compute, about three hours each across roughly 4,000 posed problems, and warns unformalized parts could have issues.

**Why it matters:** Formal verification is becoming the gate for AI-generated research, the same way tests gate AI-generated code. Watch what fraction of the claim Lean actually covers.

Sources: [Unite.AI](https://unite.ai/openai-releases-model-generated-proof-of-bsd-rank-conjecture/)

## Engineering & Tooling

### Claude Code: MCP servers can now ship skills, auto-compact moves to about 400K on 1M models, and a Stop hook with exit code 2 makes tests a hard gate
*Grounding: Primary (Claude Code docs, fetched; Anthropic product email, inbox Dec 20).*

With the MCP Skills extension, a server or claude.ai connector can deliver skills alongside its tools, called as server:skill (v2.1.331+, connectors v2.1.347+). They turn on by default for Team and Enterprise on Jan 21, 2027. MCP skills can't use allowed-tools or ! commands. Separately, auto-compact now triggers near 400K tokens (/autocompact 1m keeps the full window), and the email shows a Stop hook where exit code 2 sends Claude back to fix failing tests; exit code 1 just reports an error.

**Why it matters:** Procedures can now travel with the tool server rather than living in each repo. Review what a connector's skills do before the January default flips.

Sources: [Claude Code docs: MCP skills](https://code.claude.com/docs/en/mcp) · [Hooks guide](https://code.claude.com/docs/en/hooks-guide)

## Research

### Prime Intellect's INTELLECT-4: a 284B MoE (13B active) post-trained on DeepSeek-V4-Flash as a recursive language model with its own agent harness
*Grounding: Primary (Prime Intellect blog, Dec 18; fetched). Benchmarks are self-reported, taking the higher of published and own evals.*

The model is co-designed with Prime Agent, which writes Python in a persistent kernel, calls tools from code, hands subtasks to sub-agents and compacts its own context. RL ran 1,130 steps over 9.5 days on 456 B200s, with over 60,000 sandboxed rollouts at peak. DeepSWE pass@1 at max effort rose from 38.0% to 56.6% during RL; it leads on several agent benchmarks but trails Inkling 2 Small on DeepSWE 1.1 (58.0 vs 72.1). Weights and training stack are open; the page doesn't name a license.

**Why it matters:** Another open model trained inside its harness rather than adapted to one afterwards. If you run code-as-action agents, test it with Prime Agent, not a plain chat loop.

Sources: [Prime Intellect](https://primeintellect.ai/blog/intellect-4)

### NVIDIA Nemotron-Cascade-3: a 30B MoE (3B active) open coding model trained on about one million agentic environments
*Grounding: Primary (NVIDIA Research page, Dec 18; fetched). The page gives no benchmark numbers; technical report not yet released.*

Trained with Cascade RL plus multi-domain on-policy distillation over roughly one million environments and tasks spanning software engineering, terminal use, front-end coding, cybersecurity and 3D creation. NVIDIA describes best-in-class agentic coding and points to the Hugging Face card for results.

**Why it matters:** A 3B-active coding model is cheap enough for subagent and local use. Wait for the report or run your own evals before routing work to it.

Sources: [NVIDIA Research](https://research.nvidia.com/labs/nemotron/nemotron-cascade-3)

### Looped transformers for local AI: NVIDIA's Dory1.0-4B goes from 50.3% to 61.8% on SWE-bench Verified by running its middle layers four times
*Grounding: Inbox explainer (AlphaSignal Sunday deep dive by Ben Dickson, Dec 20) plus arXiv 2611.03998 (search result, not fetched). Scores are NVIDIA's own; reported layer counts differ between sources.*

Looped models reuse a shared block of middle layers several times per token, trading extra compute for less memory. Dory lets you pick 1, 2 or 4 loops at inference time; the paper claims 1.3–2.5x fewer generated tokens at four loops. Trade-offs: loops help coding and tool use but not factual recall, more reasoning happens in hidden state, and KV cache grows with loops unless you keep only the last one. vLLM, SGLang, Ollama and llama.cpp support looped execution, per AlphaSignal.

**Why it matters:** Loop count is a new inference-time knob, like reasoning effort but for depth. Expect less visible chain-of-thought to inspect when debugging agents.

Sources: [AlphaSignal](https://alphasignal.ai/) · [arXiv 2611.03998](https://arxiv.org/pdf/2611.03998)

## Industry & Policy

### Four states sue OpenAI, Anthropic, Google, Meta, SpaceX and four Chinese labs to halt frontier model development until an independent monitor approves
*Grounding: Secondary: ABC7 (fetched) plus consistent coverage in search results (Axios, WJLA, Fox Business). Court filing not fetched. A filing, not a ruling.*

The attorneys general of Rhode Island, Kentucky, New Hampshire and New Mexico filed in federal court in Rhode Island on Dec 16. They seek a preliminary injunction, third-party assessors with system access, public reporting of incidents and near misses, a ban on whistleblower-muzzling NDAs and at least 10% of compute for safety research. No fines. Defendants also include DeepSeek, Alibaba, Moonshot and Zhipu.

**Why it matters:** Nothing changes for API users yet. But incident and near-miss reporting is the kind of requirement that lands on agent logs first.

Sources: [ABC7](https://abc7news.com/story/ai-companies-sued-4-states-seeking-more-safety-measures-before-high-risk-technology-is-released/20168642/)

### FTC and DOJ: AI "reverse acquihires" (license the tech, hire the team) can require HSR premerger filings
*Grounding: Secondary: law-firm alerts and trade press via search (Foley, Squire Patton Boggs, Unite.AI, ITIF). Agency statement not fetched.*

A joint policy statement (Dec 17) treats a non-exclusive tech license paired with hiring key staff and releasing claims as an asset acquisition. Such deals must still clear the $133.9M size threshold, counting all consideration. The statement references an unreported deal involving a superintelligence company and supersedes inconsistent past staff advice, but says it isn't binding.

**Why it matters:** The license-and-hire route for buying AI labs gets slower. If you depend on a small model vendor, a deal now means a review period, not a surprise shutdown overnight.

Sources: [Foley](https://www.foley.com/?p=132179) · [Unite.AI](https://www.unite.ai/ftc-and-doj-set-merger-reporting-test-for-reverse-acquihires/)
