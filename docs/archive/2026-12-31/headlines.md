# Daily AI Brief — 2026-12-31

No editions had arrived today when this ran, so it uses the Dec 30 TLDR AI and TLDR editions, plus web search and primary-source fetches.

## Lead Story

### [LEAD] vLLM-Router schedules whole agent sessions, not single requests: at 128 sessions, mean time-to-first-token fell 26% (21.2 s to 15.7 s) at the same throughput

*Grounding: Primary: vLLM blog post (Dec 28; fetched) and router PR #797, merged to main Dec 28 (fetched). Related approach: NVIDIA Dynamo ThunderAgent docs (found via search). Reported in TLDR AI (Dec 30; inbox). All benchmark numbers come from the vLLM-Router team, and nobody has replicated them independently.*

With about a 95% prefix cache hit rate, requests under vLLM-Router 0.1.15 still averaged 19.58 s in the engine queue. The new opt-in build tags each request with a program_id. It moves tokenization into the router with a prefix cache, admits sessions based on projected KV growth, and keeps each session on the replica that holds its cache. During tool calls it holds the slot based on a log-normal fit of recent gaps between turns. Engine queueing fell to 8.52 s. The costs: per-token decode was slower, there is no per-feature ablation, and each data point is a single run.

**Why it matters:** If you self-host models for agents, look at queue time, not just cache hit rate. Start sending a session ID with every request now.

