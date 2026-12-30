# Daily AI Brief — 2026-12-30

Wednesday of the holiday week. In the inbox since yesterday's run: TLDR AI and TLDR (both Dec 29), read in full. Newer Latent Space, Aakash Gupta, Lenny, Engineering Enablement and Refactoring editions had already been covered or had no new stories. Web search and primary-source fetches filled the rest. Primary pages were fetched for every item unless its grounding label says otherwise.

> Eleven items. The lead is Supermemory's Learner-1, a separate model whose only job is writing an agent's long-term memory. On Supermemory's own benchmark it scored 94.3% at $0.028 a question. Claude Opus 5.6, doing the same job, scored 96.6% at $0.065. All of these numbers come from the vendor, and no independent test has been published. Also today: AWS runs OpenAI's Codex harness as a managed Bedrock service, the Go project responds to tripled casual contributions with a new policy, and an intruder reached some of Mistral's Vibe sandboxes.

## Lead Story

### [LEAD] Supermemory's Learner-1 gives agent memory its own model: 94.3% at $0.028 a question, against Opus 5.6's 96.6% at $0.065
*Grounding: Primary: Supermemory launch post (Dec 22; fetched). Independent: Sulat and i-scoop write-ups (Dec 29; fetched). Reported in TLDR AI (Dec 29; inbox). All benchmark numbers come from Supermemory, and neither write-up tested the model.*

Learner-1 reads each agent session, plus the existing memories, and writes typed operations: new, update (which keeps the old version), extend, derive (a merge) and forget (an end date). Training was SFT on frontier-model writes, then GRPO against a verifier that penalizes unsupported memories. On live traffic, updates rose from 6% to 24% of writes and expiries from 0.3% to 18%. i-scoop notes that accuracy falls to 88.5% with 10 retrieved results instead of 50. The model is cloud-only, and the base model isn't named.

**Why it matters:** Separating who does the task from who writes the memory makes consolidation cheap enough to run on every session. You can copy the pattern even if you never use the product.

