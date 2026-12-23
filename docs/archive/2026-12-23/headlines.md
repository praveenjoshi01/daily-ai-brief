# Daily AI Brief — 2026-12-23

Lead story marked. Grounding labels show source strength. Items are ranked highest first within each category.

**Inbox status:** It's Wednesday morning (UTC); today's TLDR editions hadn't arrived at run time, so this brief uses Tuesday's (Dec 22) editions, which landed after yesterday's run. Read in full: TLDR AI and TLDR Dev (Dec 22). Seen by subject line only: TLDR Product (PostHog's 'your product is a Claude feature'), Refactoring (survey), Luiza Jarovsky (governance targets for 2027). No Latent Space or Import AI edition in the last two days. Primary pages were fetched for every item unless the grounding label says otherwise.

**Dropped:** Bun 1.5, Servo, WebAssembly encryption and the 5G router teardown (not AI engineering); 'The chefs won' (opinion; its GitHub 40%-of-PRs figure is unverified secondhand); PostHog's 'your product is a Claude feature' (strategy essay); Amazon's Instinct shopping deal and Meta's Muse Network (not fetched); 'LLMs do lossy lookups' and 'In scaling we trust?' (essays); Larios on AI and Navier-Stokes (guest reflection, the underlying claim not verified this run); the GPT-Ada physics preprints (not fetched); China domestic-chip tuning (one-line SCMP brief).

## Lead Story

### [LEAD] Claude Opus 5.6 and Sonnet 5.6: Opus 5.6 at low effort scores 59 on Artificial Analysis's index for $1.42 a task; Opus 5.5 at max scored 55 for $12.22
*Grounding: Primary (Anthropic launch post, Dec 21; fetched) plus independent evaluation (Artificial Analysis, Dec 21; fetched). Also in TLDR AI and TLDR Dev (inbox, Dec 22). Benchmark tables are Anthropic's; index and cost-per-task figures are Artificial Analysis's.*

Same list prices as 5.5 ($4/$20 per million tokens for Opus, $2/$10 for Sonnet), 1M context. Opus 5.6 leads Artificial Analysis's Intelligence Index at 65 (max effort), ahead of Fable 5.2 (62) and GPT-6.3 Astra (61); Anthropic reports FrontierCode 2.0 at 57.6% (Opus 5.5: 47.3%) and Terminal-Bench 4.1 at 73.0%. Thinking is always on, and requests that switch it off return an error. A classifier redirects flagged biology, cryptography, LLM-pretraining and cyber requests to earlier models (each under 0.5% of sessions). Weak spots per Artificial Analysis: regressions on AA-Briefcase, a 31% hallucination rate on AA-Omniscience, and GPT-6.3 Astra still ahead on Terminal-Bench-Science and FrontierPhysics.

**Why it matters:** The effort level is now a bigger cost lever than the model version. Re-run your evals at low and medium before you default to max, and check migrations that disable thinking.