Sources: [vLLM blog](https://vllm.ai/blog/2026-12-28-vllm-router-agent-aware-scheduling) · [PR #797](https://github.com/vllm-project/router/pull/797) · [NVIDIA Dynamo ThunderAgent docs](https://docs.nvidia.com/dynamo/agents/thunder-agent-program-scheduler)

Deep-dive: [medium_article_2026-12-31.md](medium_article_2026-12-31.md) · Diagram: [diagram_2026-12-31.png](diagram_2026-12-31.png)

## Frontier Labs

### [SECONDARY REPORTS] Anthropic says Claude Mythos brought one model up on AMD MI355X GPUs in about three days, writing almost all the kernels, against 6–12 months before

*Grounding: Secondary reports of remarks from Anthropic's IPO roadshow: Tom's Hardware, IBTimes, letsdatascience (found via search; not fetched in full). Anthropic hasn't published a primary write-up.*

Tom Brown made the comparison. According to Tom's Hardware, the three days covered prefill, and Anthropic hasn't said whether decode was included. IBTimes says it was one workload, not a full migration. The claim comes alongside the AMD deal for up to 2 GW of MI450-series GPUs.

**Why it matters:** If kernel porting really drops from months to days, being tied to CUDA matters less. Treat it as a claim about one narrow job until Anthropic publishes details.

Sources: [Tom's Hardware](https://www.tomshardware.com/tech-industry/artificial-intelligence/anthropic-says-claude-mythos-slashed-software-work-to-onboard-amd-gpus-from-up-to-12-months-to-around-three-days-writing-almost-100-percent-of-kernels-autonomously-chips-away-at-nvidias-cuda-moat) · [IBTimes](https://www.ibtimes.com/anthropic-ai-ported-claude-amd-chips-3809680)

### Meta open-sources Stem Fission: MIT-licensed song separation into vocals, drums, bass and other, with a 444M small model about 40x faster than the 1B large one

*Grounding: Primary: facebookresearch GitHub repo (fetched). Reported in TLDR AI (Dec 30; inbox). Quality claims come from the authors.*

It comes in three checkpoints: v1-Large (1,034M parameters, 7 GB of VRAM), v1-Small (444M, 4 GB) and a vocal dereverb model. The authors say listeners rate its output about as highly as the true stems on average. The code and weights are MIT-licensed, and the reference code isn't optimized for speed.

**Why it matters:** A permissively licensed, production-grade audio preprocessing model you can run on a consumer GPU.

Sources: [GitHub](https://github.com/facebookresearch/stem-fission)

## Research

### An independent check of an 18.2-million-line Lean library presented as proving Langlands reciprocity for GL(n) has rejected nothing so far, with six of eight checks passing

*Grounding: Primary: Andrew Sutherland's verification page at MIT (Dec 29–30; fetched). Independent: Mashable (via TLDR, Dec 30; inbox).*

The proofs were checked against a challenge file of 3,858 theorems, using comparator and six independent kernels, on a machine that never had the library's sources. The checks were run with Claude Code. Two checkers couldn't give a verdict because the 99.7 GB export was too large. The page says the checks can't show whether the statements mean what their names suggest.

**Why it matters:** It shows how to check machine-generated proofs: separate machines, several kernels. And it's explicit about what checking can't tell you.

Sources: [MIT verification page](https://math.mit.edu/~drew/gln/) · [Mashable](https://mashable.com/tech/grand-unified-theory-mathematics-uploaded-github-anonymously-ai)

### [VENDOR CLAIM] AI21's Adversarial Data Refiner finds reward hacks in about 92 rollouts, where RL training took about 5,824 to surface them, using a Hacker agent, a Judge and a Fixer

*Grounding: Single primary source: AI21 blog (Dec 29; fetched). Reported in TLDR AI (Dec 30; inbox). AI21 sells this as a service.*

A Hacker agent evolves ways to pass the grader without doing the task. A precision-tuned Judge labels the rollouts that passed. A Fixer evolves grader changes that fail every hacked rollout and pass every honest one. In one run, it closed 86 of 86 hacks with all 56 honest answers still passing. On Terminal Wrench, the Judge caught 92% of hacks.

**Why it matters:** Red-team your graders before RL training, not after. The loop works without any training, so you can copy it.

Sources: [AI21](https://www.ai21.com/blog/find-reward-hacks-before-rl-training)

### [COMMENTARY] Pass@k and the cost frontier: on Terminal-Bench 4.1, Kimi K3.1 Pro reaches 84.8% at five attempts, but picking the best attempt yourself recovers only about 55% of that gain

*Grounding: Single primary source: blog post at lukasschwab.me (Dec 29; fetched). Reported in TLDR AI (Dec 30; inbox). The post itself flags contamination concerns about Kimi's scores and errors in leaderboard costs.*

The post fits pass@k curves and shows that a model with a lower pass@1 can win at higher k if it solves more distinct tasks at least once. A planner that mixes models beats repeated calls to any single model. The bottleneck is choosing which attempt to keep: citing Mercor, self-grading captures only 52–57% of the gain of choosing in hindsight.

**Why it matters:** Best-of-k is only as good as your selector. Invest in review tooling before buying more parallel attempts.

Sources: [lukasschwab.me](https://lukasschwab.me/blog/gen/pass-at-k.html)

## Engineering & Tooling

### [COMMENTARY] Drew Breunig: after Claude Code shortened its compaction prompt, summaries lost about 47% of their file notes, and Opus 5.6 read roughly twice as many files afterward

*Grounding: Single primary source: dbreunig.com (Dec 29; fetched). Reported in TLDR AI (Dec 30; inbox). Measurements are the author's own.*

The author says the Dec 9 removal of the compaction prompt's analysis section roughly halved median compaction time. But the summaries became lists of pointers, and the first turn after compaction pulled about 2.6x more file content than the summary itself. The broader argument: tools that are opaque and change often make experience hard to build up.

**Why it matters:** Keep your agent traces. A harness change you didn't ask for can shift behavior more than a model upgrade does.

Sources: [dbreunig.com](https://www.dbreunig.com/2026/12/29/can-you-master-a-tool-you-can-t-understand.html)

### [COMMENTARY] Pragmatic Engineer: GitHub availability has dropped below 95% under agent load, and Entire, at over 400 pushes per second, ranks as the top alternative

*Grounding: Single primary source: The Pragmatic Engineer (Dec 29, updated Dec 30; fetched). Reported in TLDR (Dec 30; inbox). The author discloses an investment in Entire.*

Orosz puts agent workloads at 10–100x more repository traffic than human development. He notes that Anthropic (Scion) and OpenAI (Pando) built their own internal forges. He ranks Entire first, a GitHub-compatible forge whose pull-request equivalent, Trails, is built for agents, and flags Cursor Origin, Pierre and Cloudflare Artifacts as risky.

**Why it matters:** If your agents push code at scale, the forge is now part of your agent's harness. Plan for it to fail.

Sources: [The Pragmatic Engineer](https://blog.pragmaticengineer.com/github-alternatives-for-the-ai-era/)

## Industry

### Google says an attacker used an employee credential to copy code for Gemini 4 Hydrogen and Gemini 4 Carbon from a standalone testing environment on Dec 24–25

*Grounding: Primary: Google blog (Dec 29; fetched). Independent: BetaNews, 9to5Google and other outlets (found via search). Reported in TLDR and TLDR AI (Dec 30; inbox).*

Google reports no signs of model tampering, insider involvement, or access to customer, user or training data. It describes the stolen material only as code and doesn't say whether weights were taken. It is working with law enforcement, and Alphabet disclosed the incident to the SEC.

**Why it matters:** Model artifacts are now targets for credential theft. Testing environments that hold them need production-grade identity controls.

Sources: [Google](https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/) · [BetaNews](https://betanews.com/article/hackers-steal-google-gemini-4-ai-model-code/)
