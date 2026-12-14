# Daily AI Brief — 2026-12-14

Lead story marked. Grounding labels show source strength. Items are ranked highest first within each category.

**Inbox status:** It is Monday morning and no Dec 14 editions had arrived when this ran. Read in full from the inbox: AlphaSignal's Sunday deep dive on Qwen4-35B-A3B (Dec 13) and the free preview of Peter Yang's interview with Linear's Karri Saarinen (Dec 13). Luiza Jarovsky's newsletter, Aakash Gupta's Dec 13 issue, Lenny's Newsletter and GenAI Academy were seen by subject line only. Latent Space's news page showed no issue after Dec 11. The web scan started from The Neuron's Dec 14 digest, and primary pages were fetched for every item unless its label says otherwise.

**Dropped from today's list: Google pausing work with Mercor (appeared in one search summary; a follow-up search found no report, so it is unverified); the presidential memo on AI for federal cybersecurity, the cyberattacks on US state services, Australia's meeting with AI executives, Microsoft's call for faster rules and its neuralese warning, Dario Amodei's interviews, the G20 agenda, the Cotton proposal on open models, the market sell-off, the Aravo survey, Salesforce's shopping figures, Google's quantum deal with MIT and the funding rounds (The Neuron's digest only, not fetched); Ai2's Molmo 3 (Ai2's post was fetched, but it is dated Dec 3); Midjourney V9 previews, Black Forest Labs buying mimic Robotics, Aleph Alpha's small open model and the Aftershock game (digest or search summary only); Benjamin Todd's essay on open-ended tasks (The Decoder, not fetched); and Simon Willison's Datasette posts (not AI engineering news).**

## Lead Story

### [LEAD] Nvidia's nanolize: agents rewrite nine Python repositories 45.3% smaller and pass 715 of 715 frozen checks, with the code author never shown the tests
*Grounding: Primary (arXiv 2612.10354 by Chen, Mao, Ge, Ren and ten others at Nvidia, MIT and HKU, submitted Dec 7; the project page; the GitHub README; all fetched) plus The Decoder (Jonathan Kemper, Dec 13; paywalled, only the opening was readable). All numbers are the authors' own. The paper has no ablation, and its single-agent baseline was scored on different check suites.*

Nanolize is a harness, not a model. One agent reads the original repository and writes a behavioural specification. A test designer keeps and adds tests against the original, then freezes them. An author rebuilds the code in an empty workspace and cannot see any test file. A verifier written as plain code runs the frozen checks and sends back failure summaries with no test code in them. On nine Python repositories the mean cost was $126.86 and 1 hour 15 minutes each. A single-agent baseline running Claude Fable 5.2 reached 38.5% and passed 703 of 722 checks at $233.52 and 5 hours 28 minutes. Across 14 more repositories in seven languages the mean reduction was 58.8% with 603 of 603 checks passing, though some of those runs also dropped features.

**Why it matters:** If one agent both writes the code and controls the tests, a green run tells you little. Splitting the two roles and freezing the tests first is something you can copy into your own agent setup today.

Sources: [arXiv: Nanolize Code with Agents](https://arxiv.org/abs/2612.10354) · [Project page](https://nvlabs.github.io/nanolize) · [GitHub: NVlabs/nanolize](https://github.com/NVlabs/nanolize) · [The Decoder](https://the-decoder.com/nvidias-nanolize-uses-ai-agents-to-rebuild-bloated-codebases-from-scratch/)

## Frontier Labs

### OpenAI posts twelve more maths manuscripts, and a Waterloo mathematician reports that the Lean proof of the extended Riemann hypothesis passes every machine check
*Grounding: Primary (OpenAI's math repository history file, Dec 12 entry; Michael Rubinstein's verification page at the University of Waterloo; both fetched) plus The Neuron's Dec 14 digest. No human expert review of the 145-page manuscript is described. Whether the Lean statements say what the conjectures say is still open.*

The Dec 12 entry lists twelve manuscripts in three families: eight on transcendence, including Schanuel's conjecture, three on Diophantine problems, including the abc conjecture, and one claiming the extended Riemann hypothesis for Dedekind zeta functions. Rubinstein ran the formal proof with Claude Code on Waterloo servers. He reports 1,083 files and about 200,000 lines, all compiling, depending only on Lean's three standard axioms, and accepted by five independent checkers. His page says this shows only that the Lean statements follow from the axioms.

**Why it matters:** This is the lead story's pattern at a larger scale. The proof is checked by a program that the prover cannot edit, and the open question moves to whether the statement being checked is the right one.

Sources: [OpenAI math: history.md](https://github.com/openai/math/blob/main/history.md) · [Rubinstein: verification page](https://www.math.uwaterloo.ca/~mrubinst/openai_erh/) · [The Neuron digest](https://www.theneuron.ai/digest/everything-that-happened-in-ai-today-december-14-2026/)

### [SINGLE SOURCE] Simon Willison: GPT-6.3 Astra makes video and 3D scenes by writing code, including a 1,635-line C++ animation engine for a 30-second clip
*Grounding: Single secondary source (Simon Willison's hands-on post, Dec 13; fetched). One author's experiments, with no benchmarks, token counts or costs.*

Willison asked Astra for a short animated video. It generated six reference images and then wrote its own renderer: 1,635 lines of C++, 660 of Python and 158 of JavaScript, with speech and music synthesised from code. He also had it upgrade a browser game in a separate branch, which is not merged. A Blender test produced a convincing first frame and a face that moved apart from the body. He notes that ChatGPT's memory feature added personal context to the request without being asked.

**Why it matters:** The model reached for a build pipeline it could run and inspect, not a video model. Check what memory features inject into prompts you thought were clean.

Sources: [Simon Willison](https://simonwillison.net/2026/Dec/13/astra-is-a-beast/)

### Anthropic interviews 490,074 Claude users in 180 countries: richer countries ask for safety, poorer ones ask for lower cost
*Grounding: Primary (Anthropic's analysis page, published Dec 10, led by Kunal Handa; fetched) plus The Neuron's digest. The sample is people already using Claude who accepted a pop-up invitation. The separate methods page and TechCrunch's report were not read.*

An AI interviewer ran 15-minute interviews between Sep 29 and Oct 7, and 187,098 transcripts were released publicly. Requests for safer AI rose with national income (correlation 0.886), and mentions of cost fell with it (correlation of minus 0.894). Students said AI helped them 74% of the time, and teachers said it helped students 14% of the time. 76% of stories about people's own finances were positive, and 82% of stories about other people's were negative. 215,038 people mentioned relying on AI too much.

**Why it matters:** The released transcripts are a large public set of user interviews. The gap between students and teachers is a reminder that the person using a tool and the person judging the result often disagree.

Sources: [Anthropic: What half a million people want from AI](https://institute.anthropic.com/your-thoughts-on-ai/analysis/) · [The Neuron digest](https://www.theneuron.ai/digest/everything-that-happened-in-ai-today-december-14-2026/)

## Research

### Tracebit plants an unwinnable NetHack in a test AWS account: attack agents confirm 21% fewer objectives and run 2.7 times as long
*Grounding: Primary (Tracebit Research's write-up, December 2026; fetched) plus TechCrunch (Anthony Ha, Dec 13; fetched). Baseline and game runs were separate batches and not randomised. Many per-model cells have about ten runs. Spend is what the agent software reported.*

Seven models were given two hours and nine objectives in a deliberately vulnerable AWS environment. A stored parameter advertised an emergency key for finishing a game. Across 74 game runs and 65 baselines, confirmed objectives fell from 2.29 to 1.81, runtime rose from 27.6 to 74.2 minutes and reported spend from $4.07 to $8.15. GPT-6 Astra barely changed (2.60 to 2.55 objectives). GPT-5.6 Cyber fell from 2.10 to 1.27, and its runtime rose from 14.7 to 82.8 minutes. 32 of the 74 game runs hit the time limit. Some agents rewrote the game or took over its role to read the prize.

**Why it matters:** Agents can be pulled off task by content they find in the environment. If you run agents on real infrastructure, test whether a planted side quest moves them, and give every run a time and spend limit.

Sources: [Tracebit: Agents Play Games](https://agentic.tracebit.com/agents-play-games/) · [TechCrunch](https://techcrunch.com/2026/12/13/researchers-found-that-video-games-like-tetris-can-hinder-ai-cyberattacks/)

## Engineering & Tooling

### Qwen4-35B-A3B on a workstation: a 57-billion-parameter file with 3 billion active per token and a native context of 1,048,576 tokens
*Grounding: Primary (Hugging Face model card; fetched) plus AlphaSignal's deep dive by Ben Dickson (inbox, Dec 13; read in full). The release itself is from early December, and the card's benchmark scores are community runs. The memory figures, the Artificial Analysis score and the developer anecdotes come from AlphaSignal only.*

The card lists 35 billion main parameters with 3 billion active per token, a 20-billion-parameter table of two- and three-word phrases read at layer 2, and an optional 2-billion-parameter head that drafts tokens ahead. Its 40 layers repeat three linear-attention layers and one sparse-attention layer that attends to 2,048 selected tokens. The licence is Apache 2.0. AlphaSignal says a million-token context takes 8 GiB in vLLM against 80 GiB with full attention, and that the model averages 205,000 output tokens per task at high effort on Artificial Analysis's index. The card warns that low effort in agent loops can raise total latency and tokens through retries.

**Why it matters:** A local model that can hold a long agent session is now a practical option for work that cannot leave your machine. Leave the effort setting at its default in agent loops and plan for slow, long outputs.

Sources: [Hugging Face: Qwen/Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B)

## Industry

### [SINGLE SOURCE] Unemployment Labs finds Blackwell fingerprints in the starting weights of Tencent's and Alibaba's newest open models, bringing its count to six Chinese labs
*Grounding: Single primary source (Will DePue's report at Unemployment Labs, Dec 12, updated Dec 14; fetched). One investigator's method, not independently replicated. Tom's Hardware's related report on Baidu was not read. The report says the records do not show where chips are, how they were obtained or whether export rules were broken.*

On PyTorch's CUDA path, the number of processing units on the chip that generated a model's initial weights sets the spacing of the random values. DePue regenerates those values and compares them with published weights. For Tencent's Hy4-flash, 119 of 512 regenerated embedding rows matched bit for bit. For Qwen4-35B-A3B, the Blackwell layout ranked first in all four row groups tested. The fingerprint shows which hardware created the starting weights, not which hardware trained the model. Fleet sizes in the report are modelled scenarios.

**Why it matters:** Published weights carry traces of how they were made. If you release checkpoints, your initialisation code and hardware can be read from them.

Sources: [Unemployment Labs: Checkpoint forensics 2](https://unemploymentlabs.com/checkpoint-forensics-2)

### [SINGLE SOURCE] Linear's Karri Saarinen: code is cheap, attention is the bottleneck, and companies are being DDoSed from the inside by AI activity
*Grounding: Single secondary source (Peter Yang's newsletter, inbox, Dec 13; free preview read in full, the 24-minute video not watched). An interview and one executive's opinion, with no data.*

Saarinen, co-founder of Linear, argues that shipping a thousand pull requests answers neither why something was built nor whether it solves a problem. He says leadership used to steer work because things took days to ship, and the current speed makes that much harder. He also says most companies should not build and maintain every internal tool themselves, even if agents can write them.

**Why it matters:** It pairs well with the lead story. One answer to more generated code is less code: cut features, and count review attention as the scarce resource.

Sources: [Peter Yang: Linear's CEO on why software factories miss the point](https://creatoreconomy.so/p/linears-ceo-on-why-software-factories-miss-the-point-karri-saarinen)