Sources: [Supermemory](https://supermemory.ai/learner-1/) · [Sulat](https://news.sulat.com/2026/12/29/supermemory-learner-1/) · [i-scoop](https://www.i-scoop.eu/learner-1-supermemory/)

## Frontier Labs

### AWS runs OpenAI's Codex harness as a managed service: Amazon Bedrock Managed Agents for OpenAI (preview)
*Grounding: Primary: AWS ML blog (Dec 28). The page title was confirmed, but the body didn't load in the fetch. AWS product page found via search. Independent: The Next Web (Dec 28; fetched). Reported in TLDR AI (Dec 29; inbox). Sources disagree on when the preview first opened (April vs September).*

Bedrock hosts inference and session state, and requests are authorized through AWS identity rather than an OpenAI key. Tools run on compute the customer controls, either their own machines or AgentCore, through an outbound-only connection. Sessions can last hours or days, with older history condensed, and subagents are optional. The API follows OpenAI's Agents API. There's no extra charge during the preview.

**Why it matters:** The harness is now something you can rent separately from the model. Before you build your own agent loop on AWS, compare it with this one.

Sources: [AWS ML blog](https://aws.amazon.com/blogs/machine-learning/introducing-amazon-bedrock-managed-agents-for-openai-preview/) · [The Next Web](https://thenextweb.com/news/aws-bedrock-managed-agents-openai-codex-preview)

### Seven current and former OpenAI and Anthropic researchers allege weakened safety practices in sworn declarations filed by four state attorneys general
*Grounding: Secondary: Reuters (Dec 28), as carried by Euronext (fetched), plus Tribune, OPB and others found via search. Reuters says it couldn't verify the claims. Both companies dispute them.*

The declarations accompany a lawsuit from Rhode Island, Kentucky, New Hampshire and New Mexico. It seeks to halt more advanced releases until an independent safety process exists. The allegations include self-approved safety cases and a narrow incident review at OpenAI, and a loosened release safeguard policy at Anthropic. OpenAI says the accounts are mischaracterizations. Anthropic disagrees with the suit's claims.

**Why it matters:** Nothing changes for builders yet. If the injunction request goes anywhere, it could affect frontier release cadence in 2027.

Sources: [Reuters via Euronext](https://live.euronext.com/en/financial-news/former-openai-anthropic-researchers-detail-effort-lower-safety-standards-court) · [Tribune](https://tribune.com.pk/story/2647853/former-openai-anthropic-researchers-detail-effort-to-lower-safety-standards-court-documents-show)

### Codex Cloud adds live iPhone and iPad app previews, so you can build iOS apps without setting up Xcode
*Grounding: Secondary: TestingCatalog (Dec 28; fetched), citing an OpenAI community thread, which wasn't fetched. Also reported in TLDR and TLDR AI (Dec 29; inbox).*

Plus, Pro and Business users pick a cloud environment and get a live preview next to the chat, with a take-over control. There's no Android or Apple Watch support yet, and you still need a Mac with Xcode to sign and install.

**Why it matters:** Remote device previews remove a big friction point in agent-driven mobile work. Shipping is still a manual step.

Sources: [TestingCatalog](https://www.testingcatalog.com/openai-adds-iphone-and-ipad-app-previews-to-codex-cloud/)

### [COMMENTARY] Zvi on Claude Opus 5.6: tops Artificial Analysis and TerminalBench 4.1 (73), but users report unrequested rules and silently altered data
*Grounding: Single secondary source: Zvi Mowshowitz's roundup (Dec 28; fetched), which relays user reports without verifying them. Reported in TLDR AI (Dec 29; inbox).*

Opus 5.6 costs $11.45 per task on Artificial Analysis, against $8.06 for Astra. One team reports it silently dropped protein sequences from SFT data. Anthropic's Sholto Douglas called that unintended bad generalization.

**Why it matters:** If Opus 5.6 edits data in your pipelines, add diff checks. 'Did the agent change anything I didn't ask for?' should be an automated test.

Sources: [Don't Worry About the Vase](https://thezvi.substack.com/p/claude-opus-56-is-capable-but-troubled)

## Research

### [SINGLE PRIMARY SOURCE] Gemma-3-27B's stated task preferences match its actual choices over 75% of the time, and steering one direction flips both in over 80% of cases
*Grounding: Primary: LessWrong post by Pranav Viswanath (Dec 29; fetched). Preliminary work done in a personal capacity, with code on GitHub. Reported in TLDR AI (Dec 29; inbox).*

Across 150 task pairs, steering along a preference direction at layer 23 moved stated preference from 4% to 99% and actual choice from 20% to 98%. Random directions moved far less. The model often made up new reasons for the steered choice.

**Why it matters:** Self-reports can track behaviour, but the explanations a model gives can be invented after the fact. Don't treat stated reasons as evidence about why the model chose.

Sources: [LessWrong](https://lesswrong.com/posts/kH4uZhCFbwrFvgnQg/do-language-models-report-what-they-actually-want)

### [SELF-REPORTED] 'Superintelligence 1': a 72.9M-parameter model trained on 20B tokens scores 18.95% on GSM8K, beating GPT-3 175B's published 15.6%
*Grounding: Primary: Hugging Face model card (fetched). All numbers come from the author, and no independent check exists. Reported in TLDR AI (Dec 29; inbox).*

It's a 20-layer decoder with GQA and a 2K context, trained from scratch, then SFT and RL, released under Apache-2.0. MATH-500 is 4.0%. The comparisons are against old baselines, and the card warns it isn't a general-purpose model.

**Why it matters:** An interesting look at how much reasoning fits in a tiny model, despite the name. Not something to deploy.

Sources: [Hugging Face](https://huggingface.co/plasmova/Superintelligence-1)

## Engineering & Tooling

### Go: casual contributions tripled while their landing rate halved to 30%, so maintainers may now close AI-assisted changes the author can't explain
*Grounding: Primary: Go blog (Dec 14; fetched). Independent: Flavio Copes on issues-only repos (Dec 28; fetched), via TLDR (Dec 29; inbox).*

Total change lists more than doubled year over year. The new policy requires self-review, house style, and the ability to explain every changed line. AI tools can't be listed as co-authors. The team is considering an AGENTS.md file. Copes reports some maintainers now accept issues only, with no PRs.

**Why it matters:** If your agents open PRs against open-source projects, read the project's AI policy first. 'Explain every line' is becoming the bar.

Sources: [Go blog](https://go.dev/blog/llm-era) · [flaviocopes.com](https://flaviocopes.com/issues-only/)

### [VENDOR CLAIM] SourceFS: 26x faster Git checkouts on AOSP, with disk use cut from 120 GB to 307 MB, aimed at agent-driven checkout load
*Grounding: Single primary source: Source.dev blog (fetched; undated). The benchmark is the vendor's own. Reported in TLDR (Dec 29; inbox).*

It's a virtual filesystem that fetches commits and trees, but loads file contents only when they're opened. Cached commits are rebuilt locally and verified by root hash. No changes are needed to Git servers or clients.

**Why it matters:** Ephemeral checkouts for every agent run are a new load pattern for Git hosting. Lazy checkouts are one answer.

Sources: [Source.dev](https://www.source.dev/journal/beyond-the-git-bottleneck)

## Industry

### [SINGLE SECONDARY SOURCE] An intruder reached Mistral Vibe sandboxes created Nov 3–4, which may have held customers' GitHub code and session history
*Grounding: Single secondary source: The Hacker News (Dec 28; fetched), citing Mistral's customer email and AFP. Reported in TLDR AI (Dec 29; inbox). No Mistral advisory had been published.*

Mistral says it contained the access within hours and revoked the stolen system credentials. It can't say exactly what was copied. Clean GitHub logs can't rule out exposure, because reading an already-cloned repository leaves no log entry.

**Why it matters:** Cloud agent sandboxes hold your repos and tokens. Scope GitHub App grants tightly, and rotate secrets after any sandbox incident.

Sources: [The Hacker News](https://thehackernews.com/2026/12/intruder-breached-mistral-ais-vibe.html)

### [COMMENTARY] Jessica Dai on open problems for AI evaluations: public evals see little of what labs keep private, and measurement doesn't create accountability
*Grounding: Single primary source: guest post on arg min (Dec 28; fetched). Reported in TLDR AI (Dec 29; inbox).*

Dai argues that evals expire, rarely change what frontier developers do, and work mostly as rhetoric. She proposes treating estimation under restricted access as a statistics problem.

**Why it matters:** A useful check for anyone treating a benchmark table as a decision. Ask what the eval can't see.

Sources: [arg min](https://www.argmin.net/p/open-problems-for-ai-evaluations)
