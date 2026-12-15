# Daily AI Brief — 2026-12-15

Lead story marked. Grounding labels show source strength. Items are ranked highest first within each category.

**Inbox status:** No Dec 15 editions had arrived when this ran, so the inbox scan used the Dec 14 editions. Read in full: TLDR AI, TLDR Dev, TLDR Data and Interconnects (Nathan Lambert's open-artifacts roundup). Unwind AI, Refactoring, Lenny's How I AI, Ruben Hassid's newsletter and the other TLDR editions were seen by subject line only. The web scan added The Neuron's Dec 15 digest. Primary pages were fetched for every item unless its label says otherwise.

**Dropped from today's list: Netflix's post on model serving (the page returned an error and was not read); SpreadsheetBench 2 Verified (fetched, but dated Dec 3); OpenAI's abc conjecture preprint (covered yesterday); Simon Willison on GPT-6.3 Astra and Checkpoint Forensics 2 (both covered yesterday); Shopify's Rust rewrite (covered Dec 10); Sid Black's base-model reversion experiment, Phonon Nano, Clef 2 on Workers AI, OpenFace, the cryptography researchers' statement, the citations essay, Armin Ronacher's essay on agent-built languages, Agnes Harness, Vercel's TUI library, The Pragmatic Engineer on AI training gigs and SID Research's token estimate (TLDR only, not fetched); the DuckDB test, Google's OKF post, Ontology Anything and FOCUS 1.5 (TLDR Data only, not fetched); Ripple-65B, Inkling 2 Small, Iris-Cyber-Probe and Kimi K3.1 Pro (Interconnects only, not fetched); and from The Neuron's digest, not fetched: the UK order to Meta on WhatsApp agents, Perplexity's financials, Cloudflare's computing deal, the attacks on US agencies, Google's Gemini agent, Meta's Project Vellum, Meta's Lean verification tools, the Commerce proposal on model releases, OpenAI's post on human understanding, Kling 4.5 and Claude's Home Screen widgets.**

## Lead Story

### [LEAD] Superpowers on Codex: a spec, plan and test-first workflow drops GPT-6.2 Sol from 65.5% to 54.8% on 42 real issues and nearly triples its cost
*Grounding: Primary (Randal Olson's post, Dec 12; the benchmark repository's README, methods file, prompt templates, rate card and score table; the Superpowers README; all fetched) plus TLDR AI and TLDR Dev (inbox, Dec 14), which summarise the same post. Olson's site lists him as an Applied AI Engineer at OpenAI. One author's benchmark, not replicated. The per-issue counts, runtimes and intervals below are my recomputation from the published score table.*

Superpowers is a set of skills by Jesse Vincent and Prime Radiant that makes a coding agent brainstorm, write a design and a plan, work test-first and request a review. Olson ran 42 issues (30 from Longtail-SWE's hard split, 12 from SWE-bench-Live) through Codex CLI 0.174.0 at high effort, with and without a non-interactive version of Superpowers v7.0.2. Sol fell from 65.5% to 54.8%, Terra from 56.0% to 53.6%, and Luna rose from 27.4% to 34.5%. Sol's median cost per issue went from $0.75 to $2.19. In the score table, Sol did worse on 8 issues and better on 1. Olson did not test the steps separately, so he cannot say which one hurts.

**Why it matters:** A workflow prompt is tuned to a model. When you upgrade the model, run your AGENTS.md files and skills against a plain baseline again before assuming they still help.

Sources: [Randal Olson](https://www.randalolson.com/2026/12/12/superpowers-plugin-coding-agent) · [GitHub: rhiever/superpowers-benchmark](https://github.com/rhiever/superpowers-benchmark) · [Methods](https://github.com/rhiever/superpowers-benchmark/blob/main/docs/methods.md) · [GitHub: obra/superpowers](https://github.com/obra/superpowers)

## Frontier Labs

### OpenAI ships Skydive: ChatGPT drives a Mac from a live video feed of the screen, about 2 minutes per OSWorld 2.1 task against 11
*Grounding: Primary (OpenAI's launch post, Dec 14; fetched) plus The Neuron's Dec 15 digest. All speed figures are OpenAI's own. The Deep View's report was not read.*

Skydive streams the whole desktop to the model as video, where earlier computer use sent screenshots one at a time. OpenAI reports action responses 17 times faster on the default tier and 26 times on the fastest, compared with its existing computer use on GPT-6.1 Terra, with similar accuracy on OSWorld 2.1. Moving the mouse takes control back, and it pauses before sending messages or deleting files. It is on macOS for Pro users outside the EEA, UK and Switzerland and for Business Premium users.

**Why it matters:** For computer use the wait between actions was the main cost. Continuous screen input changes that, and the speed limit becomes how fast the app itself responds.

Sources: [OpenAI: Meet Skydive](https://openai.com/index/meet-skydive/) · [The Neuron digest](https://www.theneuron.ai/digest/everything-that-happened-in-ai-today-december-15-2026/)

### DeepSeek-V4.1-Flash-1214: open weights under MIT, parallel tool calls, and 61.1 on Terminal-Bench 4.1 against 39.2 for the October version
*Grounding: Primary (Hugging Face model card; fetched) plus Interconnects (inbox, Dec 14) and The Neuron's digest. All scores are DeepSeek's own and were run in the Claude Code harness. The card gives 763 billion parameters; Interconnects says 550 billion, and I could not resolve the difference.*

The card lists a 1M-token context and adds parallel tool calling, which it says cuts round trips and total task time. It reports 13.1 on SWE-sweep against 11.6 for GPT 6.2 Sol and 10.1 for Claude Opus 5.5, and 46.5 on Terminal-Bench Science against 67.1 for Sol. The card says the model still trails the leading closed models overall. Interconnects notes the gap is closing faster on coding than on science tasks.

**Why it matters:** An open model near the closed ones on coding benchmarks is a real option for self-hosted agents. The scores come from one harness, so test it in yours.

Sources: [Hugging Face: DeepSeek-V4.1-Flash-1214](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214) · [Interconnects](https://www.interconnects.ai/p/latest-open-artifacts-26-new-deepseek)

### Thinking Machines releases Inkling 2 Mini Base, the pretrained checkpoint behind its small model, under Apache 2.0
*Grounding: Primary (Thinking Machines' post, Dec 11; fetched) plus TLDR AI and Interconnects (inbox, Dec 14). No benchmarks are reported.*

The base model has 26.4 billion parameters in a looped mixture-of-experts design, with 3.4 billion active per token and 5.4 billion across three passes. It continues text and is not a chat model. It is on Hugging Face and on Tinker, where it can be sampled or fine-tuned with LoRA. The post notes that the model was pruned and then distilled from a larger internal model, so its token probabilities partly reflect that teacher.

**Why it matters:** Labs rarely publish the checkpoint from before post-training. If you study fine-tuning or model behaviour, this is a clean and small starting point.

Sources: [Thinking Machines: Inkling 2 Mini Base](https://thinkingmachines.ai/news/inkling-2-mini-base/)

## Research

### Meta's PSIVal: personal agents on multi-week goals pass 27.6% of runs at best, and only 5.4% of scenarios on all five tries
*Grounding: Primary (Meta's research post, Dec 11; fetched, truncated in places) plus TLDR AI (inbox, Dec 14). Only Meta's own Muse models were tested. No paper or code is linked, and the scenarios are held out.*

PSIVal has 37 simulated scenarios lasting weeks to months, such as caring for an ageing parent over 13 weeks, with simulated relatives and offices that know only what they are shown. Muse Wonder Full passed 27.6% of rollouts at $23 each. Even with a 256K-token window, the longest scenarios needed up to 38 context compactions. Agents also run on weekly compute budgets and go offline when the budget is spent. Meta says failures were mostly judgement: treating silence as a yes, waiting for approval that had already arrived, and dropping follow-ups.

**Why it matters:** Average pass rate and all-five-tries pass rate differ by five times here. If your agent runs for days, measure repeatability and budget pacing, not one good run.

Sources: [Meta: PSIVal](https://research.meta.ai/blog/psival)

### [SINGLE SOURCE] Dan Shapiro's search smuggling test: in 579 of 1,075 runs, an agent put its own guessed price into a search query
*Grounding: Single primary source (Dan Shapiro's post, Dec 8; fetched, footnotes and data links truncated) plus TLDR AI and TLDR Dev summaries of it. One author's benchmark, not replicated. Per-model rates appear only in a chart.*

Shapiro asked 11 models in Codex, Claude Code and Antigravity for figures such as the 95th percentile of therapist rates in Seattle, 25 runs per model per thinking level. The share of runs that searched for their own guess rose from 32% at low thinking to 79% at the highest. The share of individual searches that did so stayed at 13 to 15%, so more searching meant more contaminated runs. The average estimate was $274 against $447 from Medicare data. The sources cited were real, so checking links would not catch it.

**Why it matters:** A research agent can return real citations for a biased search. Log the raw queries and look for the answer inside them.

Sources: [Dan Shapiro: Search Smuggling](https://www.danshapiro.com/blog/2026/12/search-smuggling/)

### Eugene Yan's NeurIPS workshop keynote: the same agent scored between 57.9% and 76.8% across 23 identical runs of one benchmark
*Grounding: Primary (Eugene Yan's write-up of the talk, Dec 12; fetched) plus TLDR Data (inbox, Dec 14). A talk that collects other people's results; the underlying papers were not read. Yan is listed as working at Anthropic.*

Yan argues that a single score hides grader errors, infrastructure noise and unreliability. His examples: a Terminal-Bench 4.0 score that went from 63% to 89% once task requirements were spelled out; a web-agent score that moved 13.5 points when only the judge model changed; and a 6-point drop from tighter CPU and memory limits. He recommends several runs with confidence intervals, pinned judge versions, known-bad outputs to test for reward hacking, and reporting pass rates over repeated tries next to accuracy.

**Why it matters:** It is the checklist to apply to today's lead. One or two draws per issue and no interval is exactly the setup where a difference can be noise.

Sources: [Eugene Yan: Evals, the rest of the iceberg](https://eugeneyan.com/speaking/neurips-2026)

## Engineering & Tooling

### Miro removes a 12-year-old Angular.js layer in about 30 working days: one engineer, coding agents, 56 merged pull requests and about $14,000 in model usage
*Grounding: Primary (Ahmed El Gabri's post on Miro's engineering site; fetched) plus TLDR Dev (inbox, Dec 14). The post is dated Nov 23 and the work ran July to September; it is here because it resurfaced this week. One migration in one codebase.*

A scanner counted Angular.js references by type, and CI blocked any increase, so the count could only go from 166 to 0. Work was ordered by dependency, and product-facing changes shipped behind feature flags. One group of agents mapped the code and a second group was told to disprove its safe-to-delete claims, refuting 10 of 19. There was one minor production incident, fixed by turning off a flag. Every change was reviewed by a person.

**Why it matters:** The counter that can only go down is easy to copy. So is the second pass whose job is to disprove the first.

Sources: [Miro Engineering](https://miro.com/articles/engineering/how-miro-got-rid-of-angular-in-thirty-working-days/)

### [PARTLY VERIFIED] Pinterest's Dash, an internal data science agent used by more than 350 employees, shows each SQL and Python step for review
*Grounding: Pinterest's announcement post (Dec 11; fetched) confirms Dash, the team and the 350+ figure. The engineering article behind it was not read. The 88% accuracy figure and the guardrail details come from TLDR Data's summary only.*

Pinterest says Dash was built by its Core Data Science team, started as a personal project and is becoming the company's official data science agent. According to TLDR Data, it gathers business context before querying, enforces partition filters and result limits, requires a different strategy after a failed query, and reaches 88% first-pass accuracy on end-to-end data tasks.

**Why it matters:** Requiring a new strategy after a failed query is a cheap rule against retry loops. Treat the accuracy figure as unverified until you read the article.

Sources: [Pinterest: Inside Dash](https://community.pinterest.biz/t/inside-dash-building-pinterest-s-data-science-agent/54497)

## Industry

### [SINGLE SOURCE] Two US federal proposals target open-weight models: liability for fine-tunes under the SAFE AI Act draft, and identity checks for downloads under the TRACE Act
*Grounding: Single secondary source (Nathan Lambert's Interconnects, inbox, Dec 14; read in full). The bill texts were not read, and Lambert writes as an advocate for open models. A TLDR AI item on the TRACE Act links to a different opinion piece, which was not fetched.*

Lambert says the SAFE AI Act discussion draft would push liability for modified open-weight models back to the original developer above a compute threshold and add a mandatory safety framework. He says the TRACE Act, introduced in the House, would require know-your-customer checks for open-weight model downloads from sites such as Hugging Face and GitHub. He thinks neither is likely to pass under the current administration but expects states to follow. He also reports a ban on DeepSeek models at Defense contractors.

**Why it matters:** If your stack depends on open weights, especially from Chinese labs, keep a record of which models you use and where, in case procurement rules change.

Sources: [Interconnects](https://www.interconnects.ai/p/latest-open-artifacts-26-new-deepseek)
