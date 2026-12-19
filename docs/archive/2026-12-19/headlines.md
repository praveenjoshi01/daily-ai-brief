# Daily AI Brief — 2026-12-19

Lead story marked. Grounding labels show source strength. Items are ranked highest first within each category.

**Inbox status:** It's Saturday; no new editions arrived on Dec 19, so the scan used Dec 18 editions. Read in full: TLDR AI and TLDR Dev (Dec 18). No Latent Space, Import AI or abinoda edition arrived in the last two days. Other Dec 18–19 editions (TLDR, TLDR IT, TLDR Founders, Aakash Gupta, Lenny's) were seen by subject line only. Primary pages were fetched for every item below.

**Dropped: Mistral 5 and Claude Conjectures (covered yesterday); the Grok roadmap item (social post only); Google's Gemini Helium and Antigravity menu (leak report only); Hermes Mobile, Stable Audio signature models, OpenCode's Rune desktop app, TypeScript 7.1, Go 1.28 and Cloudflare's crawler study (off-niche or not fetched); TLDR IT's Microsoft 365 Copilot seat numbers and Jira triage agent (subject line only, not fetched).**

## Lead Story

### [LEAD] Agent PRs needed a fix within 28 days at 13.7% vs 7.0% for humans; at the same size in the same repo, the gap is 1.1 points and not significant
*Grounding: Primary (Khare's study, Dec 17, full write-up read; public protocol and scripts on GitHub) plus TLDR AI and TLDR Dev (inbox, Dec 18) and two earlier independent arXiv preprints for context. Audit labels came from two AI raters with no human check. The author builds a related tool (agent-trace) and discloses it.*

Khare traced 84,589 PRs merged Sep 1 to Oct 26, 2026 in 200 public repos (66,767 agent, 17,822 human). The pooled gap is +6.7 points; within the same repo it's +3.5 (2.3 to 4.8); within the same repo and size band it's +1.1 (−0.2 to +2.4). 29% of agent PRs changed more than 500 lines vs 15% of human PRs, and 58% of agent bad merges were large. Passing CI was associated with 2.3 fewer points of bad merges; human review on agent PRs showed no measurable effect (−0.9, interval −3.8 to +2.1). 79% of fixes to agent bad merges were agent PRs. An earlier preprint by Takerngsaksiri et al. found a similar self-fix pattern (69.6%) and 1.62 times the odds of follow-up fixes for agent merges.

**Why it matters:** The gap mostly follows diff size, which your harness controls. Set a size budget of about 500 lines for agent PRs, require CI, and make fix commits name the PR they repair so you can measure it yourself.

Sources: [Khare study](https://siddhantkhare.com/writing/what-happens-after-an-agent-pull-request-merges) · [Protocol & scripts](https://github.com/Siddhant-K-code/agent-pr-studies) · [arXiv:2609.26847](https://arxiv.org/abs/2609.26847) · [arXiv:2609.17598](https://arxiv.org/abs/2609.17598)

## Frontier Labs

### Thinking Machines' Inkling Interaction: a real-time model that listens, watches and runs tool calls in parallel while it keeps talking
*Grounding: Primary (Thinking Machines post, Dec 17; fetched) plus TLDR AI (inbox, Dec 18). Benchmarks are company-reported.*

Part of the Inkling 2 family (about 410B total, 11.6B active parameters). Fork-based parallel decoding lets it run tool calls and backend sessions while listening and speaking; audio tokens were halved from 20Hz to 10Hz to cut cost. It scores 86.9 standalone and 87.4 with an Inkling 2 backend on the Artificial Analysis Speech-to-Speech Index, against 86.6 for Gemini 4 Live, with about 0.55s to first audio. A free US playground allows 15 six-minute sessions a day; the API is in preview with design partners.

**Why it matters:** Interactivity is moving into the model rather than the scaffolding around it. Known limits, such as waiting for the user to finish before calling tools, are exactly what a voice-agent harness has to handle today.

Sources: [Thinking Machines](https://thinkingmachines.ai/news/inkling-interaction/)

### Meta's Muse Realtime Voice: a speech-to-speech model that hands hard work to a text model or your own agent and keeps talking
*Grounding: Primary (Meta research post, Dec 17; fetched) plus TLDR AI (inbox, Dec 18). Cost figure is as reported by Artificial Analysis.*

Developers choose which queries get delegated and tune response timing after the user stops speaking. It scores 87 on the Artificial Analysis Speech-to-Speech Index at about $1.41 per hour of input audio. It offers 200+ preset voices and 70+ training languages, 11 extensively verified. Available through the Meta Model API and via LiveKit and Pipecat.

**Why it matters:** Delegation is now a model feature: the voice layer talks, your agent works. Price voice agents per hour of audio, not just per token.

Sources: [Meta](https://research.meta.ai/blog/muse-realtime-voice)

### Claude adds quick write (beta): dictate into almost any app from the desktop app, plus live translation and many more voice languages
*Grounding: Primary (Claude article, Dec 17; fetched) plus TLDR AI (inbox, Dec 18).*

Quick write works in the desktop app on Mac, Windows and Linux; it listens only while you hold the shortcut and doesn't work in terminals or password fields. Dictation grew from 23 to 60 languages and voice mode from 15 to 50. Voice mode can now run tasks, such as updating a spreadsheet, while you keep talking. Quick write is on Free, Pro, Max and Ultra plans, not yet Team or Enterprise.

**Why it matters:** Voice is becoming an input path for prompts, not a separate product. Note the terminal exclusion if you hoped to dictate into Claude Code.

Sources: [Claude](https://claude.com/resources/articles/talk-instead-of-type)

## Engineering & Tooling

### Perplexity for Engineering: one coding harness across laptops, remote servers and cloud, with any frontier model and writer/reviewer pairs
*Grounding: Primary (Perplexity blog, Dec 17; fetched) plus TLDR AI (inbox, Dec 18). Benchmarks and cost comparisons are company-reported.*

Tasks keep their history when you switch models, and two models can pair, one writing and one reviewing. Connected Devices import SSH configs so tasks run on the right machine, such as a GPU box. Perplexity reports 60.2 on the Artificial Analysis Coding Agent Index with Gemini 4 Carbon writing and Claude Opus 5.5 reviewing, above either model alone (55 and 58). On Terminal-Bench 4.1 it reports 56% at $3.04 per task vs 55% at $4.31 for Claude Code. Available for Pro and Max in the Mac app and CLI.

**Why it matters:** Another data point that the harness, not the model, sets the score: a writer/reviewer pair beat both models solo. Test the claim on your own tasks before switching.

Sources: [Perplexity](https://www.perplexity.ai/hub/blog/introducing-perplexity-for-engineering)

### Cognition's A/B test: Gemini 4 Neon beat Opus 5.5 on user experience in Devin despite similar coding benchmarks
*Grounding: Primary (Cognition blog, Dec 17; fetched) plus TLDR AI (inbox, Dec 18). Vendor's own test; total session count not stated.*

Cognition randomly routed a share of non-enterprise Devin sessions to Neon. Relative to Opus 5.5, scope-overreach complaints fell 22.1%, frustration 9.4% and completed tasks rose 4.8%. Opus ran local tests 28% more often and ran pre-commit hooks unprompted in 12 of 12 replay runs vs 3 for Neon, and was better at UI work. Cognition is moving those tasks to Neon and plans to pick the user-facing model in its Lead/Sidekick architecture by working style.

**Why it matters:** Benchmarks don't capture working style. If you route between models, measure frustration and scope creep, not just pass rates.

Sources: [Cognition](https://devin.ai/blog/neon-vs-opus)

### Whiteboard turns a pull request into an interactive diagram you can click through to the diff and the agent session behind it
*Grounding: Primary (product site; fetched) plus TLDR Dev (inbox, Dec 18). Single newsletter mention; no independent review found.*

Reviewers start from diagrams and video, then drill into semantic diffs that fold unchanged code, audit the agent sessions behind a PR, and sync comments with GitHub. Free for open source and teams under five; Team is free until January 31, then $20 per user per month.

**Why it matters:** A tool built for the problem in today's lead: agent PRs are too big to review line by line. Worth a trial on your largest diffs.

Sources: [Whiteboard](https://whiteboard.build/)

## Research

### Hugging Face's SmolSwarm: four fine-tuned 9B agents on a shared message board match 16 base agents with 4.8x fewer tokens
*Grounding: Primary (Hugging Face blog by Ben Allal, Tunstall, Beeching et al., Dec 17; fetched) plus TLDR AI (inbox, Dec 18).*

Qwen3.5-9B is fine-tuned on 4,119 filtered transcripts of its own successful teamwork. On AoPS Bench, four SmolSwarm-9B agents reach 76.0% with about 75,600 output tokens; 16 base agents reach 74.6% with about 360,000. Four collaborating agents beat token-matched serial reasoning, 76% to 65%. Training on solo solutions instead hurt team accuracy (69.8% to 60.6%). Model, data, code and a terminal extension are released.

**Why it matters:** Collaboration is a trainable skill, and the training data has to show real teamwork. An open recipe to copy if you run multi-agent setups on small models.

Sources: [Hugging Face](https://huggingface.co/blog/smolswarm)

### Mapping 72 AI evaluators: pre-release access is concentrated in US and UK firms, and almost none in societal-harm specialists
*Grounding: Primary (Hugging Face blog, Ghosh and Solaiman, Dec 17; fetched) plus TLDR AI (inbox, Dec 18).*

31 of 72 organisations had documented pre-release or embedded access; all six embedded evaluators worked with Anthropic, OpenAI or both. US and UK organisations hold 81% of access arrangements. 15 of 19 red-teaming and safeguards groups had access, against 1 of 16 focused on consumer safety, fairness or regional contexts. No academic group had access.

**Why it matters:** Who gets to test a model before launch shapes which risks get checked. Public benchmarks and open weights are still the main route for outside scrutiny.

Sources: [Hugging Face](https://huggingface.co/blog/mapping-evaluation-ecosystem)

### The shrinking half-life of an inference advantage: agents copy general serving optimisations in days, so edge moves to your own traffic
*Grounding: Primary (Wenyao Gao's essay, Dec 12; fetched) plus TLDR Dev (inbox, Dec 18). Opinion piece; the worked figures are the author's illustrations.*

Gao says an agent roughly doubled batch-size-1 decode speed on DeepSeek-V4.1-Flash in a day for a few hundred dollars, matching a path that took SGLang 54 days by hand. In the author's example, a 10% saving on a $100,000/day bill is worth about $600,000 with a two-month lead but $140,000 with a two-week lead. The argument: value shifts to optimisations tied to your own traffic, plus caching, routing and hardware choices.

**Why it matters:** If agents make generic speedups cheap to copy, the durable work is measuring your own workload and picking the right objective.

Sources: [Wenyao Gao](https://edwingao.com/posts/shrinking-half-life-of-an-inference-advantage)

## Industry

### Salesforce's Koa Decisions (preview) debuts at #1 on the Artificial Analysis Decision Index v2.1 with 81
*Grounding: Primary benchmark page (Artificial Analysis, Dec 17; fetched) plus TLDR AI (inbox, Dec 18). No Salesforce post fetched.*

Koa is a proprietary decision model with a 128k context, taking text, image and audio. It leads AA-Paperclip (87) and EvalSafe-O*NET-AA (94) but trails Gemini Decision 2 on AA-Omniscience-Decision (69 vs 79) and is about twice as slow per task (251 ms vs 123 ms). Free with rate limits through Salesforce's Agentforce Labs API.

**Why it matters:** Enterprise vendors are training narrow decision models for agent workflows. Compare latency, not just the index, before routing high-volume decisions.

Sources: [Artificial Analysis](https://artificialanalysis.ai/articles/salesforce-koa-decisions-preview)