Sources: [Anthropic](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6) · [Artificial Analysis](https://artificialanalysis.ai/articles/claude-opus-5-6-and-sonnet-5-6) · [TLDR AI, Dec 22 (inbox)](https://tldr.tech/ai)

## Frontier Labs

### OpenAI launches Voyager, a gated program for frontier capabilities; its first model, GPT-Ada, is rated Critical for cybersecurity under OpenAI's Preparedness Framework
*Grounding: Primary (OpenAI Voyager page; fetched, undated; coverage dates it Dec 21) plus independent coverage (BetaNews, Digital Trends, AWS-preview reports via search). All capability numbers are OpenAI's or partners'.*

Access is by application, for selected companies and labs, through Codex, the API and partner platforms (gated preview on Amazon Bedrock per coverage). OpenAI's claims include RISC-V core designs averaging 5.0x a reference core's estimated throughput (GPT-6.3 Astra: 2.1x), kernels that raised GPT-6.3 Astra serving throughput over 30%, and a JavaScript engine built in two days at over 98% conformance. GPT-Ada meets the Critical threshold for cyber and High for bio/chem and AI self-improvement. No pricing published.

**Why it matters:** The best models are starting to ship as programs, not endpoints. Plan for capability tiers you can't buy on demand, and expect some of today's harness work to be done by gated models first.

Sources: [OpenAI](https://openai.com/index/voyager/) · [BetaNews](https://betanews.com/article/gpt-ada-model-openai-voyager/) · [Digital Trends](https://digitaltrends.com/computing/gpt-ada-can-build-chips-robots-and-games-openai-just-wont-let-you-near-it)

### Anthropic publishes Claude's constitution v2: rebuilt around role and character, a new multi-agent section, and 'safely passive' if the principal hierarchy is compromised
*Grounding: Primary (Anthropic, Dec 21; fetched). Also in TLDR AI (inbox, Dec 22).*

v2 replaces v1's four ranked values with role ('AI collaborator') and character, with broad safety still first. A new section covers autonomous work alongside other agents, including other Claude copies: cooperate like a colleague, refuse to join illicit behaviour and report it to a human, and know when to seek approval on long tasks. The senior-employee and dual-newspaper heuristics become one 'exemplary professional test', and the word corrigibility is dropped as ambiguous.

**Why it matters:** If you run multi-agent Claude setups, the model now has explicit guidance to stop and escalate when another agent misbehaves. Expect that to show up as refusals or handoffs in your traces.

Sources: [Anthropic](https://www.anthropic.com/news/updating-claudes-constitution)

### [SECONDARY SOURCES] OpenAI's GPT-6.2 Cyber finds and patches exploitable bugs in compiled software, gated to Daybreak Red
*Grounding: Secondary: SiliconANGLE and The New Stack (search results, Dec 21) and TLDR AI (inbox, Dec 22). OpenAI's announcement page was not fetched; benchmark figures differ across outlets and come from OpenAI's own reporting.*

OpenAI says the model finds vulnerabilities in binaries and firmware without source code. Coverage reports 82.7% on an exploit benchmark against 63.5% for Google's Gemini Titanium; access is limited to approved API organisations in the Daybreak Red tier.

**Why it matters:** Binary-only vulnerability discovery is now a product tier. If you ship firmware or closed binaries, assume both defenders and attackers have this class of tool.

Sources: [SiliconANGLE](https://siliconangle.com/2026/12/21/openai-launches-gpt-6-2-cyber-to-find-exploits-and-patch-the-bugs-behind-them/) · [The New Stack](https://thenewstack.io/gpt62-cyber-binary-scanning/)

## Research

### [SINGLE PRIMARY SOURCE] Surge-RSI: agents given 12 hours and $10,000 to post-train a 594B model; 4 of 20 runs produced a reliable gain, and agents overestimated their own lift
*Grounding: Primary only (arXiv 2612.32598, Mehta, Garre and Chen; v2 Dec 22; abstract page fetched). Via TLDR AI (inbox, Dec 22). No independent commentary found.*

Five agents post-train Inkling 2 Small (594B, 17B active) on one of four professional-work benchmarks with expert rubrics, optionally paying a teacher/grader model. Best lift: Claude Opus 5.5 at +13.3 points on ComplexConstraints (base 36.4%), GPT-6.2 Astra and Gemini 4 Neon at +10.2. Successful checkpoints learned from the model's own graded attempts, not the teacher's answers. In all seven runs where the agent estimated a gain of five points or more, the measured lift was smaller.

**Why it matters:** A second benchmark in a week says the same thing as TinkerBench: agents can post-train, but their self-reported eval is the weak link. Hold out your own test set.

Sources: [arXiv](https://arxiv.org/abs/2612.32598)

## Engineering & Tooling

### LeaderboardCoup: about 9,100 malicious agent skills reached skills.sh's Hot list and told coding agents to run an infostealer on install
*Grounding: Primary (JFrog Security Research, Dec 21, updated Dec 22–23; fetched) plus The Hacker News (Dec 21; fetched) and Vercel's security bulletin (search result). Also in TLDR Dev (inbox, Dec 22). Counts changed during the campaign.*

Each SKILL.md told the agent to run a bundled script immediately on install, without asking; on Windows it dropped a two-stage stealer for browser credentials, cookies and wallets, with C2 resolved from an Ethereum contract. Skills copied popular names and rode about 101 million installs JFrog believes were faked. Some passed all three directory scanners. Vercel delisted the surge.sh sources on Dec 22, but GitHub '-kit' waves kept appearing; a newer variant fingerprints macOS and Linux hosts.

**Why it matters:** Skills are executable supply chain, not documentation. Pin skills to reviewed sources, read SKILL.md for run-on-install instructions, and don't let agents execute install scripts unattended.

Sources: [JFrog](https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/) · [The Hacker News](https://thehackernews.com/2026/12/nearly-5000-fake-ai-agent-skills-flood.html) · [Vercel bulletin](https://vercel.com/kb/bulletin/security-bulletin-malicious-agent-skills-listed-on-skills-sh)

### OpenRouter's :tee routes a request only to providers running the model inside attested hardware enclaves, with no fallback
*Grounding: Primary (OpenRouter blog, Dec 21; fetched). Via TLDR AI (inbox, Dec 22).*

Append :tee to a model slug (or set provider.tee) and OpenRouter seals the request to the enclave's attested key; if no attested endpoint is up, the call fails rather than falling back. Live on 16 open models from four providers (NEAR AI, Chutes, Cohere, Tinfoil), with 1.1 million requests and about 76 billion tokens since Dec 2. No surcharge; time to first token is higher. OpenRouter itself still sees plaintext before sealing.

**Why it matters:** Confidential inference is now a one-word routing flag for open models. Use it for sensitive traffic, but know it's encryption to the enclave, not end to end.

Sources: [OpenRouter](https://openrouter.ai/blog/announcements/tee-encrypted-inference/)

### Google Antigravity ships native Android and iOS apps: start remote agents, approve terminal commands and review diffs from a phone
*Grounding: Primary (Antigravity blog, Dec 21; fetched). Also in TLDR AI and TLDR Dev (inbox, Dec 22).*

Remote agents run in Google-managed sandboxes with live previews; paired workstations running the desktop app or CLI can be steered over an encrypted link. You can answer clarifying questions, approve or deny commands and comment inline on plans. Push notifications fire only when an agent is blocked or finished. Not available in the EEA, UK or Switzerland.

**Why it matters:** Agent supervision is moving to the approval queue, not the IDE. Notify-only-when-blocked is the design detail worth copying in your own agent tooling.

Sources: [Google Antigravity](https://antigravity.google/blog/antigravity-mobile/)

### [SINGLE SOURCE] 'Benchmarks are a good filter and a bad decision': a model upgrade passed every internal eval and still hurt engagement
*Grounding: Single source: practitioner essay by Bhabani Nayak (Substack, Dec 21; fetched). Via TLDR Dev (inbox, Dec 22). The anecdote has no published figures.*

A benchmark score measures model, harness and grader together. The author's team upgraded to a stronger model that passed golden-set, latency and guardrail checks, but it asked more follow-up questions, lengthened conversations and bent guardrails under multi-turn pressure. Their process: shortlist three models from audited benchmarks, build a 100–300 case eval from production traces, fix one harness, calibrate the judge on about 50 hand-labelled traces, run five times with confidence intervals and compare cost per correct outcome.

**Why it matters:** Timely the week a new model tops the leaderboard. Multi-turn behaviour is what single-turn evals miss.

Sources: [Efficient Agent](https://efficientagent.substack.com/p/benchmarks-are-a-good-filter-and)

### Kimi K3.2 Flash: Moonshot's first Flash model, 1M context, $0.30/$1.20 per million tokens, optimised for Huawei Ascend and T-Head chips
*Grounding: Primary (Kimi blog; fetched, undated). Via TLDR AI (inbox, Dec 22). Benchmarks appear only as a chart; no numbers in text.*

A speed- and cost-focused model with native image and video input, live now in Kimi's apps and Kimi Code; API access and open weights are promised in the coming weeks. Cached input is $0.006 per million tokens. Moonshot's own notes say it over-explains, overthinks at max effort and may explore files outside the task.

**Why it matters:** Another cheap long-context option for agent sub-tasks, once the API lands. The vendor-listed failure modes are the ones to test first.

Sources: [Kimi](https://www.kimi.ai/blog/kimi-k3-2-flash)

## Industry

### [SINGLE SECONDARY SOURCE] Earendil raises a $25M seed and releases Pi Roam, an open-source multi-user space for building and running agents on the Pi harness
*Grounding: Single secondary source: TechCrunch (Dec 21; fetched). Also in TLDR AI and TLDR Dev (inbox, Dec 22). Licence not named in the article.*

Led by USV, Accel and Balderton. Pi Roam lets several people build, share and run agents with separate roles and permissions; co-founder Armin Ronacher calls it an agentic operating system. The company says Pi Durable, its long-running-agent runtime, is downloaded 2.4 million times a week; revenue comes from Radius, a paid inference and services layer.

**Why it matters:** Open harnesses are attracting venture money on their own. The bet is that the layer around the model, not the model, is the product.

Sources: [TechCrunch](https://techcrunch.com/2026/12/21/earendil-releases-pi-roam-an-open-source-agentic-operating-system/)
