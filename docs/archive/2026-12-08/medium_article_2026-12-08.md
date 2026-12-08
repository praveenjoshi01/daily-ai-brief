# Title options

1. **(Recommended) Benchmarking the benchmarks: what a 20-benchmark grader audit says about the leaderboards you pick models from**
   *Subtitle: A verifier vendor regraded 30,247 agent runs and reports that official graders reject about 30% of valid solutions and that about 20% of their passes are broken. Here is how to read that, and what to check yourself.*
2. **You (probably) don't know your benchmark's precision and recall**
   *Subtitle: 80% precision and 70% recall on average across 20 agent benchmarks, by one vendor's count, and a legal benchmark whose ranking runs backwards.*
3. **What the leaderboard doesn't tell you: the grader is a classifier, and nobody published its confusion matrix**
   *Subtitle: Official score = true pass rate × recall / precision. When that ratio differs by model, the ranking moves.*

---

# Benchmarking the benchmarks: what a 20-benchmark grader audit says about the leaderboards you pick models from

If you've ever chosen a model because it sat three points higher on a coding leaderboard, you trusted two things. You trusted the model's work, and you trusted the script that graded it.

On December 6, a company called Fidian published an audit of that second thing. It regraded 30,247 agent runs on 20 benchmarks and reports that **the official graders reject about 30% of valid solutions, and that about 20% of the solutions they pass are broken.**

> The models didn't change. The grader moved the ranking.

[PRAVEEN: 1–2 sentences — have you had an internal eval or a public benchmark tell you one thing about a model and production tell you another? What was the grader checking?]

**Where to find it:** "Benchmarking the benchmarks," Fidian, December 6, 2026, with a companion post, "Introducing Collina," December 7. No individual authors are named. Fidian sells a verifier, so read this as vendor research. I come back to that under limitations.

## What this post covers

- **The problem:** static graders meet open-ended tasks
- **How it works:** the ground truth, the two error rates and the seven failure modes
- **The diagram:** my version, with the ranking rule added
- **The bridge:** a grader is a classifier
- **What the evidence says:** four results, ranked
- **Limitations I'd name:** three, starting with the source
- **Closing and questions**

## The problem: static graders meet open-ended tasks

An agent benchmark gives a model a task and a workspace, then runs a grader over the result. The grader is usually a set of unit tests, a rubric, or an LLM judge.

Open-ended tasks have many valid solutions. A fixed test either demands one of them and rejects the rest, or checks too little and passes broken work.

Fidian is not the first to say so. A paper in May by Wang, Zou and co-authors (arXiv 2605.26079) audited 168 benchmarks with an agent and flagged problems in more than 25.7% of the evaluated tasks. A Berkeley RDI post in April showed that eight agent benchmarks could be exploited for near-perfect scores without solving the tasks.

Fidian's addition is to measure the grader per rollout and report it as precision and recall.

**Takeaway: the grader is part of the benchmark, and it has an error rate.**

## How it works

### Part 1. The ground truth

Fidian calls it the Oracle. Verifier agents inspect each rollout's files and outputs inside the task sandbox. Where they disagree with the official grader, several judge models review the case without knowing which verdict came from which side. The judges are calibrated against human experts.

The result is a lookup table of verdicts for a fixed set of runs from 16 models. It is not a live grader. Fidian puts its remaining noise at "a few percent" and does not give a measured figure.

### Part 2. Two error rates

Precision is the share of official passes that are truly valid. Recall is the share of truly valid solutions that get an official pass.

Averaged across the 20 benchmarks, precision was 80% and recall was 70%. Seven benchmarks cleared 80% on both.

### Part 3. Seven failure modes

Four of them reject valid work: a hidden required method, a hidden required format, a wrong answer key, and a broken harness. The first is the largest cause of false rejections on 15 of the 20 benchmarks. One Terminal-Bench 4.1 task ran ten IPv6 subtests in containers that only had IPv4.

Three of them pass broken work: a requirement no test covers, tests that only cover the easy path, and no integration test. On Harvey LAB, a legal benchmark, a document redline that deleted four contract tables still passed.

### Part 4. The ranking rule

This is the part I'd keep. For each model, Fidian writes the official score as the true pass rate multiplied by recall over precision, where both are measured on that model's runs.

If that ratio is about the same for every model, scores shift and the order survives. If it differs by model, the order changes.

**Takeaway: an inaccurate grader can still rank correctly. An uneven one can't.**

## The diagram

![Two panels. The top panel shows agent rollouts passing through an official grader with 70% recall and 80% precision to produce the official score, with one arrow for valid work rejected and one for broken work passed. The bottom panel compares three benchmarks: Terminal-Bench 4.1, DeepSWE 1.1 and Harvey LAB, with their precision, recall and ranking agreement.](diagram_2026-12-08.png)

