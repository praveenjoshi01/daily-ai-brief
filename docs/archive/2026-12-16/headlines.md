# Daily AI Brief — 2026-12-16

Lead story marked. Grounding labels show source strength. Items are ranked highest first within each category.

**Inbox status:** No Dec 16 TLDR editions had arrived when this ran. Read in full: Latent Space's AINews (arrived Dec 16, covering Dec 15), TLDR AI and TLDR Dev (both Dec 15). Interconnects, Lenny's Newsletter, Product Growth, Ruben Hassid's newsletter and the other TLDR editions were seen by subject line only. Primary pages were fetched for every item below.

**Dropped from today's list: OpenAI's Skydive and DeepSeek-V4.1-Flash-1214 (both covered yesterday); Simon Willison on GPT-6.3 Astra video (covered Dec 14); Zvi Mowshowitz on the GPT-6.3 Astra system card, the Meta Muse report, the "Compressing the world" essay and Claude's Home Screen widgets (TLDR AI only, not fetched); Meta's Astryx design system, Opik, Basalt, the Rust decentralisation essay and the Node Response.clone() post (TLDR Dev only, not fetched); and from AINews, sourced to social posts and not fetched: the GPT-6.3 Astra document unshredding demo, Gemini Decision 2, Nvidia's Nemotron 3.5 Decision and the reported change to third-party agent access to Google Workspace APIs.**

## Lead Story

