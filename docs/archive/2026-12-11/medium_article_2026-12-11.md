# Title options

1. **(Recommended) Grab's analytics-agent exam: how an answer contract and a triage rule took correctness from 15.1% to 91.4%**
   *Subtitle: 18 of 119 on the first run. Then every wrong answer got an owner.*
2. **What "we added evals" doesn't tell you about Grab's analytics agent**
   *Subtitle: A pass contract on every question, a rule that checks the question before the agent, and a five-axis radar for the cases that pass.*
3. **You (probably) don't have an eval problem. You have an ownership problem.**
   *Subtitle: Grab's analysts wrote 119 questions and the agent passed 18. What they built next is worth copying.*

---

# Grab's analytics-agent exam: how an answer contract and a triage rule took correctness from 15.1% to 91.4%

If you've put a data agent in front of colleagues, you know the worry. The answer reads well. It cites a table. You still can't tell whether the number is right.

On December 9, Grab published how it handled that for the analytics agent its Fulfilment Analytics team runs. Analysts wrote 119 questions about their own topics. The agent passed 18. That is **15.1%**. Four months later the score was **91.4%**.

> The exam didn't make the agent smarter. It made every wrong answer somebody's job.

[PRAVEEN: 1–2 sentences, only if true — have you shipped an agent whose answers sounded right and pointed at the wrong metric or table? How did you find out?]

**Where to find it:** "Part 1: Grading an analytics agent like an exam," by Xuejing Song and Raghav Garg, Grab Tech blog, December 9, 2026. It is the only detailed source, and I come back to what that means.

## What this post covers

- **The problem:** a confident tone tells you nothing
- **How it works:** the contract, the triage rule, the review loop and the radar
- **The diagram:** my version, with the two gates drawn in
- **The bridge:** tests with a code owner
- **What the evidence says:** three results, ranked
- **Limitations I'd name:** three of them
- **Closing:** what to write before you tune anything

## The problem: a confident tone tells you nothing

The agent answers questions in Slack and on Grab's internal agent platform. It finds a context document for the topic, queries certified metrics or tables when it needs a number, and replies with its sources.

When the team read the traces from that first run, the failures fell into three patterns. The agent did not find the right domain folder. Or it found the folder and picked a neighbouring document. Or it found the document and answered with an adjacent metric.

Each of those produces a fluent answer. The post also says early trace reviews produced long lists of observations that belonged to no one.

The takeaway: the team had findings. It did not have owners.

## How it works

### Part 1. The answer contract

Each golden case has four fields: a name, the user input, context and an expected output. The expected output is what Grab calls a pass contract. A grader can check it, and an analyst can trace it to its source.

Four rules govern a case. The date is fixed, so "as of 2026-05" and never "last week". The source is named. The contract states the metric, filters and grain to check. For data answers, the queries are shown.

Cases come in four types: conceptual, data, clarification and out-of-scope. An out-of-scope case expects a refusal.

What I like here is the fixed date. A question whose right answer changes every week can't be a test.

### Part 2. The triage rule

When a case fails, the first check is the case itself. Only then is the failure classified and sent to one of three places: a document, a router or the agent. Each place has a named owner.

The order is the design choice. It stops people from changing the agent to satisfy a bad question.

### Part 3. The review loop

Analysts run the loop for their own teams: write or fix a case or document, review and merge, run the eval, triage, fix, rerun. A small set of agent skills carries the steps.

Those skills can edit both the golden dataset and the context documents. That is a risk, and the post names it. An agent could copy expected answers into the documents and raise the score without improving anything.

Grab has two guards. Skills only propose a diff, and an analyst approves each change. And context documents may hold definitions, formulas, source tables and routing cues. They may never hold golden answers, hardcoded values or grading tolerances.

### Part 4. The radar

Correctness is the headline. Next to it sit four more scores from 0 to 100: tool efficiency, speed, token economy and dataset health. The radar never changes the correctness score. It shows where to look.

The reasoning is that a case which passes after many tool calls and a long wait is close to failing.

