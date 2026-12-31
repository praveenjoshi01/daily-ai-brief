# Title options

1. **vLLM-Router's program scheduling: why a 95% cache hit rate still left agents waiting 19.6 seconds** *(recommended)*
2. What the vLLM-Router benchmarks don't tell you about serving coding agents
3. Your inference router doesn't know your agent exists

**Subtitle:** At 128 concurrent agent sessions, scheduling whole sessions instead of single requests cut mean time-to-first-token by 26% at the same throughput. The cache was never the problem.

---

If you've self-hosted a model for coding agents, you've probably seen this. The dashboards look healthy. Prefix cache hits are in the 90s. And the agent still pauses for 15 or 20 seconds before each turn starts.

The vLLM-Router team published a clear account of why. In their setup (16 H20-3e GPUs, 128 concurrent agent sessions, about a 95% prefix hit rate), requests under vLLM-Router 0.1.15 averaged **19.58 seconds** in the engine queue. Their experimental "program scheduling" build cut engine queueing to 8.52 seconds and mean time-to-first-token from 21.23 s to 15.65 s, **26% lower**, at the same throughput.

The cache was hitting. The scheduler couldn't see the session.

[PRAVEEN: 1–2 sentences, optional. Have you seen agent turns stall on a self-hosted endpoint even though cache metrics looked fine?]

## Where to find it

*From Requests to Programs: Agent-Aware Scheduling in vLLM-Router*, by the vLLM-Router team on the vLLM blog, December 28, 2026. The code landed the same day: router PR #797 merged to `main` as opt-in features. I found it through TLDR AI (Dec 30). NVIDIA Dynamo documents a similar ThunderAgent program scheduler. All benchmark numbers below come from the vLLM-Router team. I haven't found an independent replication.

## What this post covers

- **The problem:** why per-request routing breaks down for agents
- **How it works:** four components, in pipeline order
- **The diagram:** my redraw, with the idle-gap loop drawn in
- **The bridge:** an agent session as an OS process
- **What the evidence says:** where the gains appear, and where they don't
- **Limitations I'd name:** three, including one about how the benchmark was run

## The problem: an agent isn't a stream of requests

A router built for chat sees independent requests. A coding agent resends one growing conversation, with tool calls in between. The blog quantifies this using AgentX coding-agent traces. In one long session, turn 40 sent 131,264 input tokens, and 129,408 of them (98.6%) matched the previous turn's prefix. Across 28,051 gaps between turns, 79.3% lasted 10 seconds or less. But the gaps longer than a minute, only 12.3% of them, made up 89.2% of total idle time.

That leaves a per-request router three blind spots:

- **It can't see future demand.** A session that's halfway through a task looks the same as a brand-new one. A returning agent with a full prefix hit can queue behind new work.
- **It moves sessions around.** In the team's simulation, 3.1% of input tokens fell outside the local cache when a session stayed on one replica. Rotating it across four replicas raised that to 11.2%.
- **It re-tokenizes everything.** Re-encoding 130k mostly unchanged tokens every turn costs real CPU at high concurrency.

Takeaway: the cache hit rate tells you whether the data was there. It doesn't tell you whether the request waited.

## How it works

Each request carries a `program_id` that links the turns of one session. The router then treats the session, which the blog calls a "program," as the unit it schedules.

### 1. Tokenization moves into the router

The router renders the chat template and tokenizes requests itself, behind a two-level cache: L0 returns cached token IDs for exact matches, and L1 reuses the longest matching prefix and encodes only the new suffix. At 128 sessions, L1 avoided re-tokenizing roughly 704M tokens.

### 2. Admission control for whole programs

New and returning programs share one queue per model pool. Before admitting a new program, the scheduler estimates its KV footprint from input and expected output length. It also projects growth: remaining expected turns multiplied by the average number of tokens added per turn. It rechecks capacity right before committing.

*Why it's interesting:* this is admission control on a forecast, not just current load. A replica can have room for this turn and still be the wrong place to put a session that will keep growing.

### 3. KV-aware placement and session affinity

Replicas are scored by their uncached tokens plus remaining prefill work, multiplied by projected load. The program is then bound to the replica it lands on. A ZeroMQ feed of KV store and evict events keeps a near-real-time prefix index for each replica. In disaggregated setups, the decode replica stays fixed across turns, and prefill is chosen again each turn.

*Why it's interesting:* affinity is cheap. The event-fed index is what keeps the prefix guess honest.

### 4. Progress-TTL: should the slot be held during a tool call?

After each turn, the scheduler fits a log-normal distribution to that replica's recent gaps between turns. It then chooses how long to hold the program's admission. It keeps holding while the chance the agent returns in time, multiplied by the recomputation it would save, beats the cost of holding. The default cap is 10 seconds. After expiry, the program queues again and tries its previous replica first.

