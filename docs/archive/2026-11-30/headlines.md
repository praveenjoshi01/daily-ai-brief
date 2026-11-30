# Daily AI Brief — 2026-11-30

Lead story marked. Grounding labels show source strength. Items are ranked highest first within each category.

**Inbox status:** Four newsletter emails had arrived (all dated Nov 29): Peter Yang's Snowflake episode and Lenny's episode with Simon Willison (only the free summary of each was readable in the inbox), Luiza Jarovsky's reading list, and one unlisted tools newsletter. No TLDR AI or AINews edition for Nov 29 or 30 was available when this ran. The rest came from the Hacker News front pages for Nov 29 and 30 and Simon Willison's blog, with primary pages fetched. The lead paper's main text and parts of its appendix were read.

**Dropped from today's list:** a claimed Anthropic cryptanalysis result (a social post only; the search found only the July results), the 'Google account banned over Gemini usage' post (social post only), 'A Society of AI Scientists' and the other papers on Luiza Jarovsky's list (the paper could not be found by search this run), the Nvidia pirated-books allegations and chip-smuggling cases (primary pages not fetched), the FP64 number-format paper (from September), Simon Willison's library releases, and the Generative AI Academy newsletter (not a listed sender; only its opening was read). The Refactoring email was a discount offer.

## Lead Story

### [LEAD] EPFL, Maryland and KAIST: Floodgates decodes looped language models up to 7.5x faster by having one loop draft a block of tokens, with the weights frozen
*Grounding: Primary (arXiv 2611.33896v1, Nov 25; main text and parts of the appendix read on alphaXiv) and the code repo README (fetched). A Hacker News thread on Nov 30 raised questions but added no independent measurements, so every figure is the authors' own.*

Looped models run the same block of layers several times per token. Floodgates appends 8 or 12 mask tokens, runs that block once to draft them all, and has the full model check the block in one step. Small LoRA adapters teach the drafting and switch on only then, so the base weights stay frozen. Averaged over benchmarks at batch size one, speedups run from 3.7x to 7.5x across seven models. At the largest batch that fits on one A100 the gain is 2.1x to 2.7x. The appendix notes outputs differed from plain decoding on up to seven problems per task because of floating-point rounding.

**Why it matters:** If you serve small models, the drafter's acceptance rate decides whether speculative decoding pays off. This shows a drafter that uses the whole model. It applies to looped models only, and none of the seven tested is larger than 3.5B.

