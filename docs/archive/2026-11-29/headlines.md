# Daily AI Brief — 2026-11-29

Lead story marked. Grounding labels show source strength. Items are ranked highest first within each category.

**Inbox status:** No new newsletter editions had arrived when this ran (Sunday). Read this run: AINews (Nov 28) in full, TLDR AI and TLDR Dev (Nov 27) for items not yet covered, and the DX newsletter (Nov 27). The lead paper and HyperHarness were read in full on alphaXiv.

**Dropped from today's list:** the Claude sabotage claims (covered yesterday, nothing new verified), Gemini 4 Neon eval posts and the Opus 5.6 and Sonnet 5.6 rumours (social posts only), GigaChat 4 and the Inkling 2 Mini LoRA releases (seen only in a Reddit recap), OCRia-1, Liquid d1.3-ultra, the SemiAnalysis hardware comparisons, the Air Force and SAP breach reports and the chip export stories (primary pages not fetched this run), a six-layer agent architecture thread (one social thread), the Forethought essay, Hermes Desktop, staff moves and the math-proof claims. The SemiAnalysis and Refactoring emails were not read.

## Lead Story

### [LEAD] Stanford, Berkeley and NVIDIA: at equal token budgets, agent teams beat independent agents only when the facts are split, and passing facts beats debating them, 0.959 to 0.688
*Grounding: Primary (arXiv 2611.32606v1, Nov 24, full text read on alphaXiv). Relayed by AINews (Nov 28) from a social post. No independent technical review found, so every figure is the authors' own. The code repo named in the paper was not checked.*

The paper grades a team against independent agents that spend the same tokens, at three levels: one agent, their majority vote, and the case where any one of them is right. On six benchmarks where every agent sees the whole task, re-implemented debate, blackboard and coordinator methods never beat the vote. On HiddenBench, where each of four agents holds part of the facts, a two-round debate scored 0.688 and forwarding the raw facts scored 0.959 for fewer tokens. Agents left to organise themselves gained 18 points and spent about two thirds of their tokens on coordination.

**Why it matters:** Before adding agents, ask what each one would know that the others don't. If the answer is nothing, sample and vote. If they hold different facts, pass the facts along and leave the conclusions out.