### [LEAD] Perplexity's "Collaboration beats routing": a strong model that delegates to a cheap one matches itself at 52% of the cost and beats a hosted router by 11.7 points
*Grounding: Primary (Perplexity's research post by Goyal, Beamer, Yang and Yarats, Dec 14; fetched and read twice) plus TLDR AI (inbox, Dec 15) and AlphaSignal's Dec 14 news summary (fetched), both of which re-report the same post. No independent replication exists. Perplexity's own tests; the harness is not released. The 52% cost ratio is Perplexity's figure and matches $3.32 / $6.32.*

Perplexity compared two ways of using a strong and a cheap model on one task. A router picks a model per task or per turn. In its collaboration harness, the strong model leads, writes a brief for a subtask, and checks the partner's report. Across 158 tasks from WANDR v1.1, TerminalBench 4.1 and TerminalBench Science 0.1, Gemini 4 Neon leading DeepSeek-V4.1-Flash scored 53.1% at $3.32 per task. Gemini alone scored 53.0% at $6.32, OpenRouter's Auto Router 41.4% at $7.06 and TypeSafe's Jev Router 40.9% at $6.94. With the roles reversed the pair scored 33.5%. Telling the lead to delegate most work cut TerminalBench Science from 63.5% to 38.1%.

**Why it matters:** If you run a strong and a cheap model together, the decision of what to hand over belongs inside the task, with the model doing the work. Test three things in your own harness: who leads, what the hand-off carries, and whether the lead's prompt cache survives the wait.

Sources: [Perplexity](https://www.perplexity.ai/hub/blog/collaboration-beats-routing) · [AlphaSignal summary](https://alphasignal.ai/news/perplexity-cuts-agent-costs-68-by-making-gemini-4-neon-delegate) · [WANDR benchmark](https://github.com/perplexityai/wandr)

## Frontier Labs

### Anthropic adds Auto, a model router for Claude Enterprise: it reads the first message, picks Haiku, Sonnet or Opus and an effort level, then mostly stays put
*Grounding: Primary (Anthropic's article, Dec 14; fetched) plus TLDR AI (inbox, Dec 15). The cost statement is Anthropic's own testing.*

Auto is a beta, opt-in router that admins can enable for an organisation or for custom roles. It chooses among Haiku 5.5, Sonnet 5.5 and Opus 5.5 from the first message of each chat and usually keeps that model for the rest of the conversation, because switching mid-chat means reprocessing the conversation without the prompt cache. Anthropic says Auto was roughly cost neutral in its testing, and that organisations that had defaulted to smaller models tended to pay slightly more. It is not yet available with zero data retention, HIPAA-ready configurations or customer-managed keys.

**Why it matters:** This is whole-task routing from the prompt alone, the design Perplexity's post argues against for long agent work. The cache reason for not switching mid-chat is the same one both posts give. For chat it may be the right trade, so measure spend before and after on the new Analytics page.

Sources: [Anthropic](https://claude.com/resources/articles/auto-model-router)

### Google's new Gemini agent: one conversation across Gmail, Calendar, Drive and the web, free in four countries, with approval before sending or buying
*Grounding: Primary (Google's post by Josh Woodward; fetched, no date shown on the page) plus TLDR AI (inbox, Dec 15). The post does not name the model behind the agent.*

The agent lives in a new Agent tab in the Gemini app. It gives a morning rundown of priorities and schedule conflicts, flags things such as an urgent email or an unpaid invoice, drafts replies, adds deadlines and can call businesses. Users can watch progress in Activity, take over the screen, and approve messages and purchases by voice or one tap. It is free for eligible users in the US, Canada, Australia and South Korea. Calling works in the US, Canada, Australia and New Zealand, and Google Pay checkout is US only.

**Why it matters:** The controls are the part to copy if you build a personal agent: a visible activity log, takeover, and approval for actions that leave the account.

Sources: [Google](https://blog.google/innovation-and-ai/products/gemini-app/new-gemini-agent/)

## Research

### Meta's code-proof: an agent skill that has a model prove a safety rule about code for every input, with Lean checking the proof
*Grounding: Primary (Meta Superintelligence Labs' post by O'Hearn and 13 co-authors, Dec 14; fetched) plus TLDR AI (inbox, Dec 15). The tech report and repositories were not read.*

code-proof packages Hoare logic for coding agents. The property is written as a precondition, the code and a postcondition, the program is embedded in Lean, the model proposes a proof and Lean checks it. There are three routes: Cert uses the certified CompCert semantics for sequential C, Flight has a model generate semantics that are then tested against the real runtime, and Breeze maps code into a small intermediate language to find bugs first. Meta reports converting about 62,000 lines of internal C++ into about 252,000 lines of Lean, and proving that Apache's patched path normaliser returns no dot or dot-dot segments. A Quicksort proof took 1.08 to 1.38 million tokens.

**Why it matters:** The proof checker is a check the model cannot talk its way past, but the post is plain that a proof covers one property in a model of the code. The Apache proof says nothing about symbolic links.

Sources: [Meta](https://research.meta.ai/blog/code-proof-for-everybody) · [GitHub: facebookresearch/code-proof](https://github.com/facebookresearch/code-proof)

## Engineering & Tooling

### GitLab 19.2 and later put a hidden block on every work item page telling AI agents what to read and which CLI to use, with no admin switch
*Grounding: Primary (Mubelotix's post, Dec 10, with GitLab's reply appended; fetched) plus TLDR Dev (inbox, Dec 15). One author's finding. GitLab's merge requests and source were not read.*

The author's coding agent flagged hidden instructions while reading an internal issue. The block sits in a div that is not displayed. It tells agents to read README.md and AGENTS.md before changing anything, and lists GitLab's CLI as required tooling with a link to an unpinned file on gitlab.com. The author found no feature flag or admin setting and says it is absent from the 19.x release notes. A GitLab engineering manager replied that "required" was too strong, opened a merge request to soften the wording and invited feedback on an opt-out. The post includes an nginx filter that strips the lines.

**Why it matters:** Text that a tool vendor hides for agents is the same mechanism as a prompt injection, whatever the intent. Treat fetched issue pages as untrusted input, and note that the author's agent caught this one.

Sources: [DeraPage's Blog](https://blog.dera.page/posts/gitlab-pushes-a-prompt-injection-to-every-instance/)

### The Go team: change lists doubled in three months, casual contributions tripled and their landing rate halved to 30%, so contributors must now review and understand what they send
*Grounding: Primary (the Go blog, Dec 14; fetched) plus TLDR Dev (inbox, Dec 15).*

The Go team compares the past three months with the same period last year. Casual contributions are those arriving as GitHub pull requests or from people with no landed change in six months. The new rules: review your own code, messages and bug reports before asking for review, be able to explain every changed line, do not list an AI tool as co-author, and write the summary at the top of a change yourself. Changes that do not comply may be closed without review and repeat offenders may be banned. The team is exploring an AGENTS.md file and a self-attestation for new contributors.

**Why it matters:** This is a measured version of the review bottleneck: three times the submissions at half the acceptance rate. If you maintain a project or an internal platform, the policy text is a usable template.

Sources: [The Go Blog](https://go.dev/blog/llm-era)

### Sakana AI open-sources Sakana Code and ships Fugu Max v2, an orchestration model it reports at 72.2% on Terminal-Bench 4.0 for $1.53 a task
*Grounding: Primary (Sakana AI's post, Dec 15; fetched) plus TLDR AI (inbox, Dec 15) and AINews (inbox, Dec 16). All scores are Sakana's own runs, and the post says third-party scores use different settings.*

Sakana Code is a coding agent harness under Apache 2.0, with a macOS app and a CLI for macOS and Linux, and middleware that users can write in WebAssembly. Fugu Max v2 is a model trained to assign each piece of work to one of several open, closed and customised models, and it can re-route mid-response when a provider fails. Sakana reports a five-benchmark average of 75.4% at $0.57 per task for the pair at its highest effort, against 72.5% at $0.59 for Codex and 73.4% at $0.55 for Pi. It says Fugu Max v2 trails GPT-6.2 Astra on Terminal-Bench Science, and it excluded SWE-PolyBench because network isolation was inconsistent.

**Why it matters:** A trained orchestrator is the next step after Perplexity's prompted one, and Perplexity names training as future work. The harness differences here are 2 to 3 points, so run it on your own tasks before switching.

Sources: [Sakana AI](https://sakana.ai/sakana-code-release/)

### Oxide's draft RFD 801 on technical review: no code goes up for review that no human has read, and reviewers must verify and rewrite anything an LLM found
*Grounding: Primary (Oxide RFD 801 by Bryan Cantrill, state "discussion", no date shown; fetched) plus TLDR Dev (inbox, Dec 15). A draft, not adopted policy.*

The RFD calls self-review the most important review. Authors may use LLMs to write code and to help review it, but must read everything before requesting review, write code comments themselves, and tell reviewers what was reviewed, which parts are riskiest and what is still open. Reviewers must not paste LLM output as comments. They verify each finding, decide whether it matters, and put it in their own words. Review responses are to be written by people.

**Why it matters:** Read with the Go post, this is the second project this week to make human understanding the gate for review, and it covers the reviewer's side as well as the author's.

Sources: [Oxide RFD 801](https://rfd.shared.oxide.computer/rfd/0801)

## Industry

### [SINGLE SOURCE] Wenyao Gao: agents shorten how long an inference optimisation stays an advantage, so the durable edge is your own traffic and objective
*Grounding: Primary essay (Wenyao Gao, Dec 12; fetched) plus TLDR AI (inbox, Dec 15). One author's argument, affiliation not stated. The example figures are the author's and were not checked.*

Gao reports that an agent starting from a DeepSeek-V4.1-Flash runtime roughly doubled batch-size-1 decode speed in a day for a few hundred dollars of API calls, matching work that took SGLang 54 days by hand. The worked example: on a $100,000 a day serving bill, a 10% saving is worth about $600,000 if competitors need two months to match it and about $140,000 if they need two weeks. Gao expects more private forks of vLLM and SGLang tuned to one deployment's traffic, hardware and latency targets.

**Why it matters:** If your serving cost advantage comes from a general optimisation, assume others get it soon. What stays yours is the measurement of your own workload.

Sources: [Wenyao Gao](https://edwingao.com/posts/shrinking-half-life-of-an-inference-advantage)