*Why it's interesting:* this is the component that knows agents call tools. The gap distribution is skewed, so a fixed timeout would either waste capacity or keep paying for recomputation.

![vLLM-Router program scheduling loop](diagram_2026-12-31.png)
*My redraw of vLLM-Router's program scheduling. The original describes the components in prose. My version adds the tool-call box with the blog's own gap statistics, and draws the path from the TTL decision back to the next turn, which is where the gains come from.*

## The bridge: your agent is a process

- The `program_id` is the process ID.
- A tool call is the process blocking on I/O.
- Progress-TTL is the decision about whether to keep its pages in memory while it waits.
- Session affinity is CPU affinity: move the process and you lose its warm cache.

Per-request routing treats every system call as a new process.

## What the evidence says

**1. Queueing, not throughput, is the main gain.** At 128 sessions on H20-3e (colocated), throughput was flat: 1,854 vs 1,852 output tokens per second. But engine queue time fell from 19.58 s to 8.52 s. Adding the new 5.63 s gateway wait, total queueing fell about 28%. *Practical consequence:* same hardware bill, faster turns, and in an agent loop that saving compounds every turn.

**2. First turns benefit most against Dynamo.** Across 1,232 matched first turns, mean time-to-first-token was 14.54 s against Dynamo v1.7.0's 37.85 s (−61.6%). For follow-up turns, the build averaged 17.40 s, against 22.03 s for 0.1.15 and 20.26 s for SMG.

**3. Throughput gains depend on hardware and topology.** On Ascend 910C at 64 sessions, throughput rose 25.5% over 0.1.15 and mean end-to-end time fell from 52.09 s to 38.31 s. Disaggregated H20-3e at 128 sessions gained only 2.3%, though prefill queue time roughly halved.

**The costs.** Per-token decode was slower: at 128 sessions on H20-3e, mean time per output token was 65.31 ms, the highest of the four systems. At 64 sessions disaggregated, SMG beat it on both throughput and latency. At 96 sessions on Ascend, every system slowed sharply.

Takeaway: expect shorter waits, not more tokens per second. And expect to pay a little in per-token decode speed.

## Limitations I'd name

**1. The benchmark can't tell you which component matters.** The authors say so themselves. The four systems differ in protocol, tokenizer cache and policy. There's no ablation per feature, and each data point is a single replay. So the 26% can't be split between affinity, admission, TTL and tokenization. If you adopt one piece, you can't predict its share.

**2. It only works if your agent harness takes part.** Program scheduling depends on every request carrying a `program_id`, plus ideally an explicit end signal. Without an end signal, paused programs are reclaimed only after a timeout. The router doesn't infer sessions on its own. In practice that's a change to your agent harness, not only to your serving config.

**3. It's tested on one workload and one model.** All results use one model (DeepSeek-V4.1-Flash), one family of agent traces, and two clusters of 16 accelerators. The disaggregated runs needed worker patches. When PR #797 merged, real-worker validation was still listed as pending. RL rollouts, chat-heavy traffic and larger clusters haven't been tested yet.

## Closing

The usual story about serving agents is about caches. The vLLM-Router numbers show something else: at a 95% hit rate, the waiting was in scheduling, because the router treated each turn as a stranger.

What sticks with me: the tool-call gap is now a scheduling input, and it has a measurable distribution.

If you self-host for agents, add a session ID to every request now, even if your router ignores it today. It's the cheapest way to be ready for this.

## Now I want to hear from you

1. What does your gap distribution between agent turns look like? Is it as skewed as the blog's traces (79% under 10 s, but 89% of idle time in gaps over a minute)?
2. Would you trade roughly 8–10% slower per-token decode for about 26% lower time-to-first-token in an agent loop? Where does that trade stop being worth it?
3. Does your agent harness emit a session ID and an end signal today, or would the router have to guess?

## References

1. vLLM-Router Team. "From Requests to Programs: Agent-Aware Scheduling in vLLM-Router." vLLM Blog, December 28, 2026. https://vllm.ai/blog/2026-12-28-vllm-router-agent-aware-scheduling
2. LiangTengwen et al. "[Feature] Deliver KV-aware Program scheduling for colocated and disaggregated serving." vllm-project/router PR #797, merged December 28, 2026. https://github.com/vllm-project/router/pull/797
3. NVIDIA. "ThunderAgent Program Scheduler." NVIDIA Dynamo documentation. https://docs.nvidia.com/dynamo/agents/thunder-agent-program-scheduler
4. TLDR AI, December 30, 2026 edition (newsletter mention of vLLM-Router agent-aware scheduling).

---

*Further reading:* all my articles in one place: [link to hub article]

*If you build agent systems and want one well-sourced deep-dive like this each week, follow me here on Medium.*