Sources: [arXiv 2611.32606: Recursive Collective Intelligence](https://arxiv.org/abs/2611.32606) · [AINews, Nov 28](https://news.smol.ai/)

## Frontier Labs

### Gemini team publishes a deep-research skill of about two dozen lines: 3 to 5 sub-questions, parallel subagents capped at 8 to 12 steps, primary sources only
*Grounding: Primary (the google-gemini/demolab README and the skill file, both fetched). The repo says it is not an officially supported Google product. The over-90% preference figure is the repo's own claim, with no method published. Relayed by AINews (Nov 28).*

The skill splits a broad topic into 3 to 5 non-overlapping sub-questions and gives each to a subagent with its own angle and a cap of 8 to 12 searches or tool steps. Subagents must check claims against primary sources and return partial findings when the budget runs out. A stalled subagent is cancelled. The README says judges preferred output with the skill more than 90% of the time across hundreds of blind tests on Gemini 4 models.

**Why it matters:** A short instruction file can carry a whole research workflow. The step cap and the cancel rule are worth copying into your own subagent prompts.

Sources: [GitHub: google-gemini/demolab](https://github.com/google-gemini/demolab)

### DeepSeek documents deferred tool loading: tool schemas are appended late so the cached prefix stays valid
*Grounding: Primary (DeepSeek API docs, fetched). The page carries no date. Relayed by AINews (Nov 28) from a social post.*

Tools can be declared up front and loaded later. A loaded tool's schema is appended after the existing history, so earlier cached input still matches and only the new part is billed as fresh input. The docs say it works only on deepseek-flash, through the Anthropic-style and Responses-style interfaces. On deepseek-v4-pro the setting is ignored and all tools load at the start. Chat Completions does not support it.

**Why it matters:** If your agent carries dozens of tool definitions, loading them on demand cuts input cost without breaking the cache. Check model support before you rely on it.

Sources: [DeepSeek API docs: tool calls](https://api-docs.deepseek.com/guides/tool_calls)

## Research

### HyperHarness: a trained generator writes each user's memory code in one pass, and matches long-context prompting with 90.32% fewer answer-time tokens
*Grounding: Primary (arXiv 2611.29062v1, Nov 21, from Notre Dame, UC Santa Barbara and Microsoft, full text read this run). Relayed by AINews (Nov 28). The token figure is one comparison, on MemoryCD with a 9B model. The authors report no component ablation.*

A shared generator reads a user's history and prompts a frozen LLM to write Python retrieval and answer-guidance code for that user, checked in a sandbox. An LLM optimiser edits the generator for up to ten rounds from task scores and traces, with no weight updates. It had the top score in seven of nine benchmark and model settings against eight baselines. On MemoryCD it used 3,147 tokens per query against 32,512 for long-context prompting at the same task score.

**Why it matters:** Per-user memory can be compiled into code once and then run cheaply. The gain here is in the harness, with the model left frozen.

Sources: [arXiv 2611.29062: HyperHarness](https://arxiv.org/abs/2611.29062)

### Shiwei Liu on looped transformers: reusing the same layers adds depth without new parameters, and the hard part is making the extra passes count
*Grounding: Primary (the author's blog essay, Nov 26, fetched), linked by TLDR AI (Nov 27). It summarises papers the author worked on. The papers themselves were not checked this run.*

The essay starts from pruning results showing that deep layers compress more easily than early ones, and reads that as wasted depth. It reports that LOOM, a 700M mixture-of-experts model run for five loops, cut validation perplexity from 18.36 to 16.54 at about 7% more compute. On Sudoku-Extreme, InfiLoop reached 90.9% at 1,872 executed layers, where an earlier recursive model fell to 58.1%. The author says the results hold only for the settings tested.

**Why it matters:** Looped designs are showing up in open-weights releases. This is a readable map of why, written by someone in the field, with the limits stated.

Sources: [Shiwei Liu: From model compression to looped transformers](https://shiweiliuiiiiiii.github.io/blog/2026/from-model-compression-to-looped-transformers/)

## Engineering & Tooling

### [SINGLE SOURCE] A developer's main Claude Code session manages 84 worker agents and makes 2% of its tool calls as file edits
*Grounding: Single source (blog post by Juraj Blahunka, Nov 26, fetched), linked by TLDR Dev (Nov 27). A self-report on one iOS app. The post does not say how the counts were taken, and the before and after shipping counts may not measure the same thing.*

The main session plans, briefs agents that each work in their own git worktree, and checks the results. It does not accept a report that work is done. It checks commits, tests, a simulator recording and a Release build before merging. Over five days it started 84 agents and made 2,057 tool calls, 44 of them file edits. The author reports 37 TestFlight builds in those five days against 9 shipments in the five before. The manager skill is a 129-line Markdown file, and most of its rules came from failures.

**Why it matters:** The useful part is the list of checks. Have the coordinating session verify proof of work itself, and write each failure back into the instructions.

Sources: [Juraj Blahunka: My main Claude Code session writes almost no code](https://jurajb.dev/main-session-manager/)

### Kevin Åberg Kultalahti: agent orchestrators all ship worktrees, a terminal and a diff viewer, and leave review and integration to you
*Grounding: Primary for the argument (blog post, Nov 26, fetched) and for the AWS project (awslabs/cli-agent-orchestrator README, fetched). Both linked by TLDR Dev (Nov 27). An opinion piece with no measurements.*

The post argues that starting parallel agents is the easy part, and that the work is reviewing and merging several code streams. It adds that git worktrees separate files but not ports or databases. Its suggestions, offered as untested ideas, include a sandbox per task with its own database state and alerts only when checks pass or an agent is stuck. AWS Labs' CLI Agent Orchestrator, in the same newsletter, runs 13 agent CLIs in tmux sessions under a supervisor agent.

**Why it matters:** When you compare orchestrators, look at how each one helps you verify and merge. Running five agents at once is no longer the hard part.

Sources: [Kevin Åberg Kultalahti: Why is every agent orchestrator the exact same app?](https://kevinak.se/blog/3602153a-3f9c-4ce0-8a4b-fc8e0abceb4f) · [GitHub: awslabs/cli-agent-orchestrator](https://github.com/awslabs/cli-agent-orchestrator)

### Roberto Pieraccini's 'The AI Illusion': a speech-recognition veteran lists five places where agent claims run ahead of the evidence
*Grounding: Primary (essay by Roberto Pieraccini, Nov 26, fetched), linked by TLDR Dev (Nov 27). An opinion essay. Its own travel-planning experiment is described without models, budgets or scores, and the statistics it cites from other studies were not checked this run.*

Pieraccini covers autonomy, measurement, knowledge, coding and the market. He says agentic AI has no shared metric like the word error rate that speech recognition had. He asks for comparisons against a strong single agent at equal compute, held-out tests and repeated runs. He reports that in his own travel-planning test a single agent matched several multi-agent setups at equal compute, and says the details will follow.

**Why it matters:** His checklist is cheap to adopt: equal-compute baseline, held-out data, repeated runs. Use code for any step that has clear rules.

Sources: [Roberto Pieraccini: The AI Illusion](https://voiceinthemachine.com/2026/11/26/the-ai-illusion/)

## Industry

### [SINGLE SOURCE] DX podcast with Snowflake: weekly time saved with AI doubled to six hours, and the share of time on new work has not moved
*Grounding: Single source (the DX newsletter email of Nov 27, read in the inbox). These are the newsletter's own takeaways. The podcast was not listened to, and the DX research behind the six-hour figure was not checked.*

The newsletter says DX's research shows weekly time savings rising from three hours to six while the share of time on new work stays flat. Snowflake's Nathan Hunt describes the bottleneck moving from writing code to reviewing it. Snowflake saw pull request volume rise about 20% in one month and is planning for 10 to 30 times more. It is testing risk classifiers that let low-risk changes skip human review.

**Why it matters:** Time saved does not turn into output if review capacity stays the same. Measure review queue time next to coding time.

Sources: [DX newsletter: Engineering Enablement](https://newsletter.getdx.com/p/where-does-the-time-gained-from-using)

### Andrew Trask on measuring recursive self-improvement: track how many training tokens a method needs, and have some researchers work without AI
*Grounding: Primary (Substack essay by Andrew Trask, Nov 27, fetched), linked by TLDR AI (Nov 27). An opinion piece written in a personal capacity. It proposes measurements and reports none.*

Trask responds to Dean Ball's proposal that labs report how compute is allocated and how much merged code no human reviewed. He argues neither shows that a training method got better. He proposes sample complexity: the tokens a method needs to reach a fixed score below the frontier, which can be measured without building a stronger model. To attribute gains to AI, he suggests a random 1% to 10% of researchers work without AI tools for two weeks at a time. He admits this is costly.

**Why it matters:** The policy debate is moving toward numbers labs could be asked to report. Sample complexity is one you can already measure on your own training runs.

Sources: [Andrew Trask: Measuring RSI](https://andrewtrask.substack.com/p/measuring-rsi)