## The diagram

![Grab's exam loop, redrawn](diagram_2026-12-11.png)

*My redrawn version of the loop Grab describes. I drew the two gates explicitly: the check on the case before the agent, and the analyst approval before any rerun. The grader is a plain box because the post doesn't say whether it is a model, a rule or a person.*

## The bridge: tests with a code owner

If you maintain a test suite, you already have the mental model.

- A golden case is a test, and the pass contract is its assertion.
- The triage rule is the first question of any red build: is the test wrong, or the code?
- The owner map is a CODEOWNERS file for knowledge.
- The radar is the profiler you run on tests that already pass.

The ban on golden answers in documents is the same rule as never hardcoding the expected value into the function under test.

## What the evidence says

Ranked by how much each tells a builder:

1. **15.1% to 91.4% in four months, past a 90% target.** The exam grew from 119 to 301 cases over the period the chart covers. The consequence is trust: analysts can hand routine questions to the agent and still own the answers.
2. **A restructure cut cost with correctness flat.** One topic had 13 documents in a flat folder. Grab split it into two product folders under a smaller router and reran the same cases on the same pinned model. The median case used 28% fewer tokens, tool calls fell 9%, and the clearest case went from 18 tool calls to 6. The pass count did not move. Without the radar, that change would have looked like nothing.
3. **It scaled beyond one team.** Across Grab, golden datasets for the data agent hold more than 5,000 questions, and each team targets at least 200.

Grab is not alone in this. Uber's engineering post from November describes replaying real prompts with and without a skill and having a blind judge pick the better answer. For a warehouse-query skill, the version with the skill won 87% of comparisons. Different method, same habit: measure the system around the model.

## Limitations I'd name

**1. The source can't tell you what moved the score.** The post says the exam and the model both changed after the first run, so the two numbers are not a controlled comparison. It names no model. It does not say how the grader works. I found no independent coverage, so every figure here is Grab's own.

**2. The score is one attempt per case.** Grab uses pass@1 and says a gain is only a direction until it holds on the next run. The folder test was one run per version. The post cites τ-bench, where requiring every one of eight attempts to pass dropped agents below 25%.

**3. The exam only tests what someone thought to write.** Each case is a single turn. The platform can replay a fixed history and grade the next reply, which can't test a whole conversation. Real corrections from users are not used yet. Grab says Part 2 will cover scoring production sessions.

## Closing

I usually argue that the value sits in the system around the model. Here the post never names the model, and I didn't miss it.

The idea I'd keep is the order of the triage rule. Check the question first, then decide who owns the fix.

Before you tune a prompt, write ten questions with a fixed date, a named source and the exact filters. Then write down who fixes each kind of failure.

## Now I want to hear from you

1. When your agent gets an answer wrong, who is the named owner of the fix: the document, the routing or the agent?
2. How do you stop the agent, or the person tuning it, from fitting the exam?
3. Would you ship a change that leaves correctness flat and cuts tokens by 28%, on the evidence of one run?

## References

1. Song, X. and Garg, R. "Part 1: Grading an analytics agent like an exam." Grab Tech blog, December 9, 2026. https://engineering.grab.com/part-1-grading-an-analytics-agent
2. Mager, A., Varbedian, J. and Medisetty, U. K. "How Uber Evals 1 Million Agent Skill Invocations a Month." Uber Engineering, November 23, 2026. https://www.uber.com/us/en/blog/optimizing-ubers-agent-skills/
3. Stiller, E. "How Uber Tests Whether Agent Skills Improve Results." InfoQ, December 9, 2026. https://www.infoq.com/news/2026/12/uber-agent-skills/
4. TLDR Data, December 10, 2026 edition (newsletter summaries of both posts). https://tldr.tech/data
5. "τ-bench." arXiv:2406.12045, 2024 (as cited in the Grab post; not read for this piece). https://arxiv.org/abs/2406.12045

---

*Further reading: [link to hub article]. Follow me for a daily breakdown of one AI engineering story, with the numbers and the caveats.*