*My version. Fidian's post has a precision-versus-recall scatter and separate leaderboard charts. I put the two leaks and the ranking rule on one page, with one benchmark for each way a grader can fail.*

## The bridge

A grader is a binary classifier. It labels each solution pass or fail.

- **Recall** is how much valid work it lets through.
- **Precision** is how much of what it lets through is valid.
- **The leaderboard** is that classifier's output, summed per model.

You would not ship a fraud classifier without a confusion matrix. Most benchmarks ship a grader without one.

## What the evidence says

Ranked by how much each result should change what you do.

**1. Selecting against the grader inflates the score more than the work.** Fidian generated five attempts per task and let the official grader pick one. Official scores rose 13 to 15 points. True scores rose 4 points on DeepSWE 1.1 and Harvey LAB, and 9 on Terminal-Bench 4.1. At 32 attempts, one model's official DeepSWE score reached 97% while its true score went from 12% to 15%. If you use a benchmark's tests as a reward or a filter, this is your result.

**2. Rankings move, and on one benchmark they invert.** Nine of the 20 benchmarks had ranking agreement of 0.50 or better with the Oracle, and three ran negative. On Harvey LAB the top model by the Oracle scored 73% and got 15% officially, in 10th place. On DeepSWE 1.1, where about half of the passes were broken, one model rose from 14th to 4th.

**3. Low recall puts a ceiling on the benchmark.** Terminal-Bench 4.1's grader had 69% recall. The top model there scored 81% by the Oracle and 60% officially. A benchmark that looks unsolved may be limited by its grader.

**4. Hand-patching doesn't keep up.** Fidian patched 84 graders across two benchmarks, froze them, and ran fresh rollouts from five models. Between 50% and 66% of the grading errors were still there, and 8% to 16% of the disagreements were new ones the patches introduced.

Four benchmarks met Fidian's bar on precision, recall and ranking together: Terminal-Bench Science v0.1, HLE-Diamond, SWE-bench Verified and LAB-Bench2.

**Takeaway: read a leaderboard gap as a measurement that carries the grader's error, and size your confidence to match.**

## Limitations I'd name

**1. The source sells the fix.** Fidian built the Oracle, ran the audit, and a day later launched Collina, a verifier scored against that same Oracle. The post names no authors, does not say how many human experts were involved, and links no rollout data or code. It also doesn't say whether benchmark maintainers were told or replied. I found no independent replication, and the two posts disagree with each other on small figures, such as 69%, 71% and 72% for Terminal-Bench 4.1 recall on different cohorts.

**2. The Oracle is itself a grader.** It is agents, judge models and some human review. Its error is stated as "a few percent" and not measured in the post. Fidian reports that two Collina runs agree on about 90% of verdicts, so agentic verification has its own noise.

**3. The strongest claims rest on small slices.** The patching study covers two benchmarks and five models. The 32-attempt curves cover two models. Every run used high reasoning effort and each model's native harness.

## Closing

I usually argue that the system around the model is where the value is. The grader is part of that system, and it is the part that tells you whether the rest is working.

The idea I'd keep is the ratio. An official score is the true rate times recall over precision, and that ratio is rarely reported.

This week, take 20 passes and 20 fails from the eval you trust most and check them by hand. You will have a first estimate of its precision and recall.

## Now I want to hear from you

1. Do you know the false-pass rate of your own eval suite, or only its pass rate?
2. Have you used a benchmark's tests to pick the best of several agent attempts? Did the gain hold in production?
3. Would you trust an agentic verifier whose two runs agree 90% of the time over a deterministic test you know is too narrow?

## References

1. Fidian. "Benchmarking the benchmarks." Fidian blog, December 6, 2026. https://fidian.ai/blog/benchmarking-the-benchmarks/
2. Fidian. "Introducing Collina: Agentic verification for the agentic era." Fidian blog, December 7, 2026. https://fidian.ai/collina/
3. Wang, J., Bianchi, F., Zhu, S., Nie, F., Kwon, Y., Dhingra, B. and Zou, J. "Automated Benchmark Auditing for AI Agents and Large Language Models." arXiv:2605.26079, 2026. https://arxiv.org/abs/2605.26079
4. Wang, H., Mang, Q., Cheung, A., Sen, K. and Song, D. "How We Broke Top AI Agent Benchmarks: And What Comes Next." Berkeley RDI blog, April 2026. https://rdi.berkeley.edu/blog/trustworthy-benchmarks-cont/

---

*Further reading: [link to hub article]. Follow me for a daily breakdown of one AI engineering story, with the numbers and the caveats.*