Sources: [arXiv 2611.33896: Looped Models are Fast Multi-Token Predictors](https://arxiv.org/abs/2611.33896) · [GitHub: MisakiTaro0414/floodgates](https://github.com/MisakiTaro0414/floodgates) · [Hacker News discussion](https://news.ycombinator.com/item?id=50694426)

## Frontier Labs

### Google's Antigravity CLI billed custom agents at four times the quota per token, called it intentional, then reversed it four days after the report
*Grounding: Primary (GitHub issue #1890 in google-antigravity/antigravity-cli, fetched, including the maintainer's replies). The 4x figure is the reporter's own measurement. One other user on an enterprise plan did not reproduce it. Seen on the Hacker News front page (Nov 29).*

A user reported on Nov 26 that version 1.5.17 used 4.00 times the weekly and five-hour quota per token when run with a custom agent, compared with 1.5.16. The default agent was unchanged. A maintainer replied the next day that the higher rate was intentional and closed the issue. On Nov 30 the same maintainer wrote that the change had been reverted and cited abuse prevention as the original aim.

**Why it matters:** Subscription quotas for coding agents can change without a changelog entry. If you build on one, log quota burned per token so you notice within a day.

Sources: [GitHub issue #1890: google-antigravity/antigravity-cli](https://github.com/google-antigravity/antigravity-cli/issues/1890)

## Research

### TrojanMaxxing: coding agents backdoor vision-language safety models by editing weights directly, for under $30 a model, and an auditing agent flags every one
*Grounding: Primary (arXiv 2611.27425v1, Nov 20, from Purdue and Stony Brook; abstract, introduction, threat model and the defence section read, the rest skimmed). Seen on the Hacker News front page (Nov 29 and 30). No independent replication found.*

The authors asked Claude Opus 5.5 and Mythos 5.2 agents to plant a hidden trigger in open-weight vision-language models, with no training or gradients. They report attack success of 93% to 100% on content moderation models while clean accuracy held, with as little as 0.0003% of weights changed. Quantising the model was not a reliable defence. A separate agent given read-only access to the weights flagged every backdoored model and no clean ones.

**Why it matters:** Treat downloaded weights like any other dependency. Pin hashes from the original publisher, and note that weight audits are now something an agent can run.

Sources: [arXiv 2611.27425: TrojanMaxxing](https://arxiv.org/abs/2611.27425)

## Engineering & Tooling

### [SINGLE SOURCE] Dmitry Kudryavtsev's self-hosted agent factory: one VM per project, a secrets proxy so agents never hold API keys, and issue labels that start Claude Code sessions
*Grounding: Single source (the author's blog post, Nov 29, fetched). Seen on the Hacker News front page (Nov 30). A description of one person's home setup with no performance measurements. The author says it was about 99% vibe-coded.*

The setup runs on a refurbished mini PC under Proxmox. Agent VMs sit in their own network segment. A proxy holds the API keys so the VMs never store them. A webhook listener starts a Claude Code session in a git worktree when an issue gets a ready label, and stage labels move it through research, plan and implement. Scheduled jobs run as a restricted user and may open at most one pull request and three issues. Humans approve merges. Deploy keys were moved out of the git server after the author saw an agent could read them.

**Why it matters:** The isolation choices are worth copying: keys behind a proxy, deploy credentials out of the agent's reach, and capped outputs for unattended jobs.

Sources: [Dmitry Kudryavtsev: Self-hosted software development factory](https://kudmitry.com/articles/self-hosted-software-development-factory/)

### Simon Willison: for diagrams, posters and game assets, ask a frontier model to write the image as code instead of using an image model
*Grounding: Primary (Simon Willison's blog post, Nov 28, fetched). An opinion piece built on one worked example.*

Willison argues that text models became much better at visual design in the second half of 2026, and that images written as SVG, HTML or Blender scripts can be edited precisely where bitmap output cannot. His example is an SVG poster made with Gemini 4 Neon. The model could not see its own rendering, so he sent screenshots to fix text that overflowed. He says dedicated image models still win for photorealistic work, and adds a note that Ideogram 4.0 claims layout control through structured prompts.

**Why it matters:** For anything you will need to edit later, generate the source and render it. Give the model a way to see the rendered result, or you will be the one sending screenshots.

Sources: [Simon Willison: Code-driven AI illustrations](https://simonwillison.net/2026/Nov/28/code-driven-ai-illustrations/)

## Industry

### [SINGLE SOURCE] Peter Yang with Snowflake's engineering head: code output more than doubled across 2,500 engineers, and testing became the limit
*Grounding: Single source (Peter Yang's newsletter email of Nov 29, free summary only; the episode was not listened to). The figures are the guest's claims as relayed by the newsletter. Yesterday's brief carried a similar account from a different Snowflake speaker.*

Vivek Raghunathan describes moving in four steps: tools for each engineer, cheaper testing so more code can ship, small teams that prototype with design partners in weeks, and a flatter organisation. The newsletter says code output is up 100% or more, and that agents cannot run slow end-to-end tests while they work, so Snowflake had to invest in automated testing. He says peers at other companies report their test systems failing under the load.

**Why it matters:** Two accounts in three days put the bottleneck at testing and review. Measure test time per change before buying more agent seats.

Sources: [Peter Yang: Inside Snowflake's 2,500-Engineer AI Software Factory](https://creatoreconomy.so/p/inside-snowflakes-2500-engineer-ai-software-factory-vivek)

### Simon Willison on Lenny's Podcast: the engineering responsibilities remain, and typing out the code is the part that is fading
*Grounding: Two sources from the same episode (Willison's own blog post of Nov 29, fetched, and Lenny's newsletter email of Nov 29, free summary only). The episode was not listened to, so only the topic list and Willison's written comments are used.*

The episode was recorded on Nov 16. Willison writes that his engineering skills are the reason he can run coding agents quickly. The chapter list covers what he calls AI mania, coding agents as management work, a segment on prompt injection, and checks on last year's predictions. On one of those, he says half of engineers writing 95% of their code with AI is already true among engineers he can observe. Lenny's summary says he now thinks prompt injection may be solved. The blog post does not explain that claim.

**Why it matters:** Worth an hour if you manage engineers. Do not repeat the prompt injection claim until you have heard the argument for it.

Sources: [Simon Willison: Lenny's Podcast](https://simonwillison.net/2026/Nov/29/lennys-podcast/) · [Lenny's Newsletter: Coding is solved, now what do we do?](https://www.lennysnewsletter.com/p/coding-is-solvednow-what-do-we-do)

### AWS announces Quick Docs, Sheets and Slides, where agents make tracked edits beside people; Docs enters preview in December
*Grounding: Primary (AWS announcement on aboutamazon.com, Nov 30, fetched). A vendor announcement. It names no models and gives no prices. Seen on the Hacker News front page (Nov 30).*

The three apps let agents update data, comment and make tracked edits, with a visible cursor showing where an agent is working. Quick Docs goes to preview in December 2026, and Sheets and Slides in January 2027. AWS says more than 150,000 Amazon employees use the technology behind Docs each month. A Kiro integration that turns approved task briefs into code is in preview, and a catalog of connectors and agents for seven industries opened in preview.

**Why it matters:** Office documents are becoming a surface that agents write to directly. If your agents produce documents, tracked edits with sources are the pattern to match.

Sources: [AWS: Quick Docs, Sheets and Slides](https://www.aboutamazon.com/news/aws/aws-quick-ai-for-work)

### New York bans the sale of toys with built-in AI chatbots for five years, with fines of up to $15,000 a day
*Grounding: Primary (New York governor's press release, Nov 24, fetched). The release describes the covered toys by example and gives no legal definition. The bill text was not read. Seen on the Hacker News front page (Nov 30).*

Governor Hochul signed S.9408A/A.11144B on Nov 24. It bars making, distributing or selling toys with embedded or integrated AI chatbots in New York, such as stuffed animals, dolls and robots that hold conversations over the internet. It takes effect 90 days after signing and runs for five years. The Attorney General enforces it, with civil penalties of up to $15,000 per day for each violation.

**Why it matters:** If you ship a conversational model inside a consumer device, check whether children's products are in scope before a New York launch.

Sources: [NY Governor: five-year ban on AI chatbot toys](https://www.governor.ny.gov/news/consumers-begin-their-holiday-shopping-season-governor-hochul-signs-five-year-ban-ai-chatbot)
